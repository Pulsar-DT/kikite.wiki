# Audio Visualizer & Playback

Kikite combines native platform audio engines with fast queue startup, pre-play ReplayGain caching, multi-tier audio/artwork caching, 10-band EQ/DSP, and a volume-invariant AudioMotion-inspired real-time FFT visualizer for instant skips and smooth high-refresh rendering.

![Kikite Wave Layout with Area Visualizer](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/layout-wave.png)

---

## Playback Engines & Fast Queue Startup

- **Desktop (Linux, macOS, Windows) & Web:** Powered by `media_kit` (`libmpv` on native desktop, HTML5 audio on Web) with serialized playlist mutations for rock-solid queue and shuffle stability.
- **Android & iOS:** Powered by `just_audio` + `audio_service` (+ `audio_session`) with full background playback, lock-screen controls, and sliding-window MediaSession sync (safe for 10,000+ track queues).
- **Fast Queue Startup & Imperative Pre-Play ReplayGain:** Starting playback on a large album or playlist opens the target track immediately (avoiding unnecessary multi-track playlist setup stalls) while resolving and caching ReplayGain loudness metadata (up to 2,000 cached entries plus background prefetch of upcoming tracks) **before** audio begins so loud tracks never briefly blare on start.
- **Swipe-Down Collapsible Mini-Player:** When browsing your library, swipe down on the bottom mini-player to dismiss/collapse it cleanly (stopping playback silently when dismissed, and collapsing automatically when the queue is empty).

---

## Real-Time Volume-Invariant Audio Visualizer (7 Styles)

Kikite renders true low-latency, **volume-invariant** FFT spectrum data across **every platform** — lowering your playback volume or adjusting ReplayGain never flattens or kills the visualizer bars:

- **Linux, macOS & Windows:** Pre-volume 16-band real-time FFT extraction directly from the audio pipeline.
- **Web:** Pre-gain Web Audio API `AnalyserNode` tapping the source stream independently of output volume.
- **Android:** Native Android `Visualizer` API (`VisualizerPlugin.kt` + `VisualizerDsp.kt`) using Hann-windowed Parseval band-integrated FFT with volume-invariant normalization and per-band AGC scaling.
- **iOS:** Native `MTAudioProcessingTap` (`VisualizerPlugin.swift`) using pre-volume Hann-windowed Parseval band-integrated FFT with clean pause/swipe-off recovery.

Animations are `dt`-normalized so they feel equally fluid on **60 Hz, 120 Hz, 240 Hz, and 480 Hz** displays.

### Visualizer Styles & Configuration

Configure defaults globally in **Settings → Playback & Audio** or override them per-layout / per-tile inside the [[Visual Layout Editor|Player-Layouts-and-Editor]]:

- **7 Styles:** `bars`, `area`, `led`, `mirrored`, `line`, `radial`, `waveform`
- **3 Color Modes:**
  - `accent` — Follows your active theme or tile accent color
  - `spectrum` — Rainbow frequency gradient across bands
  - `heat` — AudioMotion-inspired heat gradient (green → amber → red)
- **Band Count:** Log-spaced stops from **`12` to `1024`** (`12, 16, 24, 32, 48, 64, 96, 128, 192, 256, 384, 512, 768, 1024`; default `24`)
- **Fine-Tuning:**
  - `sensitivity`: `0.5×` – `2.0×` (default `1.0×`)
  - `smoothing`: `0.0` – `1.0` (default `0.5`)
  - `barGap`: `0.0` – `6.0 px` (default `3.0 px`)
  - `peakHold`: Gravity peak-hold physics toggle
  - `reflection`: Soft bottom mirror reflection toggle

---

## Multi-Tier Caching & Zero-Stutter Skips

Kikite uses three coordinated cache layers on native platforms (Android, iOS, macOS, Windows, Linux) so skipping tracks and browsing large libraries feels instantaneous:

| Cache Layer | Default Budget | How It Works |
|---|---|---|
| **`AudioStreamCache`** | **500 MiB** LRU | Stored in `<app_cache>/kikite_audio_cache/`, keyed by SHA-256 of `(serverId, trackId, format, maxBitRate)`. Validates file completeness/integrity with atomic writes and fetch timeouts, automatically **prefetches the next 2 tracks** in your queue, and upgrades streams seamlessly to local files on hit. |
| **`CoverDiskCache`** | **500 MiB** LRU | Stored in `<app_cache>/kikite_cover_cache/` across `128`, `256`, `384`, and `640 px` buckets with cross-bucket reuse. Strips volatile Subsonic auth query params (`s`, `t`, `p`, `u`, `v`, `c`, `f`, `apiKey`) so artwork stays cached across restarts and salt rotations. |
| **L2 SQLite `ServerCache` & Scrobble Queue** | In-memory + Drift SQLite | Server-namespaced TTL + LRU cache (up to 2,500 hot entries in memory backed by local SQLite UI cache) with tailored TTLs (`Lyrics 24h`, `Details 60m`, `Metadata 30m`, `Playlists 15m`, `Stats 10m`, `Search 5m`), plus a persistent SQLite **Offline Scrobble Queue (`PendingScrobbles`)** that replays failed/offline scrobbles once connectivity returns. |

You can inspect cache usage and clear each cache independently in **Settings → Offline & Downloads**.

---

## Streaming Quality & Adaptive Mobile Data Picker

Configure separate quality targets for **Wi-Fi / Ethernet** and **Mobile Data** in **Settings → Playback & Audio**:

- **Built-In Presets (all OpenSubsonic servers):**
  - `Max (Original)` — Raw original lossless/source file
  - `High · 320 MP3` — 320 kbps MP3
  - `Balanced · 192 OPUS` — 192 kbps Opus
  - `Data Saver · 192 MP3` — 192 kbps MP3
- **Onzoku Server Transcode Profiles:** When connected to an Onzoku server, Kikite automatically discovers and lists your server's enabled transcode profiles right alongside `Max (Original)`.
- **Adaptive In-Player Mobile Data Picker:** When streaming over cellular data, Kikite surfaces a quick streaming quality picker directly in the player UI so you can step bitrate up or down without leaving the Now Playing screen.
- **Offline Download Format Selector:** Pick a dedicated download quality/transcode profile independently from your streaming quality in **Settings → Offline & Downloads**.

---

## 10-Band EQ, DSP & Playback Controls

![Kikite 10-Band Equalizer and Audio DSP Controls](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/eq-dsp.png)

### 10-Band Parametric Equalizer & DSP (Desktop & Android)
Available in **Settings → Playback & Audio**, the Command Palette (`Ctrl+K`), or embedded directly inside layouts like `Console`:
- **10 ISO Center Frequencies:** `32 Hz`, `64 Hz`, `125 Hz`, `250 Hz`, `500 Hz`, `1 kHz`, `2 kHz`, `4 kHz`, `8 kHz`, `16 kHz`
- **Gain Range:** `-12.0 dB` to `+12.0 dB` per band
- **7 Built-In Presets + Custom:** `Flat`, `Bass Boost`, `Vocal`, `Electronic`, `Rock`, `Acoustic`, `Late Night`, plus `Custom`.
- **Android Hardware EQ (`AndroidEqualizer`):** Interpolates 10-band gains smoothly into Android's native `AndroidEqualizer` hardware/platform bands.
- **Desktop DSP Chain & Output Routing:** Uses `libmpv` parametric EQ filters with automatic graceful fallback if `lavfi` filters are unsupported on an audio device, plus live audio output device switching without restarting playback.

### Gapless Playback & Dual-Deck Overlapping Crossfade
- **Gapless Playback:** Hardened gapless transitions between consecutive album tracks.
- **Dual-Deck Overlapping Crossfade:** Configurable equal-power overlapping crossfade (`0–12 s`) in **Settings → Playback & Audio**. On desktop (`media_kit`), dual-deck crossfade overlaps outgoing and incoming tracks smoothly instead of hard-cutting.

### ReplayGain Loudness Normalization & Pre-Play Cache
- Modes: **`Off`**, **`Track`**, **`Album`**, and **`Auto`** (uses Album gain when playing sequentially through an album, Track gain otherwise).
- Supports configurable **Pre-Amp gain (dB)** and linear dB loudness scaling across both remote OpenSubsonic servers and **Local Folder(s) Mode** files.
- **Pre-Play Cache & Prefetch:** Caches ReplayGain info for up to 2,000 tracks and prefetches upcoming queue tracks so volume normalization is applied imperatively before playback starts.

### Sleep Timer, Playback Speed & A-B Looping
- **Sleep Timer:** Quick presets (`15m`, `30m`, `60m`, or **End of track**) with a smooth equal-power fade-out window before pausing.
- **Playback Speed:** Adjustable from **`0.5×` to `2.0×`**, synchronized with desktop `media_kit` playback, Desktop IPC, and OS media controls (MPRIS, macOS, Windows SMTC).
- **A-B Loop:** 3-state A-B loop control lets you mark point A, mark point B to loop a passage continuously, and tap a third time to clear.

---

## Unified Queue (`SharedQueueList`)

Whether you view your queue in the Expanded Player drawer, the desktop sidebar, or a modular `queue` tile, Kikite uses the same unified `SharedQueueList`:

- **Drag-to-Reorder:** Grab the handle to reorder upcoming tracks smoothly.
- **1-Tap Remove & Swipe-to-Dismiss:** Remove individual tracks instantly.
- **Clear Up Next with Undo:** Clearing upcoming tracks displays an **Undo** snackbar so accidental clears can be restored in one tap.
- **Server `playQueue` Sync:** Syncs queue state with OpenSubsonic servers (including duplicate-safe `indexBasedQueue` when supported) and prioritizes the server queue cleanly on startup.

---

## Offline Downloads, Android Auto & Chromecast

- **Smart Offline Mode:** Resumable `.part` downloads, dedicated download format selector, configurable storage cap with LRU eviction, Wi-Fi-only gating, auto-download starred tracks, and offline lyrics caching (**Settings → Offline & Downloads**).
- **Android Auto Queue Persistence & Auto-Resume:** Persists local playback queues across restarts, hardens cold-start browsing and patchy-signal offline fallbacks, and automatically resumes `MediaSession` state on reconnect.
- **Chromecast (Android & iOS):** Native Google Cast with Cast-safe codec transcoding, local offline HTTP Range relay for downloaded files, bidirectional queue/playback handoff, and a persistent casting status bar.
