# Troubleshooting & FAQ

Answers to common questions about streaming quality, caches, Wayland + Vulkan Linux, MusicBrainz tagging/OAuth2, Local Folder(s) Mode, Listen-Along sync, desktop audio/windowing, and privacy.

---

## Wayland + Vulkan + Impeller Linux

### What does Kikite require on Linux?
Starting in `v0.0.85+`, Kikite runs on a native **Wayland + Vulkan + Flutter Impeller** runner with **zero GTK, GLib, OpenGL, EGL, or X11** runtime dependencies:
- **Compositor:** A Wayland compositor (Hyprland, Sway, Niri, Denial, KDE Plasma Wayland, GNOME Wayland, Cosmic, etc.).
- **GPU Driver:** A working Vulkan ICD (`vulkan-radeon`, `vulkan-intel`, `nvidia-utils`, `mesa-vulkan-drivers`, etc.) supporting Wayland WSI (`VK_KHR_wayland_surface`).
- **Audio & Portals:** `libmpv` (bundled in `.AppImage` and installed as a dependency by `.deb`/`.rpm`/`.pkg.tar.zst`) plus `xdg-desktop-portal` for native file pickers and URL launching.

### Custom titlebar or window resizing looks odd on my Linux desktop
- Toggle **Settings → Appearance → Custom window titlebar (frameless)** off to switch via `xdg-decoration-unstable-v1` to your compositor's native server-side decorations (often preferred on tiling window managers like Hyprland, Sway, or Niri).
- In frameless mode, Kikite uses a narrow edge resize border so scrollbars near the right edge remain easy to grab, with frame-paced Wayland+Vulkan resizing and clean Vulkan shutdown on window close.

### Where are my saved Linux credentials stored?
Kikite stores encrypted credentials under your XDG config directory (`~/.config/kikite/`). If you upgraded from an older GTK-based Linux release (`<= v0.0.84`), Kikite automatically migrates your legacy credential vault on first launch.

---

## Local Folder(s) Mode

### Why didn't a file or subfolder appear in Local Folder(s) Mode?
- Kikite's pure-Dart scanner intentionally skips **hidden dot-files and dot-folders** (names starting with `.`) and **does not follow symlinks** to avoid infinite directory loops.
- Verify the file extension is supported (`mp3`, `flac`, `m4a`, `mp4`, `alac`, `aac`, `ogg`, `oga`, `opus`, `wav`, `aiff`/`aif`/`aifc`, `ape`, `wv`, `wma`, `webm`, `mka`, `caf`, `dsf`, `dff`).
- On **Android**, if you moved or recreated a folder after granting Storage Access Framework (`content://`) access, remove and re-add the folder in **Settings → Local Folders** so Android refreshes tree permissions.

### How does sidecar `.lrc` editing work in Local Folder(s) Mode?
When you save edits in the Lyrics Editor for a local track, Kikite atomically writes `<track-basename>.lrc` (and `.lyricsfile.yaml` when word-synced cues are present) right beside the audio file. Ensure the parent music folder is writable by your user account.

---

## MusicBrainz `[Tagger]` (`tport`) & MetaBrainz OAuth2

### MusicBrainz's green `[Tagger]` button isn't sending releases to Kikite
1. Open **Onzoku Manager (`/onzoku`) → Tagging & Beets** and confirm the **Browser `[Tagger]` Listener** switch is enabled.
2. Kikite listens on loopback `127.0.0.1` using Picard's standard port **`8000`** (and automatically tries ports **`8000`–`8004`** if port `8000` is already occupied — for example, if MusicBrainz Picard is running at the same time).
3. Make sure you opened the MusicBrainz page via Kikite's **Lookup / Seed** link (which appends `?tport=<port>` to the URL so MusicBrainz knows which local port to target), and verify no local firewall or browser privacy extension is blocking requests to `http://127.0.0.1:8000`–`8004`.

### Why does Release / Recording seeding open a temporary `127.0.0.1` page briefly?
MusicBrainz's Release Editor (`/release/add`) and Standalone Recording (`/recording/create`) forms require HTTP **`POST`** submission for complete tracklists and artist credits. On desktop and mobile, Kikite serves a one-shot auto-submitting local `POST` form on loopback (even if the `[Tagger]` listener is off) that immediately forwards your pre-filled metadata to `https://musicbrainz.org` and shuts down once served.

### MetaBrainz OAuth2 login notes
- **1-click MetaBrainz OAuth2 PKCE (`S256`)** receives its browser redirect on `http://127.0.0.1:<port>/auth` (trying ports **`8000`–`8004`** automatically).
- Keep Kikite open until the browser shows **"MusicBrainz login received"**, then return to Kikite.
- If you are running a custom self-built binary without a bundled `KIKITE_MB_OAUTH_CLIENT_ID`, register a free installed OAuth2 application at [metabrainz.org/profile/applications](https://metabrainz.org/profile/applications) (with redirect URIs `http://127.0.0.1:8000/auth` through `8004`) and enter the Client ID in **Tagging & Beets → MusicBrainz Account**.

---

## Listen-Along Sync & Handoff

### Playback seems slightly out of sync between devices
- Kikite automatically estimates clock offset via NTP-style RTT sampling, schedules coordinated starts (`startAtMs`), and runs a gentle **PLL micro-sync** playback-rate adjustment to pull small drift smoothly into phase without audible hard seeks.
- Give playback a few seconds after joining or seeking for the PLL warmup window to settle.
- If a device still drifts noticeably, check that system clocks aren't wildly skewed and that neither device is on a high-jitter VPN or aggressively throttling background tabs (on Web).
- **Repeat-One / Repeat-All loops** stay synced across peers automatically; if you want to pull audio playback instantly to your current device or Always-Ready Android TV, use **Listen on this device** from the **Sessions** sheet.

---

## Streaming & Audio Quality

### Should I use `Max (Original)` or a transcoded profile?
- Use **`Max (Original)`** on Wi-Fi, Ethernet, or fast unlimited mobile connections to stream your server's original lossless (FLAC/ALAC/WAV) or source files bit-for-bit without server CPU overhead.
- Use a **transcoded profile** (such as `Balanced · 192 OPUS`, `High · 320 MP3`, or a custom **Onzoku server transcode profile**) on metered or slower cellular connections.
- You can configure **Streaming Quality** and **Mobile Data Quality** independently in **Settings → Playback & Audio**, and quickly switch mobile quality from the adaptive picker right inside the player UI when on cellular data.

### Why can't I seek mid-song on a transcoded stream?
Mid-song seeking on server-side transcoded streams requires the OpenSubsonic **`transcodeOffset`** extension. Verify that **Settings → Advanced → Transcode time offset (`transcodeOffset`)** is enabled and supported by your server (Onzoku supports it out of the box).

---

## Clearing Caches & Managing Storage

Kikite maintains local caches on native platforms (Android, iOS, macOS, Windows, Linux). If you notice stale cover art, outdated metadata after a big server re-tag, or want to reclaim disk space, go to **Settings → Offline & Downloads**:

- **Clear Audio Stream Cache:** Empties the 500 MiB `kikite_audio_cache` folder (integrity-checked prefetched next-2-tracks audio files). Does **not** delete your explicitly downloaded offline music.
- **Clear Cover Art Cache:** Empties the 500 MiB `kikite_cover_cache` folder so album and artist artwork is re-fetched fresh from your server.
- **Clear Metadata / UI Cache:** Clears the local Drift SQLite L2 UI cache and in-memory `ServerCache` so library lists, album details, and playlists reload from your server.
- **Clear Server Transcode Cache (Onzoku Admins):** Go to **Settings → Server & Account → Server admin → Transcoding** to inspect transcode cache file count/disk usage and click **Clear Cache** (`/rest/onzoku/transcodeClear`).
- **Clear Cached Lyrics:** Available in **Onzoku Manager (`/onzoku`) → Lyrics & Sync** or via **Clear Metadata / UI Cache**.

> **Offline Scrobbles:** If you scrobble tracks while offline or during a brief server outage, Kikite queues them in SQLite (`PendingScrobbles`) and automatically submits them once connectivity is restored.

---

## Desktop Audio, IPC & Discord Tips

### Audio output device, equalizer filters, or sleep on Desktop
- Open the **Sessions & Outputs** panel (or **Settings → Playback & Audio**) to select your active audio output device live without restarting Kikite.
- On Windows, if a `libmpv` `lavfi` equalizer filter fails to initialize on an audio device, Kikite automatically falls back and bypasses the filter so playback continues without stalling.
- Enable **Settings → Appearance → Minimize to system tray** to keep playback running in the system tray when closing the window.
- Enable **Settings → Desktop → Prevent sleep while playing** if your desktop goes to sleep during long listening sessions.

### External bar widget or `kikite-ctl` can't reach Kikite Desktop
- Confirm Kikite Desktop is running and inspect `ipc.json` (`$XDG_RUNTIME_DIR/kikite/ipc.json` on Linux, `~/Library/Application Support/kikite/ipc.json` on macOS, `%LOCALAPPDATA%\kikite\ipc.json` on Windows). See [[IPC & Desktop Integrations|IPC-and-Desktop-Integrations]] for quick `curl` health checks.

### Discord Rich Presence isn't showing up
- **Desktop IPC:** Make sure the Discord desktop app is running (not just Discord in a web browser) and **Settings → Discord → Discord Rich Presence** is enabled.
- **Mobile / TV / Web / CarPlay / Android Auto:** Local IPC is desktop-only. If you use an **Onzoku** server, enable **Server-Side Discord Presence** in **Onzoku Manager (`/onzoku`) → Discord Presence** so Onzoku broadcasts your status from any device.
- **Cover Art on LAN Servers:** Discord's servers cannot fetch images from private LAN IPs (`192.168.x.x`, `localhost`). Set **Cover art source** to `Server` (which automatically falls back to MusicBrainz + Cover Art Archive for LAN servers) or `MusicBrainz`.

---

## Privacy & Temporary Guest Session Cleanup

### Does Kikite collect telemetry or analytics?
No. Kikite has **zero telemetry, zero analytics, and zero ad/tracking SDKs**. It connects only to the music servers you explicitly configure, a host server you explicitly join via a Listen-Along invite, optional services you explicitly invoke (such as MusicBrainz or LRCLIB), and local-network Cast receivers when you cast. See [PRIVACY.md](https://github.com/Pulsar-DT/kikite/blob/main/PRIVACY.md) for full details.

### What happens when I leave a Temporary Guest Listen-Along session?
- Temporary Guest Mode authenticates using a **session-scoped `guestToken`** held strictly in memory.
- No server entry or credentials are written to your local database.
- Leaving the session (or closing Kikite) immediately notifies the host server (`/rest/onzoku/sessions/guest/leave`) and discards the `guestToken`.

---

## Diagnostics & Reporting Bugs

If you encounter a bug:
1. Open **Settings → Advanced → App logs** to inspect, filter, and export client logs.
2. For synced lyrics timing issues, run **Settings → Advanced → Check lyrics conformance** while the affected track is playing.
3. Open an issue on [GitHub Issues](https://github.com/Pulsar-DT/kikite/issues) with your platform, Kikite version, server type/version, and relevant log excerpts.
