# Getting Started with Kikite

Kikite is a cross-platform music player for **Onzoku**, any **OpenSubsonic / Subsonic** server (such as Navidrome, Gonic, or Subsonic), and **standalone local music folders** via **Local Folder(s) Mode**. You can also launch Kikite without configuring a server at all to join a friend's Onzoku Listen-Along session as a temporary guest.

![Kikite Desktop Home](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/desktop-hero.png)

---

## Supported Platforms & Downloads

Pre-built packages are published on [GitHub Releases](https://github.com/Pulsar-DT/kikite/releases):

| Platform | Package Format | Highlights |
|---|---|---|
| **Linux** | `.AppImage`, `.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz` (`x86_64` & `arm64`), **Flatpak**, **Nix Flake**, & **Denial OS** | Native **Wayland + Vulkan + Impeller** runner (**zero GTK, GLib, OpenGL, EGL, or X11**), `media_kit` (`libmpv`), XDG Desktop Portals, native Wayland CSD/SSD & transparent window chrome, system tray & mini-player, MPRIS media keys, Desktop IPC v1, 10-band EQ, dual-deck crossfade. |
| **Android** | `.apk` (`--split-per-abi`: `arm64` & `armv7`) | `just_audio` + `audio_service`, **Android TV / Google TV / Fire TV** (`LEANBACK_LAUNCHER` & 10-foot D-pad UI), Android Auto (with queue persistence & auto-resume), Now Playing home screen widget, 10-band EQ, Local Folder(s) Mode (including Android SAF), Chromecast, foldable Book/Tabletop modes, Shizuku + PackageInstaller self-updater. |
| **iOS** | `.ipa` | `just_audio` + `audio_service`, Apple CarPlay, Siri (`INPlayMediaIntent`), Chromecast, `MTAudioProcessingTap` volume-invariant FFT visualizer. |
| **macOS** | `.dmg` / `.zip` (Apple Silicon) | `media_kit` audio engine, frameless/native & transparent window chrome, system tray & mini-player, Desktop IPC v1, Discord Rich Presence, 10-band EQ, dual-deck crossfade. |
| **Windows** | `-setup.exe` / portable `.zip` | `media_kit` audio engine, Win32 DWM frameless/native & transparent titlebar, system tray & mini-player, Desktop IPC v1, SMTC artwork/timeline/seek, Discord Rich Presence, 10-band EQ, dual-deck crossfade. |
| **Web** | Static SPA / Docker | `media_kit` web playback, volume-invariant Web Audio API `AnalyserNode` visualizer, Web Media Session API, bundled out of the box in `ghcr.io/pulsar-dt/onzoku`. |

### Native Wayland + Vulkan + Impeller on Linux

Starting in `v0.0.85+`, Kikite's Linux desktop build runs on a standalone **Wayland + Vulkan + Flutter Impeller** runner with **zero GTK, GLib, OpenGL, EGL, or X11** dependencies:

- **Zero-Copy Compositor Integration:** Uses `linux-dmabuf-v1`, `linux-drm-syncobj-v1` explicit sync, `wp_presentation` vsync, `wp_fractional_scale_v1` HiDPI scaling, and `zwp_text_input_v3` IME.
- **Native Desktop Features Without GTK:** File pickers and URL launching run directly over **XDG Desktop Portals** (`org.freedesktop.portal.FileChooser` / `OpenURI`), clipboard and drag-and-drop use native `wl_data_device_manager`, single-instance deep links forward through `$XDG_RUNTIME_DIR/kikite.instance.sock`, and frameless CSD/SSD window switching uses `xdg-decoration-unstable-v1`.
- **Distribution Packaging:**
  - **Debian / Ubuntu:** Install `kikite-linux-x64.deb` or `kikite-linux-arm64.deb` with `apt install ./kikite-linux-*.deb`.
  - **Fedora / openSUSE / RHEL:** Install `kikite-linux-x64.rpm` or `kikite-linux-arm64.rpm` with `dnf` or `zypper`.
  - **Arch Linux / CachyOS / EndeavourOS:** Install `kikite-linux-x64.pkg.tar.zst` or `kikite-linux-arm64.pkg.tar.zst` with `pacman -U`, or build locally via `linux/packaging/arch/PKGBUILD`.
  - **Denial OS:** Dedicated pacman packaging (`linux/packaging/denial/PKGBUILD`) with Denial Packages Store AppStream catalog metadata (`swcatalog`).
  - **Portable AppImage / Tarball:** Run `kikite-linux-*.AppImage` directly on any Wayland + Vulkan Linux distro.
  - **Flatpak & Nix:** Build/install via `linux/packaging/flatpak/com.pulsar.kikite.yml` (`org.freedesktop.Platform//24.08`) or the repository's `flake.nix`.

---

## Local Folder(s) Mode (Standalone Offline Library)

Want to use Kikite directly with music stored on your computer or phone — **without setting up any server**? Enable **Local Folder(s) Mode** straight from onboarding (**Play Local Folders**) or anytime via **Settings → Local Folders**.

![Kikite Local Folder(s) Mode](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/local-folders.png)

- **Zero-Server Standalone Library:** Add one or more local music directories (including Android Storage Access Framework `content://` folder trees) and browse them across Kikite's full Albums, Artists, Songs, Genres, Decades, and Folders views — alongside or completely independent of remote servers.
- **Pure-Dart Recursive Scanner:** Fast incremental scanning with no external native tagger dependency, recognizing `mp3`, `flac`, `m4a`/`mp4`/`alac`, `aac`, `ogg`/`oga`/`opus`, `wav`, `aiff`/`aif`/`aifc`, `ape`, `wv`, `wma`, `webm`, `mka`, `caf`, `dsf`, and `dff` files (skipping hidden dot-files and symlinks).
- **Embedded & Folder Artwork:** Extracts embedded album covers and falls back automatically to folder artwork (`cover`, `folder`, `front`, `album`, `artwork`, `albumart`).
- **ReplayGain Loudness Support:** Reads embedded ReplayGain track/album tags during scan so loudness normalization works out of the box for local files.
- **M3U / M3U8 Playlists:** Import, create, edit, and export standard `.m3u` / `.m3u8` playlists directly against your local library.
- **Sidecar Lyrics Reading & Editing:** Reads sibling `.lyricsfile.yaml`, `.lrc`, `.elrc`, `.srt`, `.vtt`, `.ttml`, and `.txt` sidecar files (plus embedded lyrics), and lets you edit and save `.lrc` sidecars atomically right beside your audio files.

---

## Connecting to a Server

1. Launch Kikite. On first launch, choose **Connect to a Server**, **Play Local Folders**, or **Join a Listen-Along as Guest**.
2. Enter your server details:
   - **Server URL:** e.g., `https://music.example.com` or `http://192.168.1.50:4533`
   - **Username & Password** (or an **Onzoku API Key** if connecting via API key), persisted via platform-native `SecureCredentialStore` (using XDG config paths on Linux with automatic legacy vault migration).
3. Kikite automatically probes the server for **OpenSubsonic extensions** (`formPost`, `songLyrics`, `songLyrics v2`, `sonicSimilarity`, `indexBasedQueue`, `playbackReport`, `transcodeOffset`) and detects whether the server is **Onzoku**.
4. When connected to **Onzoku**, Kikite unlocks the dedicated **[[Onzoku Manager (`/onzoku`)|Lyrics-Metadata-and-Uploads]]** workspace and extra capabilities automatically:
   - Server-managed transcode profiles & **Server admin → Transcoding** cache controls
   - Shared & Federated Listen-Along sessions with QR invites
   - Synced per-user appearance/layout preferences
   - Server-side Discord Gateway presence
   - Streaming uploads, in-app tag editor, Picard-style interactive tagger with MusicBrainz browser `[Tagger]` & OAuth2, 96-dim Sonic Analyzer & Acoustic Bridge, and Server Admin dashboard

### Multi-Server & Local Switching

You can add multiple remote servers alongside **Local Folder(s) Mode** in **Settings → Server & Account** and switch between them at any time. Caches and library data are strictly namespaced per server/source ID so switching sources never mixes metadata.

---

## Temporary Guest Listen-Along (No Server Required)

If a friend invites you to an Onzoku Listen-Along session and you do **not** have an Onzoku account or server configured:

1. On the onboarding screen (or the **Add Server** screen), click **Join a Listen-Along as Guest**.
   - Alternatively, click a deep link such as `kikite://session/<CODE>?server=https://host.example.com` or paste the invite link / join code directly into the dialog.
2. Enter the **Host Server URL**, the **Session Join Code**, and a **Display Name** (defaults to your last guest name or device name).
3. Kikite authenticates using a **session-scoped `guestToken`** kept strictly in memory — no server record is saved to disk, and no permanent account is created.
4. When you leave the session (or close the app), the temporary `guestToken` is discarded cleanly.

See [[Listen-Along & Discord RPC|Listen-Along-and-Discord-RPC]] for the full join decision tree and sync details.

---

## Android TV / Google TV / Fire TV & 10-Foot TV Mode

Kikite includes a dedicated **10-foot Leanback interface** built for **Android TV, Google TV, and Fire TV** remotes — and toggleable on any desktop, tablet, mobile, or web device.

![Kikite 10-Foot Android TV Mode](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/tv-mode.png)

### Activation & Toggle

- **Automatic on TV Hardware:** On Android, Kikite automatically detects television devices (`UiModeManager.UI_MODE_TYPE_TELEVISION` or `PackageManager.FEATURE_LEANBACK`) and launches directly into the 10-foot UI with a `LEANBACK_LAUNCHER` entry and TV banner.
- **Manual Toggle on Any Platform:** Open **Settings → Appearance → TV / 10-Foot Mode** and choose **`Auto`** (default), **`On`**, or **`Off`**. You can exit back to the standard interface at any time from **TV Settings → Exit TV Mode**.

### 10-Foot Interface & Controls

- **Collapsible D-Pad Navigation Rail:** Switch cleanly between **Home**, **Library** (Albums, Artists, Playlists, Favorites with drill-down), **Search**, **Now Playing**, **Pair TV**, and **Settings**, tuned for crisp 1080p and 4K living-room legibility.
- **Zero-Typing QR & Code TV Pairing (Onzoku):**
  1. On a fresh TV launch (or via **Pair TV** / **TV Settings → Pair New Server**), enter your Onzoku server URL to display a scannable QR code (`https://<server>/pair/<CODE>`) and a 6-character code (`XXX-XXX`, valid for 10 minutes).
  2. Scan the QR code with your phone (opening `kikite://pair/<CODE>?server=...` or the `/pair/<CODE>` web handoff page) — or open **Settings → Server & Account → Pair a TV / Device** in an already signed-in Kikite client and enter the code.
  3. Once approved, Kikite receives a dedicated per-device API key automatically without typing passwords on a TV remote. A **Manual Login** option remains available for any OpenSubsonic/Subsonic server.
- **Ambient Karaoke Screensaver & OLED Protection:** In **TV Settings**, configure **Screensaver Delay** (`Off`, `15s`, `20s`, `30s`, `60s`; default `20s`) to fade transport controls into a full-screen ambient synced-lyrics screensaver, and enable **OLED Burn-In Pixel Shift** to gently drift Now Playing elements while idle.
- **Always-Ready TV Target Session:** Enabled by default in **TV Settings**, automatically advertising a solo Onzoku Listen-Along session so phones can hand off playback directly to the TV with **Listen on this device**.

---

## Desktop Window Chrome & 4K / HiDPI Scaling

### Frameless Custom Titlebar vs. Native Titlebar

On **Linux, macOS, and Windows**, Kikite includes a flush, Fitts'-law custom window titlebar across the main shell, **Settings**, and **Onzoku Manager** with drag-to-move, double-click to maximize, and smooth frame-paced edge resizing.

- To switch between the custom frameless titlebar and your operating system's native titlebar, go to **Settings → Appearance → Custom window titlebar (frameless)**.
- On Linux Wayland, live CSD/SSD toggling (`xdg-decoration-unstable-v1`) and narrow edge resize borders preserve full scrollbar access.
- **Window Transparency & System Tray:** In **Settings → Appearance**, enable **Transparent window** (with an adjustable **Window opacity** slider from `20%` to `95%`) or **Minimize to system tray** to keep playback running from the tray alongside the always-on-top **Mini-Player** mode.

### Responsive 4K / HiDPI `AppScale`

Kikite automatically scales its UI typography, spacing, and controls on high-resolution displays using viewport-responsive `AppScale`:

- Displays `<= 1280px` wide remain at `1.0×` scale.
- Scales smoothly up to `1.15×` at `1920px` (1080p), `1.30×` at `2560px` (1440p), and up to `1.55×` on 4K (`3840px+`) monitors.
- Dedicated responsive breakpoints also adapt the shell for ultra-narrow cover screens (`< 340dp`), foldable **Book** and **Tabletop / Flex** modes (`MediaQuery.displayFeaturesOf`), and ultra-wide monitors (`>= 1920dp`).

---

## Essential Desktop Keyboard Shortcuts

Press `?` anywhere on desktop to view the shortcuts overlay, or `Ctrl+K` / `Cmd+K` to open the **Command Palette** for instant fuzzy search and navigation.

| Shortcut | Action |
|---|---|
| `Ctrl+K` / `Cmd+K` | Open Command Palette |
| `?` | Show Keyboard Shortcuts Overlay |
| `Space` | Play / Pause |
| `←` / `→` | Seek Backward / Forward |
| `Shift+←` / `Shift+→` | Previous / Next Track |
| `↑` / `↓` | Volume Up / Down |
| `M` | Mute / Unmute |
| `F` | Toggle Expanded Now Playing |

---

## Next Steps

- Customize your Now Playing screen in [[Player Layouts & Visual Editor|Player-Layouts-and-Editor]]
- Tune audio quality, ReplayGain, 10-band EQ, and the volume-invariant FFT visualizer in [[Audio Visualizer & Playback|Audio-Visualizer-and-Playback]]
- Set up Listen-Along sessions and Discord Rich Presence in [[Listen-Along & Discord RPC|Listen-Along-and-Discord-RPC]]
- Connect status bars, WM keybinds, OBS, or custom scripts with [[IPC & Desktop Integrations|IPC-and-Desktop-Integrations]]
