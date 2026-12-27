# k80-infinity-release

**简体中文** · [English](README.en.md)


Redmi K80 (zorn) 自编 Infinity-X 17 的**成品发布仓库**（只放 release 资产，源码/构建配方见
[k80-infinity-build](https://github.com/zzm001-sys/k80-infinity-build)）。

发布内容：
- 完整 ROM（3.4G，分卷 part-00 / part-01，合并方法见各 release 说明）
- 内核 boot.img（BakaSU + SUSFS，含回滚镜像）
- 自编 Shizuku APK

刷机前请看 [build 仓库的 docs](https://github.com/zzm001-sys/k80-infinity-build/tree/main/docs)：
已知限制、构建方式、回滚流程。只刷 boot/dtbo/vendor_boot/super 等分区，
**不要刷 bootloader 分区**（abl/xbl/tz/uefi…）。
