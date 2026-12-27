# prompts

> **🤖 [Open the interactive Prompt Builder →](https://nickm-27.github.io/VoiceAssistant/)**
> Pick your model and toggle the capability blocks you use (Memory, Sports, Weather, Places, Food and Drink Recipes, Media Playback) to generate a ready-to-paste system prompt. Source: [docs/index.html](../docs/index.html).

The prompts that shape voice-assistant behavior. Each one feeds a different stage of the pipeline.

| File | Stage | Consumer |
| --- | --- | --- |
| [stt-prompt.md](stt-prompt.md) | Speech-to-text | Initial/bias prompt handed to the STT model |
| [llm-context-prompt.jinja](llm-context-prompt.jinja) | LLM context assembly | Home Assistant's conversation agent (rendered per request) |
| [current-state-context.jinja](current-state-context.jinja) | Per-turn state | LLM Conversation's context injection, sent as an `assistant` message before each user message |
| [primary-prompt/](primary-prompt/) | LLM system prompt | The chat model's `system` role, one file per model |

The LLM receives the primary prompt as its system message, and the rendered context prompt as part of the user-visible context Home Assistant injects. Before each user message it also receives the current state block, which tells it the area the request came from. STT operates independently.

## stt-prompt.md

Initial/bias prompt handed to the STT model. Its job is narrow: make the transcriber produce a literal English transcription and nothing else — no translation, no paraphrasing, no invented text for silence. The prompt explicitly names the expected utterance types (smart-home commands, weather, general knowledge) so the acoustic model biases toward those vocabularies without ruling out arbitrary input.

Edit this when:

- Adding a new category of utterance the STT consistently mis-hears.
- Switching languages or adding multilingual support.

Do not edit this to change assistant behavior — that belongs in the primary prompt.

## llm-context-prompt.jinja

A Jinja template rendered per LLM turn. It overrides the default Assist context-injection path via the [LLM Intents](https://github.com/skye-harris/llm_intents) integration, which is what makes a custom template possible in the first place and also what's used to hide unused built-in tools from the model.

The goal is tighter, more deliberate context than Assist gives you by default:

- Render the exposed entities as **static context** (names, areas, types — fine to answer from directly) and lean lightly on `GetLiveContext` rather than pushing the model to call it for every question. Stock Assist over-emphasizes live-state calls; this template trusts the rendered list for "do I have X" questions and only asks for live state when the answer actually depends on it.
- Map `HassTurnOn`/`HassTurnOff` onto lock/unlock so lock control flows through the same tool surface.
- Name the home's floors and tell the model to pass a floor the user names as `floor`, so "turn off the lights upstairs" targets the whole floor.
- If nothing is exposed, tell the model to instruct the user to expose entities rather than inventing devices.

Edit this when:

- Changing how devices are described to the model (e.g., exposing extra attributes).
- Changing the home's floors.
- Adding new capability flags that should gate behavior.

Tool exposure (which built-in intents the model sees) is configured separately in LLM Intents, not in this template. The current area is not rendered here; it comes from [current-state-context.jinja](#current-state-contextjinja).

## current-state-context.jinja

The per-turn state block. [LLM Conversation](https://github.com/skye-harris/hass_local_openai_llm) renders it before every user message and sends it as an `assistant` message. To set it up, open the conversation agent's options, expand **Context Injection**, set **Context injection role** to `Assistant`, and paste this file into **Context injection template**.

It renders the area of the satellite that heard the request, or `unknown` when there isn't one (for example, a typed chat). The primary prompt refers to this block as "the current state". Generic commands with no named device or area, such as "turn on the light", target the current area, and video playback checks that area for a TV.

### Why it's separate from the system prompt

By default, Home Assistant bakes the speaker's area into the system prompt. Because the area changes depending on which satellite you talk to, switching rooms changes the prompt prefix and invalidates the KV/prompt cache — forcing the model to reprocess the entire system prompt on every room switch.

Injecting the area right before the user's turn instead keeps the system prompt identical across every satellite. The prompt cache stays warm as you move from room to room, while the model still knows your current area immediately without spending a tool call to look it up.

Edit this when:

- Adding other per-request state the model needs. The template can use `area`, `floor`, and `device` (the satellite that heard the request).
- Renaming the block. The primary prompts refer to "the current area from the current state", so keep that wording in sync.

## primary-prompt/

The system prompt. This is what most shapes perceived quality, and the one most worth iterating on. Read it directly for the specifics — it's short and already grouped by topic.

There is one file per model, named after the model:

| File | Model |
| --- | --- |
| [qwen4-35b-a3b.md](primary-prompt/qwen4-35b-a3b.md) | Qwen4 35B-A3B (default) |
| [nemotron-3.5-bolt-e4b.md](primary-prompt/nemotron-3.5-bolt-e4b.md) | Nemotron 3.5 Bolt E4B |
| [gemma4-26b-a4b.md](primary-prompt/gemma4-26b-a4b.md) | Gemma4 26B-A4B |

Every file follows the same rules and section layout. What differs is the wording: models read the same instruction differently, so each file is tuned against the model it's named for. Use the file that matches the model you run, and if you're adding a model, start from the closest existing file and adjust.

### Why the prompt is this prescriptive

Out of the box a general-purpose chat model doesn't know what "good" looks like for voice. The prompt is where you encode your preferences across three axes:

- **Brevity.** Models default to conversational padding — "Sure, I can help with that. Here's what I found…" — and to exhaustive answers when a short one was wanted. For voice, every extra word is latency the user hears. The prompt sets explicit ceilings (device confirmations capped at one short sentence, multi-day forecasts capped at two or three sentences, general answers kept to what was asked without tangents) because without them the model fills the space.
- **Response shape.** Separate from length, this is *how* an answer is structured. Without guidance, the model will narrate a device action before performing it ("Okay, turning the kitchen light on now…") or answer "is the pharmacy open?" by reading off hours and letting the user do the math. The prompt pins down the shapes that matter: execute device commands first and, once the action succeeds, report the resulting state in one short sentence (so "turn on the kitchen light" is answered with "The kitchen light is on.", not "Okay, turning on the kitchen light now."), sequence weather as current temperature → conditions and precipitation arc → highs and lows, answer open/closed questions with the explicit "open right now and closes at …" / "currently closed and opens at …" templates. Consistent shape is what makes the assistant feel like a product instead of a chatbot.
- **Tool-calling effectiveness.** Models over- and under-call tools in equally annoying ways. They answer home-specific questions from guesses instead of querying memory, pass extra arguments (such as `device_class`) that misroute Home Assistant service calls, or stop after one tool call when the question needs two. Per-tool rules — when to call, what to pass, how to incorporate the result — are what turn a capable model into a reliable one.

Tune these to your own preferences. Want chattier replies? Loosen brevity. Prefer to hear the action announced before it happens? Change the response-shape rules. The point isn't the specific choices in this prompt, it's that the choices are written down — swap the model and the behavior stays close to what you wanted, after retuning the wording for the new model.

When editing, preserve the imperative voice and short, rule-shaped lines. Models follow "Do X. Never Y." far better than paragraphs of guidance.

### Editing checklist

Before shipping a prompt change:

1. Re-test the five canonical flows on the model the file is named for: a device command, an ambiguous device command, a weather question, a places query with multiple results, and a general-knowledge question.
2. Confirm responses follow their templates: device actions report the final state in one short sentence after the action succeeds, without narrating the request first; weather sequences correctly; and open/closed answers use the exact "open right now" / "currently closed" phrasing.
3. If you added a new tool section, give it the same shape as the existing ones (when to call, what args to pass, how to format the response).
4. Mirror the change in the Prompt Builder ([docs/index.html](../docs/index.html)). The shared blocks hold the default model's wording; another model whose wording differs for a block carries its own copy in `overrides`, and one whose wording differs for a search redirect (such as the Sports clause in Tool Usage) carries it in `searchRedirects`. With every capability toggled on, the builder's output for a model should match its file exactly.
