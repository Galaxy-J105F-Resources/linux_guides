# Install the server image

This replaces Android on a Samsung Galaxy J1 Mini LTE with Alpine Linux: a small
server you reach over USB and Wi-Fi. There are no phone calls, mobile data or
Bluetooth, and Wi-Fi is 2.4 GHz only. A [desktop](desktop.md) can be added later.

> **The install erases the phone, including Android itself.** Use it at your own
> risk.

**Which phones:** everything is tested on the **SM-J105F** only. Since
2026122401 the installer also accepts the SM-J105FN, M, B, G and Y with 1 GB of
RAM and hardware revision 3 or later, but nobody has confirmed those yet. It
refuses other phones before writing anything.

**How well this is tested:** on a real SM-J105F, all steps were done with build
2026120803, using Heimdall and `adb sideload`. The TWRP install and first start
were repeated with 2026120806. Newer releases were installed as updates. Each
[release](https://github.com/Galaxy-J105F-Resources/linux_tarballs/releases)
says what was tested. Odin, and installing from a microSD card, are untested.

## You need

- From the [releases](https://github.com/Galaxy-J105F-Resources/linux_tarballs/releases):
  `j1minilte-server-<version>.zip`, and `twrp-j1minilte-<version>.zip` if the
  phone has no TWRP yet.
- A microSD card, or a PC with `adb`.
- A Linux or macOS PC for the first login. Windows has no built-in driver for
  the phone's USB network (CDC-ECM).

Check the downloads, with `SHA256SUMS` in the same folder:

```sh
sha256sum -c --ignore-missing SHA256SUMS
```

## 1. Flash TWRP

Skip this if the phone already has TWRP. Flashing it does not erase your data,
but may void the warranty. In this build, anyone with the phone and a USB cable
has full access in recovery, because ADB asks for no permission.

1. In Android, tap *Build number* 7 times to get the *Developer options*, and
   turn on **OEM unlock** there. Without it the phone refuses TWRP.
2. Power off. Hold **Volume Down + Home + Power**, then press Volume Up to
   confirm. This is download mode.
3. Unpack the TWRP zip and flash it:
   - **Heimdall** (Linux, macOS): `heimdall flash --RECOVERY recovery.img --no-reboot`
   - **Odin** (Windows): choose `twrp-j1minilte.tar.md5` with the *AP* button,
     **untick *Auto Reboot*** in *Options*, then *Start*.
4. Go straight to recovery: hold **Volume Down + Home + Power** until the screen
   goes black, then at once switch to **Volume Up + Home + Power**. If Android
   starts first, it may put the old recovery back. Then flash again.

The screen may show `SECURE CHECK FAIL: (RECOVERY)`. On our test phone TWRP was
written and started anyway.

## 2. Back up

In TWRP, use *Backup* for **Boot** and **EFS**, to the microSD card or your PC.
EFS holds the phone's IMEI. Keep a copy somewhere else.

Internal storage is erased, so copy your own files off the phone too.

## 3. Install

Install `j1minilte-server-<version>.zip` in one of two ways:

- **microSD card:** *Install*, then choose the zip.
- **PC:** *Advanced*, *ADB Sideload*, then `adb sideload j1minilte-server-<version>.zip`

Do not put the zip on internal storage. The installer takes a few minutes.

Then choose *Reboot*, *System*. The first start takes about a minute.

## 4. Log in over USB

Connect the USB cable. A new network interface appears on the PC. Give it an
address, for example on Linux:

```sh
ip link                                              # find the new enx... name
sudo ip addr add 172.16.42.2/24 dev enx020000000001
sudo ip link set enx020000000001 up
ssh root@172.16.42.1                                 # password: j1minilte
```

## 5. Set it up

On the phone:

```sh
j1-setup
```

It asks for a new root password, an SSH key (optional), the time zone, a Wi-Fi
network and an [extra user](add-user.md) (optional). Until it has run, SSH works
over USB only.

To change the Wi-Fi later, run `j1-wifi-setup`. Open and WPA/WPA2 password
networks work. WPA3-only, WEP and enterprise networks do not.

Done. Next: [update](update.md), [desktop](desktop.md) or
[Docker](docker-arm64.md).

## Good to know

- The old Android system and data partitions become one compressed Btrfs volume of
  about 6.9 GB. **TWRP cannot read or back it up:** back up your files from the
  running phone.
- The phone's own screen shows a root shell without a login, unless the desktop
  is enabled.
- If the system cannot be mounted at boot, a root shell without a password opens,
  on USB only: `nc 172.16.42.1 23`

## Start over, or go back to Android

- **Clean reinstall** (erases everything): in TWRP, *Wipe*, *Format Data*, then
  install the zip again.
- **Android:** flash the full stock firmware with Odin or Heimdall.

## Problems

| What you see | What to do |
|---|---|
| `this installer is only for the 1 GiB SM-J105 LTE variants` | It is another model, or a release before 2026122401 on something other than an SM-J105F. |
| `hardware revisions 0-2 (768 MiB RAM) are not supported` | This phone has too little memory. There is no image for it. |
| `the zip is on internal storage` | Use a microSD card or `adb sideload`. |
| `cannot unmount userdata` | Reboot TWRP and try again. |
| `the zip is corrupt` | Download it again. |
| `holds a Btrfs system` or `already installed` | The system is already there: [update](update.md) it instead, or see the clean reinstall above. |
| SSH says the host key has changed | You reinstalled. Run `ssh-keygen -R 172.16.42.1` on the PC. |
| No Wi-Fi after a start | It takes about 25 seconds. The log is `/var/log/j1-wifi.log`. |
