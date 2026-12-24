# Add a user

A fresh install only has `root`. An ordinary user is safer for daily work, and
the [desktop](desktop.md) needs one.

## Before you start

- The server image 2026120807 or newer.
- A root shell on the phone, over USB (`ssh root@172.16.42.1`) or Wi-Fi.
- The phone online, if the user may use `sudo` and it is not installed yet.

## Add the user

```sh
j1-adduser
```

`j1-setup` runs the same questions during the first setup. It asks for:

| Question | Notes |
|---|---|
| Name | Lower case letters, digits, `-` and `_`, starting with a letter or `_`. Enter leaves without adding anyone. |
| Password | At least 8 characters, typed twice. |
| `sudo` | `y` lets the user run commands as root with their own password. |
| SSH public key | Paste one, or press Enter to give the user the same keys as root. |

If something goes wrong, no half-made user is left behind: run it again.
Root can still log in as before.

## Change or remove a user

```sh
passwd NAME                     # new password
addgroup NAME wheel             # allow sudo, if you said yes for any user before
delgroup NAME wheel             # take sudo away
deluser --remove-home NAME      # remove the user AND their files
```

If the desktop is enabled for that user, run `j1-desktop disable` first.

## Problems

| What you see | What to check |
|---|---|
| `j1-adduser: not found` in `ssh root@... j1-adduser` | One-off SSH commands do not search `/usr/local/sbin`. Log in first, or use `/usr/local/sbin/j1-adduser` with `ssh -t`. |
| `Could not install sudo` | The phone is offline. Run `j1-wifi-setup`, then try again. |
