---
title: "Acoustics AI: Air-Gapped CNC Spindle Protection on ESP32-S3"
date: "2026-12-10T19:02:00-08:00"
draft: false
---

[Acoustics AI](https://ceo.rmaa.pk) (formerly Forge AI, now part of RMAA Holdings and Ali CNC) is an air-gapped CNC spindle defense and acoustic telemetry system built in C++ for the dual-core ESP32-S3 (240 MHz, Xtensa LX7).

## Quick Summary

| Component | Detail |
|---|---|
| **MCU** | Dual-core ESP32-S3 (240 MHz, Xtensa LX7) |
| **Microphone** | INMP441 digital MEMS with Shore 40A gasket, 33-ohm termination, ferrite chokes |
| **Transceiver** | MAX13487 RS-485 |
| **E-stop** | 6N137 optocoupler + 2N7002 MOSFET on 24V industrial inputs |

## Core Hardware & Control Path

- **Sensor & Isolation**: INMP441 digital MEMS microphone mounted with a Shore 40A compression gasket, shielded twisted-pair cabling with 33-ohm source termination resistors and ferrite chokes, and a MAX13487 RS-485 transceiver.

- **Dual-Core ESP32-S3 Loop**: Zero-copy ping-pong DMA for fast transient RMS checks (< 1.5 ms target) alongside Radix-2 FFT / 80-band spectral analysis and Modbus-RTU feed-rate override (FRO).

- **Hardware Interlock**: 6N137 / FOD260L optocoupler with a 2N7002 MOSFET stage for fast E-stop signaling on 24V industrial CNC inputs.

## Key Signal & Protection Modules

- **Chatter & Runout Handling**: Tooth-Harmonic Synchronicity Ratio (THSR) comb filtering, collet runout compensation, tool asymmetry tracking, and 15 ms entry plunge blanking.

- **Cutting Context & Material Logic**: Material stability profiles (6061-T6 aluminum, hardwood/MDF, 360 brass), G0 transit chirp/air-cut gating, and multi-spindle notch filtering.

- **In-Situ Modal Calibration**: Tap-test ring-down analysis, parabolic sub-bin frequency interpolation, damping estimation, and stability lobe recommendations via Modbus registers (0x0041–0x0046).

- **Air-Gapped Lease & Telemetry**: Cutting-hours lease tracking across SRAM, flash, and eFuse tiers, plus AES-256-GCM authenticated telemetry chaining and Ed25519 signing.

## Status & Benchmarks

- Active R&D codebase under [BSL 1.1](https://github.com/thealidev/rmaa-ceo-website/blob/main/LICENSE) with a desktop C++17 simulation harness (`./benchmarks/run_benchmark.sh`), hardware BOM/prototype docs, and validation logs in `/benchmarks`. Portions remain experimental and are being validated against physical bench tests.

> `./benchmarks/run_benchmark.sh`
