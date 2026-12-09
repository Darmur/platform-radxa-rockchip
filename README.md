# platform-radxa-rockchip

Volumio platform files for Radxa Rockchip boards and modules, built from
Armbian. volumio-os uses this repo as `DEVICEFAMILY="radxa-rockchip"`, and a
device recipe picks its package with `DEVICEBASE` (default: the device name).

| Device | Board | Armbian target |
|---|---|---|
| `rdx-cm3` | Radxa CM3 (RK3566) on the Raspberry Pi CM4 IO Board | `radxa-cm3-rpi-cm4-io`, `current` |

## Build

```
./mkplatform.sh <device> [extra Armbian compile.sh arguments]
```

The script builds U-Boot, the kernel and `armbian-firmware` in the Armbian
tree at `../../armbian-main` (override with `ARMBIAN_DIR`), then writes
`<device>.tar.xz` and `<device>.version` here. The `linux-headers` deb goes to
`headers/<device>-linux-headers-<kernel>.deb.xz`, outside the package;
`xz -dk` on it gives back the `.deb`.

## Layout

| Path | Content |
|---|---|
| `devices/<device>.conf` | Armbian board, branch, release, kernel family, boot script, U-Boot files, extra packaging steps |
| `bootparams/<device>.armbianEnv.txt` | `armbianEnv.txt` of the package; volumio-os fills in the `UUID=` values |
| `kernel-config/volumio.config` | kernel options for every device, applied without the interactive menu |
| `kernel-config/<device>.config` | optional, kernel options for one device |
| `firmware/remove.list` | firmware removed for every device |
| `firmware/<device>.list` | optional, firmware removed for one device |
| `overlay-user/<device>/*.dts` | optional, user overlays compiled into `boot/overlay-user/` |

## Package content

```
<device>/
  boot/Image, dtb/, boot.cmd, boot.scr, armbianEnv.txt, config-*, System.map-*, overlay-user/, .next
  lib/modules/, lib/firmware/
  u-boot/   (rdx-cm3: idbloader.img for sector 64, u-boot.itb for sector 16384)
```

## Adding a device

1. Add `devices/<device>.conf` and `bootparams/<device>.armbianEnv.txt`.
2. Add `kernel-config/<device>.config`, `firmware/<device>.list` or
   `overlay-user/<device>/` if the device needs them.
3. Run `./mkplatform.sh <device>` and commit `<device>.tar.xz`, `<device>.version`
   and `headers/<device>-linux-headers-*.deb.xz`.
