# Bluetooth MAC Fix for munch (Poco F4)

A Magisk module that restores a valid, stable Bluetooth MAC address on the
Poco F4 (`munch`) when the modem NV Bluetooth address is zeroed. This is the
situation behind the well-known `00:00:00:00:00:00` adapter address and the
pairing/connection failures on AOSP-based ROMs that use the MIUI vendor
(Paranoid Android, LineageOS, etc.).

![Bluetooth working on Poco F4 (munch)](docs/bluetooth-working.png)

## The problem

On `munch`, the Bluetooth address normally comes from modem NV data. If that
data is zeroed (after unlocking the bootloader, formatting data, or flashing a
ROM), the vendor service `vendor.nv_mac` writes `00:00:00:00:00:00` to
`/data/vendor/mac_addr/bt.mac` on every boot. Xiaomi's
`/vendor/bin/init.mi.btmac.sh` then copies that value into
`persist.vendor.service.bdroid.bdaddr`, and the QTI Bluetooth HAL starts with
an all-zero address.

The result: Bluetooth turns on, but pairing fails, devices cannot find the
phone, or connections drop. Copying a file from another ROM or from stock does
not help: the address is device-specific NV data, and `nv_mac` overwrites the
property on every boot.

## What this module does

* Replaces `/vendor/bin/init.mi.btmac.sh` (via Magisk magic mount) with a
  script that runs at the same point in boot.
* Keeps the original behaviour when `bt.mac` contains a valid MAC, so devices
  with healthy NV data are untouched.
* If `bt.mac` is zero/invalid, uses a stable, locally administered MAC
  (`02:xx:xx:xx:xx:xx`) generated once per device.
* A `post-fs-data` hook adopts an existing valid MAC before `nv_mac` zeroes
  the property, so a previously working address is preserved.
* A late `service.sh` fallback checks after boot and restarts Bluetooth only
  if the property is still invalid.
* The MAC survives reboots and ROM updates. It is lost on a factory reset
  (a new one is generated; re-pair Bluetooth devices).

The module does **not** repair the modem NV data. It is a workaround that
gives the Bluetooth stack a valid, stable address. It does not touch Wi-Fi.

## Download

The ready-to-flash ZIP is in this repository:

* [`Bluetooth_MAC_Fix_munch_v2.0.zip`](Bluetooth_MAC_Fix_munch_v2.0.zip)
* SHA-256: `74ac56a9be72a84c24bb0266e758d0ebfda8569578d248ede7c142df4b912099`
* GitHub Releases: <https://github.com/fu5eok/Bluetooth-MAC-Fix-munch/releases>

## Requirements

* Poco F4 (`munch`), bootloader unlocked.
* Magisk v24+ (tested on Magisk 31.1). KernelSU/APatch may work if they
  support Magisk modules, but only Magisk was tested.
* A ROM that uses the MIUI vendor and the QTI Bluetooth HAL. Tested on
  Paranoid Android Topaz 3 (Android 13).

## Installation

1. Download `Bluetooth_MAC_Fix_munch_v2.0.zip` and copy it to the phone.
2. Open Magisk -> Modules -> Install from storage -> select the ZIP.
3. Reboot.

If you are updating from an older version of this module, install the new ZIP
directly over it (same module ID). Do not uninstall the old module first, or
the address may be regenerated.

## Verification on the test device

Tested on a Poco F4 (`munch`) running Paranoid Android Topaz 3 (Android 13)
with Magisk 31.1. The fix kept the chosen MAC across reboots and the paired
Huawei Watch Fit 5 reconnected (`STATE_CONNECTED`). See
[`docs/verification.txt`](docs/verification.txt) for the captured excerpt and
[`docs/bluetooth-working.png`](docs/bluetooth-working.png) for the summary
image.

```
$ adb shell 'su -c "getprop persist.vendor.service.bdroid.bdaddr"'
02:DD:6A:B4:C2:2D

$ adb shell 'su -c "dumpsys bluetooth_manager | grep -iE \"address:|Bonded|Connected|HUAWEI\""'
  address: 02:DD:6A:B4:C2:2D
  Address: 02:DD:6A:B4:C2:2D
  ConnectionState: STATE_CONNECTED
  Bonded devices:
    <watch address> [ DUAL ] HUAWEI WATCH FIT 5-E3A
```

On your own device, verify with:

```sh
adb shell dumpsys bluetooth_manager | grep -i "address:"
```

A valid address looks like `02:xx:xx:xx:xx:xx`, not `00:00:00:00:00:00`.
You can also check the property directly:

```sh
adb shell getprop persist.vendor.service.bdroid.bdaddr
```

### Testing status

* **v1.0** (fixed MAC) was installed and verified on the device above,
  including several reboots and pairing/connecting a Huawei Watch Fit 5.
* **v2.0** was installed over v1.0 (same module ID) on the same device and
  verified after a reboot: the Bluetooth address was preserved
  (`02:DD:6A:B4:C2:2D`), Bluetooth turned on with that address, and the paired
  Huawei Watch Fit 5 reconnected (`STATE_CONNECTED`). The new per-device MAC
  logic is also covered by an automated test suite (23 checks); if you hit any
  issue on your device, please open an issue with your ROM, Magisk version and
  the troubleshooting output below.

## Keeping or changing the MAC

The generated address is stored in `/data/adb/bt_mac_fix/mac.txt`. On devices
where `bt.mac` is zero/invalid, you can force a specific address by editing
that file (root required), putting one MAC per line in
`xx:xx:xx:xx:xx:xx` form, and rebooting. Use a locally administered unicast
address such as `02:...` to avoid collisions with real hardware. On devices
with a valid `bt.mac`, the real hardware address is kept and this file is not
used.

The module adopts the current valid address on first boot, so if Bluetooth was
already working, its address is kept.

## Uninstall

Remove the module in Magisk and reboot. The original vendor script is restored
automatically. On affected devices the address will go back to
`00:00:00:00:00:00` and pairing will fail again.

## Troubleshooting

* Still `00:00:00:00:00:00` after a reboot:
  * Check `adb shell getprop persist.vendor.service.bdroid.bdaddr`.
  * Check that the module is enabled in Magisk.
  * Collect `adb logcat -d -s MiSetBtMac bt_mac_fix` and the output of
    `ls -lZ /data/vendor/mac_addr`.
* Bluetooth connects but a device does not reconnect automatically:
  * Toggle Bluetooth once, or re-pair the device. Some devices cache the old
    address.
* After a factory reset the MAC changes. Re-pair Bluetooth devices.

## Technical details

Boot order on the MIUI vendor:

1. Magisk's `post-fs-data` stage runs `post-fs-data.sh` (before `late_start`).
2. `vendor.nv_mac` reads the modem NV address and writes
   `/data/vendor/mac_addr/bt.mac`.
3. `init.mi.btmac.sh` copies `bt.mac` into
   `persist.vendor.service.bdroid.bdaddr`.
4. The QTI Bluetooth HAL reads that property when it starts.

This module replaces step 3. `post-fs-data.sh` runs before `nv_mac` and saves
the last valid address (or generates one) in `/data/adb/bt_mac_fix/mac.txt` and
`/data/vendor/mac_addr/.bt_mac_fix`. The replacement script prefers a valid
`bt.mac`, then the saved address, then the `vendor.bt_mac_fix.addr` property,
and only generates a new random address as a last resort. `service.sh` runs
after boot as a safety net.

## Changelog

* **v2.0** - per-device stable MAC, preserves existing valid MACs, boot
  fallback.
* **v1.0** - initial fix (fixed MAC, private test).

## Credits

* Module by Eduardo.
* Thanks to the Paranoid Android / LineageOS `munch` maintainers and the XDA
  community.
* Replaces Xiaomi's `init.mi.btmac.sh` (KudProject Development,
  GPL-3.0-or-later OR Apache-2.0).

## License

GPL-3.0. See [`LICENSE`](LICENSE).

## Disclaimer

Flash at your own risk. The author is not responsible for bricked devices,
lost data, or anything else. Keep a backup.
