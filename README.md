# OrangeFox Recovery for the Infinix Smart 9 HD (X6532C) — DFE build

OrangeFox Recovery device tree for the **Infinix Smart 9 HD / X6532C**, MediaTek
MT6765, Android 12 (Go), A/B + Virtual A/B.

> This is **not** for the Infinix Smart 9 (X6532) — that model is a Helio G81 /
> MT6769Z, with a different chipset and partition layout.

This is the **auto-DFE** variant (`OF_AUTO_DFE=1`, `FOX_VARIANT=auto-dfe`).
FBE/metadata decryption is replaced by **DFE (Disable Force Encryption)**: the
`/data` encryption flags are removed from the fstab, so Android mounts `/data`
unencrypted and recovery does not try to decrypt it.

## Ready-made image

Released as [`ofrp-12.1-dfe-v1`](https://github.com/ryu4nn/ofrp_X6532C/releases/tag/ofrp-12.1-dfe-v1):

```
vendor_boot.img  67,108,864 bytes (exactly 64 MiB)
sha256 2af2c6ffd7e77483eacd95cdb287f5af64acf1506d73d1ba716a63bbbd7628e2
```

## Why recovery lives in `vendor_boot`

This phone has no `recovery` partition. The stock firmware keeps all recovery
resources in the **vendor ramdisk** inside the `vendor_boot` partition:

```
vendor_boot_a/b.img
├── vendor_ramdisk00   (lz4, 23.4 MB)  -> system/bin/recovery, recovery.fstab, init.recovery.mt6765.rc
├── dtb                (145,728 bytes)
└── AVB footer         (unsigned, Algorithm NONE)
```

The build therefore uses `BOARD_MOVE_RECOVERY_RESOURCES_TO_VENDOR_BOOT := true`
and the `vendorbootimage` target, not `recoveryimage`. The kernel stays in the
`boot` partition and is **never touched**, so a Magisk Kitsune install in the
`boot` ramdisk remains intact.

The same `vendor_boot` also carries the Android first-stage fstab
(`first_stage_ramdisk/fstab.mt6765`). Patching that file is what makes the
device DFE on a normal Android boot, not just inside recovery. Because recovery
and the fstab live in the same partition, the DFE patch persists across ROM
flashes that do not overwrite `vendor_boot`.

## What changed from the FBE build (crypto-v2)

| | FBE build (crypto-v2) | DFE build (this tree) |
|---|---|---|
| `/data` fstab | `fileencryption=…,keydirectory=/metadata/vold/metadata_encryption` | flags removed (plain f2fs) |
| Recovery decrypts `/data` | yes, via Trustonic TEE keymaster/gatekeeper | no decryption needed |
| TEE stack in ramdisk | keymaster 4.1, gatekeeper 1.0, `mcDriverDaemon`, TA registry | removed |
| `TW_INCLUDE_CRYPTO*` | true | removed |
| `init.decrypt.rc` | imported by `init.recovery.mt6765.rc` | removed |
| Android normal boot | encrypted (FBE + metadata) | unencrypted (DFE) |

One extra detail: `vold` (second stage) reads `/vendor/etc/fstab.mt6765`
before `/first_stage_ramdisk/fstab.mt6765`, and the vendor partition is a
read-only erofs image. The first-stage fstab therefore bind-mounts its own
patched copy over `/vendor/etc/fstab.mt6765`:

```
/first_stage_ramdisk/fstab.mt6765 /vendor/etc/fstab.mt6765 none bind first_stage_mount,nofail
```

The bind runs after `/vendor` is mounted and survives the switch to `/system`.
`nofail` keeps a failed bind from aborting first-stage mount; if it ever fails,
the device simply falls back to the stock (encrypted) vendor fstab instead of
bootlooping.

The VINTF manifests are kept (`system/etc/vintf/manifest.xml` and
`vendor/etc/vintf/manifest.xml`); the vendor manifest is harmless and keeps the
recovery build's `PRODUCT_ENFORCE_VINTF_MANIFEST` checks satisfied for the
remaining HALs.

## Tree contents

```
device/infinix/X6532C/
├── BoardConfig.mk            numbers from the dump; OF_AUTO_DFE=1, no TW_INCLUDE_CRYPTO
├── device.mk                 Virtual A/B, dynamic partitions, fastbootd
├── twrp_X6532C.mk            twrp_X6532C product (lunch target)
├── AndroidProducts.mk
├── system.prop               display/USB props only (no crypto/TEE hints)
├── prebuilt/dtb.img          from vendor_boot (sha256 5f2bd3de...)
└── recovery/root/
    ├── init.recovery.mt6765.rc      from the device's vendor_boot
    ├── first_stage_ramdisk/fstab.mt6765   /data encryption flags removed (DFE)
    ├── lib/modules/*.ko            156 modules, vermagic 5.10.237 (from the device)
    ├── vendor/
    │   └── etc/vintf/manifest.xml   stock vendor HAL manifest
    └── system/etc/
        ├── recovery.fstab           /data encryption flags removed (DFE)
        ├── twrp.flags
        └── vintf/manifest.xml       AOSP framework HAL manifest
```

`recovery.fstab` and `twrp.flags` are hand-written, derived from the stock fstab
but **corrected**:

| Wrong in public trees        | Correct on this device                    |
| ---------------------------- | ----------------------------------------- |
| `/metadata` -> `by-name/metadata` | `/metadata` -> `by-name/md_udc` (mmcblk0p10) |
| `/misc` -> `by-name/misc`    | `/misc` -> `by-name/para` (no `misc` partition) |
| `/tee1`, `/tee2`             | `tee_a`, `tee_b` (A/B)                    |
| super 9.126 GB               | super 5,368,709,120 bytes                 |
| kernel modules 5.10.209      | 5.10.237                                  |

Files taken from the device (`lib/modules`, `dtb.img`, init rc files, the
first-stage fstab, `mtk_plpath_utils`, `ueventd.rc`, `cgroups.json`) can be
regenerated with:

```bash
tools/extract_from_device.sh dump/vendor_boot_b.img
```

## Building with GitHub Actions

1. Push the contents of this folder (the `dump/` folder is already git-ignored,
   do not upload it — it holds personal device images).

2. Open the **Actions** tab -> **Build OrangeFox for X6532C** -> **Run workflow**.
   - `fox_branch`: `12.1` (matches Android 12.1; do not pick 14.1 for this device)
   - The workflow exports `OF_AUTO_DFE=1` and `FOX_VARIANT=auto-dfe`.

3. Wait. The OrangeFox source sync is about 45 GB (30-60 minutes), the build
   takes 40-90 minutes. The results land in **Artifacts**: `vendor_boot.img`,
   `build-info.txt`, `SHA256SUMS`.

A stock GitHub runner has only ~30 GB free after cleanup, so if the sync fails on
disk space, build locally instead (see below).

## Local build (fallback)

```bash
export ALLOW_MISSING_DEPENDENCIES=true
export FOX_BUILD_DEVICE=X6532C
export FOX_AB_DEVICE=1
export FOX_VIRTUAL_AB_DEVICE=1
export OF_AUTO_DFE=1
export FOX_VARIANT=auto-dfe
export LC_ALL=C
source build/envsetup.sh
lunch twrp_X6532C-eng
mka adbd vendorbootimage -j"$(nproc)"
```

The output is `out/target/product/X6532C/vendor_boot.img`.

If the bootloader rejects the built image, repack its ramdisk into the stock
container:

```bash
tools/repack_vendor_boot.sh dump/vendor_boot_b.img \
    out/target/product/X6532C/vendor_boot.img \
    vendor_boot_final.img
```

## Flashing

> Before flashing, make sure you have dumps of `boot_a`, `boot_b`,
> `vendor_boot_a`, `vendor_boot_b`, `vbmeta_a` and `vbmeta_b`.
>
> The active slot on this device is **b**. The image may only go to
> `vendor_boot_b`.
> Do not touch `boot`, `init_boot`, `preloader`, `seccfg`, `nvram`, `nvdata` or
> `persist`; Magisk Kitsune lives in `boot` and does not need to change.

Vendor_boot slot b has `AVB flags=3` (verification and hashtree disabled), so the
image does not need to be signed again and `vbmeta` does not need to be flashed.

### Method 1 - fastboot

```bash
adb reboot bootloader
fastboot devices
fastboot getvar current-slot          # must be b
fastboot flash vendor_boot_b vendor_boot.img
fastboot reboot recovery
```

If `fastboot flash` is refused (`not allowed in locked state`), do not force an
unlock (unlocking wipes data). Use method 2 instead.

### Method 2 - dd from a root shell (no fastboot, no unlock)

Boot Android normally, connect adb, then:

```bash
adb push vendor_boot.img /data/local/tmp/vendor_boot.img
adb shell
su
sha256sum /data/local/tmp/vendor_boot.img     # must match SHA256SUMS
dd if=/data/local/tmp/vendor_boot.img of=/dev/block/by-name/vendor_boot_b bs=1M
sync
sha256sum /dev/block/by-name/vendor_boot_b    # verify the write
reboot recovery
```

No other partition is written. If the read-back `sha256sum` differs, write again
before rebooting.

## Switching an encrypted device to DFE

If `/data` is currently encrypted (stock or the previous FBE build), the DFE
recovery cannot read it. That is expected: DFE means unencrypted `/data`.

1. Back up everything you need (Format Data erases apps, photos and internal
   storage).
2. Flash the DFE `vendor_boot.img`.
3. Boot recovery, then **Format Data** (Wipe -> Format Data, type `yes`).
   Formatting `/data` removes the old FBE/metadata-encrypted filesystem.
4. Reboot to system. Android now mounts `/data` unencrypted and does not
   re-encrypt it.

If you want to go back to an encrypted setup, restore the stock `vendor_boot`
and Format Data again (or restore a stock/encrypted backup).

## After TWRP boots

```bash
adb shell mount | grep ' /data '     # must be f2fs, not empty
adb shell ls /sdcard                 # /data/media contents must be visible
adb shell getprop ro.crypto.state    # expected: unencrypted
```

DFE is active when `/data` mounts without any password prompt.

## Rollback

```bash
# fastboot
fastboot flash vendor_boot_b dump/vendor_boot_b.img
fastboot reboot

# or dd from a root shell
dd if=/data/local/tmp/vendor_boot_b_stock.img of=/dev/block/by-name/vendor_boot_b bs=1M
sync && reboot
```

If neither fastboot nor Android can be reached: hold **Volume Up + Power**
(recovery/preloader mode), then restore with SP Flash Tool using the official
X6532C firmware. That is why the partition dumps are kept first.

## Status / limitations

- DFE: `/data` is unencrypted. No FBE/metadata decryption support is included.
- Format Data is required once when coming from an encrypted ROM.
- Normal Android boot uses the DFE fstab from this `vendor_boot`; a ROM that
  overwrites `vendor_boot` will replace both recovery and the DFE fstab.
- Vibration may not work (`regulator-vibrator.ko` loads, but TWRP needs
  `TW_NO_HAPTICS` if it crashes).
- A completely black screen during recovery boot means a panel module did not
  load. Check `lib/modules/modules.load.recovery` and make sure the modules came
  from this device, not from other firmware.

## License

This tree was written from a device dump and follows the AOSP/TWRP scheme. If you
publish builds, the tree source must be public too (GPLv3 for OrangeFox/TWRP).
