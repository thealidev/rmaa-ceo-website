---
title: "DOTNXS (.nxs): Single-File LLM & Dataset Archive in C++17 + Python"
date: "2026-12-10T19:04:00-08:00"
draft: false
---

DOTNXS (DOTNXS-F/DOTNXS) is an MIT-licensed single-file archive format and CLI for AI/LLM weights, assets, and dataset shards, combining a C++17/pybind11 archive writer with Python conversion and runtime tools.

## Quick Facts

| Property | Value |
|---|---|
| **License** | MIT |
| **Core** | C++17 + pybind11 |
| **Runtime** | Python (Inkling) |
| **Frontend** | Vite / React Native Web |
| **Chunk size (default)** | 4 MiB |
| **RAM cache** | 16 MiB default |

## Overview

It packs Safetensors files or full local Transformers directories into `.nxs` archives (default 4 MiB internal chunks via `--chunk-mib`, preserving source tensor bytes without quantizing), fetches Safetensors ranges over HTTP from Hugging Face via `dotnxs convert hf` without downloading a full checkpoint first, and packs Parquet files/shards with range-based row-group reads via `NxsParquetDataset.read_row_group()`.

## Runtime

Its experimental Inkling runtime uses a 16 MiB default RAM chunk cache, file-backed mappings capped at 1.25 GiB (or available disk) for temporary caching, and Numba JIT matvecs for selected NVFP4/MXFP8 experts alongside a Vite/React Native Web frontend (website/) and C++ HTTP gateway + Python worker (server/).

## Current Status

Unit tests run on small fixtures and tokenizer init plus one real decoder layer have run against the public NXS archive, while full 48-application chat generation and end-to-end Docker validation are still in progress. Tight free-tier RAM/CPU limits (like 512 MB RAM and 15-minute spin-downs on Render Free) remain a constraint for multi-layer CPU inference.

## Install and Run

```bash
python -m pip install --upgrade dotnxs
dotnxs convert safetensors input.safetensors output.nxs
dotnxs inspect output.nxs
dotnxs verify output.nxs
python -m unittest discover -s tests -v
```

## Links

- GitHub: [DOTNXS-F/DOTNXS](https://github.com/DOTNXS-F/DOTNXS)
