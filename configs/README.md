# configs

The voice server's llama.cpp setup: [config.ini](config.ini) defines the models, and [docker-compose.yml](docker-compose.yml) runs the server that hosts them.

`config.ini` is INI-style: a global `[*]` section applies to every model, and each `[<alias>]` section configures one model via its `hf` repo/quant. The active chat LLM (`Nemotron-Bolt`) and the STT model (`Qwen3-ASR`) set `load-on-startup = true` and stay resident, so either can be hit without a load delay. `Gemma4` stays configured with `load-on-startup = false` as an alternative.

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
| `reasoning-budget-message` | *(text)* | Injected to cut off runaway thinking so the assistant answers promptly. |
| `dedup-cache-models` | `on` | Deduplicate cached model state across slots. |

## Chat LLM — Nemotron-Bolt (default)

`unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:Q8_K_XL`, aliased `Nemotron-Bolt` (`load-on-startup = true`).

- **Chat template** — uses `/config/templates/nemotron.jinja` (with system date injected) and `chat-template-kwargs = {"conversational_mode": true}`.
- **Speculative decoding** — DFlash2 (`spec-type = draft-dflash`, `spec-draft-n-max = 7`, `spec-draft-sampling = probabilistic`) paired with `hfd = unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:Q8_0`.
- **Sampling** — `temp 1.0`, `top-p 0.95`, `top-k 64`.
- **Context** — `ctx-size 64000` with `parallel 2` (two concurrent slots), `cache-idle-slots off` (don't clear KV for idle slots), `kvu on` (unified KV cache), and `cache-ram 18480` for host-side KV offload.

## Chat LLM — Gemma4 (optional)

`unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL`, aliased `Gemma4` (`load-on-startup = false`). A 26B-A4B MoE, QAT-trained and served at a UD-Q4_K_XL quant.

- **Chat template & reasoning** — uses `/config/templates/gemma4.jinja` (with system date injected) and `reasoning = off`.
- **Speculative decoding** — `spec-type = draft-mtp`, `spec-draft-sampling = probabilistic`, `spec-draft-n-max = 4` using the model's MTP draft head.
- **Sampling** — `temp 1.0`, `top-p 0.95`, `top-k 64`, Gemma's recommended settings.
- **Vision** — `image-min-tokens`/`image-max-tokens` (`560`/`1020`) bound how many tokens an image consumes (used for Frigate camera frames).
- **Context** — `ctx-size 108000` with `parallel 4`, `cache-idle-slots off`, `kvu on`, and `cache-ram 8192`.

## STT — Qwen3-ASR

`ggml-org/Qwen3-ASR-1.7B-GGUF:Q8_0`, aliased `Qwen3-ASR` (`load-on-startup = true`). Small enough to run at a high-quality Q8_0 quant alongside the LLM.

- **`ctx-size 1024`, `parallel 1`, `kvu on`, `cache-ram 0`** — transcription is short and single-stream, so it's given a small context, one slot, and no KV offload to leave resources for the LLM.
- **`no-webui = true`** — disables the web UI for this model.

## Running it

[docker-compose.yml](docker-compose.yml) runs the official `llama.cpp:server-vulkan` image and points it at this config:

- **GPU** — Vulkan build on an AMD Radeon card (`VK_DRIVER_FILES` → `radeon_icd.json`, `/dev/dri` passed through, `GGML_VK_ALLOW_GRAPHICS_QUEUE=1`).
- **Volumes** — the Hugging Face cache is mounted so model downloads persist, and `./config` is mounted to `/config` (where `config.ini` lives).
- **Serving** — `--models-preset /config/config.ini` loads every model defined here; the server listens on port `8080`.

## Editing

- Add a model by appending a new `[<alias>]` section with `hf = <hf-repo>:<quant>`; global `[*]` defaults apply automatically.
- Swap the default LLM by setting `load-on-startup = true` on the model you want resident and `false` on the previous one — size the quant to your GPU's VRAM.
- Resident models set `load-on-startup = true`. Drop it to `false` for a model you call rarely, trading first-request latency for memory.
