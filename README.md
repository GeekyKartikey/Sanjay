# Sanjay

A personal AI voice assistant — named after the narrator of the Mahabharata, who was granted sight across the battlefield so he could tell the blind king Dhritarashtra what was happening. Sanjay is meant to work the same way: a perceptive narrator and advisor across your screen, inbox, calendar, and notes — not just a command box that waits to be barked at.

The goal: capture thoughts and to-dos by voice the moment they happen, know what's on your plate, help with email, answer questions with live web info, and generally shrink the gap between "I thought of something" and "it's handled."

## Where this is right now

This repo is currently the **unmodified foundation**, brought in from the open-source project [isair/jarvis](https://github.com/isair/jarvis) — nothing has been renamed or reshaped yet. Milestone one is simply: get this foundation running and talking to you on your own machine, so there's something real to build on top of.

Once that's working and you've used it a bit, the plan is to layer in, one step at a time:
- Notion, Gmail, and Calendar access (the foundation already supports MCP tools for these, so this is mostly wiring, not building from scratch)
- Sarvam's Indian voice models in place of the default TTS voice
- Renaming/reshaping the assistant into Sanjay as we go

## License

Because this is a derivative of isair/jarvis, this repo carries the same **non-commercial license** as the original (see [LICENSE](LICENSE)) rather than a plain MIT license — free to use, modify, and share for personal/educational/research purposes, but it can't be sold or used commercially without contacting the original author. Worth knowing if Sanjay ever grows beyond a personal project.

`UPSTREAM_CLAUDE.md` and `EVALS.md` are the original project's own internal dev docs (architecture specs, eval methodology) — kept as reference since they're genuinely useful for whoever (human or AI) works on this code next.

## Running it on your Mac

This needs a microphone, speakers, and ideally a decent amount of RAM for the local AI model — none of which exist in a cloud dev environment, so this has to run on your own machine.

1. **Clone this repo** to your Mac (not the cloud workspace):
   ```bash
   git clone <this-repo-url>
   cd Sanjay
   ```

2. **Install [Ollama](https://ollama.com/download)** — this is what runs the AI model locally on your Mac, so nothing you say leaves your machine.

3. **Pull the models it needs:**
   ```bash
   ollama pull gemma4:e2b
   ollama pull nomic-embed-text
   ```

4. **Run it:**
   ```bash
   bash scripts/run_macos.sh
   ```
   First run will take a few minutes — it creates a Python environment and installs everything. macOS will ask for microphone permission the first time; allow it.

5. **Talk to it.** Say "Jarvis" (that's still the default wake word — renaming it to "Sanjay" is one of the next steps) anywhere in your sentence, e.g. "Jarvis, what time is it?"

If anything fails partway through setup, stop there and we'll debug it together rather than pushing through — better to fix the foundation now than build on a shaky install.

## What's next

Once you've confirmed it's working end to end on your machine, we'll take the next step together — likely either wiring up your first real integration (Notion, Gmail, or Calendar) or swapping in the Sarvam voice, whichever you'd rather see working first.
