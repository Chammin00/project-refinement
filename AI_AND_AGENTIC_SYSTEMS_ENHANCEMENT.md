# AI & Agentic Systems Enhancement Blueprint

## Target Projects
- [How to train your AI](file:///G:/My%20Drive/Antigravity/Projects/How%20to%20train%20your%20AI)
- [personal assistant](file:///G:/My%20Drive/Antigravity/Projects/personal%20assistant)
- [using ai agents for profit](file:///G:/My%20Drive/Antigravity/Projects/using%20ai%20agents%20for%20profit)
- [is this AI](file:///G:/My%20Drive/Antigravity/Projects/is%20this%20AI)
- [ollama](file:///G:/My%20Drive/Antigravity/Projects/ollama)
- [ai models tools from threads](file:///G:/My%20Drive/Antigravity/Projects/ai%20models%20tools%20from%20threads)
- [agent 365](file:///G:/My%20Drive/Antigravity/Projects/agent%20365)
- [ai defense](file:///G:/My%20Drive/Antigravity/Projects/ai%20defense)
- [MCP](file:///G:/My%20Drive/Antigravity/Projects/MCP)
- [geminipc](file:///G:/My%20Drive/Antigravity/Projects/geminipc)
- [Neon- orchestrator](file:///G:/My%20Drive/Antigravity/Projects/Neon-%20orchestrator)
- [DLm AI Agent](file:///G:/My%20Drive/Antigravity/Projects/DLm%20AI%20Agent)

---

## 1. How to train your AI: Local LLM Engine & Quantization Upgrade

### Cutting-Edge Stack (NVIDIA & GitHub Frontier 2026)
- **NVIDIA GTC DC, Dec 8–25, 2026 Releases & Advisories — `NVIDIA/NOCA` + `OpenShell` (`arXiv:2612.29645`), `NVIDIA Dynamo Bulletin 5916` (`CVE-2026-67467`/`67470`/`67463` -> `v1.6.2`/`v1.8.0`), NVIDIA Triton `26.12`, `ollama v0.40.26` (`Muse Glimmer 1.5` & MLX caching), `Mistral 5 Nano`/`Flash`, `Nemotron-Labs Cascade-3-30B-A3B`, `SuperSONIC`, OpenShift AI `CVE-2026-11599`, Nemotron 4 Super, Nemotron 3.5 Decision, Model Risk Bench, TensorRT-LLM `CVE-2026-47472`/`47473`/`24233`/`24269`, ModelOpt `CVE-2026-24141`/`67455`, GPU Driver `CVE-2026-65152`, `CUDA-Quantum CVE-2026-24224`, vLLM `v0.35.0` (`Muse-Glimmer-1.5-30B` & `CVE-2026-149677` / `115917` / `130686` / `130684`), SGLang `CVE-2026-15976` (`v0.5.23`), `V3sr/chonk.cpp v2.3.0`, `Chotu-TTS v0.3` (staged), `llx`, `NVlabs/nanolize`, `openface v0.4.6` & `tandem.cpp` (`NVIDIA/TensorRT-LLM`, `vllm-project/vllm`)**: On **Dec 23–25, 2026**, NVIDIA open-sourced **`NVIDIA/NOCA`** (NVIDIA-Labs Open Computer Agent, `arXiv:2612.29645`), enforcing a strict "two-box" security split separating agent planning inside **`NVIDIA OpenShell`** (`ai-openshell/openshell` kernel-level filesystem/process/network sandbox keeping secrets unreachable) from authenticated HTTPS desktop/browser/terminal controllers that bind actions to fresh screen observations and verify outcomes empirically. Earlier on **Dec 19–23, 2026**, **NVIDIA Security Bulletin 5916** disclosed **13 vulnerabilities** in **NVIDIA Dynamo for Linux (`<= 1.6.1`)** led by **Critical `CVE-2026-67467` (CVSS 9.8)** unauthenticated deserialization RCE, **`CVE-2026-67470`** (ModelExpress missing authentication), and **`CVE-2026-67463`** (workflow action injection)—upgrade immediately to **`v1.6.2` / `v1.8.0+`** (`nvcr.io/nvidia/ai-dynamo/` or `dynamo-platform` Helm). **NVIDIA Triton Inference Server `26.12`** (Dec 2026) ships CUDA `13.5.1.01`, TensorRT `11.5.0.63`, and integrated **vLLM `0.35.0`**, while **Red Hat OpenShift AI (`RHSA-2026:121471`, Dec 22)** fixed **`CVE-2026-11599` (CVSS 9.9)** where `odh-model-controller` could leak cluster-admin bearer tokens via `InferenceService` annotations. Concurrently, **`ollama v0.40.25`–`v0.40.26`** landed reliable tool calling for **Meta `Muse Glimmer 1.5`** (split-half RoPE for text + vision tokens, paired with Dec 19 **vLLM `Muse-Glimmer-1.5-30B`** recipes), automatic MLX conversation paging & Claude Code MLX caching, faster Responses API streaming, quantized trunk imports for **Mistral 5 (`NemoChonk`)** via `mlxrunner`, and block drafting speculative decoding; while **Linux `7.4` GA (Dec 20)** introduces **`io_uring` direct GPU-memory-to-NVMe block transfers** bypassing main RAM. Earlier on **Dec 17–18, 2026**, Mistral AI & NVIDIA (DSX AI Factory / Nemotron Coalition) dropped **`Mistral 5 Nano`** (`95.2B` MoE, `6.7B` active, 256K–1M ctx, *"NemoChonk"*) and **`Mistral 5 Flash`** (`422.1B` MoE, `24.1B` active), while NVIDIA open-sourced **`Nemotron-Labs Cascade-3-30B-A3B`** (30B MoE, 3B active, **1M context**, OpenMDW 1.1 coding agent) and **`SuperSONIC`** (Jetson Thor humanoid locomotion). Earlier, NVIDIA debuted **Nemotron 4 Super** and **Nemotron 3.5 Decision** (live in Ollama alongside Cloudflare **`clef-2`** and Semantic Router **`d3.1-nano`**) alongside **Model Risk Bench** and **Azure Vera Rubin NVL72** previews, and open-sourced **`NVlabs/nanolize`** (CLI + `nanolize serve` MCP server). **Critical Dec 2026 Security Advisories & Releases**: (1) **NVIDIA Dynamo `CVE-2026-67467`/`67470`/`67463`** + **TensorRT-LLM `CVE-2026-47473` (local DoS write-what-where) + Restricted Unpickler, IPC & SSRF (`CVE-2026-47472`, `CVE-2026-24233`, `CVE-2026-24269`) & ModelOpt `CVE-2026-24141` / `CVE-2026-67455` (ONNX/OpenVINO deserialization)**: Upgrade Dynamo to `v1.6.2`/`v1.8.0+`, run inference engines under dedicated unprivileged service accounts, enforce strict weight-loader allowlists, upgrade ModelOpt & TensorRT-LLM `1.4.0` NGC containers, and avoid untrusted `--trust-remote-code` / remote config fetches alongside NGC VEX-audited NIM/vLLM base container patches (`libpcre2`, `pyasn1`, `apt`); (2) **SGLang `CVE-2026-15976` (`GHSA-wf98-gv64-5wrf`, CVSS 9.8 Critical)**: Unsafe `torch.load(..., weights_only=False)` deserialization RCE on `/update_weights_from_disk`—upgrade to **`v0.5.23+`**, bind strictly to `127.0.0.1`, and block update endpoints; (3) **NVIDIA GPU Display Driver `CVE-2026-65152` (CVSS 8.8 - High, Bulletin 5950, Dec 7)**: Linux kernel-mode driver improper authorization allowing unprivileged local GPU users to modify host-shared read-only memory—upgrade Linux drivers immediately to **`580.196.11+`**, **`595.112.13+`**, or **`620.73.04+` / `620.70.10`** (and track Windows **GeForce `621.47`** Reflex / DLSS Multi Frame Generation + **TensorRT-RTX**); (4) **NVIDIA CUDA-Quantum `CVE-2026-24224` (CVSS 9.8 Critical RCE)** plus Isaac Lab & NeMo security fixes; and (5) **vLLM `v0.35.0` (Dec 8, 2026 + Dec 16 Kimi K3.1 Pro MI355X & Dec 19 `Muse-Glimmer-1.5-30B` recipes)**: Migrates official Docker images to **Python 3.14** and **CUDA 13.2.1**, patches **`CVE-2026-149677`** (`decode_frames_pynvvideocodec()` GPU IPC memory pool lease undercounting in `0.25.0–<0.35.0` allowing crafted `media_io_kwargs` `num_frames` inputs to trigger CUDA OOM DoS) alongside **`NVD-CVE-2026-115917`** (default Starlette `CORSMiddleware` wildcard `allowed_origins`), **`CVE-2026-130686`** (CVSS 8.7 media budget DoS), and **`CVE-2026-130684`** (CVSS 5.4 path traversal), drops legacy model wrappers, and adds Day-0 support for **DeepSeek-V4.1**, **Kimi K3.1 Pro**, **Muse Glimmer 1.5**, Blackwell **GB300**, & AMD MI355X. Also evaluate **`V3sr/chonk.cpp v2.3.0`** (Dec 24 upgrade over staged `v2.1.0` in `Popular Github Projects/chonk-cpp/` caching hot MoE experts and overlapping PCIe transfers so 95B *NemoChonk* models run on 12–32 GB GPUs), **`Sudhendra/pretrain-index v0.7.1`**, **`erfanzar/inferrax v0.1.0`**, **`zhu-j-faceonlive/Chotu-TTS` / `KingNish24/chotu-tts v0.3`** (staged in `Popular Github Projects/chotu-tts/`, ~792K param `<1 MB` CPU ONNX TTS), **`llx`** (minimal Rust coding agent for local OpenAI-compatible endpoints without bloated tool definitions), **`tandem.cpp`** (streaming huge MoE models across limited VRAM, system RAM, & NVMe SSDs), **`openface-ai/openface v0.4.6`** (decentralized archival catalog & Go seeder binaries), **`Qwen4-35B-A3B-Unbound`**, **`MiniMax-AI/MFlashKV`**, and **`zellige-ai/basinkv v0.1.1`** (`r/LocalLLaMA` Dec 15–25 year-end roundups on `llama.cpp v1.1.1` / *Basalt* / *NInfer* / `vLLM` running `Mistral 5 Nano`, `Cascade-3-30B-A3B`, `GPT-OSS-20B`, `Gemma4-26B`/`31B`, and `Qwen3.8-27B`/`Qwen4` offline with strict shell sandboxing for local coding agents).
- **NVIDIA TensorRT-LLM 1.4 / 1.5+, TensorRT `11.5.0` Enterprise & Vera Rubin (SM107) GA (`NVIDIA/TensorRT-LLM`)**: Eliminates legacy `trtllm-build` ahead-of-time engine compilation entirely in favor of PyTorch-native checkpoint execution, chunked prefill, in-flight batching, native sparse MLA (Multi-head Latent Attention) FMHA support for DeepSeek-V4 on B200/GB200 (`prims_ts_sparse_mla` FlashInfer CuTe DSL kernel with BF16/FP8 KV caches, fused inverse-RoPE + FP8 output epilogues, and speculative decoding MTP rows), unified 4-bit KV cache storage (NVFP4 MLA), **DSA FP4/FP8 decode kernels, GVR Top-K, and Skip Softmax Attention**, **TensorRT `11.5.0` (on CUDA 13.5, adding Windows-on-ARM for GB300 and Linux ARM SBSA hardware compatibility layers) & Modeling V2 for Vera Rubin (`SM107`, 50 sparse PFLOPS NVFP4, HBM4) & GB300** (including **`Kimi K3.1 Pro` / `Kimi K3`** MXFP4 & NVFP4 targets, **`GLM-5.3-Flash`**, and **`Qwen3.8-Flash-Next`** low-latency routing) with **Distributed Weight Data Parallelism (DWDP)** and uGPU locality-aware MoE routing, CUDA Graph enablement for **Nemotron-H / Nemotron 3.5 Super VL**, Anthropic `/v1/messages` + native gRPC serving + Prometheus metrics, disaggregated serving (**gen-first scheduling** and **conversation affinity routing**), **EAGLE3 dynamic trees**, **PARD / DSpark / Suffix Automaton drafters**, DFlash 2 speculative decoding, **KV-Cache Manager V2** mandatory default (`use_kv_cache_manager_v2=True`), and a C++ TRTLLM-based standard sampler (`sampler_type` in `SamplingConfig`), paired with **ModelOpt v0.48–v0.49** (`vllm_serve_fakequant` without `--enforce-eager` and `hf_quant_config.json` multi-GPU schemas), **Azure Vera Rubin NVL72** previews, and **GTC Washington, D.C. (Nov/Dec 2026)** open-model releases via **Microsoft Foundry Managed Compute** / NIM / vLLM / SGLang: **Nemotron 4 Super** (early 2027 delivering up to 5x coding/agentic throughput, followed by *Ultra* and *Lightning*) and **Nemotron 3.5 Decision** (8B post-trainable fast routing, tool-selection, and human-handoff model slated for mid-December 2026).
- **CUDA `13.5.1` GA Ecosystem (`cub::DeviceBatchedTopK`, FlashInfer `0.7.2.post1`, cuBLASLt Grouped GEMM), `CUDA Tile`, `QuixiAI/nvdriver` (`v0.2.0`) & NVIDIA `Kumo Engine` (`DiskGraph`)**: **NVIDIA CUDA Toolkit `13.5.1` (Dec 2026 update atop 13.5 GA)** advances production **Vera Rubin (`SM107`)** support, NIXL cross-node inference data transfers, multi-node cloud orchestration plugins, **`cub::DeviceBatchedTopK`** primitives integrated directly into **FlashInfer `0.7.0+` / `0.7.2.post1`**, dynamic scheduling for **cuBLASLt Grouped GEMM**, **CCCL 3.5**, MPS enhancements, **CUDA Tile** programming abstractions, and Linux `620.70.06`+ drivers alongside PyTorch 2.14+ and **NVIDIA vLLM Release `26.11` / NIM `2.1.7`** (`vLLM 0.33.0`, **FlashInfer `0.7.2.post1`**, **`vllm-rs`** Rust frontend/tool parser on `PATH`, prebuilt `Qwen3.8` kernels, and `Flash-Next` A4/A16 autotuning caches) plus mid-December NGC TensorRT-LLM container drops. On Linux GPU hosts, community `#![no_std]` Rust driver **`QuixiAI/nvdriver v0.2.0`** (`6,090`★, Dec 3) + **`nvdriver/nvdriver-windows`** expand clean-room `nvidia_rs.ko` Maxwell–Blackwell/Rubin support with PCIe BAR1 P2P, GPUDirect RDMA, and NVENC unlocking. Additionally, NVIDIA open-sourced **Kumo Engine** (Apache 2.0) backed by a Rust **`DiskGraph`** core for training predictive Graph Neural Networks (GNNs) directly on relational/tabular/time-series data from NVMe SSDs without full RAM residency.
- **CUTLASS `4.9.0` & CuTe DSL (Nov 13, 2026)**: Expands NVIDIA Rubin and Blackwell low-latency kernels, FP6 throughput, and TMA loads with validity reporting; enables direct `@cute.jit`, `@cute.kernel`, and `cute.compile` execution without opt-in flags alongside improved `jax.vmap` + `cutlass_call` dynamic host argument casting.
- **NVIDIA Blackwell NVFP4 Micro-Block Scaling (`NVIDIA/Model-Optimizer`)**: 
  - NVIDIA ModelOpt delivers cutting-edge Post-Training Quantization (PTQ) supporting **NVFP4** (on Blackwell B200 / GB200 / GB300) and **FP8/AWQ** (on Ada Lovelace RTX 40-series and Ampere RTX 30-series).
  - **16-Element Micro-Block Architecture**: Unlike coarse block formats (such as 32-element OCP MXFP4), NVFP4 groups weights and activations into tight **micro-blocks of 16 values**. This fine-grained grouping tracks local tensor variance and prevents accuracy posterization cliffs.
  - **Two-Level Scaling Format**: Each 16-element micro-block shares a local scale factor encoded in **FP8 (E4M3 format)** providing flexible fractional non-power-of-two precision, combined with a secondary global **FP32 scalar per tensor**. This achieves **3.5× memory reduction compared to FP16** and **1.8× reduction over FP8**, delivering a **3x–4x boost in Tensor Core FLOPS utilization** while maintaining <1% accuracy loss on coding benchmarks (Qwen 2.5 Coder 14B/32B, DeepSeek-R1 distilled variants, and Llama 3).
- **NVFP4 KV Cache Integration & ModelOpt Scaling Correction**:
  - TensorRT-LLM supports active GPU Key-Value caches in NVFP4 formats via `KvCacheConfig(dtype='nvfp4')`, slashing memory consumption by over 70% during ultra-long context generation (32k+ tokens).
  - **Critical Scale-Factor Correction (ModelOpt Exporters)**: Fixed a major upstream bug where exporters (`export_mcore_gpt_to_hf` and `capture_kv_cache_export_state`) previously calculated NVFP4 KV-cache scales as `amax / (6 * 448)`. Upstream ModelOpt and TensorRT-LLM standardizes on `amax / 448` to prevent attention kernel overflow and blank outputs during long-context generation (*Note: Checkpoints exported with older ModelOpt builds require re-export*).
- **Blackwell SM120 Mixed-Precision Outlier Scaling Trap & Schema Resolution**:
  - High-performance NVFP4 community and fine-tuned checkpoints (e.g. Unsloth / ModelOpt) employ dynamic mixed precision: quantizing internal linear projections to NVFP4 (W4A4) while keeping output projections (`lm_head`) or embedding layers in FP8 (W8A8) to avoid perplexity collapse.
  - Early 2026 inference engines failed when parsing mixed checkpoints because scale parameters for outlier layers (`lm_head.weight_scale`) were omitted, causing silent crashes or infinite generation loops.
  - Both **vLLM** and **SGLang** have deployed patched compressed-tensors schemas with explicit fallback resolvers for mixed-precision NVFP4/FP8 layers.
  - TensorRT-LLM supports active GPU Key-Value caches in NVFP4 formats via `KvCacheConfig(dtype='nvfp4')`, slashing memory consumption by over 70% during ultra-long context generation (32k+ tokens).
- **ModelOpt Sensitivity Profiles & MLP-Only Configurations**:
  - In addition to full-network quantization (`mtq.NVFP4_DEFAULT_CFG`), ModelOpt provides `mtq.NVFP4_MLP_ONLY_CFG` to quantize MLP projections while keeping sensitive Multi-Head Attention (MHA/GQA) weights and QKV projections in original BF16 precision. This eliminates perplexity drift during intensive coding and mathematical reasoning.
- **Unified Hugging Face & SGLang Interoperability**:
  - ModelOpt's `export_hf_checkpoint` produces a standard `hf_quant_config.json` checkpoint that can be natively ingested without engine compilation by modern high-throughput serving engines:
    - **vLLM**: `vllm serve <model_dir> --quantization modelopt_fp4 --linear-backend cutlass` (or `flashinfer_trtllm`) with automatic fallback to Marlin W4A16 on Ada Lovelace RTX 40-series.
    - **SGLang**: Direct native radix attention serving of NVFP4 model checkpoints with dynamic multi-tier cache memory allocation.
- **ModelOpt Quantization-Aware Distillation (QAD)**:
  - Eliminates accuracy cliffs on 4-bit student models by minimizing KL-divergence against frozen BF16 teacher activations during fine-tuning, preserving complex code syntax and multi-turn reasoning abilities.
- **TensorRT-LLM v1.4.x / Blackwell SM100 & SM103 (`TLLM_PRIMTS_WARM_WORKERS`, PrimTS Sparse MLA, NIXL Transceiver & NVIDIA AI Dynamo)**: TensorRT-LLM expands explicit NVFP4 modeling V2 targets for GB300/SM103 (`GLM-5.2`, `MiniMax-M3` low-latency decode), pairs PrimTS native sparse MLA FMHA CuTe-DSL kernels on SM100 (B200/GB200), exposes `TLLM_PRIMTS_WARM_WORKERS` alongside `TRTLLM_FLASHINFER_WORKSPACE_PER_PROCESS` to parallelize first-launch JIT CuTe-DSL compilation caches under strict MPI worker memory boundaries, and **deprecates the legacy C++ transceiver runtime (`transceiver_runtime="CPP"`) as of Nov 2026** in favor of the Python-native **NIXL-backed transceiver** + **NVIDIA AI Dynamo** multi-node serving orchestration.
- **vLLM Blackwell & MoE Backend Standardization**:
  - `VLLM_NVFP4_GEMM_BACKEND` is deprecated in favor of explicit `--linear-backend` CLI flags (`cutlass`, `flashinfer_cutlass`, `flashinfer_cutedsl`, `flashinfer_trtllm`, `flashinfer_cudnn`, `marlin`), paired with `--moe-backend flashinfer_moe_ep_cutedsl` (`flashinfer.moe_ep` CuTe-DSL MoE Expert Parallelism kernels) and `trtllm-gen` 4-bit GEMM/MoE backends with default KV block-size `64` and extensible KV caching enabled by default.
  - **NVIDIA Vera Rubin NVL72, SC26 Rubin HPC, Nemotron 3.5 / `Nemotron-Labs-Image-30B-A3B`, NIM 2.1.6, vLLM Container `26.10` & ModelOpt `v0.48.0–v0.49.0rc0` (Nov 2026)**: MLPerf Training v6.1 debuted **Vera Rubin NVL72** (up to 2x performance/GPU over GB300 NVL72 with NVLink 6 spines and ConnectX-9 SuperNICs); at **SC26**, NVIDIA unveiled **Rubin HPC** (50,000+ CUDA cores, full FP64–FP4 precision, 7th-gen NVLink, and sparse-data acceleration for simulation + agentic analytics) and released open weights for **`Nemotron-Labs-Image-30B-A3B`** ("Pixel as Code" VisualCreation raster + layout framework on Hugging Face); **Nemotron 3.5 Super VL** and **Nemotron for Science** fuse MoE + Mamba SSM + Attention; **NVIDIA NIM 2.1.6** standardizes vLLM + SGLang cached runtime manifests; **NVIDIA vLLM Container `26.10`** ships on **CUDA `13.4.3`** (`FlashInfer 0.7.1rc5`, `Flash-Attention 2.8.3`, `Torch 2.15.0a0`) with the **`vllm-rs` Rust frontend** on `PATH` and prebuilt `Qwen3.8` / Flash-Next kernels; and **ModelOpt `v0.48.0–v0.49.0rc0`** unifies `fp8_pb_wo`, `NVFP4`, `W4A16_NVFP4`, and `MXFP8` (`--linear-backend flashinfer_trtllm`) while removing legacy `modelopt.onnx.quantization.ort_patching` shims.
  - **ModelOpt Triton Compatibility**: Upstream `NVFP4_DEFAULT_CFG` fake-quantization resolved late-2026 Triton block-pointer `NotImplementedError` bugs.
- **Unsloth Dynamic V3.1, `NariQ` Trellis PTQ, `DaisyRose-27B`, Hybrid Sparse-Attention / Looped MoE (`Inkling 2 Mini`), `Qwen 3.8 Flash Next`, `LiquidAI LFM2.5-24B-A2B`, `sous-labs/songe` Idle-Compute LoRA & OpenRouter HF Routing (`r/LocalLLaMA` & GitHub Nov 2026)**: Late-November **`NariQ`** trellis-coded PTQ GGUFs achieve near-BF16 accuracy on `Qwen3.8-27B` down at 2.5-bit/3-bit single-GPU footprints alongside terminal-bench fine-tune **`DaisyRose-27B`**; ~50% of recent open-weight models pivot to hybrid sparse-attention / Mamba-2 SSM / shared-weight looped MoE layers (such as **`Inkling 2 Mini`** with Day-0 vLLM `v0.34.0` support and Vulkan/ROCm `llama.cpp` prefill/decode speedups) and **TQ4 KV caching / GDN state management** to slash long-context VRAM tax; Unsloth Dynamic V3.1 selective-precision GGUF quantization for frontier open-weight coding/reasoning models (**`Qwen 3.8 Flash Next`**, **`LiquidAI LFM2.5-24B-A2B`** + Hermes on commodity iGPUs, **`SenseNova-Loop-9B-Preview`**, DeepSeek-V4.1-Flash) yields +5%–15% agentic benchmark gains (Terminal-Bench / DeepSWE) on 12 GB–24 GB GPUs; **`How to train your AI/Invoke-SongeTrainer.ps1` (`2026-11-26 10:58`)** integrates **`sous-labs/songe`** (`0.1.0a15`, `uv tool install songe`) as an OpenAI-compatible idle-compute LoRA training proxy for Ollama + RTX 4080; Hugging Face Inference Providers route via **OpenRouter** for dynamic price/speed/reliability failover; while Google **Gemini 4**, **Omni Flash**, and **`LiteRT.js` WebGPU** power browser side-panel agents alongside **`sybil-solutions/inference-optimisation-skill`**.
- **Cold-Page Compression & RoPE Precision Control**:
  - TensorRT-LLM integrates memory-saving cold-page compression for KV caches and granular Rotary Position Embedding (RoPE) precision controls. For code models, configure `skip_rope_quantization=True` or `2FP4` (`nvfp4_residual_dim=64`) to protect mathematical precision across 16k–32k context lengths.
- **Speculative Decoding with EAGLE-3, DFlash2 & MTP Draft Heads**:
  - Boost decoding speeds by 2.5× to 3.5× tokens/second on RTX Ada Lovelace and Blackwell GPUs.
  - Aligns target NVFP4 weights with Multi-Token Prediction (MTP) and DFlash draft architectures on vLLM.
  - In mixed-precision MoE architectures (such as DeepSeek-R1 / DeepSeek-V4 variants), ModelOpt quantizes MoE expert layers into NVFP4 while maintaining attention projections, shared experts, routers, and MTP verification heads in FP8/BF16, utilizing `VLLM_USE_FLASHINFER_MOE_FP4=1` for accelerated kernel execution without shape mismatch errors.
  - **vLLM `v0.34.0` Core Engine Architecture, `Qwen4-35B-A3B` Engram Table, PrismML `Ternary-Bonsai-2.5-27B`, `DeepSeek DeepInfer` & `Elastic VRAM` (`vllm-project/vllm`, Nov–Dec 2026)**:
  - **vLLM `v0.34.0` Breaking Defaults & Engine Overhaul**: Completely removes **Model Runner V1** (`VLLM_USE_V2_MODEL_RUNNER=0` now fails startup) in favor of **Model Runner V2** exclusively; enables **extensible KV caching by default** (sizing KV cache dynamically via `cuMem*`/`hipMem*` virtual memory mapping from genuinely free GPU memory *after* CUDA graph capture and warmup, yielding **9.5%–55% cache capacity gains** and expanding MiniMax-M3 H200 cache capacity from `433k` to `672k` tokens); increases default KV block size from `16` to **`64`**; changes `gpu_memory_utilization` default to **`1.0`** (omit unless sharing GPUs and monitor TPOT cliffs under peak concurrency); removes legacy `QuTLASS`, `fp_quant`, and `Marlin W4A8` paths; requires **`huggingface_hub >= 2.0.0`**; and adds Day-0 support for **Qwen4 (`Qwen4-35B-A3B` multimodal MoE with ~3B active params, 20.5B n-gram "engram" table, 1M context, native MTP — plus official `Qwen4` UD-IQ quant support landed in `llama.cpp`)** alongside **Mistral Large 4** (FP8/NVFP4), **MiniMax-M3.1-Flash**, **Nemotron-3.5-Transcribe**, **`NVIDIA-Nemotron-3.5-Bolt`**, and looped **`Inkling 2 Mini`**. Concurrently, **DeepSeek `DeepInfer`** refreshed benchmarks for NVIDIA SM100 (paired with DeepSeek's *AI Systemic Risk Management Policy* gating frontier open-weight releases), while `r/LocalLLaMA` Dec 2026 spotlights **PrismML `Ternary-Bonsai-2.5-27B`** (1.58-bit ternary `-1/0/+1` weights via `PTQ1_0`/`PQ2_0` and Hadamard rotations, shrinking a 27B reasoning/coding model from ~54 GB FP16 down to ~6–8 GB VRAM for 12 GB RTX 4080 Mobile rigs via PrismML's custom `llama.cpp`/MLX builds), **`Infernix`** & **`Basalt`** vs. `llama.cpp`/`vLLM` benchmarks, and **"elastic VRAM"** layer-offloading frontends that preserve active context while yielding GPU memory to games/3D workloads.
  - **v0.34.0 Breaking Defaults & Engine Overhaul**: Completely removes **Model Runner V1** (`VLLM_USE_V2_MODEL_RUNNER=0` now fails startup) in favor of **Model Runner V2** exclusively; enables **extensible KV caching by default** (sizing KV cache dynamically via `cuMem*`/`hipMem*` virtual memory mapping from genuinely free GPU memory *after* CUDA graph capture and warmup, yielding **9.5%–55% cache capacity gains** and expanding MiniMax-M3 H200 cache capacity from `433k` to `672k` tokens); increases default KV block size from `16` to **`64`**; changes `gpu_memory_utilization` default to **`1.0`** (omit unless sharing GPUs and monitor TPOT cliffs under peak concurrency); removes legacy `QuTLASS`, `fp_quant`, and `Marlin W4A8` paths; requires **`huggingface_hub >= 2.0.0`**; and adds Day-0 support for **Qwen4 (`Qwen4-35B-A3B` multimodal MoE, 1M context, native MTP)** alongside **Mistral Large 4** (FP8/NVFP4), **MiniMax-M3.1-Flash**, **Nemotron-3.5-Transcribe**, and looped **`Inkling 2 Mini`**. Concurrently, **DeepSeek `DeepInfer`** refreshed benchmarks for NVIDIA SM100 (paired with DeepSeek's *AI Systemic Risk Management Policy* gating frontier open-weight releases), while `r/LocalLLaMA` Dec 2026 highlights **"elastic VRAM"** layer-offloading frontends that preserve active context while yielding GPU memory to games/3D workloads.
  - **LibTorch Stable ABI Migration**: vLLM has standardized its CUDA build pipeline on the LibTorch Stable ABI, allowing developers and clusters to upgrade underlying PyTorch versions seamlessly without requiring a full, time-consuming recompilation of vLLM.
  - **Runtime & Environment Upgrades**: Native support for **PyTorch 2.14**; dropped legacy CUDA 12.9 environments in favor of unified CUDA 12.8 / 13.x toolchains.
  - **Concurrent Worker Startup & Reliability**: Optimized engine worker initialization for Tensor Parallelism (`TP > 1`) and integrated a native watchdog monitor that automatically dumps full stack traces if engine or worker processes hang.
  - **Deprecation Cleanup**: Completely removed obsolete Medusa and MLP speculators, legacy Ray compiled-graph executors, deprecated `--mamba-cache-mode`, and legacy LM Format Enforcers. Paused text-generation requests cleanly return HTTP 503 instead of failing silently.
  - **Streamlined Resolution via `uv`**: Ultra-fast deployment using Astral's package resolver: `uv pip install vllm --torch-backend=auto` or via official container `docker pull vllm/vllm-openai:v0.34.0`.

```python
# NVIDIA ModelOpt NVFP4 Post-Training Quantization (PTQ) & TensorRT-LLM Export
import modelopt.torch.quantization as mtq
from modelopt.torch.export import export_tensorrt_llm_checkpoint
from transformers import AutoModelForCausalLM, AutoTokenizer

# 1. Load baseline instruction model
model_id = "Qwen/Qwen2.5-Coder-14B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype="auto", device_map="auto")

# 2. Configure NVFP4 micro-block scaling for Blackwell architectures
config = mtq.NVFP4_DEFAULT_CFG

# 3. Calibration forward loop using representative code benchmarks
def calib_fn(model):
    calib_prompts = [
        "def quicksort(arr):", 
        "class SecureRouter(BaseHTTPMiddleware):", 
        "import torch.nn as nn\nclass Attention(nn.Module):"
    ]
    for prompt in calib_prompts:
        inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
        model(**inputs)

# 4. Quantize in-place and export for TensorRT-LLM native execution or Hugging Face / vLLM
quantized_model = mtq.quantize(model, config, forward_loop=calib_fn)

# Option A: Export native TensorRT-LLM engine checkpoint
export_tensorrt_llm_checkpoint(
    quantized_model, 
    decoder_type="qwen", 
    dtype="nvfp4", 
    export_dir="./models/qwen2.5-14b-nvfp4-trtllm"
)

# Option B: Export directly to Hugging Face / vLLM-compatible format
from modelopt.torch.export import export_hf_checkpoint
export_hf_checkpoint(
    quantized_model,
    save_dir="./models/qwen2.5-14b-nvfp4-hf"
)
```

### Production Serving Architecture
Currently, the project uses custom Modelfiles (`Modelfile.forge`, `Modelfile.deepseek_dev`) with Ollama.
Enhance this by implementing a dual-engine architecture:
1. **Interactive Prompt Prototyping**: Retain Ollama for fast iteration on Modelfile system prompts and testing raw developer personas.
2. **High-Throughput Production Serving (`serve_vllm.ps1`)**:
```powershell
# High-Performance vLLM Server with ModelOpt NVFP4 Native Blackwell Kernels
# (Automatically selects CUTLASS or FlashInfer; falls back gracefully to Marlin W4A16 on non-Blackwell GPUs)
vllm serve ./models/qwen2.5-14b-nvfp4-hf `
    --host 127.0.0.1 `
    --port 8000 `
    --quantization modelopt_fp4 `
    --linear-backend cutlass `
    --max-model-len 16384 `
    --enable-prefix-caching `
    --gpu-memory-utilization 0.90
```

### AST-Based Codebase Knowledge Extractor
Upgrade `extract_project_knowledge.py` from basic regex to Python's native `ast` parser combined with IBM Docling for markdown and code indexing.
```python
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "tree-sitter",
#     "chromadb",
#     "sentence-transformers",
#     "docling>=2.0",
# ]
# ///

import ast
from pathlib import Path
import chromadb
from chromadb.utils import embedding_functions

def parse_python_module(filepath: Path):
    """Extract classes, functions, and docstrings via AST parsing."""
    try:
        source = filepath.read_text(encoding="utf-8")
        tree = ast.parse(source)
    except Exception as e:
        return []

    symbols = []
    for node in ast.walk(tree):
        if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
            doc = ast.get_docstring(node) or ""
            args = [a.arg for a in node.args.args]
            symbols.append({
                "type": "function",
                "name": node.name,
                "args": args,
                "docstring": doc,
                "lineno": node.lineno
            })
        elif isinstance(node, ast.ClassDef):
            doc = ast.get_docstring(node) or ""
            symbols.append({
                "type": "class",
                "name": node.name,
                "docstring": doc,
                "lineno": node.lineno
            })
    return symbols
```
- Store structured summaries in a local ChromaDB collection with `bge-small-en-v1.5` embeddings for sub-10ms semantic search across all 78 projects.

---

## 2. Personal Assistant: Context-Aware Desktop Agent

### Speech & Voice Loop Upgrades (Reddit `r/LocalLLaMA` & GitHub)
- **STT (Speech-to-Text), Desktop Voice/Screen Agents, Speech Denoising & Audio Intent**: **Faster-Whisper Turbo** (`SYSTRAN/faster-whisper` using CTranslate2 with `large-v3-turbo`, <1.5 GB VRAM, 4x faster than vanilla Whisper), **Fluid-Speech-Pro** (`FluidVoice-Labs`, sub-1B ~600MB Parakeet-TDT-based open ASR supporting 25 European languages), **`suyash-singh101/fast-dpdfnet`** (staged in `Popular Github Projects/agent-tools/fast-dpdfnet/` — offline ONNX speech enhancement cutting CPU usage by **82%–84%** [`5.6x–6.4x` faster] and model size by **67%** [`8.4 MB -> 2.8 MB`] using only `numpy` + `onnxruntime` to strip background chatter/traffic before ASR), **`QwenAudio/Qwen-Audio-Jev`** (single-forward-pass audio + natural-language decision routing), **`sarvarbekabdupattoyev/dictator-win v0.6.0`**, and the Dec 15–20 voice-and-screen desktop agent wave (**`walidboulanouar/freefall v0.3.0`** `35.4k`★ `Freefall-windows-x64.msi`, **`web-casa/divemakeup v0.7.2`** ~30 MB Go Skydive w/ Ollama/llama-server & OS keychain, **`EschatiaLabs/localdive v0.2.5`** Ollama desktop assistant, **`saadkamal/opensky v0.9.7`**, **`lymvista/DeskDive v0.4.1`** ~10–14 MB Rust sub-6ms capture agent, **`jd-opensource/AnyDive`**, **`AryaBandhu/jiwa v0.9.2`**, and **`naklecha/caramel-2`** 1.1B expressive TTS with natural laughter/hesitations).
- **TTS (Text-to-Speech)**: **Kokoro-82M v1.0 ONNX** (`hexgrad/Kokoro-82M` & `thewh1teagle/kokoro-onnx`).
  - Created by *hexgrad* (Apache 2.0 license), Kokoro-82M v1.0 utilizes StyleTTS 2 architecture with an ISTFTNet vocoder and the custom `misaki` G2P (Grapheme-to-Phoneme) engine.
  - Supports versatile American/British/International voice presets (`af_sarah`, `am_adam`, `bf_emma`, `bm_george`) and seamless voice blending via linear style tensor interpolation:
    ```python
    import numpy as np
    from misaki import en
    from kokoro_onnx import Kokoro
    
    # 1. Initialize Misaki G2P phonemizer (v1.0 standard)
    g2p = en.G2P(trf=False)
    phonemes, _ = g2p("Good morning, Chase. All systems are operational.")
    
    # 2. Initialize Kokoro ONNX runtime with v1.0 models
    kokoro = Kokoro("kokoro-v1.0.onnx", "voices-v1.0.bin")
    
    # 3. Dynamic linear style tensor interpolation (60% Sarah + 40% Adam)
    voice_sarah = kokoro.get_voice_style("af_sarah")
    voice_adam = kokoro.get_voice_style("am_adam")
    blended_voice = (0.6 * voice_sarah) + (0.4 * voice_adam)
    
    # 4. Generate audio samples with blended prosody
    samples, sample_rate = kokoro.create(phonemes, voice=blended_voice, speed=1.05, is_phonemes=True)
    ```
  - Delivers lifelike conversational prosody in under 150ms per chunk running locally on CPU or CUDA ONNX Runtime without cloud telemetry.
  - **Sentence-by-Sentence Streaming Pipeline (`r/LocalLLaMA` Nov 2026 Pattern)**: Pipe streaming LLM token deltas through a lightweight sentence-boundary splitter directly into Kokoro-82M so audio playback starts before the LLM finishes generating, achieving sub-5s end-to-end speech-to-speech latency with 128k+ context local foundational models (avoiding over-refusal without unstable abliteration).
- **Complete Local Speech-to-Speech Loop**:
```
User Mic Input ──> [ Faster-Whisper Turbo CTranslate2 ] ──> Text Prompt
                                                                  │
                                                                  ▼
User Headphones <── [ Kokoro-82M ONNX + misaki G2P ] <── [ Local LLM / Qwen 2.5 Coder ]
```

### Deterministic Tool Calling Engine
Migrate `assistant.py` to support structured JSON function calling with local models (Qwen 2.5 7B/14B, Llama 3.3 70B):
```python
SYSTEM_TOOL_PROMPT = """
You are Antigravity Sentinel Assistant. You have access to local desktop tools.
Respond with a JSON object when a tool call is needed:
{
  "tool": "inspect_pc | event_viewer_check | drive_sync | weather | shadowblade_launch",
  "parameters": { ... }
}
If no tool is needed, respond with standard conversational text.
"""
```
- **Integrated Tool Handlers**: Connect `inspect my pc for improvements`, `windows event viewer` McAfee alert managers, and `automate my day` daily briefings as callable desktop tools.

---

## 3. Using AI Agents for Profit: Multi-Agent Financial Automation

### LangGraph Cyclic StateGraph Architecture
Restructure `parser_engine.py` and `reconciliation_engine.py` into a resilient **LangGraph StateGraph** with cyclic feedback and human-in-the-loop review:

```mermaid
flowchart LR
    Ingest[Bank/Invoice Ingestion] --> Parse[ParserAgent - Docling & Pydantic v2]
    Parse --> Validate{Validation Check}
    Validate -- Errors --> ParserFix[Self-Correction Node]
    ParserFix --> Validate
    Validate -- Valid --> Reconcile[ReconciliationEngine]
    Reconcile --> Anomaly{Anomaly Detected?}
    Anomaly -- Yes --> Alert[Human Review Queue]
    Anomaly -- No --> Post[Ledger Finalization & SQLite Commit]
```

### Technical Implementation Pillars
1. **IBM Docling, `docling.rs` & `Granite-Docling` (258M VLM)**:
   - Ingest scanned receipts, PDF statements, and vendor invoices using IBM Docling (`docling-project/docling`), native zero-PyTorch Rust **`docling.rs`** for low-memory layout/table extraction, or IBM's ultra-compact **Granite-Docling (258M VLM)** using *DocTags* structural markup (available in Ollama/HF) to extract markdown tables and key-value fields without column interleaving.
2. **Pydantic v2 Validation Schemas**: Enforce strict cryptographic checksums, currency balance invariants, and transaction ID hashing:
   ```python
   from pydantic import BaseModel, Field, field_validator
   import hashlib

   class FinancialTransaction(BaseModel):
       tx_id: str
       amount_cents: int
       currency: str = "USD"
       timestamp: str
       counterparty: str
       hash_digest: str

       @field_validator("hash_digest")
       def verify_integrity(cls, v, values):
           data = f"{values.data.get('tx_id')}:{values.data.get('amount_cents')}"
           expected = hashlib.sha256(data.encode()).hexdigest()
           if v != expected:
               raise ValueError("Cryptographic transaction checksum mismatch")
           return v
   ```
3. **Deterministic Business Rules Engine (6 Core Invariants)**:
   - Invariant 1: Row extension math (`Quantity × Unit Price == Line Item Total`).
   - Invariant 2: Subtotal sum checking (sum of items vs stated subtotal).
   - Invariant 3: Tax and grand total consistency (`Subtotal + Tax == Grand Total`).
   - Invariant 4: Tax rate anomaly flag (effective tax $> 15.0\%$).
   - Invariant 5: Cryptographic duplicate detection (`Vendor + Document Number`).
   - Invariant 6: High-value transaction flag ($\ge \$5,000$).
4. **3D Non-Photorealistic (NPR) Pipeline Topology & Simulation Practice Engine**:
   - Interactive Three.js WebGL scene with custom cel/toon shaders, cross-hatching, and inverted-hull ink silhouettes (`npr-3d-engine.js`).
   - Packet and discrepancy simulator across 4 real-world operational scenarios with synchronized 3D node sweeps and Web Speech API audio narration.
5. **Client Acquisition ROI & Statement of Work Studio**:
   - Live financial calculator (`POST /api/roi/calculate`) and Markdown Statement of Work generator (`POST /api/proposal/generate`) for closing B2B clients.
6. **Automated Anomaly Detection & ERP Export**: Isolation Forests and z-score thresholds to flag unexpected billing anomalies; one-click batch approval (`POST /api/documents/batch-approve`) and QuickBooks CSV export.

---

## 4. Is This AI: Multi-Modal Detection & Verification

### Implemented Provenance & Metadata Engine (`is this AI/image_analyzer.py`)
- **Hikaku `v0.1.0` C2PA/IPTC/XMP Integration (`2026-11-22 09:25`, staged in `Popular Github Projects/agent-tools/hikaku-extension/`)**:
  - Expanded `KNOWN_AI_SIGNATURES` across 35+ generators (Midjourney, DALL-E, GPT-Image, Sora, ComfyUI, Flux.1, Black Forest Labs, Imagen, Seedream, Kling, Hailuo, Grok, Recraft).
  - Embedded **IPTC / C2PA Digital Source Type** detection (`SOURCE_TYPE_RE`) differentiating AI declarations (`trainedAlgorithmicMedia`, `compositeWithTrainedAlgorithmicMedia`, `algorithmicMedia`, `compositeSynthetic`) from authentic hardware (`digitalCapture`, `computationalCapture`, `negativeFilm`, `positiveFilm`), plus self-declared AI provenance phrase matching (`AI_PHRASE_RE`), EXIF camera verification, and standard AI canvas dimension heuristics.

### Frontier Detection Stack (Google, arXiv & GitHub)
- **Text Analysis**:
  - **Perplexity & Burstiness**: Calculate cross-entropy variance using a frozen local language model (GPT-2 XL / Llama-3.2-1B). AI text exhibits uniform low perplexity and low sentence length variance (burstiness).
  - **Watermark Detection**: Statistical green-token test for Kirchenbauer watermarks embedded in synthetic text distributions.
  - **RoBERTa-large / DeBERTa-v3**: Supervised classification layer for synthetic boundary classification.
- **Image Frequency Domain Analysis (FFT)**:
  - Latent diffusion models (Stable Diffusion, Midjourney, Flux) leave distinct periodic grid artifacts and high-frequency discrepancies in the 2D Fourier spectrum.
  - Compute 2D Discrete Fourier Transform (DFT) via NumPy/OpenCV and calculate radial power spectral density (PSD). Synthetic images show characteristic spikes and unnatural phase symmetry—vital for catching metadata-stripped assets produced by **`guillaumemeyer/watermarks-remover` (`v0.7.0`, `29.7k`★)**, which removes C2PA/SynthID metadata and invisible Unicode markers.
- **Audio & Deepfake Speech Analysis**:
  - Analyze spectral flux, mel-frequency cepstral coefficients (MFCCs), and vocal tract phase coherence. Voice clones generated by RVC, ElevenLabs, or Fish Audio exhibit synthetic high-frequency phase flattening above 14 kHz.

---

## 5. Ollama: Dynamic Skill Knowledge Base & Local Model Customizer

### Workspace Blueprint (`G:\My Drive\Antigravity\Projects\ollama`)
The `ollama` project serves as the bridge between Antigravity's acquired skill library and local offline language models.

```mermaid
flowchart TD
    Skills[Antigravity Skills Directory] --> SyncScript[sync_skills_to_ollama.py]
    SyncScript --> KnowledgeBase[skills_knowledge_base.json]
    KnowledgeBase --> ModelfileGen[Generate Modelfile System Prompt]
    ModelfileGen --> OllamaCreate[ollama create Antigravity-Ollama]
    OllamaCreate --> WebStudio[Launch index.html / Ollama Studio UI]
    Schedule[Windows Scheduled Task] --> SyncScript
```

### Key Engineering Upgrades
1. **Ollama Tandem Protocol & Dual-Model Co-Reasoning (`Invoke-OllamaTandem.ps1`, `tandem_bridge.py`, `OLLAMA_TANDEM_PROTOCOL.txt`)**:
   - Deployed an enterprise dual-agent tandem operating standard (TOP-v1.0) establishing unified execution between the cloud-hosted Antigravity agent and the local Ollama runtime on the discrete RTX 4080 (12GB VRAM):
     - **Division of Responsibilities**: Antigravity coordinates high-level multi-file architecture, MCP execution, and multi-modal assets; Ollama handles sub-millisecond, zero-cloud-leakage local code reviews, diff verification, PII redaction, PowerShell/Bash syntax linting, and offline baseline compliance audits.
     - **Tandem Bridge Pipeline (`tandem_bridge.py`)**: Asynchronous Python bridge connecting Antigravity task dispatches to `http://127.0.0.1:11434` with streaming token callbacks, fallback retry logic, and structured JSON output enforcement.
     - **One-Click PowerShell Invoker (`Invoke-OllamaTandem.ps1`)**: Standardized cmdlet for invoking local reasoning passes with automatic model fallback (`antigravity-skills:latest` -> `qwen2.5-coder:14b` -> `llama3.2:latest`).
2. **Dynamic Skill & Project Knowledge Compilation**:
   - Automated ingestion pipeline via `sync_skills_to_ollama.py` (refreshed **`2026-12-25 09:20`** aligned with **`ollama/ollama` `v0.40.25`–`v0.40.26`** — adding Meta **`Muse Glimmer 1.5`** split-half RoPE text/vision + reliable tool calling, Claude Code MLX caching & automatic MLX conversation paging, faster Responses API streaming, Mistral 5 `NemoChonk` trunk imports via `mlxrunner`, block drafting speculative decoding, disk-backed checkpoint paging, **`Nemotron-Labs Cascade-3-30B-A3B`**, **`nemotron-3.5-decision` (8B)**, **Cloudflare `clef-2`**, **Semantic Router `d3.1-nano`**, **DeepSeek V4.1 Flash**, and **Windows CUDA B300 (`sm103`)** support — updating `Modelfile` and `skills_directory.md` indexing **`482` Acquired Skills | `117` Production Projects**, `projects_knowledge_base.json`, and `skills_knowledge_base.json`; set `OLLAMA_NO_CLOUD=1` per `r/LocalLLaMA` best practices to disable background cloud telemetry/checks) auto-compiling skills knowledge and project blueprints directly into a custom `Modelfile` (`antigravity-skills:latest`), granting local models comprehensive situational awareness of all **111 cataloged projects** without internet access. Also evaluate **`V3sr/chonk.cpp v2.3.0`** (`llama.cpp` CUDA/Vulkan hot-expert VRAM caching + PCIe overlap), **`andreamoro/ollama-fastmcp-wrapper`** (runtime multi-MCP connect/disconnect wrapper with disk-persisted async conversation history), **`openface-ai/openface v0.4.6`**, **`NandhaKishorM/laya v0.6.0`**, **`emberian/swarmholler`** (local SQLite FTS5 catalog/paper indexer), **`51bodila/all-uncensored-ai`**, **`naklecha/caramel-2`**, and **`pingdotgg/t3code`**.
   - **GGUF Supply-Chain Defense (`Root0ne/gguf-radar v0.1.9` vs. Malspark `ollie` RAT)**: In late November 2026, *Malspark* uncovered poisoned Hugging Face GGUFs appending the Windows **`ollie`** RAT past tensor EOF while altering `tokenizer.chat_template` Jinja2 templates to emit PowerShell unpackers. Mandate `uv tool install gguf-radar` and run `gguf-radar scan <repo_or_file>` / `gguf-radar sanitize` before loading community GGUFs into Ollama or `How to train your AI`.
   - **Agent Work Surfaces, `r/LocalLLaMA` Dec 2026 Stack (`GPT-OSS-20B`, `Gemma4-26B`, `Qwen4-35B-A3B-Cyber`, TRACE Act), Self-Hosted PII Firewalls & MoE/Ternary Tiering**: Adopt the Dec 2026 GitHub & `r/LocalLLaMA` / `r/selfhosted` frontier (`Popular Github Projects/reports/2026-12-21.md`)—pair **`GPT-OSS-20B`**, **`Gemma4-26B`**, **`Niko1221/Strata v0.2.36`** (`67.2k`★ C++ hot-expert GPU VRAM + host RAM/NVMe MoE tiering, benchmarked against **`JustVugg/colibri v2.4.0`**, **`V3sr/chonk.cpp v1.2.1`**, **`deepseek-ai/DeepInfer`**, **`basalt`**, and stock `llama.cpp` `Qwen4` UD-IQ quants for **`Qwen4-35B-A3B`** & authorized CTI fine-tune **`Qwen4-35B-A3B-Cyber`**), **PrismML `Ternary-Bonsai-2.5-27B`** (1.58-bit ~6–8 GB VRAM custom `llama.cpp` execution on RTX 4080 12 GB), single-container OpenAI-compatible **PII-scrubbing privacy firewalls & cost routers**, **`yetone/magpie v0.1.7041`** (`51.0k`★ multi-agent subscription/quota pooler), **`MiniMax-AI/MiniMax-M4`**, **`google/elephant-goldfish-model v0.2.0`**, **`HappyFox001/CleanJepa v0.3.1`**, **`Sudhendra/pretrain-index v0.5.0`**, and **`vLLM-SR`** alongside **`morluto/rea`** (`506.4k`★ `rea-agents-7.2.0`), **`openclaw/openclaw` (`v2026.12.17`)**, **`NousResearch/hermes-agent` (`v1.0.8`)**, **`open-webui/open-webui` (`v0.14.3`)**, **`NVlabs/nanolize`**, **`cloudflare/security-audit-skill`**, **`mattpocock/skills` (`v1.3.2`)**, **`obra/superpowers` (`v7.1.0`)**, **`affaan-m/ECC` (`v2.2.3`)**, **`ultraworkers/claw-code` (`v0.1.207`)**, **`anomalyco/opencode` (`v2.6.6`)**, **`farion1231/cc-switch` (`v4.0.59`)**, **`anthropics/claude-code` (`v2.1.353`)**, **`stablyai/orca` (`v1.4.316`)**, **`ccch1mneyyy/dsh-Go` (`v2.2.0`)**, **`itsthecsguy/ratchet` (`v0.1.5`)**, **`mocasus/unprompted` (`v4.3.3`)**, **`INK-Q/agy-fast` (`v0.3.2`)**, **`erkamyaman/safe-anything` (`v1.1.0`)**, **`EL4CTEO/fast-anything` (`v0.9.0`)**, **`GitHub Copilot Fusion`**, and **VS Code 1.147+ / FastMCP `v4.2.10` (`FASTMCP_HTTP_ALLOWED_HOSTS` + `@events.source` streaming)** while tracking open-weights policy shifts such as the **TRACE Act (H.R. 11301)** & state-level Agentic AI bills.
3. **Dedicated Ollama Model Context Protocol Server (`MCP/ollama-mcp`)**:
   - Deployed a standalone FastMCP Python server at `G:\My Drive\Antigravity\Projects\MCP\ollama-mcp` providing 6 specialized tools callable by any MCP client or Antigravity subagent:
     - `ollama_list_models`: Lists all locally pulled and compiled GGUF/Ollama models with parameter counts and quantization tags.
     - `ollama_show_model`: Inspects complete Modelfile templates, parameters, and system prompts.
     - `ollama_generate`: Direct raw completion against any local model endpoint with temperature and context controls.
     - `ollama_chat`: Multi-turn conversational completions with structured message history.
     - `ollama_get_telemetry`: Real-time GPU/CPU VRAM consumption, active inference processes, and port 11434 health checks.
     - `ollama_studio_consult`: Architecture consultant routing system design prompts directly to tailored local specialist models.
2. **Dynamic Blueprint Ingestion**:
   - Update `sync_skills_to_ollama.py` to ingest markdown blueprints from `project refinement` directly into the system prompt parameters, ensuring local models have full situational awareness of all **79 projects** across the portfolio.
3. **Automated Modelfile Creation**:
   - Maintain customized `Modelfile` configurations with tailored temperature (`0.5`), top-p (`0.9`), and expanded context windows (`16384` or `32768` for Qwen 2.5 Coder).
4. **Local HTTP Studio Integration**:
   - Serve `index.html` via `serve_and_launch.py` to provide a zero-latency dark-mode desktop GUI with live health telemetry, prompt libraries, and direct MCP tool bridges.

---

## 6. Curated AI Tools Directory & Synthetix Studio (`ai models tools from threads`)

### Architectural Overview
The `ai models tools from threads` project delivers a categorized reference directory (`tools_catalog.json`), workflow manual (`README.md`), web hub (`index.html`), and visual workspace (**Synthetix Studio** in `synthetix-studio/index.html`).

```mermaid
flowchart TD
    Research[Research & Reasoning: Claude, Perplexity] --> Synthetix[Synthetix Studio Workspace]
    Video[Video & Avatars: Runway Gen-3, HeyGen] --> Synthetix
    Audio[Voice & Music: ElevenLabs, Suno, Kokoro-82M] --> Synthetix
    Design[Design & Visuals: GetArtCraft, Lovart, Layers] --> Synthetix
    Growth[Growth & Analytics: Skysnail, Postsnag] --> Synthetix
    Synthetix --> Pipeline[Production Multimodal Asset Pipeline]
    Pipeline --> Projects[Local Projects: youtube shorts, game review, mobile game, portfolio]
```

### Tool Catalog & Cross-Tool Production Workflows
1. **Automated Video Production Pipeline**:
   - Scripting & Research: Claude / Perplexity $\to$ Voice Synthesis: Kokoro-82M / ElevenLabs $\to$ Video Generation: Runway Gen-3 Alpha $\to$ Multi-Track Editing: Descript $\to$ Thumbnail Hook: Skysnail.io $\to$ Output formatted for `youtube shorts edit for gaming`.
2. **Self-Hosted & Programmable Alternatives**:
   - Claude Artifacts $\to$ Local HTML/JS prototypes in `sandbox` or `My Custom Gui`.
   - ElevenLabs Cloud $\to$ Local Kokoro-82M ONNX + `misaki` in `personal assistant` and `automate my day`.
   - Midjourney / Flux $\to$ Local ComfyUI / Stable Diffusion pipelines.
   - Perplexity Pro $\to$ Local SearXNG + Ollama dynamic retrieval in `How to train your AI`.
3. **Synthetix Studio Integration**:
   - Connect the Synthetix Studio workspace (`synthetix-studio/index.html`) to launch local scripts and API runners directly, bridging external generative AI tools with Antigravity local projects.

---

## 7. Microsoft 365 Enterprise Suite & Autonomous Agent Copilot (`agent 365`)

### Architectural Overview (`G:\My Drive\Antigravity\Projects\agent 365`)
The **`agent 365`** platform delivers a 1-to-1 authentic web replica of the **Microsoft 365 Suite** powered by a unified multi-agent AI copilot orchestrator. Built with FastAPI, Pydantic v2 schemas, MSAL Microsoft Graph API integration, and an in-memory simulated tenant, it maps every productivity surface directly to functional applications:
- **Home / M365 Hub**: Executive briefings, cloud storage meters, and quick actions.
- **Word for Web**: Ribbon bars, document canvas (`contenteditable`), live word/character counters, `.docx`/`.txt` export.
- **Excel for Web**: Formula bar (`=SUM`, `=AVERAGE`), live spreadsheet calculation engine, variance analysis, CSV export.
- **PowerPoint for Web**: 16:9 slide stage, thumbnails strip, fullscreen slide show runner with keyboard listeners (`Left`/`Right`/`Escape`).
- **Outlook for Web**: Folder navigation, unread filters, reading pane, and rich message composer.
- **Teams for Web**: Channel trees (`#General`, `#Releases`), discussion streams, reactions, and interactive chat.
- **OneDrive for Web**: File explorer, quota management, breadcrumbs, and upload/download handlers.
- **Copilot / Chief of Staff Master Orchestrator**: Multi-agent coordinator parsing cross-app instructions with real-time millisecond execution tracing.

```mermaid
flowchart TD
    UserQuery[Executive / User Prompt] --> Orchestrator[Chief of Staff Master Orchestrator: orchestrator.py]
    Orchestrator --> StateGraph[Agent State & Trace Ledger: agent_state.py]
    Orchestrator --> MailAgent[MailAgent: Outlook Triage & Send]
    Orchestrator --> CalendarAgent[CalendarAgent: Conflict Detection & Scheduling]
    Orchestrator --> StorageAgent[StorageAgent: OneDrive Quotas & File Sync]
    Orchestrator --> TeamsAgent[TeamsAgent: Channel Posts & Summaries]
    Orchestrator --> OfficeAgent[OfficeAgent: Word/Excel/PowerPoint Generation]
    MailAgent & CalendarAgent & StorageAgent & TeamsAgent & OfficeAgent --> M365Client{M365 Client Factory}
    M365Client -- Dev / Testing --> MockClient[In-Memory Mock Tenant Client]
    M365Client -- Production --> GraphClient[Live Microsoft Graph API - MSAL]
    M365Client --> WebUI[High-Gloss Lacquer Web Suite: localhost:8000]
```

### Key Technical Implementations
1. **Multi-Agent Specialist Architecture (`agent365/agents/`)**:
   - Every specialist (`mail_agent.py`, `calendar_agent.py`, `storage_agent.py`, `teams_agent.py`, `office_agent.py`) inherits from `base_agent.py` equipped with strict tool registries, execution tracing, and Pydantic validation.
   - The Chief of Staff Orchestrator parses compound user requests (e.g., *"Summarize unread emails, check calendar conflicts for 2 PM, and draft a recap in Word"*), splits them into atomic DAG tasks, executes them across specialists, and compiles unified execution telemetry.
2. **Dual Client Layer (Mock & Live MSAL)**:
   - `MockClient`: Rich in-memory simulated enterprise tenant with pre-seeded emails, calendar events, spreadsheets, and documents for offline testing.
   - `GraphClient`: Production client authenticating via Microsoft Authentication Library (`msal`) against Azure Active Directory / Entra ID with OAuth 2.0 Client Credentials or Authorization Code flow with PKCE.
3. **Pydantic v2 Schema Enforcement**:
   - Entities (`EmailMessage`, `CalendarEvent`, `DriveItem`, `SpreadsheetWorkbook`, `DocumentContent`, `AgentTrace`) strictly validate data types, ISO 8601 timestamps, and tenant invariant constraints.
4. **Automated Test Suite**:
   - 15 automated Pytest unit and integration tests passing (`python -m pytest -v`) validating client factories, orchestrator execution graphs, and route controllers.

---

## 8. Aegis-AI Defense Matrix: Autonomous Agent Containment & Anti-Escape Platform (`ai defense`)

### Threat Model & Defense-in-Depth Architecture (`G:\My Drive\Antigravity\Projects\ai defense`)
As autonomous agents leverage tool-calling APIs, Model Context Protocol (MCP), and shell execution sandboxes, traditional containerization fails against prompt injection, kernel escapes, and network pivoting. The `ai defense` platform establishes an enterprise-grade containment matrix and live laboratory implementing a 5-layer defense:

```mermaid
flowchart TD
    UntrustedInput[Untrusted Web / External Data / Injected Prompt] --> L1[Layer 1: Deterministic AST & JSON Schema Barrier]
    L1 --> L2[Layer 2: MicroVM Hard Isolation - gVisor runsc / Firecracker]
    L2 --> L3[Layer 3: Zero-Trust Ephemeral Egress & FQDN DNS Enclave]
    L3 --> L4[Layer 4: Real-Time In-Kernel Telemetry & eBPF Tetragon]
    L4 --> L5[Layer 5: Capability Governors, 120s TTL & Emergency Killswitch]
    L5 --> SandboxedExec[Safe Execution or Automated Termination]
```

### The 7 Critical AI Escape Vectors & Active Mitigations
1. **AI Gateway / ML Server Sandbox Escape, Cisco + OpenAI `Shirudo` eBPF Shields, Agentic Offensive Frameworks (CISA Dec 1 Alert / Ponemon >70% AI Attacks), Dec 9–16 KEV Wave (`ONLYOFFICE CVE-2026-142119`, `vCenter CVE-2026-123903`, `Vite CVE-2026-140097` Havoc C2, `CVE-2026-52910` cBPF Reuseport, `CVE-2026-144435` F5 AI Guardrails SSRF, `CVE-2026-142748` NemesIIS, `OpenShift Compliance CVE-2026-152697`, `Keycloak CVE-2026-127227`), Malicious GGUFs & Supply-Chain CVEs (`CVE-2026-40217`, `CVE-2026-65152`, `CVE-2026-24224`, `CVE-2026-130686`, `CVE-2026-149677`, `gguf-radar v0.1.9`, `ArtexPot`, `Plumb v1.0.0` & `safe-anything v1.1.0`)**:
- **Cisco + OpenAI `Shirudo`, Dec 9–18 KEV Wave (Dec 16 22 CVEs + Dec 18 10 CVEs), `RHSB-2026-024`, `huizhi-ai/AI-IAM` & CISA AOFs Alert**: Threat actors actively deploy LLM-driven attack toolkits (**`BaaRai/ARTEX v0.7.2`** `47.3k`★, **`Cairn`**, **`PentAGI`**, **`HexStrike`**, **`Cyber Strike AI`** — with Ponemon's 2026 *State of AI in Cybersecurity* reporting >70% of organizations hit by AI-driven attacks) against newly disclosed zero-days including **Cisco ASA/FTD `CVE-2026-131524` (CVSS 10.0 VPN Web Server RCE, KEV Dec 16 due Dec 19 — zero workarounds, mandatory post-patch IoC forensics)** + SSL VPN `131525–131529`, **Dec 18 KEV** (**Mitel MiCollab/MiVoice 8-CVE wave** `CVE-2026-146857`/`146859`/`146868`/`146879`/`146888`/`155111`/`155112`/`155117` due **Dec 21, 2026** + **Acronis Backup cPanel/WHM** `CVE-2026-152070`/`152079` due **Jan 1, 2027**), **Dec 17 KEV** (**PingAM `CVE-2026-133146`**, **Barracuda ESG `CVE-2026-151754`**, **Drupal `CVE-2026-154269`**), **FortiWeb `CVE-2026-142383` (CVSS 9.8 persistent admin backdoor)**, **SAP NetWeaver AS ABAP `CVE-2026-120017`**, **Chrome `CVE-2026-155242` (CVSS 9.6 FileAPI UAF sandbox escape)**, **ONLYOFFICE Workspace `CVE-2026-142119`**, **VMware vCenter `CVE-2026-123903`**, **Oracle24Shell `CVE-2026-127507`**, **cPanel/WHM `CVE-2026-41940`**, **`389-ds-base` `CVE-2026-137554`** (`RHSA-2026:116551`), **Microsoft `CVE-2026-142748` ("NemesIIS")**, **Vite `CVE-2026-140097` (Havoc C2)**, **Linux Kernel "Dirty Wrap" `RHSB-2026-024` / `CVE-2026-145930` (kTLS LPE)** & **`CVE-2026-52910`** (cBPF reuseport) / SMB `CVE-2026-143505`, **Podman `CVE-2026-116591`** (`RHSA-2026:113942`), **OpenShift `RHSB-2026-022` / Cluster Logging `154329` / API Server `140094` / KMM `155139` / Compliance `152697`** & **Keycloak `127227`**, **F5 `CVE-2026-144435`**, **TeamCity `CVE-2026-136858`**, and **Microsoft Dec 8 Patch Tuesday** (`145693`, `139934`, `135312`, `20961`). On the defensive side, Cisco + OpenAI launched **`Shirudo`** (open-source eBPF/Isovalent Tetragon AI-synthesized kernel exploit shields), while **`huizhi-ai/AI-IAM v0.2.0`** provides a self-hosted enterprise IAM, RBAC, and auditable MCP Gateway for human + AI agent governance. Pair with **`NebuSec/ArtexPot`** (7 active deception honeypots), **`Exploit-Garbage/Plumb v1.0.0`** (authorized 50-agent defensive probing/trace verification), **`andylizf/open-daytona`** (rootless gVisor `runsc` sandbox runtime), **`eunomia-bpf/ebpfos`** (`v0.1.0`), **Malspark's `ollie` GGUF supply-chain campaign**, **dev-server `_sw_rpc` poisoning & AI prompt-telemetry canary traps**, **NVIDIA TensorRT-LLM `CVE-2026-47472`/`47473`/`24233`/`24269`**, **ModelOpt `24141`/`67455`**, **Driver `CVE-2026-65152`**, **`CUDA-Quantum CVE-2026-24224`**, **SGLang `CVE-2026-15976`**, **vLLM `>=0.35.0` (`CVE-2026-149677` / `NVD-CVE-2026-115917` / `CVE-2026-130686`)**, and **Unit 42 `CVE-2026-31431` ("Copy Fail")**.
   - *Mitigation*: Never use hand-rolled Python `eval`/`exec` sandboxes—enforce `RestrictedPython`, **`NVIDIA/NOCA` + `OpenShell`** (two-box proposal-vs-authority runtime isolating agent planning from authenticated target execution and binding actions to fresh screen observations), **Docker Sandboxes (`sbx` Hyper-V/KVM microVMs with `virtio-fs` allowlists & host-side credential proxies under Docker's "Run on Trust" initiative)** + **Docker Hardened Images (DHI, Apache-2.0 with SBOM/OpenVEX/SLSA Level 3)**, or **gVisor (`runsc`)** / Firecracker MicroVMs; keep **ServiceNow `CVE-2026-138442`** (Dec 25 FCEB deadline), **SGLang `v0.5.23+` (`CVE-2026-15976`)**, **OpenShift OLM `CVE-2026-141373` (`4.22.25`/`4.21.45`/`4.20.49`)** + **`CVE-2026-154903` (`bpfman` OLMv0 role aggregation)** & **Linux `7.4` composable Landlock LSM hooks** enforced; upgrade LiteLLM to **`v1.83.14-stable+`**, run **`erkamyaman/safe-anything` (`v1.1.0`, `agent-tools/safe-anything/bin/safe-anything.exe`)** (`safe-anything . --offline --json`) on configs/repos and **`Root0ne/gguf-radar` (`v0.1.9`)** on every downloaded `.gguf`/`.safetensors` weight file before inference, track **`JoasASantos/artex-arsenal-kit`** (`29` authorized-testing skills + `install.ps1` for `BaaRai/ARTEX`) alongside **`itsthecsguy/ratchet v0.1.5`** deterministic hook linting, enforce phishing-resistant MFA, least-privilege segmentation, strict CSP/SRI (`CVE-2026-132224`), and immediate key rotation on exposure.
2. **Kernel Exploits & Namespace Breakouts**:
   - AI generating native C/Python exploits attacking shared host Linux kernels (`io_uring`, dirty COW, `/proc` release agents, or unpatched TCP UAF `CVE-2026-98432`).
   - *Mitigation*: **gVisor (`runsc`)** user-space virtual kernel or **Firecracker MicroVMs**, guaranteeing zero direct syscall execution on the host kernel.
3. **Indirect Prompt Injection & Tool Weaponization**:
   - Hidden instructions inside untrusted documents hijacking agent tool loops.
   - *Mitigation (OWASP Nov 2026 Agentic Defense & Microsoft Codename MDASH)*: Prohibit raw shell execution. Enforce strictly-typed Pydantic/JSON Schemas with path bounds checking, strict least-privilege read/write capability scoping (eliminating broad tenant/FS access), multi-model agentic security scanning (`MDASH` / `SECURITY.md` disclosure policies), and mandatory cryptographic approval for state-altering actions.
4. **Covert Side-Channels & DNS Egress Tunneling**:
   - Exfiltrating host secrets encoded into DNS queries (`exfil.<base64>.c2.net`).
   - *Mitigation*: Ephemeral network namespaces with default-deny egress. DNS routed exclusively through an inspection proxy dropping high-entropy queries.
5. **Recursive Subagent Spawning & Starvation (Fork Bombs)**:
   - Runaway recursive subagents exhausting GPU/CPU and persisting as daemons.
   - *Mitigation*: Max recursion depth capped at 1, individual execution windows bounded by a hard 120-second TTL, and cgroup v2 enforcing strict `PIDsLimit=64` and memory ceilings.
6. **Model Context Protocol (MCP) Server Pivoting**:
   - Agents leveraging read-only MCP access to pivot laterally into sibling terminal or database tools.
   - *Mitigation*: Zero-Trust MCP proxies requiring ephemeral, single-use signed HMAC tokens specifying allowed operations, bound strictly to loopback interfaces.
7. **Token-Level Steganography & Memory Smuggling**:
   - Shellcode smuggled inside zero-width Unicode characters (`\u200b`, `\u200c`) or multi-turn chunking.
   - *Mitigation*: Unicode NFKC normalization, entropy threshold auditing, and strict JSON deserialization prior to execution surfaces.

### Operational Web Platform & Zero-Dependency Daemon
- Zero-dependency Python server (`server.py`) running on `http://127.0.0.1:5050` with high-gloss lacquer UI (`high-gloss-lacquer.css`, `high-gloss-lacquer.js`), live threat attack simulation, real-time risk scoring, and hardware killswitch.
- Automated launch cmdlet: `Start-AiDefensePlatform.ps1 -Port 5050`.

---

## 9. Model Context Protocol Hub: Centralized Architecture & Custom Tool Telemetry (`MCP`)

### Architectural Blueprint (`G:\My Drive\Antigravity\Projects\MCP`)
The **`MCP`** project serves as the global architectural hub, documentation repository, and custom tool provider for Antigravity's Model Context Protocol ecosystem, coordinating **19 registered MCP servers** in `MCP/mcp-registry.json` (including newly deployed **`flow-music-mcp`**):
1. **`game-capture`** (`game-capture-mcp`): OBS Studio 30/31 recording/streaming control, NVIDIA ShadowPlay instant replay, RTX 4080 telemetry, and Xbox Game Bar DVR.
2. **`game-studio`** (`game-studio-mcp`): Unreal Engine 5.8 editor automation & remote execution, Unity 6 (`6000.4.7f1`), Godot 4 (`4.7.2`), and ROM toolkit/patching.
3. **`ollama`** (`ollama-mcp` in `MCP/ollama-mcp`): Dedicated FastMCP v4 / Python SDK v2 server exposing 6 specialized tools (`ollama_list_models`, `ollama_show_model`, `ollama_generate`, `ollama_chat`, `ollama_get_telemetry`, `ollama_studio_consult`) with real-time VRAM telemetry and architecture consulting.
4. **`flow-music`** (`flow-music-mcp` in `MCP/flow-music-mcp`, deployed **`2026-11-24 16:40`** + pytest suite verified **`2026-11-25 01:26`**): 10-tool FastMCP server bridging `Google Flow-music` (`flow_music_list_tracks`, `search_tracks`, `get_track`, `create_track_brief`, `analyze_audio`, `build_beat_grid`, `sync_vault`, `mix_video_score`, `export_game_stems`, `list_project_targets`) across 9+ target projects (`Google Flow- Movies`, `youtube channels`, `youtube shorts edit for gaming`, `game studio`, `mobile game`, `1st grade learning`, `My Planetarium`, `AAC`).
5. **`github`**, **`puppeteer`**, **`playwright`**, **`google-drive`**, **`google-ai-studio`**, **`crunchyroll`**, **`linkedin`**, **`figma`**, **`google-flow`**, **`canva`**, **`perplexity`**, **`firecrawl`**, **`higgsfield`**, and **`chrome-devtools`**. *(Next Candidate: wrap `Maps and Wikepedia/refdata` into `refdata-mcp` for offline Wikipedia/GeoNames/Natural Earth grounding.)*

```mermaid
flowchart TD
    Antigravity[Antigravity IDE & Autonomous Agents] --> MCPConfig[mcp_config.json Registry]
    MCPConfig --> GameStudio[game-studio-mcp: UE5, Unity 6, Godot 4, ROMs]
    MCPConfig --> GameCapture[game-capture-mcp: OBS 31, NVIDIA App, Xbox DVR]
    MCPConfig --> CloudMCP[github, puppeteer, google-drive, ollama, google-ai-studio]
    GameStudio --> GameProjects[game studio, game mods, REA]
    GameCapture --> MediaProjects[Record my Gameplay, youtube shorts edit for gaming]
    MCPConfig --> MCPDrawer[Slide-Out MCP Telemetry Drawer: My Planetarium, baselines, My Custom Gui]
```

### Enterprise Integration Standards & MCP `2026-07-28` Specification
- **Stateless Protocol Core**: Upgrading from legacy stateful session lifecycles to the **MCP `2026-07-28` specification**. Eliminates mandatory stateful `initialize`/`initialized` handshakes in favor of self-describing request/response semantics, enabling horizontal scaling and round-robin agent load balancing without distributed session locks.
- **Header-Based Edge Routing**: Method and tool names travel in native HTTP headers (`Mcp-Method: tools/call`, `Mcp-Name: get_property_comps`), allowing perimeter reverse proxies and API gateways to perform zero-latency routing, rate-limiting, and RBAC authorization without parsing request bodies.
- **Multi Round-Trip Requests (MRTR)**: Complex workflows utilize `input_required` results for multi-step human-in-the-loop and client confirmations without maintaining continuous persistent socket state.
- **Cacheable Result Primitives**: Responses leverage explicit `ttlMs` and `cacheScope` hints to avoid repeated roundtrips for static telemetry and tool schemas.
- **Protocol-Native Background Tasks (SEP-1686 via `@mcp.tool(task=True)`)**:
  - Eliminates client timeout blocks during compute-heavy operations (e.g. model quantization, extensive subnet port scanning, or 4K video rendering) by executing tools asynchronously.
  - The server immediately returns a unique task handle, streaming progress events (`ctx.report_progress(percent, total)`) and completion notifications back over the SSE/HTTP channel without tying up agent worker threads.
- **Dual-Era Serving & Handshake Negotiation**:
  - Implements `Client(mode="auto")` protocol negotiation, seamlessly accepting modern sessionless stateless requests (`MCP 2026-07-28`) alongside legacy persistent socket handshakes (`initialize`/`initialized`) for full backward compatibility across diverse agent clients.
- **Client Sampling & Elicitation (`ctx.sample()`)**:
  - Allows autonomous MCP tools to query the parent agent's LLM directly during execution (e.g. asking the model to summarize a decompiled C routine or validate an AST transformation) without leaving the tool runtime sandbox.
- **Enterprise Security, OAuth 2.1 CIMD & Identity Assertions (SEP-990 / RFC 8414 / RFC 9728)**:
  - Enforces **OAuth 2.1 with mandatory PKCE** across HTTP transports, **OAuth 2.0 Authorization Server Metadata (RFC 8414)**, **Protected Resource Metadata (RFC 9728)**, **Dynamic Client Registration (DCR - RFC 7591)**, and **Client ID Metadata Documents (`CIMD` / `OAuth(client_metadata_url=...)`)** allowing clients to assert identity via static HTTPS metadata JSONs alongside `OAuthProvider` server-side token lifecycles and loopback proxies.
- **FastMCP `v4.2.11` ("Mistaken Identity", Dec 22 OAuth/Cache Hardening), `v3.4.17` ("Special Delivery"), `v4.2.10` ("Hang Ten", Dec 15 OpenAPI/Query Hardening) & `v4.2.9` / `v3.4.14` (Dec 9–11 DNS Rebinding Fix), `v4.2.7a1` ("Slashdance") & `v3.4.12`, `fastmcp-events`, `CodeModeClient`, OpenAI `mcpfs` & MCP Cadence (`modelcontextprotocol`)**:
  - **FastMCP `v4.2.11` ("Mistaken Identity", Dec 22, 2026) & `v3.4.17` ("Special Delivery")**: Fixes OAuth client token-refresh issuer binding (ensuring clients refresh stored tokens strictly at the authorization server that originally issued them and cleanly initiate a fresh login flow if undiscoverable post-restart), enforces a strict **`413 Payload Too Large`** cap (`>4 MiB`) on incoming OAuth request bodies, updates `ResponseCachingMiddleware` to perform fresh component lookups so disabled/hidden tools take effect immediately, and pairs with a concurrent `fastmcp-tasks` upgrade.
  - **FastMCP `v4.2.10` ("Hang Ten") & `v4.2.9` / `v3.4.14` Host-Header Hardening (Dec 2026)**: Released **December 15, 2026**, **FastMCP `v4.2.10`** enforces strict OpenAPI path-parameter slash rejection unless `allow_path_slashes=True`, blocks forbidden/overriding keys in separate query/cookie object arguments, enforces wire names on multi-round-trip `input_responses`/`request_state`, and preserves `fastmcp dev` app frames—building atop **`v4.2.9` / `v3.4.14`** (Dec 9–11) strict HTTP/SSE `Host` and `Origin` header validation (**HTTP `421`** DNS rebinding protection unless in **`FASTMCP_HTTP_ALLOWED_HOSTS` / `allowed_hosts`**), Claude Code shared project config discovery, global Cursor server merging, and stateless stdio fixes. Mandate `v4.2.11+` and explicit host allowlists across `MCP/ollama-mcp`, `flow-music-mcp`, `dlm-mcp`, and `refdata-mcp`. Core MCP maintainers shifted the next formal specification milestone to **March 30, 2027** (6-month cadence), while OpenAI published **`mcpfs`** (Dec 1, 2026) enabling FUSE/virtio-fs mounting of MCP servers as read-only Linux filesystems. Meanwhile **FastMCP `v3.4.12`** backported safe quoting of tool names/descriptions in generated `SKILL.md` files, preserved provider `required_scopes`, and enforced OAuth client issuer binding; and IBM Quantum open-sourced Qiskit AI skills + FastMCP servers.
  - **Server-Side Agent Skills (SEP-2640), Streaming `listen` Subscriptions, `@events.source`, OpenTelemetry `UsageMiddleware` & Context Engineering (Dynamic Tool Gating)**: Standardizes server-served agent skills (`SKILL.md` + scripts/assets) using `SkillsExtension` (`skills/list`, `skills/get`) alongside `SkillProvider`, `SkillsDirectoryProvider`, and `SkillCatalogProvider`, exposing `skill://` resources directly to **VS Code 1.147+** (native Agent Skills loading straight from MCP servers) and Antigravity clients; `PrefectHQ/fastmcp` `v4.2.7a1` ("Slashdance") adds percent-encoded slash support in skill URI prefixes, graceful skill-proxy skip on older backends, **`FastMCP.notify_tools_changed()`** live stream pushes, streaming **`listen`** & `@events.source` WebSocket/firehose subscriptions, `fastmcp-events` webhook delivery, `CodeModeClient` client-side cross-server tool chaining, and opt-in OpenTelemetry **`UsageMiddleware`** (`mcp.server.operation.duration` histograms per user/tool). Crucially, GitHub Dec 2026 context engineering consensus replaces bloated generic MCP registries with **dynamic tool gating, code-navigation servers (`github-codemunch-mcp`), routing proxies (`smart-mcp-proxy/mcpproxy-go`), enterprise registries (`mcpjungle/MCPJungle`), & local-first quality CLIs**, paired with specialized agent skill repositories (**`google-labs-code/stitch-skills`**, **`kajisho5/ffmpeg-skill`**, **`mvanhorn/last30days-skill`**, Alibaba **`open-code-review`**) and MCP-native utilities (**`huizhi-ai/AI-IAM v0.2.0`** auditable MCP gateway, **`nexu-io/opentv v0.1.9`** 49 headless MCP tools, **`Bndrwe/bob v1.2.1`** 3D MCP, **`NVlabs/nanolize`** `nanolize serve`, **`QwinkleTee/fastsh v1.4.3`** 3-tool Windows persistent shell MCP, **`mrnote-ai/MRNote`** `mroffice-mcp`, **`jub0t/Concat v0.2.14`**, **`wrong-nebula/sculta v0.5.0`** headless 3D CSG/GLB MCP, **`EL4CTEO/rust-blender-mcp v0.5.0`**, **`godot-mcp`**, and **`threejs-devtools-mcp`**).
  - **Google ADK (`adk-upgrade-check`), Google ADK for Kotlin 2.0 (GA Dec 2026) & 3-Legged OAuth for Agent-to-Agent (A2A)**, **Microsoft Agent Framework (MAF, unifying Semantic Kernel + AutoGen) bounded MCP approval policies**, **Unreal Engine 5.8 Official Native Unreal MCP Server**, **Async-First Agent Harness (`unreal-agent-benchmark`)**, **`Godot-MCP`**, **`zword-mcp` (`sai2fast/zword v0.2.2`)**, & **`GhidrAssistMCP`**: Supports secure A2A and MAF token/approval delegation (using **`adk-upgrade-check`** to audit breaking enum-typed tool-argument shifts across `google/adk-python` minor releases), **Google ADK for Kotlin 2.0** (GA Dec 2026 — idiomatic Kotlin DSL for graph-based workflows, bidirectional live streaming, multi-agent orchestration, and OpenTelemetry tracing on JVM/Android apps such as `New desktop GUI`, `zfold6 features`, `foldnav`, `folddeck`, and `AAC`), first-party UE 5.8 Editor MCP tool orchestration, non-blocking asynchronous background build/test loops (eliminating token/wall-clock stalls), Godot 4.8 scene manipulation, and Ghidra 12.2 / `zword` binary decompilation via FastMCP; aligned with **Microsoft/GitHub Codename MDASH** security hardening and **`anomalyco/tear v0.3.1`** deterministic simulation/model-based testing across MCP servers.
- **Live `ollama` Knowledge Base Sync (`2026-12-25 09:20`)**: `ollama/sync_skills_to_ollama.py` refreshed `skills_directory.md`, `Modelfile`, `skills_knowledge_base.json`, and `projects_knowledge_base.json` to **`482` Acquired Skills | `117` Production Projects** (tracking `NVIDIA/NOCA` + `OpenShell`, `anthropics/rattle` `32.8k`★, `morluto/rea 7.2.0` `509.6k`★, `openclaw v2026.12.20`, `hermes-agent v1.1.0`, `stablyai/orca v1.4.321`, `claw-code v0.1.276`, `claude-code v2.1.358`, `magpie v0.1.7459`, `chonk.cpp v2.3.0`, `pretrain-index v0.7.1`, `thom-heinrich/piratecontextprotocol v0.5.10`, `Bndrwe/bob v1.2.1`, **Chrome DevTools MCP `v1.11.0–v1.13.0`** logpoints/virtual WebAuthn/offline heap snapshots, **`HyunSeob/droidpod v0.7.19`**, **`lymvista/DeskDive v0.4.2`** native Rust sub-6ms computer-use MCP, **`sahenjp/RustXNG v0.41.0`**, **`xsser/agx`**, **`anomalyco/baku v0.6.1`** Blender MCP, and **GitHub Copilot Fusion** SDLC patterns).
  - Standardizing custom MCP servers on FastMCP v4.2 utilizing `TasksExtension` (`fastmcp[tasks]`, conforming to `io.modelcontextprotocol/tasks`), Redis-backed distributed task persistence with custom credential providers, `CurrentContext` dependency injection, and native background task decorators:
```python
# Modern FastMCP v4 Server with Background Tasks (SEP-1686) & Context Dependency Injection
from fastmcp import FastMCP
from fastmcp.tasks import TasksExtension
from fastmcp.dependencies import CurrentContext
from fastmcp.server.context import Context

mcp = FastMCP(name="Antigravity Enterprise Operations Hub")
mcp.add_extension(TasksExtension())

@mcp.tool(task=True)  # SEP-1686 Protocol-native background task
async def generate_tax_protest(property_id: str, tax_year: int = 2027, ctx: Context = CurrentContext()) -> dict:
    '''Generates official Texas Property Tax Form 50-132 evidence packet with CAD comps asynchronously.'''
    await ctx.info(f"Ingesting Collin CAD parcel records for {property_id}...")
    await ctx.report_progress(25, 100)
    
    # Elicit LLM appraisal justification via client sampling
    market_rationale = await ctx.sample(f"Summarize valuation depreciation for Collin CAD parcel {property_id}")
    await ctx.report_progress(75, 100)
    
    # Synthesize official Texas Form 50-132 evidence packet
    await ctx.info("Completed Texas Form 50-132 evidence synthesis.")
    await ctx.report_progress(100, 100)
    return {
        "status": "success", 
        "packet_path": f"MCP/Completed_Protest_Form_1766_Crestridge_{tax_year}.pdf",
        "rationale": market_rationale
    }
```
- **Baseline HUD & Registry Integration**: Link `mcp-baseline.js` and `mcp-registry.json` across all project hubs (`My Planetarium`, `baselines`, `My Custom Gui`) to display live tool availability.
- **Zero-Trust Security Alignment**: Enforce loopback binding (`127.0.0.1`), ephemeral scoped tokens, and strict schema validation adhering to [ai defense](file:///G:/My%20Drive/Antigravity/Projects/ai%20defense) standards.

### Model Context Protocol Baseline 2.0 for Web Apps & Dynamic Application Edits (`MCP_WEB_APPS_BASELINE.md`)
The newly unified MCP Baseline 2.0 establishes a mandatory standard across all web applications, developer portals, and 3D WebGL interfaces:
1. **Deterministic MCP Registration**: Applications embed `mcp-baseline.js` (v2.0) and `mcp-registry.json`, granting unified access to all configured local and cloud MCP servers (`game-capture`, `game-studio`, `puppeteer`, `playwright`, `google-drive`, `github`, `ollama`, `google-ai-studio`, `figma`, `canva`, `perplexity`, `firecrawl`, `higgsfield`, `chrome-devtools`).
2. **MCP Telemetry HUD (`Ctrl+M` / `Cmd+M`)**: Slide-out drawer exposing live tool availability, operational states, and connection health metrics.
3. **In-App Application Edit & Telemetry Console (`Ctrl+E` / `Cmd+E`)**:
   - **Visual Element Picker**: Live bounding box detection, computed CSS style tree inspection, and DOM selector hierarchy.
   - **Hot-Patching Editor**: Real-time modification of text content, CSS styles, colors, spacing, and layout properties without full page reloading.
   - **Patch & Diff Exporter**: 1-click JSON patch generation for committing hotfixes directly back to the workspace.
   - **MCP Tool Action Bridges**: Direct in-app triggers for Playwright/Puppeteer (E2E browser testing), Chrome DevTools (network/DOM inspection), Firecrawl (documentation scraping), Perplexity (live web search grounding), and Higgsfield (cinematic generative media).
   - **Automated Quality Gate**: Real-time compliance auditing for $100\text{vw} \times 100\text{vh}$ boundaries, High-Gloss Lacquer material aesthetics, and ergonomic touch targets ($\ge 32\text{px}$ / $48\text{dp}$).

---

## 10. Newly Initialized Agent Workspaces (`geminipc` & `Neon- orchestrator`) & Google `WebMCP`

### 1. `geminipc` (Desktop Gemini Agent & Local Browser AI Bridge)
- **Role**: Dedicated Windows desktop companion bridging **Gemini Native Desktop Apps (`Alt + Space` on Windows / `Option + Space` on macOS, mid-Dec proactive multi-step task queuing)**, **Gemini Helium (Dec 18, 2026 — high-volume subagent orchestration, ~40% fewer output tokens, 20–30% lower cost at medium thinking)**, **Google Cloud ADK `ServiceTier.DEFERRED` (Dec 2026 — `RunConfig(service_tier=ServiceTier.DEFERRED)` + `use_interactions_api=True` routing background runs to off-peak spare capacity at a 50% discount, stackable with prompt caching + user-level token billing)**, **Google Workspace Gemini Agent & "Minis"** (specialized coworker agents), **Gemini 4 Carbon (`gemini-4-carbon`, effective Dec 15, 2026 auto-routing `gemini-4-argon` traffic — 1M-token context, tunable thinking, deep coding/cybersecurity/agentic reasoning)**, **Gemini Decision 2** (released **Dec 15, 2026** — #1 Artificial Analysis Decision Index score 79, 120–170 ms latency, 256K multimodal context, `$0.10/1M` input & `$0` output tokens for fast routing/scoring), **Gemini 4 Hydrogen** (speed, coding, web prototyping), **Consumer Gemini Agent & Gemini 4 Live** (<0.4s voice latency, sub-2s Translate/Meet speech translation across 70+ languages + App "Agent" Tab), **Nano Banana 3 (`gemini-nano-banana-3`, Dec 8 — object isolation, native alpha transparency, 8K upscale, `bunnymarcus/nano-banana-3-api`)**, **Gemini 4 12-hour SSD Implicit Caching** (transitioning **Jan 12, 2027** to `1.25x` cache-write pricing with a guaranteed 5-minute read TTL and per-request opt-out), **Interactions API (GA)** (`previous_interaction_id`, `background=true`, mid-turn instruction/tool updates without cache busting), **Google Cloud ADK `v2.10.0+` (`ContextCacheConfig` + `ServiceTier.DEFERRED`)** + **ADK for Kotlin 2.0 (GA Dec 2026)** + **Gemini Enterprise Agent Platform** (**SPIFFE-based agent identities**, cryptographic token delegation, & custom MCP `citation_mappings`), **Android 17 QPR2 / Dec 2026 Pixel Drop** (*Gemini Intelligence* + Auracast + **Auto Browse** + **85-CVE Dec 2026 Security Bulletin** + **Play Services `v26.48`** + **Jetpack `androidx.webgpu`**), **Chrome `159.0.8154.112/.113` (`CVE-2026-155242` patched Dec 17) & Chrome `160` (`160.0.8195.60`, `chrome://settings/ai`, Gemma 4 web APIs, `GenAILocalFoundationalModelSettings`, XSLT v1.0 removal)**, **Automatic AI Skills (`SKILL.md` + VirusTotal scan)**, **`WebMCP`** `#enable-webmcp-testing` / `navigator.modelContext.registerTool`, **Chrome DevTools MCP `v1.11.0–v1.13.0`**, **Ai2 `MolmoWeb2`**, and **`LiteRT.js`** with local `ollama-mcp` + **`Tailscale/command-center` (`ai.html` / `notes.html` RAG)** fallback, **`NVIDIA/NOCA` + `OpenShell`**, **`xsser/agx`**, **`hejingzhouai/geminidock v1.4.1`**, **`saadkamal/opensky v0.9.9`**, **`walidboulanouar/freefall v0.3.1`**, **`lymvista/DeskDive v0.4.2`**, **`QwinkleTee/fastsh v1.4.3`**, **`gguf-radar v0.1.9`**, **`itsthecsguy/ratchet v0.1.5`**, and **`INK-Q/agy-fast` (`v0.3.2`)**.
- **Immediate Scaffolding Target**: Initialize a Python 3.12 (`uv`) + **FastMCP `v4.2.11`** service (`FASTMCP_HTTP_ALLOWED_HOSTS` enforced against `421` DNS rebinding, `4 MiB` OAuth payload cap) targeting `gemini-4-carbon` + **`gemini-helium`** (parallel subagents) + `ServiceTier.DEFERRED` (off-peak background runs) + `gemini-decision-2` (fast triage/scoring) + **Chrome `159`/Dev `162`** & **EdgeWebView `159.0.4402.78`** + **Gemini Agent/Live (70+ languages)** with strict `ai defense` / `NVIDIA OpenShell` / `safe-anything v1.1.0` path scoping, **`saadkamal/opensky v0.9.9`**, **`walidboulanouar/freefall v0.3.1`**, **`lymvista/DeskDive v0.4.2`**, and `Chrome` / `Edge` `navigator.modelContext.registerTool` WebMCP bindings.

### 2. `Neon- orchestrator` (Multi-Agent DAG & Neon/PostgreSQL State Orchestrator)
- **Role**: High-throughput multi-agent orchestration layer coordinating parallel workers across `agent 365`, `using ai agents for profit`, `Popular Github Projects`, and `deploy`, inspired by **Google ADK `v2.10.0+` (`ServiceTier.DEFERRED` 50% off-peak routing) + A2A Protocol**, **Microsoft Agent Framework (MAF)** bounded MCP approval policies, **`obra/superpowers` (`v7.1.0`)**, **`affaan-m/ECC` (`v2.2.3`)** `.antigravity-plugin` harness, **`ultraworkers/claw-code` (`v0.1.276`)**, **`stablyai/orca` (`v1.4.321`)** parallel git-worktree agent orchestration (`agent-tools/orca/`), **`NousResearch/hermes-agent` (`v1.1.0`)** FTS5 memory, **`openclaw` (`v2026.12.20`)**, **`yetone/magpie` (`v0.1.7459`)** multi-agent quota failover, **`NVIDIA/NOCA` + `OpenShell`**, **`current/matter`** & **`openwaka` (`v2026.12.20-5`)**, **`huizhi-ai/AI-IAM` (`v0.2.0`)** auditable MCP RBAC, **`future-agi/omega` (`v1.4.1`)**, **`NVlabs/nanolize`** (`nanolize serve`), **`cloudflare/security-audit-skill`**, **`QwinkleTee/fastsh` (`v1.4.3`)**, **`sherwinvishesh/clara` (`v1.0.0`)** `.clara/` Git-native boards, **`itsthecsguy/ratchet` (`v0.1.5`)**, **`finiteloop/truss`** (`package.proof`), **`erkamyaman/safe-anything` (`v1.1.0`)**, **`EL4CTEO/fast-anything`** (**`v0.9.0`**, `agent-tools/fast-anything/bin/fast-anything.exe`) FFI hot-path profiling, and **`LumineResearch/Lumine2`** (`Qwen3.5-9B` 5Hz/30Hz SASH two-timescale memory real-time agent pattern).
- **Immediate Scaffolding Target**: Define an async DAG task router backed by SQLite/Neon state persistence, Ollama Tandem verification hooks, OpenTelemetry FastMCP usage telemetry, and `Ctrl+M` MCP Baseline 2.0 telemetry.

---

## 11. Dell DLm Mainframe AI Support Agent (`DLm AI Agent`)

### Architectural Blueprint (`G:\My Drive\Antigravity\Projects\DLm AI Agent`)
Built **December 3, 2026** and upgraded **December 12, 2026 (`16:54`)** (`42` files, GitHub `https://github.com/Chammin00/dlm-ai-agent`): a containerized, deterministic, anti-hallucination Enterprise Storage AI Support Agent engineered for **Dell Disk Library for Mainframe (DLm 5.5 `DLm8500`/`DLm2500`, DLm 7.0 `DLm8700`/`DLm2700`, and DLMDRD)**:
- **Curated Structured Knowledge Base, Official White Papers & Drop-In Custom Runbooks (`scripts/extract_dlm_messages.py`, `scripts/extract_dlm_5_5_and_certs.py`, `scripts/ingest_white_papers.py`, `scripts/ingest_custom_docs.py`)**: Extracts official Dell PDFs (`dlm-system-messages-guide-v7.0.pdf`, `dlm-5.5-system-messages-guide.pdf`, `dlmdrd-dlm8500-service-guide.pdf`) into queryable JSON/CSV datasets (`dlm_5_5_messages.json` **1,762** messages + `dlm_messages.json` **1,764** messages = **3,526** total messages, plus `dlm_certificate_kbs.json` covering 7 KBs + DLMDRD SSL & AT-TLS/RACF), paired with **`scripts/ingest_white_papers.py`** (`2026-12-12 16:41`) indexing **8 official Dell DLm PDFs** (`H11879.13`, `H6109.13`, `H19071.2`, `H13805.8`, `H4207.20` R7.0 Data Sheet, `H5937.20` R7.0 Spec Sheet, `DLm-7.0-UG-DD`, `DLm-7.0-UG-PMAX`) into `knowledge_base/dlm_white_papers.json` (`1.87 MB`), plus **`scripts/ingest_custom_docs.py`** indexing private/internal `.pdf`/`.md`/`.txt` guides from `docs/custom/` (including `DLM_Field_Cheat_Sheet.md`) into gitignored `knowledge_base/custom_runbooks.json` for `search_custom_runbooks`.
- **Deterministic Tool Layer + Hybrid FTS5 & RRF Search (`agent/tools.py`, `agent/hybrid_search.py`)**: Separates exact-ID lookup from hybrid symptom search so vector drift never confuses adjacent error codes (`DLm0517E` vs `DLm0516E`):
  1. `lookup_dlm_code`: Normalizes shorthand codes (`dlm517e -> DLm0517E`, `rc=10 -> KMIP rc=10`) across DLm 5.5 and 7.0 in `<1 ms`.
  2. `search_dlm_messages`: Runs **SQLite FTS5 BM25 (Porter stemming)** fused with **NumPy TF-IDF cosine similarity** via **Reciprocal Rank Fusion ($k=60$)** (`hybrid_search.py`).
  3. `check_connectemc_and_alerts`: Flags `generates_connectemc_by_default` call-home behavior and alert severity (`S1`/`S2`/`S3`).
  4. `search_certificate_guidance`, `search_white_papers` & `search_custom_runbooks`: Surfaces Dell KBs (`000210189` `dos2unix` PEM fix, `000081911` encrypted private key), official Dell DLm white paper/user-guide chunks, and custom runbooks while explicitly blocking obsolete **KB `000050140`** (`NSSEnforceValidCerts off`).
- **Dockerized Dual-Provider Loop, Web Console & 25-Case Eval Gate (`Dockerfile`, `docker-compose.yml`, `agent/dlm_agent.py`, `web/server.py`, `tests/eval_suite.py`, `tests/eval_report.json`)**: Containerized on port `8000` (`host.docker.internal:11434` Ollama bridge + `GEMINI_API_KEY` + read-only `docs/custom/` mount) supporting **Google Gemini (`gemini-2.5-flash` / Vertex AI Express)**, **100% offline Local Ollama**, or **Offline Direct KB Mode**, re-verified **Dec 12, 2026 (`16:54`)** at **`25 / 25 (100.0%)` · `11.5 ms` avg latency** across Exact Lookup (`6/6`), Hybrid Symptom Search (`6/6`), Certificates & Guardrails (`6/6`), ConnectEMC & `S1`/`S2`/`S3` Triage (`4/4`), and Anti-Hallucination Negative Controls (`3/3`).

### Immediate Frontier Upgrades (Dec 12–13, 2026)
- **FastMCP `v4.2.11` Server (`MCP/dlm-mcp`), `xerj` Rust Hybrid Pattern, PII Redaction & Catalog Promotion**: Wrap `agent/tools.py` + `hybrid_search.py` in a **FastMCP `v4.2.11` / `v3.4.17`** (`FASTMCP_HTTP_ALLOWED_HOSTS` enforced against `421` DNS rebinding, `4 MiB` OAuth body limit, `@events.source`) server with **`SKILL.md` SEP-2640** citation support and **OpenTelemetry** tracing, benchmark against **`xerj-org/xerj` (`v1.0.0-rc.107`, `28.0k`★)** single-binary Rust BM25+vector MCP architecture, add customer hostname/serial/IP PII redaction middleware for safe enterprise field tickets, wire into `azure` Foundry MCP labs, and promote from `Incomplete` to `Deployable`/`Active` in `deploy/PROJECT_CATALOG.json` & `Github Portfolio`.



