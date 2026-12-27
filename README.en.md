# Redmi K80 (zorn) — Unofficial Infinity-X releases for Android 17

[简体中文](README.md) · **English**

> [!WARNING]
> **Do not flash the Infinity-X 4.3 ROM ZIP from `k80-20261224` (2026-12-27 notice).**
> `zorn-4.3-23.12.2026.zip` contains a corrupt XZ stream in `product` (operation 437, global 2050). Decompression fails even when the published SHA-256 matches. Do not retry this ZIP or wipe data to fix this error. Wait for a verified replacement.

[All releases](https://github.com/zzm001-sys/k80-infinity-release/releases) · [English build guide and credits](https://github.com/zzm001-sys/k80-infinity-build/blob/main/README.en.md)

This repository hosts the builds I publish for the Redmi K80. The source changes and build instructions live in [k80-infinity-build](https://github.com/zzm001-sys/k80-infinity-build).

## Downloads

- **Infinity-X 4.3 ROM ZIP — do not flash.** See the warning above.
- [Infinity-X 4.2](https://github.com/zzm001-sys/k80-infinity-release/releases/tag/k80-20261214) also includes a rollback boot image and my Shizuku APK.

For the 4.2 ROM, download both `part-00` and `part-01` from the **same release**. Follow that release's instructions to merge the files and verify the checksum before flashing.

## Before flashing

Read the release's `README-flash.md`, the [known limitations](https://github.com/zzm001-sys/k80-infinity-build/blob/main/docs/limits.md) and the [build and rollback guide](https://github.com/zzm001-sys/k80-infinity-build/blob/main/docs/build.md). These detailed guides are in Chinese.

Flash only the partitions specified in the instructions, such as `boot`, `dtbo`, `vendor_boot` and `super`. **Never flash bootloader partitions** such as `abl`, `xbl`, `tz` or `uefi`. Doing so may relock the bootloader.
