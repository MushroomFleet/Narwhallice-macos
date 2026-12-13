# narwhallice for macOS

**Create, organize, and play instrumental music locally on Apple silicon — with no Python, no cloud account, a full Music Library with custom playlists and persistent playback, live hardware performance feedback, atomic album tagging, and a built-in MCP Operator Seat for AI agents.**

**narwhallice** is a local, offline-first desktop music studio and player for Apple silicon Macs. It bundles a native GPU-accelerated (Metal) inference engine directly inside the application so you can download a single quantized [ACE Music v1 Flash](https://acemusic.ai) model file once, generate instrumental tracks on-device with live streaming progress and hardware bottleneck diagnostics, browse tag-driven album galleries and custom ordered playlists with a persistent cross-tab player bar, export single tracks or whole collections as lossless WAV or FLAC straight into `~/Music`, and optionally hand the controls to any MCP-compatible AI agent.

> **Signed & Apple-Notarized macOS Release.** Download the latest `.dmg` directly from [GitHub Releases](https://github.com/MushroomFleet/Narwhallice-macos/releases) — Apple Developer ID signed, hardened-runtime, and stapled for macOS Gatekeeper with no Terminal quarantine workarounds required.

---

## Highlights

- **100% local & private:** All music generation, playback, library management, hardware monitoring, and audio export run on your Mac. The only network activity is checking and downloading the model file on first run.
- **No Python environment:** The native Metal inference engine ships inside the `.app` — no virtual environments, conda, or package setup.
- **Dedicated Music Library, Custom Playlists & Persistent Player Bar:** Browse tag-based albums and custom ordered playlists in the full-width **Library** tab with deterministic geometric cover art, continuous cross-tab playback through a single shared bottom **Player Bar** (`Repeat Off / All / 1`, smart `Prev`, `Option+← / Option+→`, scrubber, persisted volume), and synchronized Studio playback.
- **Atomic tags & collapsible albums:** Organize tracks with Gmail-style atomic tags into collapsible albums (multi-tagged songs appear in every matching album), filter with `All (AND)` / `Any (OR)` / `Untagged`, and manage tags from the dedicated **Tag Manager** tab without ever corrupting sibling tags.
- **Live SSE progress & Apple silicon PerfMon:** Track real-time generation percentage, synthesis phase, multi-window progress, live ETA, and pace delta inline — paired with a zero-privilege top-bar **PerfMon** badge monitoring Metal GPU utilization, unified memory pressure, macOS thermal state, Low Power Mode, and competing background apps.
- **Built-in MCP Operator Seat & ACE Flash Structure Converter:** Let MCP-compatible agents (Antigravity, Claude Desktop, Cursor, and more) compose prompts with their own skills, convert multi-track album prompts with deterministic instrumental structure, generate tracks, manage tags and playlists, control playback, and batch-export albums through a windowless stdio bridge — with **45 built-in tools**, a built-in guidance resource, 1-click config copy, instant token reset, destructive-action guardrails, and live UI mirroring.
- **Lossless single-track & batch export:** Save individual tracks via the macOS save dialog or batch-export entire albums and playlists as numbered uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** directly into `~/Music/<Album Name>/` (with optional custom folder override and non-clobbering `(2)` collision numbering; zero GPL/LGPL encoders bundled).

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

## Using narwhallice

**narwhallice** is organized into four top-bar views — **Studio**, **Library**, **Tag Manager**, and **MCP Seat** — anchored by a persistent bottom **Player Bar** so you can switch tabs freely without interrupting active audio playback or losing your draft prompt.

### 1. Composing, Live Progress & PerfMon (`Studio`)

In the **Studio** tab, use the left **Compose** panel:

1. **Describe the music** (up to **4,096 combined Unicode code points**, `4,061` caption-only): Specify style, instrumentation, mood, and tempo — or click one of the four built-in genre starter presets. Your prompt is preserved byte-for-byte with a live code-point budget counter and a non-truncating over-budget warning. *(narwhallice generates instrumental music only; sung lyrics and vocals are excluded by design, while bracket-only structural section tags are supported.)*
2. **Choose track length:** Drag the slider from **10 seconds to 10 minutes** in 5-second steps. The control shows whether the track fits in one fast synthesis window or spans multiple windows, with a long-generation advisory on 16 GB-class Macs.
3. **Choose a Seed:** Keep **Random** for a fresh take each time, or pick **Fixed** (`0` to `4294967295`) to reproduce a track or test small prompt tweaks.
4. **Advanced controls (optional):** Expand **Advanced** to adjust:
   - **Loop depth** (`1`–`3`): iterative passes through the model's shared core
   - **Diffusion steps** (`1`–`50`)
   - **Sampler:** `ab3` or `euler`
   - **Pre-audio score planning:** optional toggle before audio synthesis
   - **Musical cues:** optional **BPM** (`20`–`300`), **Key / Scale** (e.g., `F# minor`, `D dorian`), and **Time signature** (`3/4`, `4/4`, or `6/8`)
   - **Structure skeleton (`zxx`):** optional bracket-only instrumental arrangement tags (such as `[Intro]`, `[Main Theme]`, `[Bridge]`, `[Outro]`) with zero sung words
   - **Reset to defaults:** one-click return to baseline settings
5. Press **Generate** (or `⌘↵`). While generating, an inline **Generation Progress Card** streams real-time percentage (`0%–100%`), current synthesis phase (`loading`, `planning`, `composing`, `diffusion`, `decoding`, `saving`), rendered vs. target seconds, window counter, live ETA, historical pace delta (`On pace` / `+N% slower`), and any active hardware bottleneck alert. Click **Stop** anytime to cancel immediately and reload the engine cleanly.
6. **Top-bar PerfMon badge:** Click the live GPU/RAM badge in the top bar anytime to inspect Apple silicon Metal GPU utilization and GPU memory, unified RAM, engine working memory, kernel memory pressure, macOS thermal state, Low Power Mode, heaviest competing background app, and best historical generation pace — all collected locally without administrator privileges.

### 2. Song Detail, Synchronized Playback & Studio Library

Every generated track is saved locally in your library along with the exact prompt, seed, cues, structure skeleton, and synthesis parameters that produced it:

- **Synchronized playback:** Click any track in the Studio list to open **Song Detail** and press **Play / Pause** — playback drives the shared bottom **Player Bar** so Studio and Library stay completely in sync with zero overlapping audio.
- **Rename inline:** Click the track title to edit and save a custom name (1–120 characters).
- **Add to Playlist:** Click **+ Playlist** directly in Song Detail (or in the bottom Player Bar) to add the track to an existing playlist or create a new playlist inline.
- **Use these settings:** Load a saved song's exact prompt, duration, fixed seed, cues, structure skeleton, and advanced parameters back into **Compose** to reproduce or vary it.
- **Export WAV / FLAC:** Save any completed track as uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** via the native macOS save dialog. Exports write atomically so incomplete files never appear at the destination.
- **Show in Finder & Delete:** Reveal saved or exported audio directly in Finder, or remove unwanted tracks using a two-step confirmation (deleted tracks are automatically removed from any playlists that referenced them).

### 3. Music Library Tab, Albums, Custom Playlists & Batch Export (`Library`)

Click the **Library** tab in the top bar for a dedicated, full-width music player experience with two sub-views:

- **Albums Gallery & Album Detail:**
  - Automatically displays every atomic tag (plus **Untagged** when untagged tracks exist) as an album card with deterministic generative cover art, track count, total runtime, quick **▶ Play**, and **Export ▾**.
  - Search albums or tracks and sort galleries by `Name A–Z`, `Most tracks`, or `Newest track`.
  - Click any album card to open **Album Detail**, defaulting to chronological **Album order (oldest first)** (`01` → `N`) so multi-track albums play straight through from opener to finale (with `Newest first` and `Title A–Z` sort options, musical cue summaries, **+ Add album to playlist**, **Export ▾**, and **Open in Studio ↗**).
- **Custom Ordered Playlists:**
  - Independent of atomic tags — create color-coded playlists (1–60 characters, 8 curated swatches) from the Playlists gallery or inline via any **+ Playlist** menu across Albums, Studio, or the Player Bar.
  - Open **Playlist Detail** to rename inline, change color swatch, reorder tracks with **↑ / ↓**, remove tracks (`×`) without deleting songs from the library, batch-export in exact playlist order, or delete the playlist (two-step confirmation; underlying audio files remain untouched).
- **Persistent Bottom Player Bar:**
  - Stays docked across **Studio**, **Library**, **Tag Manager**, and **MCP Seat** while audio is active.
  - Displays cover art, clickable track title (jumps to the track in Studio), active album/playlist name and queue position (`Track 1 of N`), **Prev** (`> 3 s` restarts current track; `≤ 3 s` skips to previous), **Play / Pause**, **Next**, **Repeat** (`Off → All → 1`), seek scrubber, **+ Playlist**, mute & persisted volume slider, and close (`✕`).
  - Keyboard shortcuts when focus is outside text inputs: **`Option+←`** (Previous track) and **`Option+→`** (Next track).
- **Batch WAV / FLAC Export to `~/Music`:**
  - Click **Export ▾** on any album or playlist card (or inside its Detail header) to export all finished tracks as numbered files (`01 - Track Title.flac` or `.wav`) straight into `~/Music/<Album or Playlist Name>/`.
  - Use **Choose folder… (WAV)** or **Choose folder… (FLAC)** to pick a custom parent folder via the native macOS folder picker.
  - Unfinished or failed tracks are skipped cleanly and summarized; re-exporting into the same folder auto-numbers collisions (`(2)`, `(3)`) so existing files are never overwritten; a live progress banner tracks encoding and finishes with a one-click **Show in Finder** button.

### 4. Atomic Tags & Tag Manager (`Tag Manager`)

Instead of fragile comma-separated text strings, **narwhallice** uses **atomic tags** — standalone labeled records similar to Gmail labels applied to music tracks and albums:

- **Tagging a track (Studio → Song Detail):**
  - Click `+ Add tag…` to pick an existing tag or type a brand-new tag name (1–40 characters) and press `Enter`. New tags are **automatically registered in Tag Manager** and attached to the song in one step.
  - Click `×` on any tag pill to detach just that tag without disturbing any sibling tags (the tag stays available in Tag Manager).
- **Studio Collapsible Albums vs. All Songs & Multi-Tag Filters:**
  - In **Studio**, switch between **Albums** (collapsible per-tag sections plus **Untagged**, with persistent collapse state and **Expand all / Collapse all**) and **All Songs**.
  - Filter by one or more tags with **Match: All (AND)** / **Match: Any (OR)** or **Untagged**, combined with real-time search across titles, prompts, and tag names.
- **Tag Manager Tab:**
  - Create tags with one of **8 curated dark/light accessible color swatches**, change colors anytime, search or sort (`Name A–Z`, `Most used`, `Newest`), and click a tag's album count to open that album directly in **Library → Album Detail**.
  - **Rename** a tag inline and every track pill, Studio filter chip, and Music Library album updates immediately without touching any sibling tags.
  - **Delete** a tag (two-step confirmation) to strip only that tag from every track that carries it while leaving all other tags intact.

### 5. Settings & Diagnostics (`⚙ Settings`)

- **Model:** Switch between installed Q8/Q4 models, download the second tier, or delete an inactive model file to reclaim disk space.
- **Performance:** Toggle **Memory saver** (recommended and on by default for 16 GB Macs; shows a tiling advisory on higher-memory Macs) or set an explicit **CPU thread** count (`0` for automatic up to `64`).
- **Engine & Diagnostics:** Manually **Restart engine**, inspect the live **Engine log**, or **Open data folder** in Finder.

---

## Using the Built-In MCP Operator Seat

**narwhallice** includes an opt-in **MCP Operator Seat** so external AI agents and MCP-compatible harnesses (such as **Antigravity**, **Claude Desktop**, **Cursor**, or **Codex**) can operate the studio alongside you — writing and structuring music prompts with their own skills, generating tracks locally on your Mac's GPU, organizing outputs into atomic-tag albums and custom playlists, driving live playback, and batch-exporting finished audio.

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

### What Connected Agents Can Do (45 Built-In Tools + Guidance Resource)

Every interactive control in **narwhallice** is available as a typed MCP tool, and agent actions mirror live in the app window so you can watch the studio update in real time:

- **Status, Telemetry, Settings & Engine:** Inspect live seat, engine, generation progress, PerfMon hardware telemetry (GPU/RAM/thermal/alerts), playlist count, and Music folder path; read or update Settings (`activeModel`, `memSaver`, `threads`); check/download/cancel models; restart the engine; inspect engine logs; and open the data folder.
- **Compose & Non-Blocking Generation:** Mirror parameters, musical cues, structure skeletons, or built-in genre presets into the live Compose panel; start generation (`generate_song`, with optional `tags` auto-registered in Tag Manager); cancel a running generation; and await completion with `wait_for_song` (returning live progress and performance alerts on timeout, or optional inline `wait: true` for short clips).
- **ACE Structure Conversion & Album Batching:** Read the built-in `narwhallice://guidance/ace-flash-structure` MCP guidance resource (or `get_ace_structure_guidance`), wrap single prompts with `convert_ace_structure`, or parse and convert multi-track markdown album catalogues with `convert_endless_album` (`fixed`, `per_track`, or `spread` durations across `caption_prefix`, `lyric_skeleton`, or `structure_line` placement) while preserving original prompt text byte-for-byte and respecting the 4,096 code-point budget. Configure conversion behavior in the **MCP Seat** tab (**Off**, **Guidance only**, or **Auto** + default placement, default album duration, and karaoke-safe vocal texture toggle).
- **Library, Albums, Custom Playlists & Batch Export:** List and filter songs (`AND` / `OR` / `Untagged` + text search), read album groupings, inspect track metadata, rename songs, recall song settings, reveal files in Finder, export single WAV/FLAC files, perform full custom playlist CRUD (`list_playlists`, `get_playlist`, `create_playlist`, `update_playlist`, `add_to_playlist`, `remove_from_playlist`, `delete_playlist`), and batch-export entire albums or playlists (`export_album`, `export_playlist`) as numbered WAV/FLAC tracks into `~/Music/<Name>/` (or an optional existing parent folder).
- **Atomic Tags, Live UI Navigation & Playback Control:** List, create, rename, recolor, attach, and detach atomic tags; switch tabs (`Studio` / `Library` / `Tag Manager` / `MCP Seat`), jump straight into Library albums or playlists, toggle Studio filters, select tracks, and drive the shared bottom **Player Bar** live via `control_playback` (`play_album`, `play_playlist`, `play_song`, `pause`, `resume`, `next`, `prev`, `set_repeat`).

### Example Prompts to Give Your AI Agent

Once connected, try asking your agent:

- *"Check narwhallice seat status and tell me which model is loaded and how GPU/RAM look right now."*
- *"Compose a 90-second dreamy synthwave track at 108 BPM in F# minor with analog arpeggios and gated drums, tag it under 'Synthwave' and 'Night Drive', wait for it to finish, and add it to a 'Late Night Drive' playlist."*
- *"Convert my 10-track markdown album prompts for ACE Music v1 Flash using spread durations between 150 and 210 seconds, generate the album under one tag, and batch-export the finished album as FLAC into ~/Music."*
- *"Open the 'Night Drive' album in narwhallice's Library tab, start playing it, and set repeat to All."*
- *"Rename the 'Drafts' tag to 'Archive' and color it slate."*

### Safety & Security Controls

- **Local loopback only:** The MCP endpoint listens strictly on your Mac's local loopback interface (`127.0.0.1`) and requires the per-installation bearer token.
- **Destructive tools disabled by default:** Deleting songs, tags, playlists, or model files — as well as writing converted album markdown files to disk — is blocked over MCP unless you explicitly enable **Allow destructive tools** in the **MCP Seat** tab *and* the agent passes `confirm: true`. Non-clobbering album and playlist audio exports (`export_album`, `export_playlist`) remain available safely without enabling destructive mode.
- **Instant Reset Token:** Click **Reset token** (two-step confirmation) to rotate the credential immediately and revoke all previously copied harness configs until you copy the new config.
- **Live Activity Feed:** Watch every tool call in real time inside the **MCP Seat** tab (last 50 calls with timestamp, pass/fail status, duration, and summary) and see when an agent is active via the top-bar **MCP Active** pill.

---

## Capabilities & Limits

| Capability | Limit / Specification |
| --- | --- |
| **Music scope** | Instrumental music only (no sung lyrics, vocals, audio-to-audio covers, or manual score editing; bracket-only `[Section]` structure tags supported) |
| **Prompt budget** | Up to `4,096` combined Unicode code points (`4,061` caption-only), preserved byte-for-byte without silent truncation |
| **Track duration** | 10 seconds to 10 minutes (5-second steps) |
| **Concurrency** | 1 active generation at a time; 1 active model download at a time |
| **Seed range** | Random, or fixed integer `0` to `4294967295` |
| **Advanced controls** | Loop depth `1`–`3`; diffusion steps `1`–`50`; sampler `ab3` or `euler`; optional pre-audio score; optional BPM (`20`–`300`), key/scale, time signature (`3/4`, `4/4`, `6/8`), and tags-only structure skeleton (`zxx`) |
| **Song title length** | 1 to 120 characters |
| **Atomic tags** | 1 to 40 characters, case-insensitively unique, 8 curated dark/light color swatches |
| **Custom playlists** | 1 to 60 characters, case-insensitively unique, ordered deduplicated track references, 8 curated dark/light color swatches |
| **Export formats** | Uncompressed 16-bit stereo 48 kHz WAV and lossless FLAC — single-track save dialog or numbered batch export to `~/Music/<Name>/` with collision numbering (no GPL/LGPL encoders) |
| **Hardware PerfMon** | Zero-privilege Apple silicon Metal GPU %, unified RAM, kernel memory pressure, macOS thermal state, Low Power Mode, competing background app, and historical pace baseline |
| **MCP Operator Seat** | Local loopback only; **45 typed MCP tools** + built-in guidance resource; rolling 50-entry activity log; destructive tools off by default |
| **CPU thread override** | `0` (automatic) to `64` |

### Planned Capabilities

- Streaming audio playback during generation (listen before a track finishes)
- Multi-prompt generation queue
- One-click seed variations (batch of consecutive seeds from one song's settings)

---

## Privacy, Accessibility & Licensing

- **Privacy:** All inference, library storage, playlists, tagging, hardware telemetry, playback, and export stay on your Mac. No accounts, analytics, or cloud APIs are used.
- **Accessibility:** Full keyboard navigation across library lists, album/playlist cards, and tabs (`Option+←`/`Option+→` track skipping, `Escape`-dismissed popovers), modal focus trapping in Settings, live-region status announcements, WCAG AA contrast across automatic macOS light and dark themes, and reduced-motion support.
- **Model License:** **narwhallice** downloads ACE Music v1 Flash weights directly from the public model hub under the **ACE Music v1 Flash Community License Agreement** (linked during first-run setup). Generated music requires visible attribution to [ACE Music](https://acemusic.ai) (displayed in the app footer), restricts other use of the ACE Music name, and prohibits using the model or its outputs to train other AI models. Please review the license terms before redistributing generated outputs.
- **Permissive Audio Export:** All bundled audio export functionality uses permissively licensed codecs with zero GPL or LGPL dependencies.

---

## Citation

If you use **narwhallice** in your creative work or research:

```bibtex
@software{narwhallice_macos,
  title = {narwhallice for macOS: a local Apple silicon instrumental music studio, library player, and MCP Operator Seat},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/Narwhallice-macos},
  version = {0.1.7}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
