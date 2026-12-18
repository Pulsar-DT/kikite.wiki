# Welcome to the Kikite Wiki

**Kikite** (`v0.0.73`) is a unified, cross-platform OpenSubsonic music player built with Flutter — designed for **Android, iOS, macOS, Windows, Linux, Web, Foldables, CarPlay, and Android Auto**, and the official companion frontend for **[Onzoku](https://github.com/Pulsar-DT/onzoku)**.

<p align="center">
  <img src="https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/mobile-layouts-showcase.png" alt="Kikite Modular Player Layouts Showcase" width="100%" />
</p>

---

## Documentation Index

| Guide | Overview |
|---|---|
| **[[Getting Started\|Getting-Started]]** | Platforms & downloads, connecting to Onzoku or OpenSubsonic servers, secure credential storage, Guest Listen-Along, desktop window chrome/tray/mini-player, and 4K/HiDPI `AppScale`. |
| **[[Player Layouts & Visual Editor\|Player-Layouts-and-Editor]]** | Modular Player Layout Engine v2, all 23 atomic modules, 10 built-in presets, `_Lyrics` & `_Queue` sub-layouts, Live Preset Preview, 1×–4× normalized grid density, draft/undo/redo, keyboard shortcuts, per-tile colors/icons, pullout drawer styling, and JSON/Base64 sharing. |
| **[[Audio Visualizer & Playback\|Audio-Visualizer-and-Playback]]** | 7-style real-time FFT audio visualizer (Hann-windowed Parseval mobile DSP), gapless & dual-deck overlapping crossfade, integrity-checked 500 MiB `AudioStreamCache` with next-2-tracks prefetch, 500 MiB `CoverDiskCache`, L2 SQLite `ServerCache`, SQLite offline scrobble queue (`PendingScrobbles`), 10-band EQ (Desktop & Android), ReplayGain, Sleep Timer, Playback Speed, and `SharedQueueList`. |
| **[[Listen-Along & Discord RPC\|Listen-Along-and-Discord-RPC]]** | Shared Sessions, Federated Listen-Along, Temporary Guest Mode (`guestToken`), QR sharing for Sessions & Shares, NTP/RTT/`seekRevision` sync, peer-track routing, Client IPC Discord RPC (`Settings → Discord`), Server-Side Discord Presence (**Onzoku Manager (`/onzoku`) → Discord Presence**), and `kikite://session/<CODE>` deep links. |
| **[[Lyrics, Metadata & Uploads\|Lyrics-Metadata-and-Uploads]]** | **Onzoku Manager (`/onzoku`)** workspace, synced lyrics & editor, inline tag editor, streaming uploads & Beets re-tagging, Genres/Decades/Folders library tabs, Multi-Select bulk actions, **Acoustic Bridge (Sonic Path)**, Smart Playlists with live preview & `.m3u8` import/export, Android home screen widget, and CarPlay / Android Auto / MPRIS / Windows SMTC. |
| **[[Themes & Customization\|Themes-and-Customization]]** | 10 themes (8 curated multi-tone themes + **Material You** & **Material You AMOLED**), **Auto Light/Dark** system theme pair, 6 accent palettes, dynamic album-art ambience, desktop window transparency & opacity slider, minimize to system tray / mini-player, foldables, and synced per-user preferences. |
| **[[Troubleshooting & FAQ\|Troubleshooting-and-FAQ]]** | Raw stream vs. transcoding, **Server admin → Transcoding** cache clearing, clearing local caches, desktop window & audio tips, Android Auto auto-resume, privacy, guest session cleanup, and diagnostics. |

---

## Project Links

- **Kikite Repository:** [github.com/Pulsar-DT/kikite](https://github.com/Pulsar-DT/kikite)
- **Releases & Downloads:** [github.com/Pulsar-DT/kikite/releases](https://github.com/Pulsar-DT/kikite/releases)
- **Onzoku Companion Server:** [github.com/Pulsar-DT/onzoku](https://github.com/Pulsar-DT/onzoku) · [Onzoku Wiki](https://github.com/Pulsar-DT/onzoku/wiki)
- **Privacy Policy:** [PRIVACY.md](https://github.com/Pulsar-DT/kikite/blob/main/PRIVACY.md)
