# Kacper-Ports-Kernel-4-Degas

GKI kernel build for the **Xiaomi 14T** (`degas`): Linux **6.1.182**, `android14-6.1`.

> **Work in progress.** Flash at your own risk and keep your stock `boot.img`.

## What's in this repo

| File | Purpose |
|---|---|
| `.github/workflows/build-kernel.yml` | Builds the kernel and packs an AnyKernel3 zip |
| `patches/bore-6.1-gki.patch` | BORE 5.1.0 scheduler |
| `patches/eevdf-bore-6.1-gki.patch` | Experimental: EEVDF + BORE 7.0 instead of CFS |

Sources: [Android Common Kernel](https://android.googlesource.com/kernel/common), tag `android14-6.1-2026-12_r1`.

## Build options

All optional features are off by default.

- **Root:** SukiSU-Nova, with optional SUSFS
- **Scheduler:** BORE or EEVDF + BORE (pick only one)
- **Tuning profile:** `none`, `safe` (MGLRU, BBR), `aggressive`, `battery`
- **LTO:** `none` or `thin`

## How to build

1. Open **Actions** and select the build workflow.
2. Click **Run workflow**. Keep the defaults for the first build.
3. Download the artifact and extract the AnyKernel3 zip from it.

## Notes for degas

- Keep `HZ=250`, the stock vendor modules expect it.
- Keep KASAN enabled, the device hangs at the boot logo without it.

## Credits

Android Common Kernel, BORE, SukiSU-Nova, SUSFS, AnyKernel3.

Kernel code is licensed under GPL-2.0.
