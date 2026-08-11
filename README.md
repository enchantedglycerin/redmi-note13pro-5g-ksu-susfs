# redmi-note13pro-5g-ksu-susfs

KernelSU-Next + SuSFS kernel for the **Xiaomi Redmi Note 13 Pro 5G / POCO X6 5G** (codename **`garnet`**, Qualcomm SM7435), based on the Android Common GKI kernel **`android12-5.10.198`**.

The build keeps a **stock kernel identity** — `/proc/version` and `/proc/config.gz` are byte-identical to the stock boot image — and is compiled with **CFI + thin-LTO + Shadow Call Stack** so it loads the stock `vendor_dlkm` modules unchanged.

## Components

| Component | Source | Version / branch |
|-----------|--------|------------------|
| Base kernel | Android Common Kernel (AOSP) | `android12-5.10.198` |
| Root | [KernelSU-Next](https://github.com/rifsxd/KernelSU-Next) | `dev-susfs` (vendored in `KernelSU-Next/`) |
| Hiding | [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) | SuSFS **v2.2.0**, `gki-android12-5.10` |

Manager app: **KernelSU-Next** (`com.rifsxd.ksunext`, v3.3.0+).

## Device

- Xiaomi Redmi Note 13 Pro 5G / POCO X6 5G — codename **garnet** (Qualcomm SM7435)
- GKI `android12-5.10`, Android 14 / HyperOS
- This is a **GKI** image — it goes into the `boot` partition (repacked into the stock `boot.img`). `vendor_boot`, `dtbo`, etc. are left untouched.

## Building

Toolchain: AOSP clang **r416183b** (or a compatible `android12-5.10` prebuilt clang) plus `aarch64-linux-gnu` binutils.

```sh
export PATH=/path/to/clang-r416183b/bin:$PATH
export ARCH=arm64 LLVM=1 LLVM_IAS=1
export CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu-
export KBUILD_BUILD_USER=build-user KBUILD_BUILD_HOST=build-host   # matches stock

# 1) defconfig — MUST be generated with the full LLVM env (see note below)
make O=out gki_defconfig

# 2) make sure CFI/LTO/SCS + KSU/SUSFS + IKCONFIG are on
scripts/config --file out/.config \
  -d LTO_NONE -e LTO_CLANG -e LTO_CLANG_THIN \
  -e CFI_CLANG -e CFI_CLANG_SHADOW -e SHADOW_CALL_STACK \
  -e KASAN -e KASAN_HW_TAGS -d KASAN_GENERIC -d KASAN_SW_TAGS \
  -e KSU -e IKCONFIG -e IKCONFIG_PROC
make O=out olddefconfig

# 3) build
make O=out Image -j"$(nproc)"
# -> out/arch/arm64/boot/Image
```

> **Build note (important).** Generate `gki_defconfig` with the full LLVM env above. A bare `make gki_defconfig` (without `CROSS_COMPILE`/`CLANG_TRIPLE`) silently drops the LLVM-gated Kconfigs — CFI, thin-LTO and Shadow Call Stack all turn **off**. garnet's stock `vendor_dlkm` modules are CFI-built, so a non-CFI kernel panics on the first indirect call into them and bootloops. Verify `CONFIG_CFI_CLANG=y`, `CONFIG_LTO_CLANG_THIN=y` and `CONFIG_SHADOW_CALL_STACK=y` stuck in `out/.config` before building.

### Stock identity pins

The stock `/proc` identity comes from three edits (already applied in this tree):

- `scripts/setlocalversion` — hardcodes the stock release suffix so `uname -r` / `/proc/version` match.
- `scripts/mkcompile_h` — pins the stock `UTS_VERSION` timestamp and the exact clang/LLD `LINUX_COMPILER` string.
- `kernel/Makefile` — points `IKCONFIG`'s `config_data` at `arch/arm64/configs/stock_defconfig`, so `/proc/config.gz` decompresses to the stock config.

## Flashing

```sh
# repack: swap only the kernel into the stock boot.img (raw -> raw)
magiskboot unpack stock_boot.img
cp out/arch/arm64/boot/Image kernel
magiskboot repack stock_boot.img new-boot.img

# test in RAM first (zero-risk), then flash
fastboot boot  new-boot.img
fastboot flash boot new-boot.img
```

Keep your **stock `boot.img`** as a backup.

## How it was assembled

Reproducing the KSU-Next + SuSFS integration on a clean `android12-5.10.198` tree (WildKernels-style):

```sh
curl -LSs "https://raw.githubusercontent.com/rifsxd/KernelSU-Next/dev-susfs/kernel/setup.sh" | bash -s dev-susfs
git clone https://gitlab.com/simonpunk/susfs4ksu -b gki-android12-5.10
cp susfs4ksu/kernel_patches/fs/*            fs/
cp susfs4ksu/kernel_patches/include/linux/* include/linux/
patch -p1 < susfs4ksu/kernel_patches/50_add_susfs_in_gki-android12-5.10.patch
```

For sublevel `.198` a couple of context fixups are needed (VMA_PAD_START fallback, `set_nameidata` 3-arg). `config KSU depends on KPROBES || SUSFS`, so SuSFS supplies the inline hooks — no separate manual-hook config is required.

## Credits & licensing

- **Android Common Kernel** — © Google LLC and Linux kernel contributors. Base: `android12-5.10.198`. GPL-2.0-only (`COPYING`, `LICENSES/`).
- **KernelSU-Next** — © rifsxd and contributors (`dev-susfs`). GPL-3.0 (`KernelSU-Next/LICENSE`). <https://github.com/rifsxd/KernelSU-Next>
- **susfs4ksu / SuSFS v2.2.0** — © simonpunk and contributors. <https://gitlab.com/simonpunk/susfs4ksu>
- Integration recipe follows **WildKernels** — <https://github.com/WildKernels>

The base kernel remains GPL-2.0-only; KernelSU-Next is GPL-3.0. They are distributed together as an aggregate, each under its own license with complete corresponding source.

## Disclaimer

Unofficial, provided **as-is with no warranty**. Flashing a custom kernel can bootloop or brick your device and may trip Android Verified Boot or affect your warranty. You are responsible for your backups and for what you flash.
