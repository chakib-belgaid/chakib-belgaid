<p align="center">
  <a href="https://chakibbelgaid.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme-hero-banner-dark.webp">
      <source media="(prefers-color-scheme: light)" srcset="assets/readme-hero-banner-light.webp">
      <img src="assets/readme-hero-banner-light.webp" width="100%" alt="Chakib Belgaid, PhD — Watercolor notebook header featuring a winding valley river and origami fox in a paper canoe: Applied AI & Product Engineer, Energy-Aware Infrastructure. I build AI that fits its constraints, then I measure it.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://chakibbelgaid.com"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://chakibbelgaid.com/writing/"><strong>Writing</strong></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/chakib-belgaid"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/chakibmed"><strong>Hugging Face</strong></a> &nbsp;·&nbsp;
  <a href="mailto:chakib.belgaid@gmail.com"><strong>Email</strong></a>
</p>

---

Applied AI & product engineer (Ph.D. in Software Engineering). Lead AI Engineer at [MCQ Scan](https://mcq-scan.com/), building production LLM agent systems, local-first AI products, developer tools, and energy-aware infrastructure.

My work connects product craft with measurable systems: **local AI should remain useful without giving up privacy, developer tooling should preserve evidence, and energy claims should be reproducible before they are optimized.**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/engineering-pillars-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/engineering-pillars-light.webp">
    <img src="assets/engineering-pillars-light.webp" width="100%" alt="Three Pillars of Craft (watercolor-and-ink field guide): 01 Local-First AI (Whisperbook, BP Log, Pocket TTS), 02 Measurable Energy (Wattch, Rattle zlib, pyJoules), 03 Governed Agents & Game AI (Leastward, Areobot, innobot)">
  </picture>
</p>

---

## Featured work

### [Wattch](https://github.com/chakib-belgaid/wattch)

**Trace-first energy measurement for software and AI workloads (`v0.6.2`)**

Wattch separates privileged hardware acquisition from unprivileged analysis. A small privileged daemon (`wattch-powerd`) reads raw, timestamped energy and OS counters — `linux-rapl`, `linux-perf-rapl`, `nvidia-nvml`, `apple-powermetrics`, Linux C-states/cgroup telemetry, and a deterministic `synthetic` backend — tracks RAPL counter wraps, and streams frames over a local Unix socket (`Protocol v0.4.0`). Unprivileged tools (`wattch` CLI, `pywattch` with a pyJoules-compatible API, pyinstrument-based profiler, Energy Tests / VS Code extension, `wattch-mcp`, `wattch-convert`, and JavaScript, Go, and Java clients) preserve source descriptors and samples as replayable traces.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wattch-architecture-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/wattch-architecture-light.webp">
    <img src="assets/wattch-architecture-light.webp" width="100%" alt="Wattch privilege-split architecture: privileged wattch-powerd reading Linux RAPL, NVIDIA NVML, Apple powermetrics, and Linux OS/C-States across a Unix socket (Protocol v0.4.0) to unprivileged CLI, pywattch, Energy Profiler, Energy Tests / VS Code, wattch-mcp, and JS/Go/Java clients">
  </picture>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="assets/projects/wattch-core/deterministic-trace.png"><img src="assets/projects/wattch-core/deterministic-trace.png" width="100%" alt="Wattch deterministic test-daemon protocol trace"></a><br>
      <strong>Deterministic protocol trace</strong><br><sub>Frame and sample generation through the checked-in scenario.</sub>
    </td>
    <td align="center" width="50%">
      <a href="assets/projects/wattch-core/energy-tests.png"><img src="assets/projects/wattch-core/energy-tests.png" width="100%" alt="Wattch Energy Tests result surface with deterministic demo values"></a><br>
      <strong>Energy Tests</strong><br><sub>Unit-test-style time, energy-domain, and budget results in VS Code.</sub>
    </td>
  </tr>
</table>

> **Evidence & scope:** I designed the architecture and validation approach; the Rust implementation was developed with AI coding assistance. The captures above use deterministic/synthetic values to verify the daemon, client, and reporting path — they are not physical-hardware measurements or per-process energy claims. The profiler's time-share attribution is labeled as an estimate, hardware counters cover device activity across an interval rather than isolating one function automatically, and no reproducible overhead benchmark against a native RAPL reader is linked yet.

[Documentation](https://chakibbelgaid.com/wattch/) · [Case study](https://chakibbelgaid.com/work/wattch/) · [Research impact](https://chakibbelgaid.com/wattch/research-impact) · [Latest release](https://github.com/chakib-belgaid/wattch/releases/latest)

`Rust` · `Linux RAPL` · `Unix sockets` · `Python` · `pywattch` · `VS Code` · `MCP` · `Replayable traces`

---

### [Whisperbook](https://github.com/whisperbook-app/whisper-book) & [Whispbook Studio](https://github.com/whisperbook-app/whispbook)

**Offline-first Android audiobook reader + self-hosted audiobook studio**

**[Whisperbook](https://github.com/whisperbook-app/whisper-book)** turns local EPUB and PDF books into synchronized, multi-voice audiobooks directly on Android (`API 26+`, `arm64`, no account, no cloud upload; the original prototype deliberately had no `INTERNET` permission). A Kotlin/Compose app backed by four Rust processors over JNI & JSON contracts handles import, chapter detection, speaker attribution, SHA-256 voice packs (Supertonic 3 EN, Piper FR), Media3 playback, read-along state, voice casting, and MP3 export — with an optional self-hosted Companion.

- **Speaker attribution:** A fine-tuned [Ettin 150M ranker](https://huggingface.co/chakibmed/literary-speaker-attribution-ettin-150m) scores unresolved English dialogue and abstains when uncertain — **98.6% precision** on *Pride and Prejudice* (31.7% recall vs 14.6% rules); held-out Dickens reaches **90.9% strict** (98.5% under a post-inspection surname judge).
- **Modular app ([whisperbook-android](https://github.com/whisperbook-app/whisperbook-android)):** Since `2.2` (Dec 2026), voices and models install as separate model packs from a catalog, and voice routing follows each pack's capabilities. Model downloads, HTTPS imports and the optional paired Companion are the only network paths; playback of installed books stays offline.
- **On-device performance:** **5.8–6.3× faster** on Hexagon NPU vs CPU (`80 s` vs `498 s` on Nothing Phone (3)); **424 → 3 s** correction time on a 39,561-block book after indexing Conductor.

<table>
  <tr>
    <td align="center" width="33%">
      <a href="assets/projects/whisperbook/now-playing.webp"><img src="assets/projects/whisperbook/now-playing.webp" width="100%" alt="Whisperbook now-playing screen with offline status, chapter, speaker, playback, seek, timer and cast controls"></a><br>
      <strong>Now playing</strong><br><sub>Progressive local narration with the active speaker in view.</sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/projects/whisperbook/read-along.webp"><img src="assets/projects/whisperbook/read-along.webp" width="100%" alt="Whisperbook synchronized read-along with speaker-labelled passages and playback controls"></a><br>
      <strong>Read along</strong><br><sub>Synchronized passages with manual speaker correction.</sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/projects/whisperbook/voice-cast.webp"><img src="assets/projects/whisperbook/voice-cast.webp" width="100%" alt="Whisperbook voice-cast screen with book language and local character voices"></a><br>
      <strong>Voice cast</strong><br><sub>Previewable voices and language settings per book.</sub>
    </td>
  </tr>
</table>

**[Whispbook Studio](https://github.com/whisperbook-app/whispbook)** is the separate self-hosted React/FastAPI web studio for editing documents, casting voices, previewing local TTS (Kokoro, Chatterbox, Chatterbox Turbo), and exporting chapter audio, subtitles, M4B audiobooks, and a reproducible Python script. The web studio does not wire a model-based speaker-annotation provider; the [Qwen3-4B LoRA speaker-attribution experiment](https://huggingface.co/chakibmed/whispbook-qwen3-4b-speaker-lora-speaker_lora_v1_easy_evidence_only_cleaned) is separate from the shipped studio workflow.

> **Evidence & scope:** The mobile captures above are API 36 captures of the production Compose UI using deterministic QA data. Source is MIT-licensed under [whisperbook-app](https://github.com/whisperbook-app); Ettin 150M weights and 2,628 PDNC scenes are published on Hugging Face.

[Case study](https://chakibbelgaid.com/work/whispbook/) · [Latest Android release](https://github.com/whisperbook-app/whisper-book/releases/latest) · [Ettin 150M model](https://huggingface.co/chakibmed/literary-speaker-attribution-ettin-150m)

`Kotlin` · `Jetpack Compose` · `Rust (JNI)` · `Media3` · `ONNX Runtime` · `Supertonic 3` · `FastAPI` · `React` · `TypeScript`

---

### Game AI: [Areobot](https://github.com/chakib-belgaid/terraforming-mars) & [innobot](https://github.com/innovation-gift/innobot)

**Reinforcement-learning opponents for two board games, served as small ONNX models inside the game server**

- **[Areobot](https://areobot.onrender.com/)** *(Terraforming Mars fork · [play it live](https://areobot.onrender.com/))* — Three selectable difficulties: a rule-based **Easy** bot, **Medium** (`v3-ppo-pilot-i6`, per-card cross-attention, `5.9 MiB` ONNX) and **Hard** (`v4-ppo-i8`, adds per-tile board attention, award-race and endgame features, `6.0 MiB` ONNX). On **1,536** untouched seeded games across all 12 boards, 2–5 players, with and without draft, v4 beat v3 in all 8 cells by **+6.5 ± 1.0 pp** above seat parity (`z = +6.48`). A decision averages **3.38 ms** in Node.js `onnxruntime-web` (WASM) on an M5. Weights: [chakibmed/areobot](https://huggingface.co/chakibmed/areobot); self-play data: [areobot-selfplay-games](https://huggingface.co/datasets/chakibmed/areobot-selfplay-games); Docker images with a zero-recording default and an opt-in training variant.
- **[innobot](https://github.com/innovation-gift/innobot)** *(Innovation Ultimate · all six sets, 705 cards)* — A single TypeScript encoder and a PyTorch PPO league exported to ONNX (the promoted v2 model averages `0.54 ms`/decision on one CPU thread). Human playtesting showed the first bot wasting about a quarter of its card activations; a leak-safe probe (tests a move without seeing hidden information) plus a small shaping penalty cut wasted activations from **25.6% to 5.4%** on the same 40 starting deals. On an untouched 864-game bank, `v3-base` beat `v1-base` by **+7.5 ± 1.6 pp** above seat parity (2-player win rate **62.5%**).

> **Evidence & scope:** All strength figures are bot-vs-bot on held-out seeds. Strength against skilled human players is **not yet measured** for either bot. Fan expansions are out of Areobot's training distribution; bots play them legally.

`PyTorch` · `PPO` · `ONNX Runtime (WASM)` · `TypeScript` · `Bun` · `Docker` · `Hugging Face`

---

### [BP Log — bp-tracker](https://github.com/chakib-belgaid/bp-tracker)

**Offline seven-segment monitor reader in 54 KB of plain JavaScript**

A phone web app that reads a blood-pressure monitor's display from a photo, lets the user review and correct values before saving, and keeps all history in browser storage with CSV/JSON export — no cloud OCR, no account, and no ML runtime libraries. Image-processing rules handle display geometry; a **10,123-parameter CNN** trained solely on synthetic digits runs directly in JavaScript (`54 KB` weights file).

- **Published evaluation:** **40% → 91%** complete readings on 55 real photos from one monitor; **99.5% digit accuracy** on 187 held-out digits; **268 ms** median phone latency across three runs on an Android 10 device.
- **Caveat:** The 55-photo reading set guided pipeline development, so it is not an independent holdout; users review and confirm every reading before saving.

`JavaScript` · `Python / PyTorch` · `Synthetic training data` · `Offline inference` · `Evaluation`

---

## Recent projects & experiments

*Updated December 2026. Project implementation languages are distinct from my level of expertise in each language.*

### Professional work at [MCQ Scan](https://chakibbelgaid.com/work/mcq-scan/)

- **[Leastward](https://leastward.dev/)** *(started as AgentDiet · funded proposal → [public project](https://github.com/Mcqscan/leastward))* — Conceived the agent-governance architecture: signed Biscuit tokens, attenuated delegations, and local Datalog checks before an MCP server runs a tool. Built the original Python/FastAPI demonstrator and wrote the technical proposal, market analysis, budget, and project plan; awarded a **2026 Hyper Open X grant funded by France 2030**. *The original demonstrator simulated authorization decisions; the public project now has a Rust core and a Python package.*
- **[Store Chat](https://chakibbelgaid.com/work/mcq-scan/#store-chat)** *(structured-output evaluation)* — Clothing-shopping assistant using Llama 3.1 8B LoRA, local vLLM inference, LM Format Enforcer, and Pydantic business validation. Internal evaluation separates **97% structurally valid, enum-compliant requests** from **95% semantic accuracy per attribute**. *Internal evaluation, not a public benchmark; my contribution was tool evaluation and integration, not a custom sampler.*

### Recent open-source builds

| Project | Focus | Highlights |
|---|---|---|
| **[Living Notebook Portfolio](https://github.com/chakib-belgaid/living-notebook-portfolio)** | `Astro` · `TypeScript` · `Three.js` | A watercolor-and-ink river valley with seven towns powering [chakibbelgaid.com](https://chakibbelgaid.com), with an estimated per-visit carbon cost cloud and writing. |
| **[Borrowed Wings](https://github.com/chakib-belgaid/borrowed-wings) & [Borrowed Shapes](https://github.com/chakib-belgaid/borrowed-shapes-game)** | `WebGL 2` · `TypeScript` · `Browser games` | Interactive constraint-driven worlds: a reversible 3D origami pop-up book guiding a folded fox home ([play](https://chakibbelgaid.com/borrowed-wings/)), and an ink-drawn coastal adventure for a shadow and a spark ([play](https://chakibbelgaid.com/borrowed-shapes-game/)). |
| **[Wayrune](https://github.com/chakib-belgaid/wayrune)** | `JavaScript` · `Canvas` · `Zero-dependency` | Single-map (`960 × 700` tiles, no loading screens) open-world browser game where a runemaster drives a van and commands elementals — no build step, no dependencies. |
| **[Innovation Engine](https://github.com/innovation-gift/innovation) & [Web Client](https://github.com/innovation-gift/innovation-client)** | `TypeScript` · `Bun` · `React` · `SQLite` | Game-agnostic deterministic card-game kernel (256-bit ChaCha20 CSPRNG, text-free plugin contract, Hono HTTP/SSE/SQLite) with per-seat hidden-information views, a public spectator view and move-by-move replays + animated 2–4 player client covering all five expansions, Web Push turn alerts, a dogma stepper and synthesized Web Audio. Bot opponent: [innobot](#game-ai-areobot--innobot). |
| **[Terraforming Mars · areobot](https://github.com/chakib-belgaid/terraforming-mars)** | `ONNX` · `RL / PPO` · `Node.js` · `Docker` | Self-contained local RL opponent (`~6 MiB` cross-attention PPO ONNX models) running directly inside the Node.js server with zero Python, GPU, or external APIs. Easy / Medium / Hard seats, [live demo](https://areobot.onrender.com/), [weights](https://huggingface.co/chakibmed/areobot). Details: [Game AI](#game-ai-areobot--innobot). |
| **[mcpfs · per-server tool filters](https://github.com/openai/mcpfs/pull/39)** | `Open-source contribution` · `MCP` | Proposed per-server allow and deny lists for OpenAI's mcpfs, so filtered tools stay out of an agent's directory and search results. *Pull request open, not merged.* |
| **[Earcons](https://github.com/chakib-belgaid/earcons)** | `Android` · `Kotlin` | Rootless notification listener that plays per-category audio earcons while respecting Do Not Disturb, silent/vibrate, active calls, and connected watches or cars. |

### Writing, benchmarks & hardware experiments

- **[Rattle verified `zlib`: energy & tokens measured](https://github.com/chakib-belgaid/rattle-zlib-energy)** *(public benchmark & articles · [Where the joules go](https://chakibbelgaid.com/writing/rattle-zlib-energy/) · [Where the tokens go](https://chakibbelgaid.com/writing/rattle-zlib-tokens/))* — Bare-metal Linux Intel RAPL benchmarks of Anthropic's Rattle verified `zlib` against PGO Rust (`zlib-rs`, `miniz_oxide`) and CPython/`zlib 1.3`. On six non-Silesia files (`30.6 MB`/pass, 2 runs × 12 paired blocks), `rattle-faster` uses **44.5%–48.1% less** CPU package energy above idle than PGO `zlib-rs` (with 3.3%–18.1% smaller archives) and **72.0%–75.4% less** than Python/`zlib 1.3`; at L6, disabling proof checking leaves runtime energy unchanged (`1.007` ratio), while a clean proved Bazel build costs **26,088 J** (`212.3 s`) vs **233 J** (`3.1 s`) unproved (**93.5–138.9×**). In the codebase itself, proofs are **58%** of the non-comment text vs **13.5%** executable code. *Single host (Intel Core i7-11700F, Linux 7.0); decompression proof-toggle result is provisional; clean proved build also re-checks Rattle's logic and standard library.*
- **Z-Image-Turbo · Android** *(personal experiment · mobile diffusion)* — Porting 512×512 image generation to Nothing Phone (3): 100 runtime/precision configurations, INT8/INT4 quantization, QNN `w8a16` on Hexagon NPU, numerical checks, activation-saturation diagnosis, and calibration across diffusion steps. *Single-block timings do not establish an end-to-end generation speedup; no public repository is linked here.*
- **[Pocket TTS Android Benchmark](https://github.com/chakib-belgaid/pocket-tts-android-benchmark)** *(public benchmark · OnePlus 6T)* — Pinned English INT8 Pocket TTS running through `sherpa-onnx` on Android 11 (CPU, 2 threads): recorded real-time factors of **0.94**, **1.01**, and **1.06** for 2, 4, and 8 diffusion steps, with audio samples and machine-readable logs. *One observed run per setting; not averages or a Whisperbook benchmark.*
- **[Speculative decoding · MLX](https://github.com/chakib-belgaid/speculative-decoding-mlx)** *(public experiment · negative result documented)* — Compared Qwen3 4B with a Qwen3 0.6B draft model on 40 labeled speaker-classification samples on Apple Silicon. Both reached **97.5% accuracy**, but speculative decoding was **28.3% slower** in the recorded protocol. *Short outputs and per-call model loading limit the conclusion; not a steady-state serving benchmark.*

---

## Research foundation

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/thesis-brain-map-ai-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/thesis-brain-map-ai.png">
    <img src="assets/thesis-brain-map-ai.png" width="100%" alt="Watercolor-and-ink visual map of Chakib Belgaid's PhD thesis on Sustainability in IT and Green Coding: Measure (Energy Profiling, Benchmarks — pyRAPL, pyJoules, PowerAPI), Test (Reproducibility, Accuracy), and Optimize (Programming Languages & Runtimes — JVM, Python, Web Services)">
  </picture>
</p>

My Ph.D. at the University of Lille / Inria focused on energy-aware software engineering: measurement, benchmarking, testing, optimization, language/runtime behavior, and reproducibility. That work produced open-source energy measurement libraries — **[pyRAPL](https://github.com/powerapi-ng/pyRAPL)**, **[pyJoules](https://github.com/powerapi-ng/pyJoules)**, **[Jouleit](https://github.com/powerapi-ng/jouleit)**, and **[JouleHunter](https://github.com/powerapi-ng/joulehunter)** — later adopted in independent studies across sustainable software engineering, ML, and LLM energy research (documented on the **[Wattch Research Impact](https://chakibbelgaid.com/wattch/research-impact)** page). [Wattch](https://github.com/chakib-belgaid/wattch) carries that foundation into developer infrastructure with an explicit acquisition boundary, typed evidence, deterministic validation, and replayable traces.

- **[chakib_belgaid_thesis](https://github.com/chakib-belgaid/chakib_belgaid_thesis)** — thesis source and materials.
- **[jreferral](https://github.com/chakib-belgaid/jreferral)** — recommends energy-efficient JVM configurations for Java software.
- **[IJoules](https://github.com/chakib-belgaid/IJoules)** — measures energy consumption of Python code on macOS / Intel CPU.
- Diagram sources: [thesisBrainMap.svg](assets/thesisBrainMap.svg) · [thesisBrainMap.drawio](assets/thesisBrainMap.drawio)

---

## Experience & engineering practice

| Period | Role & Organization | Highlights |
|---|---|---|
| **2024–present** | **Lead AI Engineer · MCQ Scan** | Lead a two-person technical team under the CTO across multi-agent workflows, APIs, interfaces, serverless client packaging, and deployment. A dependency graph, smaller-model routing, and caching reduced end-to-end workflow processing time by **60%** in internal measurements. |
| **2022–2024** | **Research Engineer · Inria (with Qarnot Computing)** | Contributed to adapting and deploying PowerAPI / HWPC sensors on Qarnot's infrastructure on an ANR project, reducing binary size by roughly **300×**. |
| **2018–2022** | **Ph.D. Candidate · University of Lille / Inria & Davidson Consulting** | Research and open-source tooling for measuring, benchmarking, and optimizing software energy consumption (`pyRAPL`, `pyJoules`, runtime studies). |
| **2014–2018** | **Co-founder & CTO · Funecs** | Led six employees and two interns at a serious-games advertising startup; delivered two Unity games after winning Ooredoo T-Start (2014). Our 2016 national campaign drew **300,000+ unique subscriber numbers**. |

- **Core stack:** Python is my strongest language. I build APIs, interfaces, and AI workflows with FastAPI, Django, Pydantic, React, and TypeScript, and deliver with Docker, GitHub Actions, and GCP.
- **Inference & ML:** Hands-on work with local vLLM, MLX on Apple Silicon, ONNX Runtime, LoRA fine-tuning, quantization, and calibration — distinguished clearly from specialist operation of production GPU LLM clusters.
- **AI-assisted engineering:** I use AI coding assistants regularly and review and validate their output. Wattch's Rust implementation was developed with AI assistance; my Rust skill is reading and understanding code, not Python-level fluency.

### Other selected work

- **[Fractal Brushes](https://github.com/chakib-belgaid/fractal-brushes)** — generative fractal and symmetry backgrounds ([live demo](https://chakibbelgaid.com/fractal-brushes/)).
- **[Voxel Garden](https://github.com/chakib-belgaid/voxel-garden)** — interactive voxel portfolio with explicit ASCII, live, and game energy modes.
- **[Vintage Letters](https://github.com/chakib-belgaid/vintage-letters)** — interactive vintage postcard and letter studio built with React and Vite.

---

## Engineering taste

- **Measurable before optimized.**
- **Local-first when possible.**
- **Explicit about uncertainty and overhead.**
- **Useful to developers, not only impressive in demos.**
