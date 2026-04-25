# apollo-tweaks

Magisk module for Xiaomi Mi 10T (apollo) performance tweaks.

## Tested on
- Device: Xiaomi Mi 10T (apollo)
- ROM: LineageOS 23.2 + MicroG
- Kernel: stock LineageOS kernel

## What it does

| Parameter | Before | After |
|-----------|--------|-------|
| I/O Scheduler | cfq | deadline |
| Swappiness | 60 | 10 |
| Dirty ratio | 20 | 15 |
| Dirty background ratio | 10 | 5 |
| ZRAM algorithm | lzo | lz4 |
| GPU min freq | 305MHz | 400MHz |
| TCP rmem_max | 16MB | 32MB |
| TCP wmem_max | 8MB | 32MB |
| USAP pool | off | on (2-5) |
| Doze | default | aggressive |

## Install
Flash via Magisk Manager.

## Compatibility
Should work on any AOSP-based ROM on apollo.
GPU tweak is apollo-specific (Adreno 650).

## License
MIT
