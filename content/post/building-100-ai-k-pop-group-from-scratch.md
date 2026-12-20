---
title: "Building a 100% AI K-Pop Group From Scratch"
date: "2026-12-10T15:41:00-08:00"
draft: false
---

Most virtual idols still rely on human session vocalists, motion-capture actors, or heavy diffusion video pipelines. With NEXIS-4, I wanted to see what happens when you strip out human performers entirely and build every layer of the stack—audio synthesis, synthetic vocal identity, and vector motion visuals—from first principles.

Instead of wrapping off-the-shelf consumer generators, **[NEXIS-4](https://nexis4.rmaa.pk)** acts as a showcase for four custom underlying systems built to run lean and deterministic.

## 1. The Group and Debut (Zero-Day Resonance)

NEXIS-4 is a four-member virtual girl group launched with the debut single "Zero-Day Resonance (0-DAY)". Everything from the vocal tracks and arrangement to the character visuals was generated synthetically with zero human performers.

| Member | ID |
|---|---|
| Kaiya | 01 / N4 |
| Lumen | 02 / N4 |
| Sola | 03 / N4 |
| Vexa | 04 / N4 |

## 2. MusicAI: Harmonic Codebooks and Acoustic Retrieval

Rather than relying purely on end-to-end black-box audio diffusion, MusicAI uses harmonic codebooks and acoustic retrieval to synthesize and refine sound. By indexing pre-computed cyclic harmonic state matrices (`matrix_1500`) alongside linear STFT grids, the audio layer can retrieve, graft, and refine harmonic structure deterministically instead of re-generating every frame from noise.

## 3. VoiceBankSDK: Synthetic Vocal Identities Without Donors

A four-member group needs four distinct vocal timbres that stay consistent across tracks. VoiceBankSDK (RMAAPK/VoiceBankSDK) packages compact `.bin` vocal identity archives engineered without human vocal donors, giving each member a repeatable vocal profile.

## 4. VectorVision: Timed Vector Sequences Instead of Heavy Raster Video

Rendering high-framerate dance and performance visuals with pixel-level video models is compute-heavy and prone to temporal drift. VectorVision (RMAAPK/VectorVision) defines custom geometric formats for vector stills (`.svgc`) and timed sequences of vector scenes (`.svgv`), pairing compact boundary loops and displacement vectors with a lightweight 0.5B foundation model to drive clean motion.

Alongside the media stack, the broader ecosystem also includes **CallSDK**, a custom `.ccc` codec built for low-latency voice pipelines.

## Why Build It This Way?

Keeping the representation compact—pre-computed harmonic matrices, donor-free `.bin` voice banks, and vector scene sequences—means the entire pipeline stays inspectable, modular, and cheap to run compared to brute-force GPU rendering.

You can explore the members, debut release, and project links at **[nexis4.rmaa.pk](https://nexis4.rmaa.pk)**.
