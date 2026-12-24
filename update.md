# Update the server image

For a phone that already runs the image. Your files, passwords, Wi-Fi settings,
users and containers stay.

**Do not flash a newer server zip in TWRP to update.** TWRP cannot read the
system, so the installer refuses. (Only phones from before the merged Btrfs
volume can still be updated that way.)

## Update

Download `j1minilte-update-<version>.tar` from the
[releases](https://github.com/Galaxy-J105F-Resources/linux_tarballs/releases),
and read the notes of that release. Copy it to the phone:

```sh
scp -O j1minilte-update-<version>.tar root@172.16.42.1:/root/
```

Then, as root on the phone:

```sh
j1-update --reboot /root/j1minilte-update-<version>.tar
```

The package is signed, and `j1-update` refuses a damaged or unofficial one. It
replaces the kernel, its modules and this project's own scripts. Put your own
startup commands in a file of their own, such as `/etc/local.d/99-mine.start`.

You can delete the `.tar` afterwards.

## Other software

```sh
apk update && apk upgrade
```

This is separate from the above: `j1-update` does not upgrade Alpine.

## Go back

If the new version misbehaves but you can still log in:

```sh
j1-update --rollback --reboot
```

This returns to the version before the last update. If the desktop is enabled and
you go back to 2026120906 or older, run `j1-desktop disable` first.

## If the phone no longer starts

Your files are still there; only the kernel has to go back.

1. Take `boot.img` out of the **server zip of the version you had before**.
2. In TWRP: *Install*, *Install Image*, choose `boot.img`, then *Boot*.
3. Reboot, log in, and run `j1-update --rollback --reboot` to put the scripts
   back as well.

We have not tried this route through TWRP's menu. The "Boot" backup from the first
install does not help here: it holds Android's kernel.

## Problems

| What you see | What to do |
|---|---|
| `j1-update: not found` | One-off SSH commands do not search `/usr/local/sbin`. Log in first, or write the full path. |
| `bad signature` | The download is damaged or not from this project. Download it again. |
| `is not newer than the installed` | You already have this version. `--force` installs it again. |
