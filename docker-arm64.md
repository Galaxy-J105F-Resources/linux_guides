# Docker with arm64 emulation

The SM-J105F is a 32-bit ARM (`armv7`) phone. With QEMU registered in the
kernel, Docker on it can also run `arm64` containers.

**Expect it to be slow.** In our benchmarks arm64 was about 5 to 17 times
slower than native, and building a Go "hello world" took 30 minutes. Use an
`armv7` image whenever one exists.

**How well this is tested:** installing Docker, setting up QEMU, running arm64
containers (including the Compose example) and a reboot were done on a real
SM-J105F with image 2026120807. The removal steps at the end were not tested.
Redis, Node and Go, and the speed figures above, come from earlier tests on the
same phone with older system builds.

## Before you start

- The server image 2026120807 or newer, set up with `j1-setup`. Docker is not
  part of the image.
- The phone online.
- About 300 MB of free space for Docker, QEMU and a few small images.
- A root shell. Run everything below on the phone.

Check that the kernel can register other program formats:

```sh
grep binfmt_misc /proc/filesystems
```

It should print a line containing `binfmt_misc`. If it prints nothing, your
kernel lacks `CONFIG_BINFMT_MISC=y`.

## 1. Install Docker

```sh
apk update
apk add docker docker-cli-compose
```

Make Docker use the system's `containerd` service. Without this, Docker can
race it at boot and start its own empty one, and your images and containers
seem to vanish.

```sh
sed -i 's|^DOCKER_OPTS=.*|DOCKER_OPTS="--containerd /run/containerd/containerd.sock"|' /etc/conf.d/docker
echo 'rc_need="containerd"' >> /etc/conf.d/docker
```

Start both services now and at every boot:

```sh
rc-update add containerd default
rc-update add docker default
rc-service containerd start
rc-service docker start
```

Check that a normal container runs. This prints `armv7l`:

```sh
docker run --rm alpine uname -m
```

## 2. Get QEMU

Use the static QEMU 7.2 from **Debian bookworm**. This command takes it out of a
temporary Debian container and puts it in `/usr/local/bin`:

```sh
docker run --rm -v /usr/local/bin:/out debian:bookworm-slim sh -c \
  'apt-get update && apt-get install -y --no-install-recommends qemu-user-static && cp /usr/bin/qemu-aarch64-static /out/'
```

Check it:

```sh
/usr/local/bin/qemu-aarch64-static --version
```

Do not swap in another QEMU:

- Alpine's `armv7` `qemu-*` user packages crash on this phone, even with
  `--version`.
- QEMU 10.0 and newer cannot run 64-bit programs on a 32-bit machine, so a
  newer Debian will not work either.

## 3. Register QEMU with the kernel

Copy the whole block. The long line must stay on one line, unchanged.

```sh
mkdir -p /etc/binfmt.d
cat > /etc/binfmt.d/qemu-aarch64.conf <<'CONF'
:qemu-aarch64:M::\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\xb7\x00:\xff\xff\xff\xff\xff\xff\xff\x00\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff\xff:/usr/local/bin/qemu-aarch64-static:F
CONF
rc-update add binfmt boot
rc-service binfmt start
```

Check the registration:

```sh
cat /proc/sys/fs/binfmt_misc/qemu-aarch64
```

The output should include `enabled` and `flags: F`. The `F` flag is what lets
the emulator work inside containers.

## 4. Run an arm64 container

This prints `aarch64`:

```sh
docker run --rm --platform linux/arm64 alpine uname -m
```

In a Compose file, set the platform on the service:

```yaml
services:
  web:
    image: nginx:alpine
    platform: linux/arm64
    ports:
      - "80:80"
```

Reboot once and run the `uname -m` test again to confirm it all starts by itself.

## Problems

| What you see | What to check |
|---|---|
| `exec format error` | QEMU is not registered. Run `rc-service binfmt restart`, then the check in step 3. |
| QEMU crashes or segfaults | You are probably using Alpine's QEMU package. Redo step 2. |
| Images or containers disappeared after a reboot | The `containerd` settings in step 1. |

## Updating and removing

The kernel keeps the QEMU file open once registered. After replacing it (by
running step 2 again), reboot.

To remove arm64 emulation:

```sh
rc-update del binfmt boot
rm /etc/binfmt.d/qemu-aarch64.conf /usr/local/bin/qemu-aarch64-static
reboot
```
