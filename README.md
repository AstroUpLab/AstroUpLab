<div align="center">

# 🛰️ Astroup Lab

### Space Embodied AI · Orbital Manipulation · AI-for-Spacecraft Design

*向上跃升（北京）科技有限公司 · Beijing, China*

[![Website](https://img.shields.io/badge/Website-astroup.com-0F4C81?style=flat-square&logo=googlechrome&logoColor=white)](https://astroup.com)
[![arXiv](https://img.shields.io/badge/arXiv-Publications-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](#-selected-publications-2026)
[![Open Source](https://img.shields.io/badge/Open_Source-5_Projects-16A34A?style=flat-square&logo=github&logoColor=white)](#-open-source-ecosystem)
[![Contact](https://img.shields.io/badge/Contact-wangzizhe%40astroup.com-2563EB?style=flat-square&logo=gmail&logoColor=white)](mailto:wangzizhe@astroup.com)

</div>

---

**Astroup Lab** (**向上跃升（北京）科技有限公司**) builds **physics-grounded embodied AI and autonomous robotics for space** — bridging flight-proven aerospace engineering with world models, foundation models, and AI-for-Science spacecraft design tools for orbital servicing, in-space assembly, and deep-space autonomy.

<div align="center">
  <a href="https://github.com/AstroUpLab/CoMo-WM">
    <img src="https://raw.githubusercontent.com/AstroUpLab/CoMo-WM/main/media/demo_ood_comparison.gif" width="94%" alt="CoMo-WM: Free-Floating Orbital Capture on NASA CALIPSO + Kinova Gen3" />
  </a>
  <p>
    <em>Featured: <a href="https://github.com/AstroUpLab/CoMo-WM"><b>CoMo-WM</b></a> (arXiv:2612.14830) — Conservation-structured SE(3) world model &amp; &gt;1 kHz recoil-compensated capture on a 2.5×-lighter OOD NASA CALIPSO bus.</em>
  </p>
</div>

---

## 🌐 Open-Source Ecosystem

| Project | Pillar | Description & Links | Stack | Stars |
| :--- | :--- | :--- | :---: | :---: |
| **[CoMo-WM](https://github.com/AstroUpLab/CoMo-WM)** | 🦾 Orbital Manipulation | Conservation-structured $SE(3)\times\mathfrak{se}(3)^*$ hybrid world model, label-free IC-CLS inertia ID & $>1\,\text{kHz}$ `CoMo-GJM` capture ([arXiv:2612.14830](https://arxiv.org/abs/2612.14830)) | `JAX` · `MuJoCo-MJX` | [![Stars](https://img.shields.io/github/stars/AstroUpLab/CoMo-WM?style=flat-square)](https://github.com/AstroUpLab/CoMo-WM) |
| **[FlashVLA](https://github.com/AstroUpLab/FlashVLA)** | ⚡ Event-VLA | Wiener-gated `10 Hz`-VLM / `50 Hz`-EVK4 asynchronous Event-VLA for `0.70 m/s` high-speed, `0.04×` extreme low-light, `6.25 Hz` strobe & 3D gravity manipulation ([arXiv:2612.14717](https://arxiv.org/abs/2612.14717)) | `PyTorch` · `MuJoCo` | [![Stars](https://img.shields.io/github/stars/AstroUpLab/FlashVLA?style=flat-square)](https://github.com/AstroUpLab/FlashVLA) |
| **[AstroBench](https://github.com/AstroUpLab/AstroBench)** | 🧪 Space Benchmark | Free-floating capture & ISS cabin manipulation benchmark — 8,414 Objaverse objects, 5 cabins, MELFI & RRM workcells ([arXiv:2610.31064](https://arxiv.org/abs/2610.31064) · [Site](https://astroup.com/astrobench/)) | `Python` · `GLB/Blender` | [![Stars](https://img.shields.io/github/stars/AstroUpLab/AstroBench?style=flat-square)](https://github.com/AstroUpLab/AstroBench) |
| **[SatDesign Studio](https://github.com/AstroUpLab/dsh-satdesign-studio)** | 📐 Spacecraft AI4S | Zero-dependency Python + 60 FPS WebGL Phase 0/A small-satellite conceptual design workbench & DeepSeek Harness (`dsh`) plugin (MDO, 16×16 thermal CAE, 8K Earth, STEP/STL) | `Python` · `WebGL` | [![Stars](https://img.shields.io/github/stars/AstroUpLab/dsh-satdesign-studio?style=flat-square)](https://github.com/AstroUpLab/dsh-satdesign-studio) |
| **[SatDesign-Bench](https://github.com/AstroUpLab/satdesign-bench)** | 📊 AI4S Benchmark | Open, vendor-neutral 4-tier (`L1–L4`) benchmark for spacecraft conceptual design & AI4S co-design agents across 77 real orbiting satellites | `Python` · `AI4S` | [![Stars](https://img.shields.io/github/stars/AstroUpLab/satdesign-bench?style=flat-square)](https://github.com/AstroUpLab/satdesign-bench) |

<div align="center">
  <a href="https://github.com/AstroUpLab/FlashVLA">
    <img src="https://raw.githubusercontent.com/AstroUpLab/FlashVLA/main/media/demo_comparison.gif" width="94%" alt="FlashVLA: Wiener-Gated 50 Hz Asynchronous Event-VLA at 0.70 m/s" />
  </a>
  <p>
    <em>Featured: <a href="https://github.com/AstroUpLab/FlashVLA"><b>FlashVLA</b></a> (arXiv:2612.14717) — Linear-radiance Wiener-gated 50 Hz Event-VLA for 0.70 m/s high-speed blur, 0.04× darkness, 6.25 Hz strobes &amp; 3D gravity interception.</em>
  </p>
</div>

<div align="center">
  <a href="https://github.com/AstroUpLab/dsh-satdesign-studio">
    <img src="https://raw.githubusercontent.com/AstroUpLab/dsh-satdesign-studio/main/docs/images/social_preview.jpg" width="90%" alt="SatDesign Studio — Phase 0/A Small-Satellite Design Workbench" />
  </a>
</div>

---

## 📄 Selected Publications (2026)

- **CoMo-WM: Conservation-Structured Hybrid World Models for Free-Floating Coupled Manipulation**  
  Zizhe Wang, Jia Deng, Yunjian Zhang, Mengyi Yan · [`arXiv:2612.14830`](https://arxiv.org/abs/2612.14830) · [`Code`](https://github.com/AstroUpLab/CoMo-WM)
- **FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation**  
  Zizhe Wang, Yi Huang, Jia Deng, Jianing Li · [`arXiv:2612.14717`](https://arxiv.org/abs/2612.14717) · [`Code`](https://github.com/AstroUpLab/FlashVLA)
- **Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space**  
  Zizhe Wang, Jianing Li, Yao Zhu, Yunjian Zhang, Mengyi Yan, Jingzheng Li, Yi Huang, Jia Deng · [`arXiv:2611.37278`](https://arxiv.org/abs/2611.37278)
- **AI for Science in Space: Orbital Laboratories, Planetary Fieldwork, and Embodied Autonomy**  
  Astroup Lab · [`arXiv:2610.39689`](https://arxiv.org/abs/2610.39689)
- **AstroBench: Benchmarking Free-Floating Capture and Space Robotic Manipulation**  
  Zizhe Wang, Jia Deng, Xin Lu, Zehao Jia, Yi Huang, Yao Zhu · [`arXiv:2610.31064`](https://arxiv.org/abs/2610.31064) · [`Code`](https://github.com/AstroUpLab/AstroBench)
- **Compressing Onboard Language Models for Space Robots under a Behavioral-Fidelity Requirement**  
  Jia Deng, Zizhe Wang, Xin Lu, Zehao Jia, et al. · [`arXiv:2610.29302`](https://arxiv.org/abs/2610.29302)
- **Paired-Outcome Learning for Selective Spacecraft Attitude Capture under Torque Limits**  
  Donghe Chen, Jia Deng, Zehao Jia, Lin Cheng, Shengping Gong · [`arXiv:2610.24763`](https://arxiv.org/abs/2610.24763)
- **Foundation Models for Autonomous Space Robotics: Architectures, Physical Adaptation, and Validation**  
  Zizhe Wang, Jia Deng, Xin Lu, Zehao Jia, Yi Huang, Yao Zhu, Jianing Li, et al. · [`arXiv:2610.23068`](https://arxiv.org/abs/2610.23068)

---

## ⭐ Ecosystem Star History

<div align="center">
  <a href="https://star-history.com/#AstroUpLab/CoMo-WM&AstroUpLab/FlashVLA&AstroUpLab/AstroBench&AstroUpLab/dsh-satdesign-studio&AstroUpLab/satdesign-bench&Date">
    <img src="https://api.star-history.com/svg?repos=AstroUpLab/CoMo-WM,AstroUpLab/FlashVLA,AstroUpLab/AstroBench,AstroUpLab/dsh-satdesign-studio,AstroUpLab/satdesign-bench&type=Date" alt="Astroup Lab Star History" width="700" />
  </a>
</div>

---

<div align="center">
  <b>Astroup Lab · 向上跃升（北京）科技有限公司</b><br/>
  🌐 <a href="https://astroup.com">astroup.com</a> &nbsp;·&nbsp; ✉️ <a href="mailto:wangzizhe@astroup.com">wangzizhe@astroup.com</a> / <a href="mailto:dengjia@astroup.com">dengjia@astroup.com</a>
</div>
