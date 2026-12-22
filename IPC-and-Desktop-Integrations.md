# IPC & Desktop Integrations

Kikite Desktop (`v0.0.84+`) includes a lightweight, cross-platform **Desktop IPC Protocol (`v1`)** on **Linux, macOS, and Windows** so external bars, compositor plugins, launchers, OBS overlays, hardware controllers, and scripts can inspect live playback state, stream real-time updates, fetch cover art and synced lyrics, search your library, and control playback using **one uniform HTTP/1.1 + JSON + Server-Sent Events (SSE) contract**.

---

## Discovery & Transports

Every desktop platform speaks the exact same HTTP/JSON + SSE protocol, with automatic local discovery:

### 1. Loopback HTTP (Linux, macOS, Windows)
- Binds exclusively to IPv4 loopback (`127.0.0.1`), default port **`47823`** (`http://127.0.0.1:47823`).
- If port `47823` is already in use, Kikite automatically falls back to an ephemeral loopback port and records the bound port in the discovery file.
- On **Windows**, integrations connect over this loopback HTTP transport discovered via `ipc.json`.

### 2. Unix Domain Socket (Linux & macOS)
- Exposes the **exact same HTTP/JSON + SSE protocol** over a per-user `0600` Unix domain socket:
  - **Linux:** `$XDG_RUNTIME_DIR/kikite/ipc.sock` (fallback `~/.cache/kikite/ipc.sock`)
  - **macOS:** `~/Library/Application Support/kikite/ipc.sock`
- Example:
  ```bash
  curl --unix-socket "$XDG_RUNTIME_DIR/kikite/ipc.sock" http://localhost/state
  ```

### 3. Discovery File (`ipc.json`)
On startup, Kikite atomically writes a per-user JSON discovery file (and removes it on clean shutdown):

| OS | Default Path |
|---|---|
| **Linux** | `$XDG_RUNTIME_DIR/kikite/ipc.json` (fallback `~/.cache/kikite/ipc.json`) |
| **macOS** | `~/Library/Application Support/kikite/ipc.json` |
| **Windows** | `%LOCALAPPDATA%\kikite\ipc.json` |

```json
{
  "protocolVersion": 1,
  "appVersion": "0.0.93",
  "pid": 12345,
  "host": "127.0.0.1",
  "port": 47823,
  "url": "http://127.0.0.1:47823",
  "socketPath": "/run/user/1000/kikite/ipc.sock"
}
```

> `socketPath` is omitted on Windows or if Unix socket binding is unavailable. Integrations prefer `socketPath` on Linux/macOS when present and transparently fall back to `url`.

---

## Security Model

Because the IPC server binds on loopback alongside local web browsers, Kikite enforces three lightweight guards:

1. **No cross-origin browser access:** Any request containing an `Origin` header is rejected with `403 Forbidden`.
2. **DNS-rebinding guard:** On TCP loopback, the `Host` header (if present) must resolve to `127.0.0.1`, `localhost`, or `::1`; other hosts receive `403 Forbidden`.
3. **Strict JSON POSTs:** `POST /control` requires `Content-Type: application/json`, caps request bodies at **16 KiB** (`413`), and rejects malformed JSON with `400 Bad Request`.

---

## Protocol v1 Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` (alias `/`) | `GET` | Liveness check returning `{"ok":true,"protocolVersion":1,"appVersion":"..."}`. |
| `/state` | `GET` | Current playback snapshot (`playing`, `positionMs`, `positionUpdatedAtMs`, `durationMs`, `volume`, `speed`, `shuffled`, `repeatMode`, `starred`, `track`, and active Listen-Along `session`). |
| `/events` | `GET` | Long-lived **Server-Sent Events (`text/event-stream`)** pushing an initial `event: state` snapshot immediately, new `event: state` frames on any playback/track/session/seek (`> 2s`) change, and `: keepalive` comments every 25 seconds. |
| `/cover[?trackId=<id>]` | `GET` | Artwork bytes (`image/jpeg`, `image/png`, `image/webp`, or `image/gif`) served from Kikite's local downloads/cover cache (or fetched on demand so integrations never need server credentials). |
| `/lyrics[?trackId=<id>]` | `GET` | JSON array of OpenSubsonic `StructuredLyrics` objects (including line timestamps and optional word-by-word `cueLine` timings) for `trackId` or the currently playing track. |
| `/search?q=<query>` | `GET` | JSON array of up to 20 matching tracks (`id`, `title`, `artist`, `album`, `coverArt`) from the active server or local library. |
| `/control` | `POST` | Sends a JSON playback or window command `{"action":"<name>","value":<optional>}`. |

### Smooth Progress & Synced Lyrics Interpolation (Zero Polling)

Subscribe to `GET /events` and compute the live playhead locally whenever `playing` is `true`:

```text
livePositionMs = min(durationMs, positionMs + (nowMs - positionUpdatedAtMs) * speed)
```

### `POST /control` Actions

| Action | `value` | Description |
|---|---|---|
| `play` / `pause` / `togglePlayPause` / `stop` | *(none)* | Transport playback controls (`stop` pauses and seeks to `0` ms). |
| `next` / `previous` | *(none)* | Skip to next track or restart/return to previous track. |
| `seek` | number (`>= 0`, ms) | Seek to an absolute timestamp in milliseconds. |
| `seekRelative` | number (ms, `+/-`) | Seek relative to current position (clamped to track bounds). |
| `volume` | number (`0.0`–`1.0`) | Set playback volume and persist preference. |
| `shuffle` | optional `bool` | Set shuffle explicitly or toggle when omitted. |
| `repeat` | optional `"off" \| "all" \| "one"` | Set repeat mode explicitly or cycle when omitted. |
| `speed` | number (`0.5`–`2.0`) | Set playback speed multiplier. |
| `toggleStar` | *(none)* | Favorite / unfavorite the currently playing track. |
| `playTrack` | `trackId` (string) | Play a specific track by ID (e.g., from queue or `/search` results). |
| `raiseWindow` / `toggleWindow` | *(none)* | Bring Kikite to the foreground or toggle window visibility. |

### Quick Shell Examples

```bash
# Inspect current playback state
curl -s http://127.0.0.1:47823/state | jq

# Stream real-time updates over SSE (zero polling)
curl -N http://127.0.0.1:47823/events

# Download current track cover art
curl -s http://127.0.0.1:47823/cover -o /tmp/kikite-cover.jpg

# Search and jump to a track
curl -s 'http://127.0.0.1:47823/search?q=night' | jq
curl -X POST http://127.0.0.1:47823/control \
  -H 'Content-Type: application/json' \
  -d '{"action":"playTrack","value":"tr-101"}'
```

On Windows PowerShell:

```powershell
$ipc = Get-Content "$env:LOCALAPPDATA\kikite\ipc.json" | ConvertFrom-Json
Invoke-RestMethod "$($ipc.url)/state"
Invoke-RestMethod -Method Post "$($ipc.url)/control" `
  -ContentType 'application/json' `
  -Body '{"action":"togglePlayPause"}'
```

---

## Official Ecosystem: `kikite-integrations`

The official **[Pulsar-DT/kikite-integrations](https://github.com/Pulsar-DT/kikite-integrations)** repository provides zero-dependency native binaries, compositor plugins, bar modules, scripts, and a Go SDK built directly on IPC v1 (~1–2 ms CLI startup, ~3–5 MB RAM for live SSE bar watchers, and automatic `ipc.json` / Unix socket discovery).

| Integration | Platform | Highlights |
|---|---|---|
| **`kikite-ctl`** | Linux, macOS, Windows | Fast native CLI (`status`, `watch`, `cover`, `lyrics`, `volume +5%`, `star`, transport controls). |
| **`pkg/ipc` (Go SDK)** | Linux, macOS, Windows | Zero-dependency Go client library with `WatchLoop`, `LivePositionMs`, `Cover`, `Lyrics`, and typed controls. |
| **Waybar (`kikite-waybar`)** | Linux | Live SSE Waybar JSON module with Pango escaping and zero polling. |
| **Polybar (`kikite-polybar`)** | Linux | Live SSE Polybar `tail = true` module. |
| **Hyprland / Sway / Niri** | Linux | Ready-to-source WM keybind configs wired to `kikite-ctl`. |
| **Quickshell / AGS / Eww** | Linux | Native widget & shell snippets consuming `kikite-waybar` or `kikite-ctl watch --json`. |
| **KDE Plasma 6 Widget** | Linux | Native Plasma 6 plasmoid displaying a Now Playing card with playback controls. |
| **Denial Compositor (`denial_kikite`)** | Linux | Denial compositor plugin with now-playing surfaces, status mark, window rules, and live SSE lyrics overlay. |
| **SketchyBar (`kikite-sketchybar`)** | macOS | Live SSE SketchyBar helper with cover art caching and LaunchAgent plist. |
| **macOS MenuBar (SwiftBar & Raycast)** | macOS | SwiftBar menu bar plugin and Raycast TypeScript extension powered by `kikite-ctl`. |
| **Windows (PowerShell & AutoHotkey v2)** | Windows | Native `KikiteIpc.psm1` module (`Watch-KikiteState`, `Get-KikiteLivePosition`) and global AutoHotkey v2 media/volume/seek/star hotkeys. |
| **OBS Studio (`kikite-obs`)** | Linux, macOS, Windows | Atomic Now-Playing text and cover-art file exporter for stream overlays. |

### Installing Prebuilt Binaries or Go SDK

- **Prebuilt Releases:** Download the latest archives for all integrations from [kikite-integrations Releases](https://github.com/Pulsar-DT/kikite-integrations/releases/latest), or install `kikite-ctl` directly with Go:
  ```bash
  go install github.com/Pulsar-DT/kikite-integrations/cmd/kikite-ctl@latest
  ```
- **Go SDK (`pkg/ipc`):**
  ```bash
  go get github.com/Pulsar-DT/kikite-integrations/pkg/ipc
  ```
  ```go
  client := ipc.NewClient() // auto-discovers ipc.json (Unix socket or loopback HTTP)
  state, err := client.State(context.Background())
  if err == nil && state.Track != nil {
      fmt.Printf("%s — %s\n", state.Track.Artist, state.Track.Title)
  }
  ```

For the complete wire protocol reference, see [`docs/ipc.md`](https://github.com/Pulsar-DT/kikite/blob/main/docs/ipc.md) in the Kikite repository.
