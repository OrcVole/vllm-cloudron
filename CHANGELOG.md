[0.5.0]

- Update vLLM 0.32.0 to 0.34.0 (through 0.33.0). A minor, not a patch, because upstream lists breaking
  changes. Those that can matter to this CPU package:
  - Model Runner V1 is removed; `VLLM_USE_V2_MODEL_RUNNER` is gone, and setting it to anything but `1`
    now fails at startup. The package does not set it.
  - Removed: the Medusa and MLP speculators, QuTLASS / `fp_quant` checkpoints, the Marlin W4A8 paths, and
    the Keye-VL models. If `LLM_MODEL` or `LLM_EXTRA_ARGS` uses one, change it before updating.
  - `--mamba-cache-mode` now has no effect, and `--ir-op-priority` and the LM Format Enforcer
    structured-output backend are deprecated.
  - API: requests sent while generation is paused return HTTP 503; beam search scores are normalised by
    generated length; LoRA adapters on modules vLLM does not wrap are refused.
  - `huggingface_hub` 2.0 or newer is required.
- Security (upstream's release notes): per-request budgets for downloaded and decoded media bytes
  (#61226); speculator checkpoint metadata can no longer reference local verifier paths (#61587); a
  regular-expression denial of service in the validation-error sanitiser fixed (#52120); FunAudioChat
  audio bounded to the profiled duration (#57411); refreshed CA certificates (#62868); raised dependency
  floors including aiohttp, Pillow, filelock and OpenTelemetry (#62835, #63574).
- Memory is tight with the default settings (a 4 GiB KV cache inside the 10 GiB limit). If a start logs
  "less than requested memory for kv", raise the memory limit or set `VLLM_CPU_KVCACHE_SPACE=2`. In
  testing, 0.4.1 hit this on one first start and then restarted by itself; four starts of 0.5.0 did not.

[0.4.1]

- Base image cloudron/base 6.0.0 to 6.0.1: Ubuntu security updates, including the removal of the compromised eMudhra emSign ECC Root CA - G3 from the trusted certificates.
- Update vLLM 0.31.0 to 0.32.0. Breaking changes from upstream's notes:
  - **Default CORS origins are now none** (they were every origin). A browser page on another origin
    can no longer call the API unless the server is started with `--allowed-origins` (add it to
    `LLM_EXTRA_ARGS`). Same-origin pages, including this package's landing page, and non-browser clients
    are unaffected.
  - `transformers>=5.16.1,<5.20.0` and `tokenizers>=0.23.2` are required (the image ships transformers
    5.19.0 and tokenizers 0.23.3). Python 3.10 support is dropped; this package ships its own CPython 3.12.15.
  - Removed: cascade attention (`--disable-cascade-attn` now only warns), `--mamba-cache-mode all`, the
    torch.compile sequence parallelism and AsyncTP passes. `max_tokens` is now an upper bound on output
    rather than reserved from the context window.
- Security (upstream's own Security section): fixes for GHSA-4hhp-h66f-j5j7 (chat template resource
  exhaustion, #50300), GHSA-q97c-p368-75c4 (tokenizer `max_token_id`, #59491) and GHSA-frvg-qw88-hww9
  (P2P ZMQ socket exhaustion, #51504); CORS no longer allows every origin by default (#61009); dependency
  bumps including `aiohttp>=3.14.3` and `pillow>=12.3.0`.
- Fix: the store description showed the upstream version as 0.30.0; it now follows the manifest.

[0.4.0]

- Base image cloudron/base 5.1.0 to 6.0.0 (Ubuntu 26.04). Base 6 carries Python 3.14 and no venv,
  so the package now ships its own CPython 3.12.15, installed by uv under /app/code/python. Same
  Python minor as before; no future base bump can move it.
- Update vLLM 0.30.0 to 0.31.0. A minor, not a patch, because upstream lists breaking changes:
  - Per-request `mm_processor_kwargs` and `media_io_kwargs` are now refused unless the server is
    started with `--trust-request-mm-kwargs` (add it to `LLM_EXTRA_ARGS` only if you trust every
    caller).
  - `tokenizer_mode="slow"` is removed.
  - `--enable-mamba-fine-grained-prefix-cache` is renamed `--enable-mamba-shared-prefix-checkpoint`.
- Security (upstream's own Security section): per-request multimodal kwargs gated (#58830); prefix
  cache keys tagged by source and LoRA paths hashed, so one tenant cannot collide another's cached
  blocks (#51899, #59335); a stale receiver cache no longer overrides fresh multimodal input (#57833);
  upper-case memory addresses filtered from messages (#58832); LoRA adapters named after a served
  model refused (#59286).
- Fix: vLLM 0.31 writes compiled Triton kernels to the home directory, which is read-only on Cloudron,
  so the engine crash-looped on first boot while the dashboard still showed the app as running. The
  kernel cache now lives beside the model cache in /var/lib/vllm (kept across restarts, not backed up).

[0.3.1]

- Update vLLM 0.29.0 to 0.30.0
- New models: DeepSeek-V4.1-Flash, GLM-5.3-Flash, K2-Horizon; Fast Start weight-cache daemon
- Watermarking support and HiSparse tiering improvements
- Scale-out endpoints now opt-in via `--enable-scale-out` flag (env var removed upstream)
- Packaging: no changes required for this Cloudron package
- Base image cloudron/base 5.0.0 to 5.1.0: the Ubuntu 24.04.4 point release, with its OS security
  updates. Same Ubuntu 24.04 release and glibc 2.39.

[0.3.0]

- Update vLLM 0.28.0 to 0.29.0
- Model Runner V2 is now the default engine; new model support includes Hy4-preview, Qwen3.8-Flash-Next, GraniteSWA/MoE and Kimi K3 NVFP4
- Performance improvements across CUDA ROCm and CPU backends
- New opt-in ASGI authentication middleware (available via `--api-key`)
- Ten deprecated model architectures removed: Arctic, Chameleon, Cheers, Fairseq2Llama, FireRedLID, GritLM, HCXVision, MPT, RWForCausalLM/StableLMEpochForCausalLM aliases and PrithviGeoSpatialMAE
- PyAV video decoder backend removed; use OpenCV or Torchcodec instead
- Environment variables `VLLM_TEST_FORCE_FP8_MARLIN` and `VLLM_ROCM_USE_AITER_FP4_ASM_GEMM` removed
- FlashInfer all-reduce now enabled by default for TP CUDA groups (opt out with `VLLM_ALLREDUCE_USE_FLASHINFER=0`)
- Check before updating: vLLM 0.29 removes the ten model architectures listed above and makes Model Runner V2 the
  default engine. If your install serves one of those models, or passes a removed option or environment variable
  through `LLM_EXTRA_ARGS`, it will fail to start on this version; change the model or options first.

[0.2.1]

- Update vLLM 0.27.1 -> 0.28.0
- Security: fixes prevent denial of service via forged audio sample rates and oversized image inputs, unauthenticated access to API endpoints, arbitrary code execution from untrusted model repositories, and resource exhaustion from unbounded generation requests
- Breaking: bitsandbytes quantization moved to an out-of-tree plugin; Transformers dependency bumped to 5.15.0; removed flags `calculate_kv_scales` and `override_attention_dtype`; `reasoning_content` no longer included in output; MoE legacy code paths removed; `cache_salt` now required to be non-empty
- Behaviour changes: `max_num_batched_tokens` default raised to 16384; prefix caching now enabled by default for Mamba models; Blackwell CUDA graph capture default raised to 1024; KV offload tiering metrics renamed from block to chunk
- Packaging: pin moved; /dev/shm detection in start.sh unchanged and still required

[0.2.0]

- vLLM 0.27.1 (from 0.26.0), which upstream calls a breaking environment change: PyTorch moves to 2.13.0 with torchvision 0.28.0 and Triton 3.7.1
- Upstream removed the `max_num_partial_prefills` and `max_long_partial_prefills` arguments and dropped the Plamo2 and Ouro models; this package used none of them, so no packaging change was needed
- New models available upstream include Qwen3.5 dense and MoE, K-EXAONE-2.0, VaultGemma and jina-embeddings-v5-text-nano
- Packaging fix required by 0.27.x: its engine now runs in a separate process and brokers work over a shared-memory ring buffer needing 160 MiB of /dev/shm, while a Cloudron app container has a fixed 64 MiB. The app would not have started at all. start.sh now measures /dev/shm at boot and runs the engine in-process when it is under 200 MiB, which costs nothing on a single-model CPU server, and logs which mode it chose. Written as a measurement rather than a constant, so the package returns to upstream's default automatically if the platform limit ever rises

[0.1.0]

- Initial release: vLLM 0.26.0 OpenAI-compatible inference server, CPU backend (amd64, AVX2 minimum)
- One model per install, default Qwen/Qwen3-0.6B, configurable via LLM_MODEL
- Generated API key protects /v1; health, readiness and landing page open
- Model cache on a persistent path outside backups; restores stay small and fast
- Full gate ladder passed: install, auth, streamed flows through the platform proxy, backup/restore, memory sizing (10 GiB limit from measured 7.4 GiB steady footprint)
