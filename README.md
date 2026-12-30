<div align="center">

# SuperVSR v2

### Real-Time 4K Controllable Video Restoration on Consumer GPUs

[![Live Demo](https://img.shields.io/badge/Live%20Demo-SuperVSR%20v2%204K%20Showcase-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![GitHub Stars](https://img.shields.io/github/stars/chxy95/SuperVSR?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/chxy95/SuperVSR/stargazers)
[![Demo Views](https://hits.sh/chxy95.github.io/SuperVSR.svg?style=for-the-badge&label=Demo%20Views&color=0ea5e9&labelColor=1e293b)](https://chxy95.github.io/SuperVSR/)
[![RTX 5090](https://img.shields.io/badge/RTX%205090-~29%20FPS%204K%20%7C%20~37%20FPS%201080p-22c55e?style=for-the-badge&logo=nvidia&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![Compact Model](https://img.shields.io/badge/Compact%202.76B-~1.7%E2%80%932.5%20GB%20%7C%2012%E2%80%9316GB%20GPU-8b5cf6?style=for-the-badge)](https://chxy95.github.io/SuperVSR/)

[**Interactive 4K Demo / 在线交互对比**](https://chxy95.github.io/SuperVSR/) · [**What's New in v2 / v2 升级亮点**](#-whats-new-in-supervsr-v2--v2-核心升级) · [**Performance Benchmarks / 性能表现**](#-performance-benchmarks--速度与显存表现) · [**Citation**](#-citation--引用) · [**Contact**](#-contact--联系)

<br/>

[![SuperVSR v2 Interactive 4K Showcase](assets/showcase_preview.jpg)](https://chxy95.github.io/SuperVSR/)

<sub>Click the preview above to launch the live interactive SuperVSR v2 4K showcase (continuous Fidelity ↔ Detail style slider, curtain wipe, 1×–8× zoom, frame stepping & fullscreen).</sub>

</div>

---

## Live Interactive Showcase / 在线交互对比

> **[Open SuperVSR v2 Live Showcase → https://chxy95.github.io/SuperVSR/](https://chxy95.github.io/SuperVSR/)**

Explore **18 curated real-world, AI-generated, and public benchmark video comparisons** (`×4 / ×3 / ×2 / ×1`, covering `AI-Generated 480p→4K`, `540p/720p/1080p→4K`, `4:3 480p→1920p`, `UDM10`, `VideoLQ`, `MCL-JCV`, and `1080p/720p` noisy restoration) directly in your browser:

- **Continuous Style Slider (`-1.0 Fidelity ↔ 0.0 Balanced ↔ +0.5 Crisp ↔ +1.0 Detail`)** — interactively compare restoration vs. fine-detail synthesis on the exact same frame with **`0 ms` extra inference overhead**
- **Curtain Wipe / Side-by-Side / Instant Flash (`1`/`2`)** comparison modes (wipe `Input` vs. any style stop, or wipe two style stops directly!)
- **`1×–8×` Synchronized Mouse-Wheel Zoom & Drag Pan** + **Fullscreen (`F`)** inspection
- **Frame-by-Frame Stepping (`←`/`→`)**, slider shortcuts (`[`/`]`), and **Bilingual Interface (`中文 / English`)**

---

## What's New in SuperVSR v2 / v2 核心升级

- **Continuous Fidelity ↔ Detail Control (`0 ms` Overhead)**: One unified model with a continuous style slider (`s ∈ [-1.0, +1.0]`) smoothly spans strong denoising & maximum stability (`-1.0`), balanced natural restoration (`0.0`), everyday clarity (`+0.5`), and ultra-fine texture synthesis (`+1.0`) for AI-generated & high-detail footage — with **zero extra inference latency**.
- **Faster Real-Time 4K Throughput**: Reaches **`28.9 – 29.4 FPS`** at 4K UHD (**nearly 30 FPS real-time**) and **`37.2 – 37.6 FPS`** at 1080p on a single **RTX 5090** (`+18%` faster than v1).
- **Half the Footprint, Broader Consumer GPU Reach**: Compact **`2.76B`** unified model (**`~1.7 – 2.5 GB`** packaged footprint, `-46%` smaller than v1) with only **`~8.7 – 9.5 GiB`** active VRAM — running comfortably on **RTX 4090 / 4080 / 4070 (12–16 GB)** consumer GPUs.
- **Any-Scale (`×1` – `×4`), Any-Aspect & Long-Video Stability**: Handles `×1` heavy denoising and `×2 / ×3 / ×4` super-resolution across `16:9`, `9:16`, `4:3`, and arbitrary resolutions with smooth, flicker-free motion over arbitrarily long videos.

### v1 → v2 Generation Upgrade / 代际性能对比

| Capability / Metric | SuperVSR v1 | **SuperVSR v2** | Improvement |
|---|---:|---:|---|
| **Model Scale** | `5.1B` | **`2.76B`** | **`-46%` parameters** |
| **Packaged Footprint** | `~4.5 GB` | **`~1.7 – 2.5 GB`** | **Nearly `2×` more compact** |
| **RTX 5090 4K Throughput** | `24.5 – 24.7 FPS` | **`28.9 – 29.4 FPS`** | **`+18%` faster (near 30 FPS)** |
| **RTX 5090 1080p Throughput** | `29.6 – 32.1 FPS` | **`37.2 – 37.6 FPS`** | **`+19%` faster** |
| **Active VRAM (1080p / 4K)** | `11.5 – 14.0 GiB` | **`~8.7 / ~9.5 GiB`** | **Fits `12–16 GB` consumer GPUs** |
| **Style Controllability** | Fixed single output | **Continuous Slider (`-1.0 ↔ +1.0`)** | **Single model, `0 ms` overhead** |

---

## Performance Benchmarks / 速度与显存表现

### Consumer GPU Throughput (1080p & 4K Steady-State)

RTX 5090 figures are exclusive single-GPU measurements; RTX 4090 / 4080 / 4070 figures are hardware-calibrated estimates. Speed is identical across all continuous style slider settings (`0 ms` overhead).

| Consumer GPU | GPU VRAM | **1080p Output** (FPS / Active VRAM) | **4K UHD Output** (FPS / Active VRAM) |
|---|---:|---|---|
| **RTX 5090** *(Measured)* | 32 GB | **`37.2 – 37.6 FPS`** · `~8.7 GiB` | **`28.9 – 29.4 FPS`** · `~9.5 GiB` |
| **RTX 4090** *(Est.)* | 24 GB | **`~29.0 – 31.0 FPS`** · `~8.7 GiB` | **`~22.5 – 24.0 FPS`** · `~9.5 GiB` |
| **RTX 4080 / 4080S** *(Est.)* | 16 GB | **`~21.5 – 23.0 FPS`** · `~8.7 GiB` | **`~16.5 – 17.8 FPS`** · `~9.5 GiB` |
| **RTX 4070 / 5070** *(Est.)* | 12 GB | **`~14.0 – 16.0 FPS`** · `≤ 9.5 GiB` | **`~10.0 – 12.0 FPS`** · `≤ 9.5 GiB` |

### Throughput Across Resolutions & Scales

| Resolution & Scale | RTX 5090 Throughput | Active VRAM | RTX 4080 16GB Est. |
|---|---:|---:|---:|
| **`AI-Generated 480p / 540p / 720p / 1080p → 4K`** (`×2` / `×3` / `×4`) | **`28.9 – 29.4 FPS`** | `~9.5 GiB` | `~16.5 – 17.8 FPS` |
| **`4:3 480p → 1920p`** (`×4`) | **`29.4 FPS`** | `~9.2 GiB` | `~17.5 FPS` |
| **`270p → 1080p` / `1080p → 1080p`** (`×4` / `×1`) | **`37.2 – 37.6 FPS`** | `~8.7 GiB` | `~21.5 – 23.0 FPS` |
| **`720p → 720p`** (`×1` Heavy Denoise) | **`~82.0 FPS`**\* | `~6.5 GiB` | `~48.5 FPS` |
| **`176p → 704p` / `240p → 960p`** (`×4`, UDM10 / VideoLQ) | **`~63.8 – 91.0 FPS`**\* | `~5.8 – 6.4 GiB` | `~37.8 – 54.0 FPS` |

<sub>* Sub-1080p throughput figures are calibrated from measured 1080p/4K single-GPU runtime profiles.</sub>

---

## Citation / 引用

If you find **SuperVSR** helpful in your research or projects, please consider citing:

```bibtex
@misc{supervsr2026,
  author       = {Xiangyu Chen},
  title        = {SuperVSR v2: Real-Time 4K Controllable Video Restoration on Consumer GPUs},
  year         = {2026},
  howpublished = {\url{https://github.com/chxy95/SuperVSR}}
}
```

---

## Contact / 联系

- **Email**: [chxy95@gmail.com](mailto:chxy95@gmail.com)
- **GitHub**: [https://github.com/chxy95/SuperVSR](https://github.com/chxy95/SuperVSR)
