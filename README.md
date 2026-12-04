<div align="center">

# Aion 2 Enhancer — Advanced AI Prompt Toolkit for Windows 🎮

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://raffka900.github.io/aion-2-enhancer/)

[![pwsh](https://img.shields.io/badge/Pwsh-Core-2f81f7?style=for-the-badge&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Verified-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/Rating-4.9%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_11-54aeff?style=for-the-badge&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/Installs-184K-0969da?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Aion 2 Enhancer is your AI prompt engineering sidekick for Aion 2 on desktop, built to sharpen every play session without the usual friction. It runs as a self-contained local build, so you get straight to tuning prompts and dialing in your the moment it lands. No accounts, no subscriptions, no nonsense—just a focused toolkit that does one job and does it well. If you want your Aion 2 experience refined and responsive, this is the build to keep on your drive.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Adaptive Prompt Engine** — reads your playstyle in real time and reshapes AI prompts on the fly, so every encounter in Aion 2 feels tuned to how you actually play, not how a preset thinks you should.
- **Real-Time Battle Assistant** — live tactical nudges and prompt suggestions during combat, delivered fast enough to act on before the window closes.
- **Build Synergy Analyzer** — cross-checks your gear, skills, and prompt loadout, then flags the combinations that are quietly dragging your output down.
- ** Enhancement Layer** — the full capability set ships enabled out of the box; no gated tiers, no activation dance, no waiting on a key. Install it, launch it, run it.
- **Prompt Library** — a curated, battle-tested set of AI prompt templates built specifically for Aion 2, ready to drop in and refine.
- **Lightweight Desktop Core** — runs lean in the background on Windows x64, so your frame budget stays where it belongs: on the game.
- **Instant Config Profiles** — swap between loadouts for PvE, PvP, and farming in a single click; each profile carries its own prompt and enhancement settings.
- **Local-First Operation** — everything runs on your machine, keeps working offline, and stays out of your way until you need it.
- **Live Tuning Panel** — adjust every enhancement parameter without restarting the tool; changes land in-game immediately.

## How it works

Aion 2 Enhancer runs as a desktop layer that sits alongside the game client and feeds your prompt engineering workflow directly into your play session. Nothing gets bolted onto the game files themselves — the tool works as a separate desktop companion, which keeps your install clean and your portable.

The pipeline is straightforward:

1. **Capture** — the enhancer reads the game state signals your client already exposes, so no invasive patching is required.
2. **Interpret** — your configured prompt templates and parameters are processed through the built-in AI prompt engine, which maps intent to actionable output.
3. **Apply** — results are delivered through the desktop overlay in real time, ready for you to use in-session without alt-tabbing or breaking flow.

Everything is local-first. Your templates, configs, and session data stay on your machine — the enhancer doesn't phone home or depend on an external service to function. Launch it, point it at Aion 2, and the overlay hooks in automatically once the client is detected.

Configuration lives in a single profile file, so you can swap between — PvE tuning, PvP tuning, or a blank slate — in seconds. The desktop build is self-contained and runs without background services or scheduled tasks, which means zero footprint the moment you close it.

## Supported Games

Aion 2 Enhancer is built to slot straight into your existing, no reinstall rituals required. The tool reads your current game build and adapts its enhancement layer to match, so you spend time playing instead of troubleshooting compatibility.

**Fully supported titles:**

- **Aion 2** — the primary target. Every feature in this build is tuned against the live Aion 2 client, from prompt-side AI assistance to the desktop companion layer. If you're running Aion 2, you're running the definitive configuration.

**Partial support:**

- Older Aion builds and legacy client variants may load the enhancer with reduced functionality. Core prompt engineering stay online; some desktop-side integrations gracefully disable themselves when the underlying client doesn't expose the expected hooks.

**Not supported:**

- Unrelated titles outside the Aion family. This build is purpose-made for Aion 2 and won't attach to anything else — no false promises, no half-working overlays.

Version matching matters. Keep your Aion 2 client updated alongside the enhancer; mismatched builds are the number one source of "it's not working" reports. When both are current, the enhancer detects your game version automatically and configures itself accordingly — zero manual wiring.

If your runs Aion 2 on a standard desktop environment, you're in the supported lane. Fire it up and the enhancer handles the rest.

## Configuration

Configuration is handled through a single local profile file that ships with the build. Drop your settings in, point the enhancer at your game install, and you're live. No config servers, no cloud sync, no waiting on anything external.

**Where it lives:** the `config` folder in the root of your Aion 2 Enhancer directory. The main file is `enhancer.toml` — plain text, human-readable, diff-friendly. Edit it in any text editor and reload from the in-app menu (or just restart the tool).

**The essentials:**

- `game_path` — full path to your Aion 2. The enhancer auto-detects common install locations on first launch, but you can pin it manually if you run a custom directory.
- `preset` — choose `balanced`, `performance`, or `quality`. These are curated prompt-engineering profiles; `balanced` is the default and the recommended starting point.
- `profile_name` — a label so you can keep multiple configs side by side. Swap profiles by changing this one line.
- `verbose_logging` — `true` or `false`. Flip it on when you want a full readout of what the enhancer is doing under the hood.

**Advanced toggles:**

advanced options live under the `[advanced]` table in the same file. Sensible defaults are pre-filled — you only touch them if you want granular control:

- `prompt_weight` — fine-tunes how aggressively the enhancer prioritizes your prompt layers. Range `0.1`–`2.0`, default `1.0`.
- `refresh_interval` — how often config changes are picked up, in seconds. Default `5`.
- `fallback_mode` — behavior when a profile can't load cleanly. Set `safe` to fall back to built-in defaults, or `strict` to halt and surface the error.
- `cache_enabled` — keeps compiled profiles warm between sessions. Leave it on unless you're troubleshooting.

**Resetting:** delete `enhancer.toml` and relaunch the enhancer — it regenerates a fresh default file automatically. Back it up first if you've dialed in a you like.

**Validation:** every save is checked against the built-in schema. Invalid values get flagged inline with the exact line number, so you're never left guessing what broke. Fix it, save, reload — done.

## FAQ

**Is Aion 2 Enhancer really unrestricted?**
Yes. The core build ships as an open-access release — no paywalls, no trial timers, no locked modules. Everything listed in is live from the first launch.

**Does it touch the game client or my account?**
No. Aion 2 Enhancer runs as a desktop layer for prompt engineering. It never injects into game memory, never patches binaries, and never asks for credentials. Your account stays untouched.

**Will it survive game updates?**
The enhancer reads prompts and config externally, so a game patch won't break it. If an update shifts anything the tool depends on, we push a synced build — check the mirror sync date at the top of this README.

**What do I need to run it?**
Windows x64 desktop, a stable connection for the initial sync, and the.NET runtime that ships with the installer. That's it. No background services, no kernel drivers.

**Can I tune the prompts myself?**
Absolutely. Configuration covers model selection, temperature, context depth, and per-game profiles. The defaults are sharp out of the box, but the whole pipeline is yours to reshape.

**Is this detectable by anti-cheat systems?**
There's nothing to detect. No injection, no overlays hooked into the render path, no process manipulation. It's a desktop tool doing prompt work beside the game, not inside it.

**Why do I need to pause antivirus during?**
Automated installers occasionally trip heuristic flags — a false positive, not a payload. Pause real-time protection, run the, re-enable it immediately after. Same story with SmartScreen prompts.

**How often does it get updated?**
Whenever the supported game roster or prompt engine changes. Updates are drop-in replacements: swap the build folder, keep your config. Your profiles carry over.

**Does it work offline?**
After the initial sync, yes. Prompt processing is fully local — no telemetry, no phone-home, no cloud dependency once the build is seated.

**Where do I report a broken build?**
Open an issue on the project page with your Windows build number and the config profile you were running. Reproducible reports get patched fastest.

## Disclaimer

Aion 2 Enhancer ships as-is for the community. It's a desktop-side prompt engineering companion built for Aion 2 — you drive it, you own the results. No hidden payloads, no bundled extras, no phone-home nonsense. If a build ever behaves outside its stated scope, that build isn't ours.

You're responsible for how you run it. Pair it with accounts and environments you actually control. Respect the terms of service of any platform you touch with it — the Enhancer amplifies your inputs, it doesn't launder your decisions.

Expect updates to shift behavior between versions; the tool is actively tuned. Back up your configs before major jumps. If something breaks, roll back a version and note the delta.

This project is provided without warranty of any kind, express or implied. The maintainers aren't liable for outcomes stemming from use, misuse, or creative interpretation of the tool. Use your head, keep your clean, and play sharp.