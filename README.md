<div align="center">

# SuperVSR

### Real-Time 4K Controllable Video Restoration on Consumer GPUs

[![Live Demo v2](https://img.shields.io/badge/Live%20Demo-SuperVSR%20v2%20(Latest)-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![v1 Archive](https://img.shields.io/badge/v1%20Demo-Archive-475569?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chxy95.github.io/SuperVSR/v1/)
[![GitHub Stars](https://img.shields.io/github/stars/chxy95/SuperVSR?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/chxy95/SuperVSR/stargazers)
[![Demo Views](https://hits.sh/chxy95.github.io/SuperVSR.svg?style=for-the-badge&label=Demo%20Views&color=0ea5e9&labelColor=1e293b)](https://chxy95.github.io/SuperVSR/)
[![RTX 5090](https://img.shields.io/badge/RTX%205090-~29%20FPS%204K%20%7C%20~37%20FPS%201080p-22c55e?style=for-the-badge&logo=nvidia&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![VRAM Friendly](https://img.shields.io/badge/12%E2%80%9316GB%20GPUs-Active%20VRAM%20%E2%89%A49.5%20GiB-38bdf8?style=for-the-badge&logo=nvidia&logoColor=white)](https://chxy95.github.io/SuperVSR/)

[**Interactive v2 Demo / v2 在线对比**](https://chxy95.github.io/SuperVSR/) · [**v1 Demo Archive / v1 历史展示**](https://chxy95.github.io/SuperVSR/v1/) · [**Updates / 版本动态**](#-updates--版本动态) · [**Performance Benchmarks / 性能表现**](#-performance-benchmarks--速度与显存表现) · [**Citation**](#-citation--引用) · [**Contact**](#-contact--联系)

<br/>

[![SuperVSR v2 Interactive 4K Showcase](assets/showcase_preview.jpg)](https://chxy95.github.io/SuperVSR/)

<sub>Click the preview above to launch the live interactive <b>SuperVSR v2</b> 4K comparison page (continuous Fidelity ↔ Detail style slider, curtain wipe, 1×–8× zoom, frame stepping & fullscreen). Looking for the original release? Visit the <a href="https://chxy95.github.io/SuperVSR/v1/"><b>SuperVSR v1 Demo Archive</b></a>.</sub>

</div>

---

## Updates / 版本动态

- **`2026.12` — SuperVSR v2 Released**: Faster real-time throughput (**`28.9 – 29.4 FPS`** at 4K UHD, **`37.2 – 37.6 FPS`** at 1080p on RTX 5090), significantly lower active VRAM (**`~8.7 – 9.5 GiB`**, enabling **12–16 GB** consumer GPUs), and a new **Continuous Style Slider (`-1.0 Fidelity ↔ +1.0 Detail`)** with **`0 ms` extra latency**. → **[Launch v2 Live Demo](https://chxy95.github.io/SuperVSR/)**
- **`2026.12` — SuperVSR v1 Initial Release**: Real-time 4K (`24.5 – 25.2 FPS`) and 1080p (`29.6 – 32.1 FPS`) video restoration on single consumer 16 GB+ GPUs across 26 real-world and public benchmark clips. → **[Browse v1 Demo Archive](https://chxy95.github.io/SuperVSR/v1/)** · **[v1.0 Snapshot](https://github.com/chxy95/SuperVSR/tree/v1.0)**

---

## Live Interactive Showcase / 在线交互对比

> **[Open SuperVSR v2 Live Showcase → https://chxy95.github.io/SuperVSR/](https://chxy95.github.io/SuperVSR/)**  
> **[Open SuperVSR v1 Archive (26 clips) → https://chxy95.github.io/SuperVSR/v1/](https://chxy95.github.io/SuperVSR/v1/)**

Explore **18 curated v2 comparisons** (`×4 / ×3 / ×2 / ×1`, covering `AI-Generated 480p→4K`, `540p/720p/1080p→4K`, `4:3 480p→1920p`, `UDM10`, `VideoLQ`, `MCL-JCV`, and `1080p/720p` noisy restoration) directly in your browser:

- **Continuous Style Slider (`-1.0 Fidelity ↔ 0.0 Balanced ↔ +0.5 Crisp ↔ +1.0 Detail`)** — smoothly compare heavy denoising vs. fine-detail synthesis on the exact same frame with **`0 ms` extra latency**
- **Curtain Wipe / Side-by-Side / Instant Flash (`1`/`2`)** comparison modes (wipe `Input` vs. any style stop, or directly wipe two style stops side by side)
- **`1×–8×` Synchronized Mouse-Wheel Zoom & Drag Pan** + **Fullscreen (`F`)** inspection
- **Frame-by-Frame Stepping (`←`/`→`)**, slider shortcuts (`[`/`]`), **Version Switcher (`v2` ↔ `v1`)**, and **Bilingual Interface (`中文 / English`)**

---

## Key Capabilities / 核心亮点

- **Real-Time 4K Throughput (Nearly 30 FPS)**: Up to **`28.9 – 29.4 FPS`** at 4K UHD / 1920p, **`37.2 – 37.6 FPS`** at 1080p, and **`~63.8 – 91.0 FPS`** at ≤960p on a single **RTX 5090** (`+18%` faster than v1).
- **Continuous Fidelity ↔ Detail Control (`0 ms` Overhead)**: Smoothly adjusts restoration style from strong denoising & maximum temporal stability (`-1.0`) to balanced natural restoration (`0.0`), everyday sharpness (`+0.5`), and fine texture synthesis (`+1.0`) for AI-generated & high-detail footage — with **zero speed penalty**.
- **Consumer 12–16 GB GPU Friendly**: Active VRAM stays within **`~5.8 – 9.5 GiB`**, bringing high-resolution 1080p & 4K video restoration comfortably within reach of **RTX 4090 / 4080 / 4070** consumer GPUs.
- **Any-Scale (`×1` – `×4`), Multi-Aspect & Long-Video Stability**: Handles `×1` heavy denoising and `×2 / ×3 / ×4` super-resolution across `16:9`, `9:16`, `4:3`, and arbitrary resolutions with smooth, flicker-free motion over arbitrarily long clips.

---

## Performance Benchmarks / 速度与显存表现

### v1 → v2 Performance Progression / 代际性能提升

| Metric / Capability | SuperVSR v1 ([Archive](https://chxy95.github.io/SuperVSR/v1/)) | **SuperVSR v2** ([Latest](https://chxy95.github.io/SuperVSR/)) | Improvement |
|---|---:|---:|---|
| **RTX 5090 4K Throughput** | `24.5 – 24.7 FPS` | **`28.9 – 29.4 FPS`** | **`+18%` faster (near 30 FPS)** |
| **RTX 5090 1080p Throughput** | `29.6 – 32.1 FPS` | **`37.2 – 37.6 FPS`** | **`+19%` faster** |
| **RTX 4080 16GB Est. (4K / 1080p)** | `~10.8 / ~14.0 FPS` | **`~16.5–17.8 / ~21.5–23.0 FPS`** | **`+55%` higher throughput** |
| **Active VRAM (1080p / 4K)** | `11.5 – 14.0 GiB` | **`~8.7 / ~9.5 GiB`** | **Lower memory footprint** |
| **Consumer GPU Reach** | 16 GB+ GPUs | **12 – 16 GB+ GPUs** | **Extends to RTX 4070 / 5070** |
| **Style Controllability** | Fixed single output | **Continuous Slider (`-1.0 ↔ +1.0`)** | **`0 ms` extra overhead** |

### SuperVSR v2 Consumer GPU Throughput (1080p & 4K Steady-State)

RTX 5090 figures are exclusive single-GPU measurements; RTX 4090 / 4080 / 4070 figures are hardware-calibrated estimates. Throughput is identical across all continuous style slider settings.

| Consumer GPU | GPU VRAM | **1080p Output** (FPS / Active VRAM) | **4K UHD Output** (FPS / Active VRAM) |
|---|---:|---|---|
| **RTX 5090** *(Measured)* | 32 GB | **`37.2 – 37.6 FPS`** · `~8.7 GiB` | **`28.9 – 29.4 FPS`** · `~9.5 GiB` |
| **RTX 4090** *(Est.)* | 24 GB | **`~29.0 – 31.0 FPS`** · `~8.7 GiB` | **`~22.5 – 24.0 FPS`** · `~9.5 GiB` |
| **RTX 4080 / 4080S** *(Est.)* | 16 GB | **`~21.5 – 23.0 FPS`** · `~8.7 GiB` | **`~16.5 – 17.8 FPS`** · `~9.5 GiB` |
| **RTX 4070 / 5070** *(Est.)* | 12 GB | **`~14.0 – 16.0 FPS`** · `≤ 9.5 GiB` | **`~10.0 – 12.0 FPS`** · `≤ 9.5 GiB` |

### SuperVSR v2 Throughput Across Resolutions & Scales

| Resolution & Scale | RTX 5090 Throughput | Active VRAM | RTX 4080 16GB Est. |
|---|---:|---:|---:|
| **`AI-Generated 480p / 540p / 720p / 1080p → 4K`** (`×2` / `×3` / `×4`) | **`28.9 – 29.4 FPS`** | `~9.5 GiB` | `~16.5 – 17.8 FPS` |
| **`4:3 480p → 1920p`** (`×4`) | **`29.4 FPS`** | `~9.2 GiB` | `~17.5 FPS` |
| **`270p → 1080p` / `1080p → 1080p`** (`×4` / `×1`) | **`37.2 – 37.6 FPS`** | `~8.7 GiB` | `~21.5 – 23.0 FPS` |
| **`720p → 720p`** (`×1` Heavy Denoise) | **`~82.0 FPS`**\* | `~6.5 GiB` | `~48.5 FPS` |
| **`176p → 704p` / `240p → 960p`** (`×4`, UDM10 / VideoLQ) | **`~63.8 – 91.0 FPS`**\* | `~5.8 – 6.4 GiB` | `~37.8 – 54.0 FPS` |

<sub>* Sub-1080p throughput figures are calibrated from measured 1080p/4K single-GPU runtime profiles.</sub>

<details>
<summary><b>SuperVSR v1 Historical Benchmarks (Click to expand)</b></summary>

Measured on a single **RTX 5090** (exclusive single-GPU runtime). Interactive clips remain available at **[SuperVSR v1 Demo Archive](https://chxy95.github.io/SuperVSR/v1/)**.

| Resolution & Scale (v1) | RTX 5090 Throughput | RTX 5090 VRAM | RTX 4080 16GB Est. FPS | RTX 4080 Est. VRAM |
|---|---:|---:|---:|---:|
| **`1080p / 720p / 540p → 4K`** (`×2` / `×3` / `×4`) | `24.5 – 24.7 FPS` | `14.0 GiB` | `~10.8 – 10.9 FPS` | `≤ 12.6 GiB` |
| **`720p → 1440p`** (`×2`) | `24.7 FPS` | `13.0 GiB` | `~10.9 FPS` | `≤ 12.6 GiB` |
| **`4:3 480p → 1920p`** (`×4`) | `25.2 FPS` | `12.4 GiB` | `~11.1 FPS` | `≤ 12.4 GiB` |
| **`270p → 1080p`** (`×4`, MCL-JCV) | `31.1 – 32.1 FPS` | `11.5 GiB` | `~14.0 – 14.5 FPS` | `≤ 11.4 GiB` |
| **`1080p → 1080p`** (`×1` Denoise / Restore) | `29.6 – 30.6 FPS` | `13.2 GiB` | `~13.3 – 13.8 FPS` | `≤ 11.4 GiB` |
| **`720p → 720p`** (`×1` Heavy Denoise) | `66.7 – 70.4 FPS` | `7.9 GiB` | `~30.1 – 31.7 FPS` | `≤ 7.9 GiB` |
| **`176p → 704p` / `240p → 960p`** (`×4`, UDM10 / VideoLQ) | `53.1 – 76.1 FPS` | `7.0 – 7.7 GiB` | `~23.9 – 34.3 FPS` | `≤ 7.7 GiB` |

</details>

---

## Citation / 引用

If you find **SuperVSR** helpful in your research or projects, please consider citing:

```bibtex
@misc{supervsr2026,
  author       = {Xiangyu Chen},
  title        = {SuperVSR: Real-Time 4K Video Restoration on Consumer GPUs},
  year         = {2026},
  howpublished = {\url{https://github.com/chxy95/SuperVSR}}
}
```

---

## Contact / 联系

- **Email**: [chxy95@gmail.com](mailto:chxy95@gmail.com)
- **GitHub**: [https://github.com/chxy95/SuperVSR](https://github.com/chxy95/SuperVSR)
