# Porting guide: building a new Kino client

How to build another client (Android, Linux, or anything else) that joins the same screens as Windows and the web.
It says what a platform must provide, how the two existing clients provide it, and in what order to build and test.
The rules themselves are in the reference pages: build from those, not from memory of either codebase.

**Contents:** [What every client must do](#what-every-client-must-do) · [Platform capabilities](#platform-capabilities) ·
[Order of work](#order-of-work) · [Tests a new client must pass](#tests-a-new-client-must-pass) ·
[Platform traps already found](#platform-traps-already-found) · [Reference pages](#reference-pages)

## What every client must do

A client is compatible when it:

1. Speaks the protocol exactly ([[Reference-Protocol]]): the same messages, fields, limits and version checks. A client
   that is too old for a theatre must say so and not join ([[Reference-Lobby-and-Screens]]).
2. Runs the same clock sync and sync engine, with the same constants ([[Reference-Sync]]). This is what keeps a
   Windows viewer and an Android viewer within milliseconds of each other. Port the engine and its tests together; do
   not "simplify" a threshold.
3. Follows the same timeline rules: nobody's local player rewrites the shared timeline; only commands do (play, pause,
   seek, item changes), with permissions ([[Reference-People-and-Roles]]).
4. Never sends what must stay local: file paths and contents, chat mute/hide, picture settings, offsets, resume
   positions ([[Reference-Subtitles-View-and-Storage]]). Only a file's **name and duration** are shared.
5. Matches files the same way, so the same playlist maps to the same copies everywhere ([[Reference-Playlist-and-Media]]).
6. Shows the same things in the same places where the platform allows ([[Reference-Player-Layout]],
   [[Reference-Chat-and-Notices]]). Design direction (owner, 2026-12-03): the web follows Material 3 Expressive, Windows
   uses native WinUI controls; a new platform uses its own native controls (Material 3 on Android; GTK/libadwaita or Qt
   on Linux) with the same layout, wording and behaviour.

## Platform capabilities

What the player and the platform must offer. "Proposed" columns are suggestions for the platforms not built yet; check
them against the platform's current documentation before relying on them.

| Need | Why | Windows (built) | Web (built) | Android (proposed) | Linux (proposed) |
|---|---|---|---|---|---|
| Playback speed change without a pitch shift, in small steps (about ±5%) | Smooth drift correction ([[Reference-Sync]]) | libmpv `speed` with `audio-pitch-correction=yes` | `playbackRate` with `preservesPitch` | Media3 ExoPlayer `PlaybackParameters(speed, pitch = 1)` | libmpv, as on Windows |
| Exact seeks and a frequent position read | Drift is measured every tick (250 ms) | libmpv `hr-seek=yes`, `time-pos` | `currentTime` | ExoPlayer `seekTo` with `SeekParameters.EXACT`, `currentPosition` | libmpv |
| Monotonic clock in ms | Clock sync must not jump with wall-clock changes | `Stopwatch` | `performance.now()` | `SystemClock.elapsedRealtime()` (keeps counting in deep sleep) | `CLOCK_MONOTONIC` |
| A tick that survives the background | A hidden or backgrounded player must stay in step | `PeriodicTimer` | a dedicated worker's timer (`core/ticker.worker.ts`) | a foreground media service while in a screen | a normal timer |
| WebSocket | The protocol | `ClientWebSocket` | `WebSocket` | OkHttp WebSocket or Ktor | libsoup or any |
| Device identity kept on the device | Rejoin, ranks, bans | per profile under `%LOCALAPPDATA%\Kino` | browser storage | app-private storage (Keystore for the secret) | `$XDG_DATA_HOME/kino` |
| Pick local files, read a duration | Matching | file picker, libmpv probe | `<input type=file>`, a `<video>` probe | Storage Access Framework, `MediaMetadataRetriever` | the file-chooser portal, libmpv probe |
| Drop files in | Adding and "use as my copy" | OLE drop target on the video window | `drop` events | share sheet / "Open with" | drag and drop (GTK `DropTarget`) |
| Draw over the video | Chat pop-ups, notices, reactions, subtitles | windowed popups above the native video window ("airspace") | DOM over `<video>` | Compose or views over a `SurfaceView`/`TextureView` | GL overlay or widgets above a `GtkGLArea` |
| YouTube | YouTube items | WebView2 with the IFrame Player page served by the directory (`/yt`) | IFrame Player API | Android `WebView` with the same page | WebKitGTK with the same page |
| System media controls | Media keys go through the screen | System Media Transport Controls | Media Session API | Media3 `MediaSession` | MPRIS over D-Bus |
| Keep the display awake while playing | | libmpv's screensaver handling (unverified, WIN-12.11) | Screen Wake Lock API | `FLAG_KEEP_SCREEN_ON` | the ScreenSaver inhibit portal |
| Invite links open the app | `kino://join/<theatre>/<code>` and `https://kino.sriharan.me/join#<theatre>/<code>` | per-user `kino://` scheme registration; one instance | the web app reads `#<theatre>/<code>` | intent filter for `kino://` and an App Link for the join page | a `.desktop` file with `x-scheme-handler/kino` |
| Updates | New versions reach people | in-app updater: GitHub release, SHA-256 checked, silent installer or portable file swap ([[Reference-Lobby-and-Screens]] §17) | a reload when `/version.json` changes | Play Store updates (the in-app update API for a prompt) | Flatpak or distro package updates |
| Subtitles SRT, WebVTT, ASS/SSA | | libmpv | Kino's own parser and renderer | Media3 text renderers, or port the web parser | libmpv |
| Formats | | everything libmpv plays | what the browser plays; a warning names what it can't | what the device's codecs play; name the codec when it fails | everything libmpv plays |

## Order of work

The order the web port followed, which worked:

1. **Protocol types and contract tests** against `protocol/examples` in the main repo ([[Reference-Protocol]]).
2. **Clock sync and the engine**, with the existing tests ported one for one (the web's `test/sync.test.ts` is a port
   of Windows' `SyncTests.cs`: same scenarios, same bounds). Use a simulated player first.
3. **Session**: connect, join, reconnect, anchors, playlist and roles state; live tests against a real theatre (Aurora
   is the test theatre).
4. **Player**: the platform player behind the engine's player interface; the 5-minute sync check against Windows or the
   web in one screen.
5. **Lobby, create and join**, invite links.
6. **Playlist and matching**, then chat, reactions and notices, then subtitles, picture settings and the rest.
7. **Release**: packaging, updates, the release checklist (`RELEASE-CHECKLIST.md` in each client repo).

## Tests a new client must pass

- The ported sync tests (unit), with every constant equal to [[Reference-Sync]].
- Protocol contract tests: every example in `protocol/examples` parses and round-trips.
- Live tests against Aurora: create, join, reconnect after a dropped connection, a long tick gap runs a full clock
  burst, an RTT jump runs a full burst, YouTube items end once everyone reports the end.
- In one screen with Windows and the web: play, pause, seek, item change and handover keep everyone within 100 ms
  (C-21.7 in the master roadmap). The automated version is `scripts/cross-sync.mjs` in kino-enhanced-web: it runs Kino for
  Windows and headless browsers in one screen on a live theatre and compares positions on the PC's clock; a new
  client needs a sync log with wall-clock times (Windows: `--synclog`, column `unix_ms`) to join it.
- A device test of the real app against a local theatre, with a second viewer as a plain session in the test: Android's
  `ScreenDeviceTest` (CI starts `wrangler dev` on the runner; the emulator reaches it as `http://10.0.2.2:8787`, passed
  as the instrumentation argument `kinoTheatre`; only debug builds allow that cleartext address).
- The platform's release checklist.

## Platform traps already found

- **Android WebView and WebView2 differ in their bridge:** Kino's YouTube page talks through `window.chrome.webview`; Android
  defines that object itself with a document-start script over a `WebMessageListener`, both for Kino's origin only
  ([[Reference-Playlist-and-Media#145-android]]).
- **A dialog window with a text field never lets Robolectric go idle:** screenshot the dialog's card on its own.
- **Native video surfaces cover other views** (Windows "airspace"): anything over the video must be its own window or
  layer above it, and must not take the mouse unless it means to. Plan overlays from the start.
- **Embedded web views bring their own behaviour:** WebView2 navigated away when a file was dropped on it, and took the
  media keys for itself. Lock the YouTube page to its origin and turn off its media-key handling.
- **Background timers get throttled** (browsers slow hidden tabs to once a minute); the engine must tick from something
  that isn't, and cap one step at 1 s.
- **Sleep keeps the connection alive sometimes:** a tick more than 3 s late must run a full clock burst even if the
  socket never dropped.
- **A missing runtime must not crash the app** (WebView2 on some Windows 10 PCs): check, explain, and keep local files
  working. A YouTube item that can't play on this device (no runtime, a player error, a bad link) must still send
  `item.ended` once, or the whole screen waits at its end ([[Reference-Playlist-and-Media]]).
- **One bad message must not end the connection:** skip a frame that doesn't parse (no `type`, a field of the wrong
  kind) and contain an exception thrown while handling one; otherwise the session looks connected but hears nothing
  ([[Reference-Protocol]]).
- **Volume boost is optional per platform:** Windows has it (up to 200% after a one-time yes); the web doesn't, by
  decision (owner, 2026-12-04), because a browser can only boost sources that allow audio processing. A new client may
  leave it out.

## Reference pages

| Page | What it covers |
|---|---|
| [[Reference-Protocol]] | HTTP endpoints, the WebSocket lifecycle, every message, errors and limits |
| [[Reference-Sync]] | Clock sync, the shared timeline, the engine's zones and every constant |
| [[Reference-Lobby-and-Screens]] | Identity, names, theatres, the lobby, create, join, invites, screen settings, leaving |
| [[Reference-Player-Layout]] | Every bar, button, shortcut and overlay, and where it sits |
| [[Reference-Playlist-and-Media]] | Items, adding, matching, drag and drop, resume, formats, links, YouTube |
| [[Reference-People-and-Roles]] | Viewers list, host and co-hosts, roles, permissions, moderation |
| [[Reference-Chat-and-Notices]] | Chat, GIFs, reactions, pop-ups, mute and hide, ready checks, notices and error texts |
| [[Reference-Subtitles-View-and-Storage]] | Subtitles, picture and sound, what is stored locally, diagnostics, versions |
| [[docs]] | The product specification these pages implement |
