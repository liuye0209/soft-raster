English | [简体中文](./README.zh-CN.md)

# soft-raster

[![Language: C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#quick-start)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero_(No_OpenGL)-16A34A?style=flat-square)](#architecture--engineering-decisions)
[![Stages: L0–L5](https://img.shields.io/badge/Stages-L0_to_L5_Gated-0F172A?style=flat-square)](#stage-progression--numerical-gates)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

A from-scratch **C++17 software rasterizer** (zero external libraries, zero OpenGL) and stage-gated learning workflow that renders `african_head.obj` from Bresenham wireframes (L0) to two-pass shadow mapping (L5) with deterministic numerical acceptance gates at every stage.

## Render Showcase

Compiled and rendered locally from `src/lesson5_shadow.cpp` (`c++ -std=c++17 -O2`, 125 ms on macOS Apple Silicon) with all four Stage 5 numerical gates passing (`G1: 28.56%`, `G2: 4.23e-16`, `G3: 9.10%`, `G4: 56.08%`):

| Stage 5 Final Render (`lesson5_shadow.png`) | Orthographic Shadow Depth Map (`lesson5_shadowmap.png`) |
| :---: | :---: |
| ![Stage 5 Final Shadow-Mapped Render](./docs/renders/lesson5_shadow.png) | ![Stage 5 Orthographic Shadow Map](./docs/renders/lesson5_shadowmap.png) |

## Why & Key Features

When implementing a software rasterizer from scratch, the hardest failure mode is **compounded bugs stacked into one broken frame**—inverted backface culling, flipped UV coordinates, broken perspective division, faceted per-face tangents, clamped specular math, and arbitrary shadow bias colliding simultaneously so visual inspection cannot isolate the root cause.

- **Strict Stage-Gated Progression (`L0` → `L5`)**: Each stage is a standalone `.cpp` executable that prints deterministic quantitative metrics and exits with `0` only when all acceptance gates pass.
- **Zero Dependencies & Pure Standard C++17**: Built solely on standard headers (`<algorithm>`, `<cmath>`, `<vector>`, `<cstdio>`, etc.) with custom math, OBJ loader, TGA I/O, and triangle rasterizer headers in `src/`.
- **Diagnostic Helpers Included**: Ships dedicated debug programs (`debug_winding.cpp`, `debug_selfproj.cpp`, `debug_shadowwinding.cpp`, `debug_turntable.cpp`) and `SKILL.md` documenting common failure signatures and decisive diagnostics.
- **Self-Contained Assets**: Includes `african_head.obj` and diffuse / tangent-space normal / specular TGA maps directly in `assets/`.

### Stage Progression & Numerical Gates

| Stage | Topic | Numerical Acceptance Gate |
| :---: | :--- | :--- |
| **L0** | Bresenham Line Rasterization | Complete head wireframe rendered to TGA |
| **L1** | Triangle Rasterization & Flat Shading | Convex lit / concave dark; intentional mouth artifact demonstrating missing z-buffer |
| **L2** | Barycentric Interpolation, Z-Buffer & UV Texturing | Canvas coverage `56.08%`, UV range within `[0.001, 0.999]` |
| **L3** | Tangent-Space Normal Mapping | Per-fragment orthonormal TBN worst dot correlation `4.4e-16`; surface pore/scar detail visible |
| **L4** | Phong Specular Lighting | Specular highlight (`spec > 0.5`) covers `0.0193%` (nose tip, collarbone, lips) |
| **L5** | Two-Pass Orthographic Shadow Mapping | Shadow map fill `28.56%`; lit-face shadow share `9.10%` (`bias = 0.03`) |

## Architecture & Engineering Decisions

### Repository Layout

```text
soft-raster/
├── SKILL.md            # Stage workflow, coordinate conventions, common pitfalls, and diagnostics
├── README.md           # Project overview and cross-platform build guide (EN)
├── README.zh-CN.md     # Chinese documentation
├── assets/             # african_head.obj + diffuse, tangent-normal, and specular TGA textures
├── src/
│   ├── geometry.h      # vec/mat algebra, lookat, perspective, orthographic transforms
│   ├── model.h         # Wavefront OBJ mesh loader and normalization
│   ├── tga.h           # Uncompressed / RLE TGA reader & writer
│   ├── raster.h        # Shared triangle rasterizer, barycentric clipping & keep-max z-buffer
│   ├── lesson0_wireframe.cpp ... lesson5_shadow.cpp
│   ├── tga2bmp.cpp     # TGA-to-BMP converter utility
│   └── debug_*.cpp     # Targeted winding, projection, and turntable diagnostic harnesses
├── fetch-assets.ps1    # Optional Windows asset downloader with mirror fallback & size checks
└── tga2png.ps1         # Optional Windows batch BMP-to-PNG helper
```

### Key Graphics Pipeline Decisions

1. **Unified Depth Convention (`depth = 1 - z_ndc ∈ [0, 2]`, Larger = Closer)**: Right-handed OpenGL-style camera space paired with a **keep-max** z-buffer so both the main camera pass and the light-space shadow pass obey identical depth comparison semantics.
2. **Explicit Backface Culling Sign Under Screen-Y Flip**: Because TGA screen coordinates flip `y`, front-facing triangles satisfy `area2 < 0` (`if (area2 >= 0) return;`), preventing silent inside-out lighting inversion.
3. **Per-Vertex Tangent Accumulation + Per-Fragment Gram-Schmidt**: Computing tangents per face causes hard faceted seams; `lesson3`–`lesson5` accumulate unnormalized face tangents per vertex, normalize once, and re-orthogonalize against the interpolated smooth normal per fragment (`worst |dot| < 1e-9`).
4. **Histogram-Calibrated Shadow Bias (`0.03`)**: Instead of guessing shadow bias, `lesson5_shadow.cpp` inspects the trimodal `(shadow_z - depth_light)` distribution across sun-facing fragments so `bias = 0.03` eliminates the `±0.006` quantization spike without detaching real occluders.

## Quick Start

### macOS / Linux (`clang++` or `g++`)

```bash
git clone https://github.com/liuye0209/soft-raster.git
cd soft-raster
mkdir -p out

# Build & run Stage 5 (final shadow-mapped head; prints 4 acceptance gates)
c++ -std=c++17 -O2 -Isrc src/lesson5_shadow.cpp -o out/lesson5
./out/lesson5 assets out

# Optional: convert TGA output to BMP for quick viewing
c++ -std=c++17 -O2 -Isrc src/tga2bmp.cpp -o out/tga2bmp
./out/tga2bmp out/lesson5_shadow.tga out/lesson5_shadow.bmp
```

### Windows (MinGW `g++` + PowerShell)

```powershell
mkdir out -Force
g++ -std=c++17 -O2 -Isrc src/lesson5_shadow.cpp -o out/lesson5.exe
.\out\lesson5.exe assets out
g++ -std=c++17 -O2 -Isrc src/tga2bmp.cpp -o out/tga2bmp.exe
.\out\tga2bmp.exe out/lesson5_shadow.tga out/lesson5_shadow.bmp
powershell -NoProfile -ExecutionPolicy Bypass -File tga2png.ps1
```

Each earlier stage (`lesson0_wireframe.cpp` through `lesson4_phong.cpp`) compiles and runs with the same command pattern (`-std=c++17 -O2 -Isrc`, arguments: `assets out`).

## Roadmap

- Add a GitHub Actions workflow compiling and running all 6 gated stages (`L0`–`L5`) on Linux/macOS/Windows to verify every numerical gate automatically.
- Expand `docs/renders/` with an L0–L4 stage progression composite alongside the Stage 5 renders.

## Credits & License

- Course progression and model assets originate from [ssloy/tinyrenderer](https://github.com/ssloy/tinyrenderer), with an independent C++17 implementation, diagnostic utilities, and numerical gate suite built on top.
- Licensed under the [MIT License](./LICENSE) (`Copyright (c) liuye0209`).
