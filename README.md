# Berylium
<img width="1280" height="720" alt="Berylium logo" src="https://github.com/user-attachments/assets/c2562667-26f4-42d9-b70e-2010a336820f" />

Berylium is a lightweight, performance-focused Chromium fork based on [Thorium](https://github.com/Alex313031/Thorium). It keeps Thorium's compiler optimizations and strips away extra background overhead to run comfortably on older and low-spec machines (such as 4 GB RAM laptops with small SSDs).

## About

Berylium tracks recent Chromium releases via Thorium and inherits its core build optimizations:
- Compiler flags including LTO, PGO, and LLVM loop optimizations
- CPU-specific builds targeting SSE3, SSE4, AVX, and AVX2

Right now, Berylium is primarily configured and tuned for low memory usage and fast startup times rather than adding new browser features. Benchmarks on target hardware (e.g. Intel Pentium Silver N5000, 4 GB RAM) will be added here once standardized tests are completed.

## Differences from Thorium

- **Branding:** Custom name, icon (`berylium.png` / `.ico`), and stripped-down default metadata.
- **Defaults & tuning:** Configured with `--process-per-site`, GPU rasterization, and disabled background networking out of the box to reduce RAM pressure.
- **Storage footprint:** Includes simple launcher-level cache management to keep profile sizes small on 64 GB SSDs.
- **UI & privacy:** Keeps Chromium's native interface minimal without extra telemetry services or preinstalled bloat.

## Installation

Prebuilt packages are not published yet. Currently, Berylium is structured as a portable wrapper/configuration layer over Thorium on Windows 10 and Windows 11.

See `docs/BUILDING.md` (coming soon) for platform notes and future release links.

## Building / Setup

```bash
git clone [https://github.com/CodeBrend/Berylium.git](https://github.com/CodeBrend/Berylium.git)
cd Berylium
