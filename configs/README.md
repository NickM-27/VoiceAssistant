# configs

The voice server's llama.cpp setup: [config.ini](config.ini) defines the models, and [docker-compose.yml](docker-compose.yml) runs the server that hosts them.

`config.ini` is INI-style: a global `[*]` section applies to every model, and each `[<alias>]` section configures one model via its `hf` repo/quant. The active chat LLM (`Qwen4`) and the active STT model (`Cohere-Nano-ASR`) set `load-on-startup = true` and stay resident, so either can be hit without a load delay. `Gemma4`, `Nemotron-Bolt`, and `Qwen3-ASR` stay configured with `load-on-startup = false` as alternatives.

## Global defaults — `[*]`

Applied to all models unless overridden.

| Setting | Value | Why |
| --- | --- | --- |
| `n-gpu-layers` / `n-gpu-layers-draft` | `all` | Offload all main and draft model layers to the GPU. |
| `flash-attn` | `on` | Flash attention — lower memory, faster prefill. |
| `fit` | `off` | Don't auto-shrink offload to fit VRAM; layout is tuned by hand. |
| `backend-sampling` | `on` | Run token sampling on the GPU backend. |
| `prio` / `prio-batch` | `3` | High scheduling priority for generation and batch work. |
| `batch-size` / `ubatch-size` | `2048` / `1024` | Larger batches for faster prompt processing. |
| `cache-disk` / `cache-disk-max-size` | `/cold-cache` / `1024` | Disk-backed cold KV cache location and size limit (MB). |
| `reasoning-budget-message` | *(text)* | Injected to cut off runaway thinking so the assistant answers promptly. |
| `dedup-cache-models` | `on` | Deduplicate cached model state across slots. |

## Chat LLM — Qwen4 (default)

`unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS`, aliased `Qwen4` (`load-on-startup = true`). A 35B-A3B MoE served at a UD-IQ4_XS quant.

- **Chat template & reasoning** — uses `/config/templates/qwen4.jinja` (with system date injected) and `reasoning = off`.
- **Speculative decoding** — `spec-type = draft-mtp`, `spec-default = on`, `spec-draft-sampling = probabilistic`, `spec-draft-n-max = 3` using the model's MTP draft head.
- **Sampling** — `temp 0.7`, `top-p 0.8`, `top-k 20`, `min-p 0.0`, `presence-penalty 0.0`.
- **Context** — `ctx-size 172000` with `parallel 2` (two concurrent slots), `cache-idle-slots off` (don't clear KV for idle slots), `kvu on` (unified KV cache), `cache-type-k`/`cache-type-v = q8_0` (quantized KV cache), and `cache-ram 12868` for host-side KV offload.

## Chat LLM — Gemma4 (optional)

`unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL`, aliased `Gemma4` (`load-on-startup = false`). A 26B-A4B MoE, QAT-trained and served at a UD-Q4_K_XL quant.

- **Chat template & reasoning** — uses `/config/templates/gemma4.jinja` (with system date injected) and `reasoning = off`.
- **Speculative decoding** — `spec-type = draft-mtp`, `spec-draft-sampling = probabilistic`, `spec-draft-n-max = 4` using the model's MTP draft head.
- **Sampling** — `temp 1.0`, `top-p 0.95`, `top-k 64`, Gemma's recommended settings.
- **Vision** — `image-min-tokens`/`image-max-tokens` (`560`/`1020`) bound how many tokens an image consumes (used for Frigate camera frames).
- **Context** — `ctx-size 108000` with `parallel 4`, `cache-idle-slots off`, `kvu on`, and `cache-ram 8192`.

## Chat LLM — Nemotron-Bolt (optional)

`unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:Q6_K_XL`, aliased `Nemotron-Bolt` (`load-on-startup = false`).

- **Chat template & reasoning** — uses `/config/templates/nemotron.jinja` (with system date injected), `chat-template-kwargs = {"conversational_mode": true}`, and `reasoning = off`.
- **Speculative decoding** — DFlash2 (`spec-type = draft-dflash`, `spec-draft-n-max = 7`, `spec-draft-sampling = probabilistic`) paired with `hfd = unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:Q8_0`.
- **Sampling** — `temp 1.0`, `top-p 0.95`, `top-k 64`.
- **Context** — `ctx-size 32000` with `parallel 2`, `cache-idle-slots off`, `kvu on`, and `cache-ram 1024`.

## STT — Cohere-Nano-ASR (default)

`ggml-org/cohere-transcribe-2.0-nano-GGUF:Q8_0`, aliased `Cohere-Nano-ASR` (`load-on-startup = true`). Small enough to run at a high-quality Q8_0 quant alongside the LLM.

- **`ctx-size 1024`, `parallel 1`, `kvu on`, `cache-ram 512`** — transcription is short and single-stream, so it uses a small context and one slot to leave resources for the LLM.

## STT — Qwen3-ASR (optional)

`ggml-org/Qwen3-ASR-1.7B-GGUF:Q8_0`, aliased `Qwen3-ASR` (`load-on-startup = false`). Alternative Q8_0 ASR model configured with `ctx-size 1024`, `parallel 1`, `kvu on`, and `cache-ram 0`.

## Running it

[docker-compose.yml](docker-compose.yml) runs the official `llama.cpp:server-vulkan` image and points it at this config:

- **GPU** — Vulkan build on an AMD Radeon card (`VK_DRIVER_FILES` → `radeon_icd.json`, `/dev/dri` passed through, `GGML_VK_ALLOW_GRAPHICS_QUEUE=1`).
- **Volumes** — the Hugging Face cache is mounted so model downloads persist, and `./config` is mounted to `/config` (where `config.ini` lives).
- **Serving** — `--models-preset /config/config.ini` loads every model defined here; the server listens on port `8080`.

## Editing

- Add a model by appending a new `[<alias>]` section with `hf = <hf-repo>:<quant>`; global `[*]` defaults apply automatically.
- Swap the default LLM by setting `load-on-startup = true` on the model you want resident and `false` on the previous one — size the quant to your GPU's VRAM.
- Resident models set `load-on-startup = true`. Drop it to `false` for a model you call rarely, trading first-request latency for memory.
