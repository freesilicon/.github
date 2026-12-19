<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/freesilicon/.github/main/profile/assets/banner-dark.jpg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/freesilicon/.github/main/profile/assets/banner-light.jpg">
    <img alt="FreeSilicon — Clean-room open silicon drivers, compilers, and zero-copy runtimes" src="https://raw.githubusercontent.com/freesilicon/.github/main/profile/assets/banner-dark.jpg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/freesilicon/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0%20%7C%20MIT%20%7C%20GPL--2.0-3ECF8E?style=flat-square&labelColor=11151B" alt="Licenses: Apache-2.0, MIT, GPL-2.0"></a>
  <img src="https://img.shields.io/badge/runtime-Zero%20Vendor%20.so-F0B44C?style=flat-square&labelColor=11151B" alt="Runtime: Zero Vendor .so">
  <img src="https://img.shields.io/badge/targets-Unrooted%20Android%20%7C%20Mainline%20Linux-38BDF8?style=flat-square&labelColor=11151B" alt="Targets: Unrooted Android and Mainline Linux">
  <img src="https://img.shields.io/badge/standard-Clean--Room%20CI%20Audited-3ECF8E?style=flat-square&labelColor=11151B" alt="Standard: Clean-Room CI Audited">
</p>

<p align="center">
  <a href="https://github.com/freesilicon/.github/blob/main/VISION.md">Vision</a> &middot;
  <a href="#verified-silicon-milestones">Milestones</a> &middot;
  <a href="#the-open-stack">Repositories</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="https://huggingface.co/freesilicon">Hugging Face</a>
</p>

<p align="center">
  <strong>Clean-room open silicon drivers, compilers, and zero-copy schedulers for non-NVIDIA mobile, edge, and robotics hardware</strong> — shipping standalone Apache-2.0 / MIT / GPL-2.0 infrastructure across <strong>Google Tensor (Pixel 10 &amp; Pixel 11)</strong> and <strong>Qualcomm Snapdragon (<code>IQ-9075</code>, <code>VENTUNO Q</code>, <code>Snapdragon 8 Elite Gen 5</code>)</strong> with zero proprietary vendor runtime walls.
</p>

---

## Verified Silicon Milestones

| Silicon | Stack | Verified Clean-Room Result | Repository |
| --- | --- | --- | --- |
| **Pixel 11 (`CXTP-48-1536`, Tensor G6 — Unrooted)** | Clean-room Mesa PowerVR Volcanic (`DT_NEEDED=0` LL-NDK `.so`) & `FreeUSC` ISA | **`2.59×` faster than stock Vulkan 26.1** on indirect draw (`5.12 ms` vs `13.25 ms`, `#83`), **`1.93×`** opaque LESS UBO (`1.48 ms` vs `2.86 ms`, `#86`), **`1.53×`** K16 3D (`363.5 ms` vs `557.6 ms`, `#77`), `3,200`-frame churn p99 `6.81 ms` (`0` leaks, `#92`), native `FSQRT` `2→1` ULP (`#87`, `freepvr#32`), **`0` GPU/MMU faults** | [freesilicon/mesa](https://github.com/freesilicon/mesa), [freesilicon/freepvr](https://github.com/freesilicon/freepvr) |
| **Pixel 11 EdgeTPU (Tensor G6)** | Bare-metal `/dev/edgetpu-soc` VLIW runtime (`FreeTile` + `ggml-edgetpu`) | **`1,200/1,200` W8A16 dispatches passed** across cold sessions, **`0` CPU fallbacks**, **`58.66 GOPS`** (`143 µs` on `1×2048×2048`, max rel L2 `0.000199`, `freetpu#75`, upstream `llama.cpp#33715`) | [freesilicon/freetpu](https://github.com/freesilicon/freetpu) |
| **Pixel 10 (`DXT-48-1536`, Tensor G5)** | Clean-room Mesa Volcanic Vulkan + mainline Linux 3-bus memory-fabric OPP + EdgeTPU | **Zero-env `151.22 t/s` prefill / `15.12 t/s` decode** on `llama.cpp` (**faster than Google stock Android 17 `DDX 25.3` `14.89 t/s`**, `0/0` faults), `3.66×` decode lift from 3-bus OPP; **`34.84 t/s` `SmolLM2`** (`5.55 TOPS/W`, `20 µs` EdgeTPU ↔ GPU `DMA-BUF`) | [freesilicon/mesa](https://github.com/freesilicon/mesa), [freesilicon/linux](https://github.com/freesilicon/linux), [freesilicon/freetpu](https://github.com/freesilicon/freetpu) |
| **Snapdragon 8 Elite Gen 5 (`SM8850`, `uid=2000` Enforcing)** | Clean-room `Adreno 840` shader-direct `32×32` `AHardwareBuffer` ↔ `Hexagon v81` HMX VLA | **`1,170 FPS` (`M=256`) / `625 FPS` (`M=1024`) — `3.88×` faster than Adreno 840 GPU-only**, `112×` less DSP copy, **`23.19 TFLOPS`** portable `v73–v85` FP16 HMX (`0` mismatches, zero QNN/QAIRT) | [freesilicon/freesched](https://github.com/freesilicon/freesched) |
| **Qualcomm `IQ-9075` & `Arduino VENTUNO Q` + Android AAR** | Clean-room Dual/Single `Hexagon v73` HMX + `Adreno` (`Vulkan`/`Turnip`) zero-copy `DMA-BUF` + Prefab AAR | **`163 FPS`** 3-arm heterogeneous VLA (**`2.68×–8.85×`** vs single-chip), **`11.95 TFLOPS`** Dual-HTP FP16 HMX, non-root Ubuntu Turnip parity; **`16 KiB`-aligned** Google Play Android AAR (`freesched#71`) | [freesilicon/freesched](https://github.com/freesilicon/freesched) |

---

## The Open Stack

| Layer | Repository | License | What It Does |
| --- | --- | --- | --- |
| **Zero-Copy Scheduler** | [freesilicon/freesched](https://github.com/freesilicon/freesched) | `Apache-2.0` | Clean-room C11 `DMA-BUF` / `AHardwareBuffer` + `sync_file` scheduler, `16 KiB`-aligned Android Prefab AAR, and `ggml` adapter across Qualcomm Snapdragon (`FreeHexagon` `v73–v85` + `Adreno`) and Google Tensor (`FreeTPU` + `FreePVR`). |
| **Volcanic Vulkan Driver** | [freesilicon/mesa](https://github.com/freesilicon/mesa) | `MIT` | Clean-room Mesa fork implementing PowerVR Volcanic (`DXT-48-1536` / `CXTP-48-1536`) Vulkan compute & 3D, shipping as an unrooted `DT_NEEDED=0` LL-NDK `.so` and Linux DRM driver. |
| **GPU ISA & Validators** | [freesilicon/freepvr](https://github.com/freesilicon/freepvr) | `Apache-2.0` | Clean-room PowerVR Volcanic specifications (`FreeUSC` shader ISA + `FreeCS` packet specs), offline `freepvr-twin` validators, and differential SPIR-V probes. |
| **EdgeTPU Runtime & Compiler** | [freesilicon/freetpu](https://github.com/freesilicon/freetpu) | `Apache-2.0` | Clean-room bare-metal EdgeTPU C11/C++17 runtime, `FreeTile` VLIW synthesizer, and `ggml-edgetpu` `llama.cpp` backend with zero vendor `.so` dependencies. |
| **Mainline Linux Kernel** | [freesilicon/linux](https://github.com/freesilicon/linux) | `GPL-2.0` | Distro-agnostic mainline Linux kernel for Tensor G5 & Tensor G6 clean-room SoC enablement (PowerVR Volcanic DRM, 3-bus memory-fabric OPP, EdgeTPU, GXP, `iif` DMA-fence bridge). |
| **Open Weights** | [huggingface.co/freesilicon](https://huggingface.co/freesilicon) | Open | Compact open-weight showcase models aligned for local edge execution. |

---

## Architecture

```text
  [ Applications: llama.cpp / ggml / robotics VLA / Vulkan 3D / local agents ]
                                      |
  [ freesilicon/freesched: C11 Zero-Copy DMA-BUF / AHB + sync_file ]
         +----------------------------+----------------------------+
         v                            v                            v
  [ Google Tensor ]         [ Qualcomm Snapdragon ]           [ ARMv9 CPU ]
   freetpu (EdgeTPU)         FreeHexagon v73-v85 HMX           NEON / SME2
   freepvr + mesa (PVR)      Adreno 623/663/840 VK
         +----------------------------+----------------------------+
                                      v
  [ Mainline Linux Kernel: freesilicon/linux (Tensor G5/G6 SoC enablement) ]
```

---

## Clean-Room Standard

Every public repository under `github.com/freesilicon` ships original clean-room code, hardware specifications, frozen C11 ABIs, and offline functional/ABI validators with **zero proprietary blobs, zero vendor `.so`/SDK runtime dependencies, and automated clean-room CI audits**.
