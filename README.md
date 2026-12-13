# narwhallice for macOS

**Create instrumental music locally on Apple silicon from a text description — with no Python, no cloud account, atomic album tagging, and a built-in MCP Operator Seat for AI agents.**

**narwhallice** is a local, offline-first desktop music studio for Apple silicon Macs. It bundles a native GPU-accelerated (Metal) inference engine directly inside the application so you can download a single quantized [ACE Music v1 Flash](https://acemusic.ai) model file once, generate instrumental tracks on-device, organize outputs into collapsible albums with atomic tags, export lossless WAV or FLAC audio, and optionally hand the controls to any MCP-compatible AI agent.

> **Signed & Apple-Notarized macOS Release.** Download the latest `.dmg` directly from [GitHub Releases](https://github.com/MushroomFleet/Narwhallice-macos/releases) — Apple Developer ID signed, hardened-runtime, and stapled for macOS Gatekeeper with no Terminal quarantine workarounds required.

---

## Highlights

- **100% local & private:** All music generation, playback, library management, and audio export run on your Mac. The only network activity is checking and downloading the model file on first run.
- **No Python environment:** The native Metal inference engine ships inside the `.app` — no virtual environments, conda, or package setup.
- **Atomic tags & collapsible albums:** Organize tracks with Gmail-style atomic tags into collapsible albums (multi-tagged songs appear in every matching album), filter with `All (AND)` / `Any (OR)` / `Untagged`, and manage tags from the dedicated **Tag Manager** tab without ever corrupting sibling tags.
- **Built-in MCP Operator Seat:** Let MCP-compatible agents (Antigravity, Claude Desktop, Cursor, and more) write prompts with their own skills, generate tracks, manage tags/albums, and export audio through a windowless stdio bridge — with 1-click config copy, instant token reset, destructive-action guardrails, and live UI mirroring.
- **Lossless export:** Save finished tracks as uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** (zero GPL/LGPL encoders bundled).

---

## Requirements

- **Mac:** Apple silicon (M1 or newer)
- **OS:** macOS 14 (Sonoma) or later
- **Memory:** 16 GB unified memory or more recommended *(Memory Saver is enabled automatically on 16 GB-class Macs)*
- **Storage:** ~8 GB free disk space for the Q8 model (~6.8 GB) or ~6 GB for the Q4 model (~4.9 GB), plus room for your songs *(1 GB safety headroom is verified before download)*

---

## Installation

1. Go to [Releases on Narwhallice-macos](https://github.com/MushroomFleet/Narwhallice-macos/releases) and download the latest `narwhallice_<version>_aarch64.dmg`.
2. Open the `.dmg` and drag **narwhallice.app** into your `/Applications` folder.
3. Launch **narwhallice** normally from `/Applications` or Spotlight.

Because the disk image and app bundle are Developer ID signed and Apple-notarized, macOS Gatekeeper opens the app cleanly with no extra steps.

---

## First-Run Setup

When you launch **narwhallice** for the first time, the setup screen displays your Mac's detected unified memory and available disk space and checks the public model hub for available weights:

| Model Tier | Approximate Size | Best For |
| --- | --- | --- |
| **Q8** | ~6.8 GB | Highest audio fidelity *(recommended when disk/memory allow)* |
| **Q4** | ~4.9 GB | Smaller footprint and lower peak memory usage |

- Click **Download** on your preferred tier. Progress shows live percentage, byte count, and transfer speed.
- **Resumable & verified:** If a download is paused, cancelled, or interrupted by a dropped connection, partial progress is preserved and resumes cleanly. Every model file is verified against its SHA-256 checksum before activation.
- Once installed, the bundled Metal inference engine loads automatically and the top-bar badge switches to **Ready**.
- You can download the other tier, switch your active model, or delete an inactive model file anytime in **⚙ Settings**.

---

## Using the Studio

**narwhallice** is organized into three top-bar views — **Studio**, **Tag Manager**, and **MCP Seat** — so you can switch tabs without interrupting active audio playback or losing your draft prompt.

### 1. Composing & Generating Music

In the **Studio** tab, use the left **Compose** panel:

1. **Describe the music** (1–2,000 characters): Specify style, instrumentation, mood, and tempo — or click one of the four built-in genre starter presets to get started quickly. *(narwhallice generates instrumental music only; lyrics and vocals are excluded by design.)*
2. **Choose track length:** Drag the slider from **10 seconds to 10 minutes** in 5-second steps. On 16 GB-class Macs, an advisory appears for longer tracks.
3. **Choose a Seed:** Keep **Random** for a fresh take each time, or pick **Fixed** (`0` to `4294967295`) to reproduce a track or test small prompt tweaks.
4. **Advanced controls (optional):** Expand **Advanced** to adjust:
   - **Loop depth** (`1`–`3`): iterative passes through the model's shared core
   - **Diffusion steps** (`1`–`50`)
   - **Sampler:** `ab3` or `euler`
   - **Pre-audio score planning:** optional toggle before audio synthesis
   - **Reset to defaults:** one-click return to baseline settings
5. Press **Generate** (or `⌘↵`). While generating, the panel shows elapsed time and a **Stop** button that immediately cancels the job, discards the incomplete entry, and reloads the engine cleanly.

### 2. Song Library, Playback & Lossless Export

Every generated track is saved locally in your library along with the exact prompt, seed, and synthesis parameters that produced it:

- **Listen & scrub:** Click any track to open the **Song Detail** pane with built-in audio playback, seek bar, and volume control.
- **Rename inline:** Click the track title to edit and save a custom name (1–120 characters).
- **Use these settings:** Load a saved song's exact prompt, duration, fixed seed, and advanced parameters back into **Compose** to reproduce or vary it.
- **Export WAV / FLAC:** Save any completed track as uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** via the native macOS save dialog. Exports write atomically so incomplete files never appear at the destination.
- **Show in Finder & Delete:** Reveal saved or exported audio directly in Finder, or remove unwanted tracks using a two-step confirmation so accidental clicks never delete music.

### 3. Atomic Tags, Collapsible Albums & Tag Manager

Instead of fragile comma-separated text strings, **narwhallice** uses **atomic tags** — standalone labeled records similar to Gmail labels applied to music tracks and albums:

- **Tagging a track (Song Detail):**
  - Click `+ Add tag…` to pick an existing tag or type a brand-new tag name (1–40 characters) and press `Enter`. New tags are **automatically registered in Tag Manager** and attached to the song in one step.
  - Click `×` on any tag pill to detach just that tag without disturbing any sibling tags (the tag stays available in Tag Manager).
- **Collapsible Albums vs. All Songs:**
  - Switch between **Albums** (collapsible per-tag sections plus an **Untagged** section) and **All Songs** (flat newest-first list).
  - Multi-tagged tracks appear inside **each** matching album. Collapse states persist across sessions, and **Expand all / Collapse all** toggles every album at once.
- **Multi-tag Filtering & Search:**
  - Click one or more tag filter pills in the Library bar. Selecting multiple tags defaults to **Match: All (AND)** with a one-click toggle to **Match: Any (OR)**, plus a mutually exclusive **Untagged** filter.
  - Use the search box to filter in real time across track titles, prompt descriptions, and attached tag names.
- **Tag Manager Tab:**
  - Create tags with one of **8 curated dark/light accessible color swatches**, change colors anytime, search or sort (`Name A–Z`, `Most used`, `Newest`), and click a tag's song count to jump straight to that album in **Studio**.
  - **Rename** a tag inline and every track pill, filter chip, and collapsible album header updates immediately without touching any other tag.
  - **Delete** a tag (two-step confirmation) to strip only that tag from every track that carries it while leaving all sibling tags completely intact.

### 4. Settings & Diagnostics (`⚙ Settings`)

- **Model:** Switch between installed Q8/Q4 models, download the second tier, or delete an inactive model file to reclaim disk space.
- **Performance:** Toggle **Memory saver** (recommended and on by default for 16 GB Macs) or set an explicit **CPU thread** count (`0` for automatic up to `64`).
- **Engine & Diagnostics:** Manually **Restart engine**, inspect the live **Engine log**, or **Open data folder** in Finder.

---

## Using the Built-In MCP Operator Seat

**narwhallice** includes an opt-in **MCP Operator Seat** so external AI agents and MCP-compatible harnesses (such as **Antigravity**, **Claude Desktop**, **Cursor**, or **Codex**) can operate the studio alongside you — writing rich music prompts with their own skills, generating tracks locally on your Mac's GPU, organizing outputs into atomic-tag albums, and exporting finished audio.

### Quick Setup (4 Steps)

1. Open **narwhallice** and click the **MCP Seat** tab (or click the top-bar `MCP Off` pill).
2. Check **Enable MCP Operator Seat** — the local loopback server starts (`127.0.0.1` only; never exposed to the network) and the top-bar pill turns green (**MCP Ready**).
3. Click **1-Click Copy MCP Config**.
4. Paste the copied JSON into your MCP harness configuration (for example, Antigravity's `mcp_config.json`, Claude Desktop's `claude_desktop_config.json`, or Cursor's MCP settings) and reload your MCP servers:

```json
{
  "mcpServers": {
    "narwhallice": {
      "command": "/Applications/narwhallice.app/Contents/MacOS/narwhallice",
      "args": ["--mcp-bridge"],
      "env": {
        "NARWHALLICE_MCP_TOKEN": "<your-copied-token>"
      }
    }
  }
}
```

> **How the windowless bridge works:** Your MCP harness launches the installed **narwhallice** binary with `--mcp-bridge`. In bridge mode, it runs strictly as a lightweight headless stdio process — **no extra window, no Dock icon, and no Node/Python runtime needed** — forwarding authenticated MCP JSON-RPC 2.0 requests to your running **narwhallice** app over local loopback. Keep **narwhallice** open with **MCP Operator Seat** enabled whenever an agent is using it.

### What Connected Agents Can Do (32 Built-In Tools)

Every interactive control in **narwhallice** is available as a typed MCP tool, and agent actions mirror live in the app window so you can watch the studio update in real time:

- **Status, Settings & Engine:** Inspect seat/engine/system readiness, read or update Settings (`activeModel`, `memSaver`, `threads`), check/download/cancel models, restart the engine, inspect engine logs, and open the data folder.
- **Compose & Non-Blocking Generation:** Mirror parameters or built-in genre presets into the live Compose panel, start generation (`generate_song`, with optional `tags` auto-registered in Tag Manager), cancel a running generation, and await completion with `wait_for_song` (or optional inline `wait: true` for short clips) so long Apple silicon renders never trigger MCP client tool timeouts.
- **Library, Albums & Export:** List and filter songs (`AND` / `OR` / `Untagged` + text search), read collapsible album groupings, inspect track metadata and audio paths, rename songs, recall song settings into Compose, reveal files in Finder, and export lossless **WAV** or **FLAC** files.
- **Atomic Tags & Live UI Navigation:** List, create, rename, recolor, attach, and detach atomic tags; switch tabs (`Studio` / `Tag Manager` / `MCP Seat`), toggle `Albums` vs. `All Songs`, apply Library filters, and select tracks live.

### Example Prompts to Give Your AI Agent

Once connected, try asking your agent:

- *"Check narwhallice seat status and tell me which model is loaded."*
- *"Compose a 45-second dreamy synthwave track with analog arpeggios and gated drums, tag it under 'Synthwave' and 'Night Drive', wait for it to finish, and export it as FLAC to my Desktop."*
- *"Show me all tracks tagged 'Lo-Fi' in narwhallice, load the settings from the newest one, and generate two new seed variations."*
- *"Rename the 'Drafts' tag to 'Archive' and color it slate."*

### Safety & Security Controls

- **Local loopback only:** The MCP endpoint listens strictly on your Mac's local loopback interface and requires the per-installation bearer token.
- **Destructive tools disabled by default:** Deleting songs, tags, or model files is blocked over MCP unless you explicitly enable **Allow destructive tools** in the **MCP Seat** tab *and* the agent passes `confirm: true`.
- **Instant Reset Token:** Click **Reset token** (two-step confirmation) to rotate the credential immediately and revoke all previously copied harness configs until you copy the new config.
- **Live Activity Feed:** Watch every tool call in real time inside the **MCP Seat** tab (last 50 calls with timestamp, pass/fail status, duration, and summary) and see when an agent is active via the top-bar **MCP Active** pill.

---

## Capabilities & Limits

| Capability | Limit / Specification |
| --- | --- |
| **Music scope** | Instrumental music only (no lyrics, vocals, audio-to-audio covers, or score editing) |
| **Prompt length** | 1 to 2,000 characters |
| **Track duration** | 10 seconds to 10 minutes (5-second steps) |
| **Concurrency** | 1 active generation at a time; 1 active model download at a time |
| **Seed range** | Random, or fixed integer `0` to `4294967295` |
| **Advanced controls** | Loop depth `1`–`3`; diffusion steps `1`–`50`; sampler `ab3` or `euler`; optional pre-audio score |
| **Song title length** | 1 to 120 characters |
| **Atomic tags** | 1 to 40 characters, case-insensitively unique, 8 curated dark/light color swatches |
| **Export formats** | Uncompressed 16-bit stereo 48 kHz WAV and lossless FLAC (no GPL/LGPL encoders) |
| **MCP Operator Seat** | Local loopback only; 32 typed MCP tools; rolling 50-entry activity log; destructive tools off by default |
| **CPU thread override** | `0` (automatic) to `64` |

### Planned Capabilities

- Streaming audio playback during generation (listen before a track finishes)
- Multi-prompt generation queue
- One-click seed variations (batch of consecutive seeds from one song's settings)

---

## Privacy, Accessibility & Licensing

- **Privacy:** All inference, library storage, tagging, playback, and export stay on your Mac. No accounts, telemetry, or cloud APIs are used.
- **Accessibility:** Full keyboard navigation across library lists and tabs, modal focus trapping in Settings, live-region status announcements, WCAG AA contrast across automatic macOS light and dark themes, and reduced-motion support.
- **Model License:** **narwhallice** downloads ACE Music v1 Flash weights directly from the public model hub under the **ACE Music v1 Flash Community License Agreement** (linked during first-run setup). Generated music requires visible attribution to [ACE Music](https://acemusic.ai) (displayed in the app footer), restricts other use of the ACE Music name, and prohibits using the model or its outputs to train other AI models. Please review the license terms before redistributing generated outputs.
- **Permissive Audio Export:** All bundled audio export functionality uses permissively licensed codecs with zero GPL or LGPL dependencies.

---

## Citation

If you use **narwhallice** in your creative work or research:

```bibtex
@software{narwhallice_macos,
  title = {narwhallice for macOS: a local Apple silicon instrumental music studio with atomic tagging and MCP Operator Seat},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/Narwhallice-macos},
  version = {0.1.4}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
