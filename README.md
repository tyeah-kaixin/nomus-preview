<div align="center">

# NOMUS-preview

### A Neural Operator Model for Universal Simulation

**大道衍 · Nomovance**

[![arXiv](https://img.shields.io/badge/arXiv-2612.27896-b31b1b.svg)](https://arxiv.org/abs/2612.27896)
[![PDF](https://img.shields.io/badge/PDF-22%20pages-1d8280.svg)](https://arxiv.org/pdf/2612.27896)
[![HTML](https://img.shields.io/badge/HTML-arXiv%20HTML-1d8280.svg)](https://arxiv.org/html/2612.27896)
[![Website](https://img.shields.io/badge/website-live-1d8280.svg)](https://tyeah-kaixin.github.io/nomus-preview/)
[![License](https://img.shields.io/badge/license-arXiv%20non--exclusive-64748b.svg)](http://arxiv.org/licenses/nonexclusive-distrib/1.0/)

</div>

[![NOMUS-preview title card — click to watch the promo video](assets/nomus-preview-promo-poster.jpg)](assets/nomus-preview-promo.mp4)

## Interactive website · 在线交互页面

**Live: [GitHub Pages](https://tyeah-kaixin.github.io/nomus-preview/) · [Hugging Face Space](https://huggingface.co/spaces/Tyeahx/nomus-preview)**

An interactive comparison viewer for NOMUS-preview: **12 physical simulation scenarios, 20 data views, and 5 error reports**. Step frame by frame, toggle side-by-side comparisons against baselines and reference solutions, inspect evidence hashes, and run the built-in shallow-water experiment in the browser. The static build is served from [`docs/`](docs/) (GitHub Pages) and deployed to the Hugging Face Space via GitHub Actions.

## Promo video · 宣传视频

▶ **[Watch / download the promo video (3:19, 1080p, Chinese)](assets/nomus-preview-promo.mp4)** — click the title card above or this link.

The video uses a "why do language models end up universal?" analogy to introduce the case for a single universal physical simulation system, then walks through side-by-side comparisons (3D obstacle dam break vs. WorldParticle BF16, acoustics Helmholtz vs. FNO) and the 98-operating-point benchmark sweep.

## Overview

**NOMUS-preview** is a technical report from **Nomovance (大道衍)** presenting a universal physical computation framework that combines a unified neural physics foundation model with a multi-path numerical collaboration engine.

The neural core contains approximately **3B parameters** with a hidden dimension of **2,048** across **24 hybrid layers**:

- **Heterogeneous encoding** — six encoders map distinct input modalities into a unified physical latent space while preserving the original geometry and topology.
- **Hybrid physics backbone** — four parallel branches: multiscale neural operators, spatial attention, selective temporal state space models, and physics coupling modules.
- **Decoding & diagnostics** — multiscale decoders, physics consistency modules, and residual and uncertainty heads that output state predictions together with reliability diagnostics.
- **Physics-aware routing** — a two-stage router schedules four computation paths: parameterized response reuse, direct neural inference, residual-driven local numerical refinement, and standalone numerical solving. Adaptive time integration and a multi-stream mixed-precision GPU runtime deliver full **FP64** output.

## Results at a glance

- Evaluated on a **single consumer GPU (NVIDIA RTX 5060)** across **11 benchmark families** and **98 measured operating points**, with **25 ablations** and **33 references** in the report.
- Under tight error control or improved accuracy relative to official baselines: **1.12× to 1,644×** end-to-end speedups in the 18-row main comparison table — e.g. PlanetSWE long rollout **1,644×**, acoustic waves in random inclusions **591–1,088×**, Sand-3D granular collapse **172–345×**.
- Tight per-frame relative-L2 gate ($10^{-4}$) results include PDEBench circular dam break **18,200 / 18,200** frames, FerroX ferroelectric film **1,600 / 1,600**, and random-inclusion acoustic waves **864 / 864**.
- Inverse design reaches sub-micrometer error convergence with complete decision agreement; the fixed-geometry molecular DFT/SCF extension matches strict independent references. Same-device measurements and cross-device reference results are reported under strictly separated protocols.

## Paper

| | |
|---|---|
| **Title** | NOMUS-preview, A Neural Operator Model for Universal Simulation |
| **arXiv** | [2612.27896](https://arxiv.org/abs/2612.27896) (cs.LG) |
| **PDF** | [arxiv.org/pdf/2612.27896](https://arxiv.org/pdf/2612.27896) |
| **Authors** | E. W., Yi Tan, Mingzhi Ye, Yanhui Chen, Elsie Dai, Tongxu Lin, Shaobin Ling, Zhaorong Dai, Weijian Liu, Langqi Zhao, Wenyuan Li |
| **Length** | 22 pages, 7 figures |

## Citation

```bibtex
@misc{nomuspreview2026,
  title         = {NOMUS-preview, A Neural Operator Model for Universal Simulation},
  author        = {W., E. and Tan, Yi and Ye, Mingzhi and Chen, Yanhui and Dai, Elsie and Lin, Tongxu and Ling, Shaobin and Dai, Zhaorong and Liu, Weijian and Zhao, Langqi and Li, Wenyuan},
  year          = {2026},
  eprint        = {2612.27896},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  url           = {https://arxiv.org/abs/2612.27896}
}
```

## 中文简介

**NOMUS-preview** 是大道衍（Nomovance）的通用物理仿真技术报告：将统一的神经物理基础模型（约 3B 参数、隐藏维度 2,048、24 层混合层）与多路径数值协同引擎结合，覆盖流体、固体力学、材料、波动、颗粒流、等离子体与分子电子结构等物理场景。

核心设计包括：六类异构编码器将不同输入模态映射到统一物理隐空间；四条并行分支（多尺度神经算子、空间注意力、选择性时序状态空间模型、物理耦合模块）推进隐动力学；多尺度解码器、物理一致性模块与残差/不确定性头输出预测与可靠性诊断；两阶段物理感知路由器在四种计算路径间调度（参数化响应复用、直接神经推理、残差驱动局部数值精化、独立数值求解），配合自适应时间积分与多流混合精度 GPU 运行时，最终交付完整 FP64 结果。

实验在单张消费级 GPU（NVIDIA RTX 5060）上覆盖 **11 个评测族、98 个实测操作点、25 项消融、33 篇对照文献**；主表端到端加速比 **1.12×–1,644×**，并包含反问题设计与 DFT/SCF 精度验证。同设备实测与跨设备参考结果按严格分离的口径报告。

- 论文（arXiv）：<https://arxiv.org/abs/2612.27896>
- 宣传视频（3 分 19 秒，1080p，中文动效）：[`assets/nomus-preview-promo.mp4`](assets/nomus-preview-promo.mp4)

## Repository contents

| Path | Description |
|---|---|
| `README.md` | Project overview, links, and citation |
| `assets/nomus-preview-promo.mp4` | 3:19 promo video (1080p) |
| `assets/nomus-preview-promo-poster.jpg` | Title-card poster used above |
| `docs/` | Interactive website static build, served via GitHub Pages |

> Code, model weights, and benchmark datasets are not included in this repository. The paper is distributed under arXiv's [non-exclusive license to distribute](http://arxiv.org/licenses/nonexclusive-distrib/1.0/).
