# Lyrics, Metadata, Uploads & System Integrations

Kikite goes beyond playback with karaoke-style synced lyrics, multi-format drag-and-drop lyrics import/export, direct LRCLIB publishing, a Picard-style interactive MusicBrainz tagger with MetaBrainz OAuth2 login, streaming folder/archive uploads, and native automotive/desktop media integrations.

![Synced Lyrics Editor](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/lyrics-editor.png)

---

## Synced Lyrics, Built-In Editor & LRCLIB Publishing

### Plain, Line-Synced & Word-Synced Lyrics
- Supports **Plain**, **LRC (Line-Synced)**, and **TTML / Enhanced LRC (`.elrc`) / OpenSubsonic `songLyrics v2` (Word-Synced / Karaoke)** lyrics with monotonic microsecond timing and agent/vocalist role support.
- **Upcoming Track Pre-Loading:** Automatically pre-loads lyrics for upcoming tracks in your queue so lyrics appear instantaneously when the next track begins.
- **Sync-Kind Badges & Inline Re-Fetch:** Displays whether lyrics are plain, line-synced, or word-synced, with an inline two-tap **Re-fetch** button to pull fresh lyrics from your configured providers.
- **Per-User Provider Rankings (Onzoku):** Rank and toggle lyrics providers in **Onzoku Manager (`/onzoku`) → Lyrics & Sync**.
- **Lyrics Conformance Diagnostics:** Validate structured lyrics and cue offsets for the currently playing track in **Settings → Advanced → Check lyrics conformance**.

### Built-In Synced Lyrics Editor, Drag/Drop Import/Export & LRCLIB
Open the **Lyrics Editor** directly from the lyrics view on **Onzoku servers** or in **Local Folder(s) Mode** to:
- Author or edit **Plain**, **Line-Synced**, and **Word-Synced** lyrics with live tap-to-sync timing and **per-track static timing offsets**.
- **Multi-Format Drag-and-Drop Import & Export:** Drag and drop (or pick) lyric files directly into the editor — and export edited lyrics out — across **`.lrc`**, **`.elrc` (Enhanced LRC)**, **`.srt`**, **`.vtt`**, and **`.txt`** (plus `.ttml` and `.lyricsfile.yaml` reading).
- **Direct LRCLIB Publishing:** Publish your synced or plain lyrics straight to **[LRCLIB](https://lrclib.net)** directly from the Lyrics Editor (automatically solving LRCLIB's publish challenge behind the scenes) so the wider community benefits from your timings.
- **Local Folder(s) Mode Sidecar `.lrc` Editing:** When playing local files, Kikite automatically discovers sibling `.lyricsfile.yaml`, `.lrc`, `.elrc`, `.srt`, `.vtt`, `.ttml`, and `.txt` sidecars (as well as embedded tags), and saving in the Lyrics Editor atomically writes `<track>.lrc` (and `.lyricsfile.yaml` when word-synced) right next to your audio file on disk.

### Per-Layout Lyrics Modules
In the [[Visual Layout Editor|Player-Layouts-and-Editor]], the `lyrics` module supports:
- **Display Styles:** `scrolling` (full synced list), `spotlight` (focused active line), or `caption` (compact overlay).
- **Formatting:** Left/center/right alignment, text scale (`0.7×`–`1.5×`), karaoke word-sync toggle, and top/bottom edge fade.
- **Tap Action:** Tap a line to `seek` to that lyric timestamp, or set `open_lyrics` to jump into a dedicated `_Lyrics` sub-layout.

---

## Onzoku Manager (`/onzoku`), Picard-Style Tagger & Uploads

![Streaming Folder Uploads and Visual Beets Tagger](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/tagger-uploads.png)

When connected to an **Onzoku** server, open **Onzoku Manager (`/onzoku`)** (with its own matching frameless desktop titlebar chrome) to access all Onzoku-exclusive tools in one dedicated workspace:
- **Uploads & Ingest:** Stream **single files**, **entire folders** (preserving relative paths plus `cover.jpg` and `.lrc` sidecars), or **`.zip` / `.tar.*` archives** directly from disk with live progress, cancellation, and Beets album batching.
- **Tagging & Beets (Picard-Style Interactive Tagger):** Run per-library **MusicBrainz enrichment** with live progress, trigger **Beets re-tagging** on existing tracks, and curate releases interactively inside Kikite's Picard-style tagger workspace.
- **Sonic Analysis:** Inspect library acoustic coverage (96-dim embeddings, mood, BPM, energy, brightness) and start/monitor Sonic analysis runs.
- **Lyrics & Sync:** Configure provider priority rankings, inspect lookup traces, and launch the synced lyrics editor.
- **Integrations:** Manage **ListenBrainz** scrobbling/feedback sync and **MusicBrainz** enrichment.
- **Discord Presence:** Configure **Server-Side Discord Gateway Presence** (token or QR login).
- **API Keys:** Generate and revoke personal Onzoku API keys.

### Picard-Style Interactive Tagger & MusicBrainz Integration

Kikite's **Onzoku Manager → Tagging & Beets** workspace delivers a full MusicBrainz Picard-style workflow directly inside the app:

- **Candidate Picker & Per-Track Diffs:** Compare scored MusicBrainz release candidates side-by-side with clear per-track before/after metadata diffs (title, artist, track/disc numbers, year, album, and MBIDs) before applying tags.
- **Manual Search / MBID Lookup Dialog:** Search MusicBrainz releases interactively or paste a Release / Recording MBID (or MusicBrainz URL) directly when an album needs manual matching.
- **Browser `[Tagger]` (`tport`) Loopback Listener:** Toggle the Picard-compatible local loopback listener (`127.0.0.1`, default port **`8000`**, automatically stepping through **`8000`–`8004`** if Picard or another tool is already bound). Clicking MusicBrainz's green **`[Tagger]`** button in your browser (`/openalbum`, `/openrelease`, `/opennat`, `/openrecording`) loads that exact Release or Recording straight into Kikite's tagger.
- **Always-POST MusicBrainz Release & Standalone Recording Seeding:** If a release or track isn't on MusicBrainz yet, seed a pre-filled **Release Editor (`/release/add`)** or **Standalone Recording (`/recording/create`)** form directly from your local track tags. Matching Picard's `addrelease.py` and MusicBrainz's `ReleaseEditor.pm`, Kikite always submits via HTTP **`POST`** (using a short-lived one-shot loopback auto-POST page on desktop/mobile — even when the `[Tagger]` listener switch is off — or a hidden DOM form POST on Web) and passes `?tport=<port>` in the query string when the listener is active.
- **1-Click MetaBrainz OAuth2 PKCE Account Login:** Sign in to your MusicBrainz / MetaBrainz account with one click using **RFC 7636 OAuth2 PKCE (`S256`)** and a local loopback `/auth` callback (`127.0.0.1` on ports `8000`–`8004`). Refresh tokens are persisted securely in `SecureCredentialStore` (and you can optionally supply a custom MetaBrainz application Client ID / Secret in Tagging settings).

### In-App Song, Album & Artist Tag Editor
Open the context menu on any track, album, or artist to edit embedded metadata tags directly inside Kikite without an external desktop tagger.

### Server Admin (`Settings → Server & Account → Server admin`)
Server administrators (`PermAdmin`) also get dedicated **Server admin** controls for user management, invite/reset links, runtime settings, logs, library management, and **Server admin → Transcoding** (live transcode cache file count, disk size, and **Clear Cache**).

---

## Library Browsing, Acoustic Bridge, Smart Playlists & Stats

- **Full-Catalog Library Tabs (`Genres`, `Decades`, `Folders`):** Browse your full catalog with sorting/filtering across Albums, Artists, Songs, **Genres**, **Decades**, and **Folders** (`getMusicFolders` / `getIndexes` / `getMusicDirectory`), plus a quick **Music Folder filter pill**.
- **Multi-Select Bulk Track Actions:** Enter multi-select mode in track lists (with range selection via `Shift+Click` on desktop) to bulk **Play**, **Queue**, **Add to Playlist**, **Download**, or **Star** selected tracks.
- **Full Artist Discography:** Browse complete artist pages with **Top Songs**, **Play**, and **Shuffle** across the artist's full discography.
- **Acoustic Bridge (Sonic Path) & Instant Mix:** Build smooth acoustic transition queues and saveable playlists between any two tracks using **Build Acoustic Bridge…** (available from track menus, player actions, and the `Ctrl+K` Command Palette), or seed endless similarity radio mixes.
- **Enhanced Smart Playlists & M3U8 Import/Export:** Create and edit dynamic rule-based smart playlists with expanded metadata/audio rules, nested AND/OR rule groups, and live **Smart Playlist Preview** (`totalCount` + sample tracks), plus **`.m3u` / `.m3u8` playlist import & export** (on both servers and Local Folder(s) Mode).
- **Command Palette, Search & Listening History / Stats:** Use `Ctrl+K` / `Cmd+K` for quick navigation, Acoustic Bridge, and Equalizer shortcuts; right-click desktop search results for Quick Action Menus and inline queue/radio buttons; and inspect **Listening History** and **Top Genres** alongside listening hours, top artists/albums/tracks, and daily trends in **Stats**.

---

## Automotive, Widgets, Voice & Desktop Media Integrations

![Kikite Mobile Home, Album Detail and Queue](https://raw.githubusercontent.com/Pulsar-DT/kikite/main/docs/images/mobile-shell.png)

- **Android Auto & Apple CarPlay:** Glanceable in-car browsing for **Now Playing**, **Quick Picks**, **Playlists**, **Offline Downloads**, and **Library**, with Android Auto local queue persistence and auto-resume.
- **Android Now Playing Home Screen Widget:** Native home screen widget (`KikiteMediaWidgetProvider`) showing album art, track metadata, and Play/Pause/Previous/Next controls.
- **Siri Voice Playback (iOS):** Native `INPlayMediaIntent` integration lets you ask Siri to play tracks, albums, artists, or playlists from your library.
- **MPRIS (Linux):** Native D-Bus MPRIS2 integration for desktop media keys, playback speed, panel widgets, and lock screens.
- **SMTC (Windows):** Native Windows System Media Transport Controls with album artwork, timeline duration/position, seek scrubbing, and hardware media keys.
- **Web Media Session API:** Lock-screen and browser media controls when running Kikite Web.
- **Desktop IPC v1 & `kikite-integrations`:** Connect Waybar, Polybar, Hyprland, KDE Plasma, Denial, SketchyBar, SwiftBar, Raycast, PowerShell, AutoHotkey, OBS, and custom scripts — see [[IPC & Desktop Integrations|IPC-and-Desktop-Integrations]].
