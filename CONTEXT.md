# Sanjay — Project Context

This file exists so a fresh session (e.g. Claude Code running locally in VS Code) can pick up this project without Kartikey having to re-explain everything. Written 2026-07-15, at the end of the session that set up the foundation.

## The vision

Sanjay is a personal AI voice assistant Kartikey talks to daily to help run his life — named after the Mahabharata's narrator, who had divine sight across the battlefield and told the blind king Dhritarashtra what was happening. The goal is the same shape: a perceptive narrator/advisor across his screen, inbox, calendar, and notes — not a command box that waits to be barked at.

What it should do:
- Capture thoughts/to-dos by voice the moment they happen
- Tell him what's on his plate — due items, upcoming things
- Help with email — drafting replies, staying on top of the inbox
- Answer questions using live web info
- Generally shrink the gap between "I had a thought" and "it's handled"

Tools it should plug into: **Notion** (notes/tasks), **Gmail + Calendar**, the browser. Voice should use **Sarvam's** Indian voice models, not a generic TTS voice.

Kartikey is not a strong programmer — he's building this with AI help and wants small, checkable steps rather than big leaps, plain-terms trade-off explanations when there's a real decision, and to actually use each milestone before more gets piled on.

## The foundation

Rather than build from scratch, this project is built on top of **[isair/jarvis](https://github.com/isair/jarvis)**, an open-source local-first voice assistant. It was chosen over two other candidates (`ethanplusai/jarvis`, `amanimran786/jarvis-ai`) because:
- It already supports **MCP tools for Notion and Google Workspace (Gmail/Calendar)** — the integrations Kartikey wants aren't custom-built, they're mostly config
- **TTS is already abstracted/swappable** (Piper/Chatterbox today) — matters because swapping in Sarvam later should be a component swap, not a rewrite
- Cross-platform (the other two are macOS-only)
- Actively maintained (1.4k stars, release two months old at the time of research) vs. thin/unproven alternatives

**License consequence:** isair/jarvis is source-available and non-commercial ("free for personal/educational/research use; derivative works carry the same terms"). Because this repo is a derivative, the root `LICENSE` file was replaced with those terms (previously plain MIT) — free for what Kartikey's doing, but he can't sell or commercialize this without contacting the original author.

**What's in this repo right now:** the vendored isair/jarvis source (`src/`, `tests/`, `evals/`, `scripts/`, etc.), unmodified except for what running it needs. Nothing has been renamed or reshaped toward "Sanjay" yet — that comes after milestone 1. `UPSTREAM_CLAUDE.md` and `EVALS.md` are the original project's own dev docs (architecture specs, eval methodology) — kept because they're genuinely useful reference for whoever works on this code next.

GitHub remote: `https://github.com/GeekyKartikey/Sanjay`.

## Decisions made so far

- **Run target:** Kartikey's own Mac (Apple Silicon). The cloud dev environment this was set up in has no microphone, speakers, or GPU — it can hold code but can never run/test this end to end. All real running and testing has to happen locally.
- **LLM strategy:** staying **local-only via Ollama for now** (default model `gemma4:e2b`). We discussed swapping in a bigger local model or routing to a cloud API (OpenAI) for better tool-calling, but explicitly **deferred both** until milestone 1 proves whether local tool-calling is actually a problem in practice — no sense optimizing before we've heard it talk.
- **Cloud option is ready if needed later:** Kartikey already has an OpenAI API account with credits available and access to the GPT-5.6 line (Sol = frontier/priciest, Terra = balanced cost/intelligence, Luna = cost-optimized) plus Audio models. If hybrid routing becomes worth it later, **Terra** looks like the natural fit for the harder reasoning/tool-selection calls. Note: GPT-5.6 postdates Claude's training data, so its actual tool-calling quality/pricing wasn't independently verified — worth a fresh look before committing.
- **Hybrid local+cloud is real engineering work, not a toggle.** Investigated the codebase: the chat model name is threaded as a plain string through ~20 call sites (main reply/tool-calling loop, planner, intent judge, echo detection, diary/memory summarization, nutrition parsing, tool search, weather...). Doing hybrid properly means: a real cloud API client (auth, different request/response format — current code talks to Ollama's native API only), a per-call-site decision of local vs. cloud, secure API key handling (not committed to the repo), a deliberate privacy/redaction checkpoint before anything leaves the machine (this foundation's whole design ethos is "redact before it touches disk"), graceful fallback to local on network/API failure, and test coverage that doesn't require a live paid key. This is scoped but **not started**.

## Where things stand

**Milestone 1 (current, not yet confirmed working):** get the vanilla foundation running end-to-end on Kartikey's Mac — talking to it by voice, nothing customized yet. Setup steps are in `README.md`:
1. Clone this repo to the Mac
2. Install Ollama
3. `ollama pull gemma4:e2b` and `ollama pull nomic-embed-text`
4. `bash scripts/run_macos.sh`
5. Grant mic permission, say "Jarvis" (still the default wake word) and talk to it

This has **not been run or verified yet** — the instructions were built by reading the upstream project's docs and code, not by testing (couldn't, no mic/GPU here). First real run may surface setup issues that need debugging.

## Not started yet (the backlog, roughly in likely order)

1. Confirm milestone 1 actually works on the Mac
2. Rename/reshape from "Jarvis" branding toward "Sanjay" (wake word, naming)
3. Wire up first real integration — Notion, Gmail, or Calendar (Kartikey's choice which comes first)
4. Swap default TTS for Sarvam's voice models
5. Revisit local-vs-hybrid LLM routing, but only if milestone 1 shows the local model's tool-calling is actually flaky in practice

## How to work with Kartikey

- Explain trade-offs in plain terms when there's a real decision; give a recommendation, not a menu, and let him choose
- Small, checkable steps — not big leaps
- Get one thing working end to end before adding more
- He can't run/verify code changes remotely — testing happens on his Mac, so be upfront about what's been verified vs. what's inferred from docs/code reading
