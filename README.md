<div align="center">

# SuperVSR

### Real-Time 4K Video Restoration on Consumer GPUs

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Interactive%204K%20Showcase-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![GitHub Stars](https://img.shields.io/github/stars/chxy95/SuperVSR?style=for-the-badge&logo=github&color=f59e0b)](https://github.com/chxy95/SuperVSR/stargazers)
[![Demo Views](https://hits.sh/chxy95.github.io/SuperVSR.svg?style=for-the-badge&label=Demo%20Views&color=0ea5e9&labelColor=1e293b)](https://chxy95.github.io/SuperVSR/)
[![RTX 5090](https://img.shields.io/badge/RTX%205090-~25%20FPS%204K%20%7C%2032%20FPS%201080p-22c55e?style=for-the-badge&logo=nvidia&logoColor=white)](https://chxy95.github.io/SuperVSR/)
[![RTX 4080](https://img.shields.io/badge/RTX%204080%2016GB-VRAM%20Friendly%20(%E2%89%A413GB)-38bdf8?style=for-the-badge&logo=nvidia&logoColor=white)](https://chxy95.github.io/SuperVSR/)

[**Interactive 4K Demo / 在线交互对比**](https://chxy95.github.io/SuperVSR/) · [**Performance Benchmarks / 性能表现**](#-performance-benchmarks) · [**Key Capabilities / 核心亮点**](#-key-capabilities) · [**Citation**](#-citation) · [**Contact**](#-contact)

<br/>

[![SuperVSR Interactive 4K Showcase](assets/showcase_preview.jpg)](https://chxy95.github.io/SuperVSR/)

<sub>Click the preview above to launch the live interactive 4K comparison page (curtain wipe, 1×–8× zoom, frame stepping & fullscreen).</sub>

</div>

---

## Live Interactive Showcase / 在线交互对比

> **[Open SuperVSR Live Showcase → https://chxy95.github.io/SuperVSR/](https://chxy95.github.io/SuperVSR/)**

Explore **26 curated real-world and public benchmark video comparisons** (`×4 / ×3 / ×2 / ×1`, covering `480p/540p→4K`, `720p→4K`, `1080p→4K`, `4:3 480p→1920p`, `MCL-JCV`, `UDM10`, `VideoLQ`, and `720p/1080p` noisy restoration) directly in your browser:

- **Curtain Wipe / Side-by-Side / Instant Flash (`1`/`2`)** comparison modes
- **`1×–8×` Synchronized Mouse-Wheel Zoom & Drag Pan** + **Fullscreen (`F`)** inspection
- **Frame-by-Frame Stepping (`←`/`→`)** and **`0.25× / 0.5× / 1×`** playback speed control
- **Bilingual Interface (`中文 / English`)** with per-clip RTX 5090 measured & RTX 4080 estimated performance

---

## Key Capabilities / 核心亮点

- **Real-Time 4K Throughput**: Up to **`24.5 – 25.2 FPS`** at 4K / 1920p, **`29.6 – 32.1 FPS`** at 1080p, and **`53.1 – 76.1 FPS`** at ≤960p on a single **RTX 5090**.
- **Consumer 16GB GPU Friendly**: Runs cleanly within **`7.0 – 14.0 GiB`** VRAM (`≤ 12.6 GiB` projected on **RTX 4080 16GB**), making high-resolution restoration practical on single consumer GPUs.
- **Any-Scale (`×1` – `×4`) & Multi-Aspect Support**: Handles `×1` denoising/deblurring and `×2 / ×3 / ×4` super-resolution across `16:9`, `4:3`, and arbitrary resolutions.
- **Sharp Detail & Temporal Consistency**: Recovers fine textures, text, and edges even under heavy compression or noise while maintaining smooth, flicker-free motion across long clips.

---

## Performance Benchmarks / 速度与显存表现

Measured on a **single RTX 5090** (exclusive single-GPU runtime). RTX 4080 16GB figures are hardware-calibrated estimates.

| Resolution & Scale | RTX 5090 Throughput | RTX 5090 VRAM | RTX 4080 16GB Est. FPS | RTX 4080 Est. VRAM |
|---|---:|---:|---:|---:|
| **`1080p / 720p / 540p → 4K`** (`×2` / `×3` / `×4`) | **`24.5 – 24.7 FPS`** | `14.0 GiB` | `~10.8 – 10.9 FPS` | `≤ 12.6 GiB` |
| **`720p → 1440p`** (`×2`) | **`24.7 FPS`** | `13.0 GiB` | `~10.9 FPS` | `≤ 12.6 GiB` |
| **`4:3 480p → 1920p`** (`×4`) | **`25.2 FPS`** | `12.4 GiB` | `~11.1 FPS` | `≤ 12.4 GiB` |
| **`270p → 1080p`** (`×4`, MCL-JCV) | **`31.1 – 32.1 FPS`** | `11.5 GiB` | `~14.0 – 14.5 FPS` | `≤ 11.4 GiB` |
| **`1080p → 1080p`** (`×1` Denoise / Restore) | **`29.6 – 30.6 FPS`** | `13.2 GiB` | `~13.3 – 13.8 FPS` | `≤ 11.4 GiB` |
| **`720p → 720p`** (`×1` Heavy Denoise) | **`66.7 – 70.4 FPS`** | `7.9 GiB` | `~30.1 – 31.7 FPS` | `≤ 7.9 GiB` |
| **`176p → 704p`** (`×4`, UDM10 Heavy) | **`76.0 – 76.1 FPS`** | `7.0 GiB` | `~34.2 – 34.3 FPS` | `≤ 7.0 GiB` |
| **`240p → 960p`** (`×4`, VideoLQ Real) | **`53.1 FPS`** | `7.7 GiB` | `~23.9 FPS` | `≤ 7.7 GiB` |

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

