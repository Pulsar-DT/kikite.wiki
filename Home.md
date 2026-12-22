# Welcome to the Kikite Wiki

> 🌐 **Language / 语言:** **English** | **[简体中文文档](https://github.com/Pulsar-DT/kikite/blob/main/docs/zh-CN/README.md)** · **[简体中文 README](https://github.com/Pulsar-DT/kikite/blob/main/README.zh-CN.md)**

**Kikite** (`v0.0.93`) is a unified, cross-platform OpenSubsonic & standalone local-folder music player built with Flutter — designed for **Android, Android TV, iOS, macOS, Windows, Linux (native Wayland + Vulkan + Impeller), Web, Foldables, CarPlay, and Android Auto**, and the official companion frontend for **[Onzoku](https://github.com/Pulsar-DT/onzoku)**.

<p align="center">
  <img src="https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/mobile-layouts-showcase.png" alt="Kikite Modular Player Layouts Showcase" width="100%" />
</p>

---

## Documentation Index

| Guide | Overview |
|---|---|
| **[[Getting Started\|Getting-Started]]** | Platforms & downloads (including native Wayland + Vulkan + Impeller Linux `.AppImage`, `.deb`, `.rpm`, `.pkg.tar.zst`, Flatpak, Nix & Denial OS), **Local Folder(s) Mode** (standalone offline folder library), connecting to Onzoku/OpenSubsonic servers, Android TV Leanback & QR pairing, Guest Listen-Along, and desktop chrome/shortcuts. |
| **[[Player Layouts & Visual Editor\|Player-Layouts-and-Editor]]** | Modular Player Layout Engine v2, all 23 atomic modules, 10 built-in presets, `_Lyrics` & `_Queue` sub-layouts, Live Preset Preview, 1×–4× normalized grid density, draft/undo/redo, keyboard shortcuts, per-tile colors/icons, pullout drawer styling, and JSON/Base64 sharing. |
| **[[Audio Visualizer & Playback\|Audio-Visualizer-and-Playback]]** | 7-style volume-invariant real-time FFT audio visualizer across all platforms, fast queue startup & pre-play ReplayGain cache, 10-band EQ/DSP & dual-deck overlapping crossfade, swipe-down collapsible mini-player, 500 MiB `AudioStreamCache` & `CoverDiskCache`, SQLite offline scrobble queue, Sleep Timer, Playback Speed, and `SharedQueueList`. |
| **[[Listen-Along & Discord RPC\|Listen-Along-and-Discord-RPC]]** | Shared Sessions, Federated Listen-Along, Temporary Guest Mode (`guestToken`), QR sharing, PLL micro-sync, coordinated start, loop-mode sync, fast **"Listen on this device"** handoff, Client IPC Discord RPC (`Settings → Discord`), Server-Side Discord Presence (**Onzoku Manager (`/onzoku`) → Discord Presence**), and `kikite://` deep links. |
| **[[Lyrics, Metadata & Uploads\|Lyrics-Metadata-and-Uploads]]** | **Onzoku Manager (`/onzoku`)** workspace, multi-format drag/drop lyrics import/export (`.lrc`, `.elrc`, `.srt`, `.vtt`, `.txt`), **LRCLIB publishing**, Local Mode sidecar `.lrc` editing, **Picard-style interactive tagger** (candidate picker, per-track diffs, Search/MBID dialog, Browser `[Tagger]` `tport` listener, always-POST MusicBrainz seeding, 1-click MetaBrainz OAuth2 PKCE login), Acoustic Bridge, Smart Playlists, and CarPlay / Android Auto / MPRIS / SMTC. |
| **[[IPC & Desktop Integrations\|IPC-and-Desktop-Integrations]]** | Cross-platform **Desktop IPC Protocol (`v1`)** (`ipc.json`, Unix socket / loopback HTTP, SSE `/events`, `/cover`, `/lyrics`, `/search`, `POST /control` with `playTrack`) and the official **`kikite-integrations`** ecosystem (Waybar, Polybar, Hyprland, KDE Plasma, Denial, SketchyBar, macOS MenuBar, Windows, OBS, `kikite-ctl`, Go SDK). |
| **[[Themes & Customization\|Themes-and-Customization]]** | 10 themes (8 curated palettes + **Material You** & **Material You AMOLED**), **Material Color Utilities (Celebi + Score + HCT)** cover-art palettes, Auto Light/Dark system theme pair, desktop window transparency & opacity slider, frameless settings & Onzoku Manager chrome, 10-foot Android TV Mode & ambient karaoke screensaver, and synced per-user preferences. |
| **[[Troubleshooting & FAQ\|Troubleshooting-and-FAQ]]** | Wayland + Vulkan Linux tips, MusicBrainz `[Tagger]` (`8000`–`8004`) & OAuth2 notes, Local Folder(s) Mode notes, Listen-Along sync notes, raw stream vs. transcoding, cache management, privacy, and diagnostics. |

---

## Project Links

- **Kikite Repository:** [github.com/Pulsar-DT/kikite](https://github.com/Pulsar-DT/kikite)
- **Releases & Downloads:** [github.com/Pulsar-DT/kikite/releases](https://github.com/Pulsar-DT/kikite/releases)
- **Desktop Integrations & Go SDK:** [github.com/Pulsar-DT/kikite-integrations](https://github.com/Pulsar-DT/kikite-integrations)
- **Onzoku Companion Server:** [github.com/Pulsar-DT/onzoku](https://github.com/Pulsar-DT/onzoku) · [Onzoku Wiki](https://github.com/Pulsar-DT/onzoku/wiki)
- **Privacy Policy:** [PRIVACY.md](https://github.com/Pulsar-DT/kikite/blob/main/PRIVACY.md)
