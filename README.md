# LineageOS 23.2 for Google Kukui (Krane)

LineageOS 23.2, Android 16, for the Lenovo IdeaPad Duet (Google Krane,
sku176). The bootloader stays the factory ChromeOS depthcharge. The image
boots from a USB stick with Ctrl+U, and an installer in that system can
copy it onto the internal eMMC.

The machine this tree was brought up on already had postmarketOS on the
eMMC. The installer can leave that Linux install in place and add Android
beside it, or it can replace the internal system and keep the existing
Android data partition.

## Status

Tested on one Krane sku176. Other Kukui boards are not tested.

The current image reaches the desktop from USB and from the internal
disk. The keyboard, touchscreen, stylus, Wi-Fi, Bluetooth HID, cameras,
battery, and sensors work on this machine. Video playback uses the
hardware H.264 decoder. SELinux is permissive. Video output is not
verified.

The engineering notes under `docs/` are in Chinese. The build and
install instructions below are the ones to follow.

## Download

The latest published image is `lineage-23.2-kodama-4sku-20261201.zip` on the
[kodama-20261201](https://github.com/nnnnnnnnnnnnate/android_device_google_kukui/releases/tag/kodama-20261201)
release: a 4-SKU Kodama installer image plus its `.img.sha256`. Sizes and
SHA-256 values are in the release notes. This repository stays the Kukui
device tree; the published image targets the Kodama SKUs. (The 2026-11-29
source archive remains attached to the `kodama-20261129` release; later source
changes are committed to `main`.)

This build adds a touch-orientation picker to the **Install to eMMC** app
(auto / 0° / 90° / 180° / 270° with an on-screen test), carried into the eMMC
install.

## Known limitations

- Wired USB-C adb is not physically implementable: the port stays in host
  mode for Ctrl+U boot. Use wireless adb.
- Video output (external display) is not verified.
- SELinux is permissive.

## Install

The download is a USB image, not a recovery package. depthcharge does
not run `adb sideload` or an `updater-script`.

See [docs/install.md](docs/install.md).

## Build

See [docs/build.md](docs/build.md).

```
patches/apply-patches.sh /path/to/lineage-23.2
```

Lunch target: `lineage_kukui-trunk_staging-userdebug`.

## Layout

| Path | What it is |
| --- | --- |
| `device/google/kukui` | The device tree. Soong does not follow a directory symlink, so a Lineage tree needs one symlink per file. `patches/apply-patches.sh` creates those links. |
| `local_manifests/kukui.xml` | LineageOS 23.2 projects this build needs beyond the default manifest. |
| `patches/` | Changes to the Lineage tree. They are not Gru patches. |
| `bringup/release/` | Builds the USB zip and writes a USB stick. |
| `bringup/kernel/`, `bringup/camera/` | Kernel and camera patches on top of Linux 6.18.28-mt81. |

## License

The device tree is Apache 2.0. See [LICENSE](LICENSE).

Kernel modules and kernel patches are GPL-2.0-only. The Wi-Fi, Bluetooth,
and SCP firmware files, and the camera prebuilts, keep the licenses named
in [NOTICE](NOTICE). Those licenses are also stored next to the firmware.
