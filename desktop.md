# GNOME desktop on the phone's screen

The image is a server without a picture. This adds GNOME on top of it, with
GPU drawing, touch, an on-screen keyboard, automatic rotation and sound.
It is **experimental**.

**How well this is tested:** it was used on a real SM-J105F with image
2026122401, and removed again with 2026122402. Other models are untested.

## Before you start

- Image **2026122401 or newer**. The desktop also exists in 2026120906, but
  there GNOME logs in by itself, **without a password or a screen lock**, and
  there is no sound.
- The phone online, and about 700 MB of free space.
- An ordinary user with a password: see [Add a user](add-user.md).
- A root shell on the phone.

## Enable it

```sh
j1-desktop enable NAME      # installs the packages
reboot
```

Then log in on the screen as `NAME`, with that user's password.

```sh
j1-desktop status
```

## Using it

- **The screen locks** after 2 minutes without a touch, or with *Lock* in the
  system menu. This can also happen during a video.
- **Screen off? Tap it to wake it**, then tap again for the password box.
- **The on-screen keyboard** does not always open on a tap (in Console, for
  example). Swipe up from the bottom edge.
- **Powering off and suspending are refused**, because only the power button
  brings the phone back. GNOME still lists *Power Off*. Restart works, and root
  can still use `poweroff`.
- `root` cannot log in on the screen, and neither can a user without a password.
- Notifications are not shown on the lock screen.
- The screen flashes once a few seconds after login. That works around a GNOME
  50 bug that would otherwise stop automatic rotation.
- Apps feel slower than GNOME itself: the GPU draws GNOME, but the Mali-400 is
  too old for GTK 4 apps, so the CPU draws those.
- File search and online accounts are switched off to save memory, and
  compressed swap in memory (zram) is added.

**The lock does not protect your files.** It stops someone who picks the phone
up, but the storage is not encrypted: TWRP or a USB connection can get at them.

## Back to a plain server

```sh
j1-desktop disable
reboot
```

The packages stay installed, so enabling it again is quick. Do this **before**
`j1-update --rollback`: an older release cannot undo all of it, and could not wake
a screen that had switched off.

### Uninstall it

From image 2026122402 on, this also removes the packages:

```sh
j1-desktop remove
reboot
j1-desktop remove
```

The first run only switches the desktop off if it is running, and asks for the
reboot. The second one uninstalls. If the desktop was already off since the last
start, one run is enough.

Your users, their files and apps you added yourself stay. Remove an app such as
Firefox with `apk del firefox`. Packages that you had before enabling the desktop
stay too, but only if you first enabled it with 2026122402 or newer: earlier
images did not write down which those were.

Without the desktop, the phone's screen shows a root shell without a login, and
sound and touch are off.

## Problems

| What you see | What to do |
|---|---|
| `no such user` | Add one first: [Add a user](add-user.md). |
| `has no password to log in with` | `passwd NAME`, then enable again. |
| `could not install the packages` | The phone is offline. Nothing was changed. |
| After an update from 2026120906 it asks for a password you never set | Log in as root over SSH and run `passwd NAME`. |
| The start hangs | Restart once more. The next boot leaves the GPU, display and sound drivers out, so that SSH works; the one after tries again. |
| The picture is broken | `j1-desktop display copy`, then `reboot`. This display path is simpler: the backlight stays on when the screen locks, and touch does not follow rotation. `j1-desktop display direct` goes back. |
