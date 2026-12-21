<p align="center">
  <img src="https://raw.githubusercontent.com/kiran-embedded/AETHER-Releases/main/assets/banner.png" alt="AETHER Kernel" width="100%">
</p>

<h1 align="center">⚡ AETHER Kernel — Redmi Note 10 (<code>mojito</code> / <code>sunny</code>)</h1>

<p align="center">
  <a href="https://github.com/kiran-embedded/AETHER-Releases/releases/latest"><img src="https://img.shields.io/badge/Latest-v2.2-10b981.svg?style=flat-square" alt="Latest v2.2"></a>
  <img src="https://img.shields.io/badge/Kernel-4.14.357-success.svg?style=flat-square" alt="Kernel 4.14.357">
  <img src="https://img.shields.io/badge/Android-16%20%7C%2017-blue.svg?style=flat-square" alt="Android 16 | 17">
  <img src="https://img.shields.io/badge/CPUFreq-Reflex-blueviolet.svg?style=flat-square" alt="Reflex">
  <img src="https://img.shields.io/badge/CPUIdle-Nap%20v0.7.0-0ea5e9.svg?style=flat-square" alt="Nap v0.7.0">
  <img src="https://img.shields.io/badge/Stealth-SuSFS%20v2.4.0-10b981.svg?style=flat-square" alt="SuSFS v2.4.0">
</p>

<p align="center">
  Official release hub for <b>AETHER Kernel</b> on Xiaomi Redmi Note 10 (<code>mojito</code> / <code>sunny</code>, Qualcomm SM6150).
</p>

---

## ✨ Latest Release — `v2.2`

| Detail | Value |
| --- | --- |
| **Device** | Xiaomi Redmi Note 10 (`mojito` / `sunny`) |
| **Kernel** | Linux `4.14.357` |
| **Android** | Android 16 & Android 17 ROMs |
| **Root** | Multi-Manager (KernelSU, KernelSU-Next UAPI v5+) |
| **Stealth** | SuSFS `v2.4.0` · NoMount |
| **CPUFreq / CPUIdle** | `reflex` · `nap` (`v0.7.0`) |
| **I/O Scheduler** | `kyber` (`blk-mq`) |
| **ZRAM** | Multi-compression (`lz4` primary + `zstd` recompression) |

### What's New in `v2.2`
- Replaced WebUI module with standalone **Aether Control** app
- Added **Adreno Boost** in Aether Control app
- Updated **Nap** idle governor (Neural Adaptive Predictor `v0.7.0`)
- Tuned thermal engine for cooler temps and sustained performance
- Smoother wake-up after deep sleep (no micro-stutters)
- Overall memory, multitasking, and system stability improvements

### Quick Settings Tiles
- **Bypass Charging** · **DC Dimming** · **Sunlight HBM**
- **Hi-Fi Audio** · **USB Shield** · **FPS Meter**

---

## 📥 Installation

1. Download **`AETHER-Kernel-v2.2-mojito.zip`** from [**Releases**](https://github.com/kiran-embedded/AETHER-Releases/releases/latest).
2. Reboot to recovery (PBRP / TWRP / OrangeFox).
3. Flash the ZIP — your boot image is automatically backed up to `/sdcard`.
4. Reboot to system.

> **Tip:** Flash cleanly over your ROM's stock boot image when switching from another custom kernel.

---

## 🔗 Links

- **Releases:** [kiran-embedded/AETHER-Releases](https://github.com/kiran-embedded/AETHER-Releases/releases)
- **Kernel Source:** [AETHER-Kernel-mojito-OSS](https://github.com/kiran-embedded/AETHER-Kernel-mojito-OSS)
- **Base Kernel:** [ximi-mojito](https://github.com/ximi-mojito/android_kernel_xiaomi_mojito)
- **Managers:** [KernelSU](https://github.com/tiann/KernelSU/releases) · [KSU Next](https://t.me/Rom_project/48125) · [Spoofed](https://t.me/Rom_project/52351)
- **Stealth Modules:** [SuSFS](https://github.com/sidex15/susfs4ksu-module) · [NoMount](https://github.com/maxsteeel/nomount)

---

## 🙏 Credits & Special Thanks

- **Testers & Supporters:** `@Whiteduck07`, `@ham1do`, `@saxo06`, `@MasMasBertelur`
- **Upstream & Ecosystem:** `ximi-mojito`, `osm0sis` (AnyKernel3), `tiann` / `backslashxx` / `rifsxd` (KernelSU / Next), `simonpunk` / `sidex15` (SuSFS), `maxsteeel` (NoMount), `Masahito Suzuki` / `firelzrd` (BORE / Reflex / Nap), Google, Qualcomm, Xiaomi.
