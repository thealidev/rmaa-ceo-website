---
title: "VectorVision: AI-Friendly Vector & 3D Scene Formats in C++20"
date: "2026-12-10T18:59:00-08:00"
draft: false
---

VectorVision (VectorVisionOrg/VectorVision) is a C++20 reference binary format and codec project built under RMAA Holdings (thealidev) to explore compact, structured representations for 2D vector scenes, sequences, and 3D geometry rather than heavy raw pixel dumps or bloated text.

## Formats in the Repo

| Format | Description |
|---|---|
| **`.svgc`** | Reference binary format for vector-only still scenes. |
| **`.svgv`** | Timestamped vector-frame sequences. The v1 reference codec writes full scenes per frame; temporal delta coding is future work. |
| **`.stpx`** | STEP-derived 3D. Early-stage format aimed at preserving mathematical/logical geometry alongside color and rigging without requiring triangle meshes as the canonical representation. |

## Current Status (Honest Baseline)

**What exists today:** A C++20 + CMake reference codec/library (`src/`, `include/`, `tests/`, `bench/`) with ctest tests and svgv_bench CSV benchmark tooling using zlib, libpng, and libjpeg.

**What is NOT built yet:**

- Not yet a raster-to-curve encoder
- Temporal delta coding is not in `.svgv` yet
- `.stpx` currently stops at signature recognition
- Synthetic benchmark numbers are only a starting point until tested against real, licensed corpora

## Build & Test

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
./build/svgv_bench --csv build/benchmark.csv
./build/svgv_bench --experimental-residual --csv build/benchmark-residual.csv
```

## Links

- GitHub: [VectorVisionOrg/VectorVision](https://github.com/VectorVisionOrg/VectorVision)
- Format specs: `FORMAT.md`, `LOGIC_V0.md`, `STPX_FORMAT.md`

Licensed under MIT (VectorVisionOrg/VectorVision). Feedback, critiques, and ideas on the format specs are welcome.
