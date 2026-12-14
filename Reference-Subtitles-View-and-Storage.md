# Reference: subtitles, picture and sound, local storage, diagnostics and versions

This page records, as implemented on 2026-12-03, everything a viewer's device does on its own: subtitles (parsing,
sources, sharing through the theatre, the per-item choice, timing and style, where lines are drawn); picture settings
(zoom, pan, aspect, fit) and how they map to the player; volume, mute, boost and audio tracks; the personal sync offset;
everything each client keeps on the device; the diagnostics log; versions, update checks and About; and the production
defaults switch (C-20.8). It describes the Windows client (`kino-enhanced-windows`, C# + WinUI 3 + libmpv), the web
client (`kino-enhanced-web`, TypeScript + React), and the theatre's shared-subtitle storage (`kino/theatre`). Where the
two clients differ, both are given. Where code and [[docs]] disagree, see [Differences from the spec](#10-differences-from-the-spec).
A new client (Android, Linux) should be buildable from this page plus [[Reference-Protocol]], [[Reference-Sync]] and
[[Reference-Player-Layout]].

Citations are `repo/path:line`, with repos `kino-enhanced-windows`, `kino-enhanced-web` and `kino` (the theatre).

**Android layout (2026-12-14 redesign, 0.6.0).** [[Reference-Android-Design]] has the Picture, Audio and Subtitles sheets (bottom sheets on a phone held upright, side sheets otherwise), and that they work alone too. The rules on this page are unchanged.

## Contents

1. [Subtitles](#1-subtitles)
   1. [Formats and parsing](#11-formats-and-parsing)
   2. [Sources on each client](#12-sources-on-each-client)
   3. [Sharing a file with the screen](#13-sharing-a-file-with-the-screen)
   4. [The viewer's choice per item](#14-the-viewers-choice-per-item)
   5. [Timing offset](#15-timing-offset)
   6. [Style](#16-style)
   7. [Where the lines are drawn](#17-where-the-lines-are-drawn)
   8. [The Subtitles panel: controls and texts](#18-the-subtitles-panel-controls-and-texts)
2. [Picture](#2-picture)
3. [Sound: volume, mute, boost, audio track](#3-sound-volume-mute-boost-audio-track) (3.4 tracks for everyone, 3.5 YouTube quality)
4. [Personal sync offset](#4-personal-sync-offset)
5. [The Picture and sound panel: order and texts](#5-the-picture-and-sound-panel-order-and-texts)
6. [Sync details and production defaults (C-20.8)](#6-sync-details-and-production-defaults-c-208)
7. [What each client stores locally](#7-what-each-client-stores-locally)
8. [Diagnostics log](#8-diagnostics-log)
9. [Versions, update checks and About](#9-versions-update-checks-and-about)
10. [Differences from the spec](#10-differences-from-the-spec)
11. [Possible bugs and Windows/Web inconsistencies](#11-possible-bugs-and-windowsweb-inconsistencies)
12. [Checklist for a new client](#12-checklist-for-a-new-client)

---

## 1. Subtitles

Subtitles belong to one playlist item, never to the playlist. They work on local files and links; Kino offers none for
YouTube items (the web; Android; Windows from 0.4.0, where the Subtitles button is disabled for them). Everything except a
shared file stays on the device.

### 1.1 Formats and parsing

Supported extensions on every part of the system: `.srt`, `.vtt`, `.ass`, `.ssa`. The format always comes from the
file name's extension, compared case-insensitively.

| Where | Rule | Source |
|---|---|---|
| Windows | `SubtitleFormats = ["srt", "vtt", "ass", "ssa"]`; `SubtitleFormatOf(path)` returns the lower-cased extension, or null. `.ssa` stays `"ssa"`. | `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:333-337` |
| Web | `subFormatOf(name)` returns `"srt"`, `"vtt"` or `"ass"`; `.ssa` maps to `"ass"`. | `kino-enhanced-web/src/core/subs.ts:11-17` |
| Theatre | Upload `format` must be one of `srt`, `vtt`, `ass`, `ssa` (lower-cased). | `kino/theatre/src/subs.ts:8,29-30` |

**Windows: libmpv parses and renders.** Files are added with `sub-add <path> select`; libmpv/libass handles every
format, including ASS positioning (`kino-enhanced-windows/src/Kino.Player/MpvPlayer.cs:188-192`). Since 0.5.0 libmpv
starts with `sub-ass-override=force` (`SubtitleStyle.MpvOptions`), so Kino's style ([§1.6](#16-style)) applies to
every text subtitle, ASS/SSA files and MKV tracks included, as on the web. **Why styling "didn't work" before (owner
report, 0.4.x):** with libmpv's default (`scale`) ASS/SSA subtitles, which most MKV tracks are, kept their own font,
colour, size, outline and box. It is set once as an option and never changed while playing: in libmpv 0.42, changing
`sub-ass-override` at runtime left SRT subtitles stuck in their old look (checked offscreen with `screenshot-to-file`).
Picture subtitles (PGS `hdmv_pgs_subtitle`, VobSub `dvd_subtitle`, DVB) can't be restyled; the flyout says so
(`SubtitleStyle.IsPictureCodec`). **Windows 0.6.0** (owner 2026-12-13): their **size and position** do change: Size
sets libmpv's `sub-scale` to `Size / 46` (46 is 1×; 20–90 is 0.43×–1.96×, around the picture's own centre) while a
picture track shows, and 1 for text (whose size is `sub-font-size`); `sub-pos` moves pictures as it moves text (100 = their
own place, lower values up by (100 − pos)% of the height). Checked offscreen in libmpv 0.42 with `sub-ass-override=force`
on a hand-made PGS track (`screenshot-to-file … subtitles`: 1.5× gave a 600 × 150 box for a 400 × 100 one, 0.5× and
`sub-pos=50` a 200 × 50 box 360 px higher); `sub-font-size` changes nothing for them. libmpv's
`current-tracks/sub/codec` is observed, so changing tracks re-applies it (`SubtitleStyle.MpvProperties(offset, picture)`,
unit `PlayerRulesTests`).

**Web: Kino parses and draws the lines itself** (`kino-enhanced-web/src/core/subs.ts`). The result is a list of cues
`{ start, end, text }` (seconds; lines separated by `\n`), sorted by start time (`subs.ts:89-92`).

Time values (`parseTime`, `subs.ts:19-25`), regex `^\s*(?:(\d+):)?(\d{1,2}):(\d{1,2})(?:[.,](\d{1,3}))?\s*$`:

| Input | Seconds |
|---|---|
| `01:02:03,456` (SRT) | 3723.456 |
| `01:02:03.456` / `02:03.456` (VTT, hours optional) | 3723.456 / 123.456 |
| `1:02:03.45` (ASS centiseconds) | 3723.45 (the fraction is divided by 10^digits) |
| anything else | NaN (the cue is dropped) |

SRT and WebVTT (`parseSrtVtt`, `subs.ts:36-49`):

1. A leading BOM (U+FEFF) is removed; `\r` is removed.
2. The text is split into blocks on blank lines (`\n\s*\n`).
3. In each block the first line containing `-->` is the timing line. Blocks without one are skipped. That drops the
   `WEBVTT` header, `NOTE`, `STYLE` and `REGION` blocks and SRT index lines.
4. Start = the text before `-->`; end = the first whitespace-separated token after it. VTT cue settings
   (`position:`, `align:` …) are dropped.
5. The text is the lines after the timing line, with all `<…>` tags removed (`<i>`, `<b>`, `<font>`, `<c.x>`,
   `<v Name>`; the voice name is lost) and only the entities `&amp; &lt; &gt; &nbsp;` decoded (`subs.ts:27-33`).
6. A cue is kept only if start and end are finite, `end > start`, and the trimmed text isn't empty.

ASS/SSA (`parseAss`, `subs.ts:52-86`):

1. `\r` removed; each line trimmed. A line starting `[` starts a section; only `[Events]` (case-insensitive) is read.
2. In `[Events]`, a `Format:` line gives the field order (lower-cased names). `Dialogue:` lines before a `Format:` line
   are dropped. `Comment:` and every other line type are ignored.
3. A `Dialogue:` line is split on commas; `start` and `end` come from their named fields; the text is every field
   from the `text` field on, re-joined with commas.
4. In the text: every `{…}` override block is removed; `\N` and `\n` become a line break; `\h` becomes a space.
5. Kept when start/end are finite, `end > start` and the text isn't empty.
6. Dropped: `[Script Info]`, `[V4+ Styles]` and all styling, positioning, layers, margins, effects, karaoke and
   vector drawings: since 2026-12-09 a `{\p1}` (or higher) block up to the next `{\p0}` (or the end) is removed with its coordinates.

Decoding (since 2026-12-09, `decodeSubtitles`, `core/subs.ts`): UTF-16 LE or BE by its byte-order mark; else UTF-8 when the bytes are valid UTF-8 (a UTF-8 BOM is dropped); else Windows-1252. Other code pages come out wrong. Before: `new TextDecoder()` (UTF-8) on the whole file (`kino-enhanced-web/src/ui/Subtitles.tsx:43`,
`ScreenView.tsx:319`). Files in other encodings are mis-decoded; there is no encoding detection on the web. libmpv on
Windows does its own detection.

Showing at time `t`: cues with `start <= t - offset < end`; several can show at once, joined with `\n`
(`subs.ts:94-98`, `Subtitles.tsx:68,80`).

**Size limits for your own file:** none on either client; the whole file is read. A web file that parses to zero cues
is refused with "No subtitle lines found in {name}." (`Subtitles.tsx:44`). Sharing has a limit ([§1.3](#13-sharing-a-file-with-the-screen)).

### 1.2 Sources on each client

| Source | Windows | Web |
|---|---|---|
| **Load a file…** | `FileOpenPicker`, starts in the Videos library, filter `.srt .vtt .ass .ssa` (`MainWindow.Subtitles.cs:171-182`). Becomes "Your file: {file name}" and is shown at once. Needs a loaded file ("Open a video first." otherwise). | Hidden `<input type="file" accept=".srt,.vtt,.ass,.ssa">` (`Subtitles.tsx:188-198`). Parsed at once; becomes "Your file: {name}" and is shown. |
| **Same-named file next to the video** | From 0.4.0 (C-17.2): offered as "Next to the video: {name}" after the shared files and before "Your file", never turned on by itself: the main player sets `sub-auto=no` (`MpvPlayer.cs:62`; the probe instance already did, `MediaProbe.cs:22`). Windows can read the video's folder, so it looks there itself (top level, `.srt .vtt .ass .ssa`), with the web's name rule; an exact name wins over one with a language, then by name (`Kino.Core/Media/SubtitleFiles.cs`, unit `SubtitleTests`). Only for a local file that is loaded (in a screen: the current item's mapped file). Choosing it makes it "Your file: {name}" for that item, and the offer goes (`MainWindow.Subtitles.cs:103-108`, `:135-157`). Before 0.4.0 libmpv's default `sub-auto=exact` loaded it as an unlisted external track. | Offered as "Next to the video: {name}", never turned on by itself (`ScreenView.tsx:326-327`, `Subtitles.tsx:162-176`). Browsers can't see neighbouring files, so the subtitle file must reach Kino with the video: dropped together, chosen together in the file picker, or in a picked folder (top level only: `webkitRelativePath` with at most 2 parts, `ScreenView.tsx:460`). Kino keeps every subtitle file it was given (a later file with the same name replaces it) (`player/controller.ts:332-340`). Only for local items with a mapped file. Playing alone: a subtitle file dropped with the video and named after it is offered the same way (`soloPick`, `core/solo.ts:50-56`). |
| **Embedded tracks** | Every non-external `sub` track from libmpv's `track-list`, as "In the file: {label}" (`MainWindow.Subtitles.cs:96-97`). Label = `title · LANG · codec` (empty parts skipped), or `Track {id}` (`MpvPlayer.cs:155-169`). | Since 2026-12-09 (C-17.4): the text tracks of a Matroska file (local items and files alone): codec `S_TEXT/UTF8`, `S_TEXT/ASCII`, `S_TEXT/ASS`, `S_TEXT/SSA`, `S_TEXT/WEBVTT`, `S_ASS`, `S_SSA` (bitmap ones, PGS and VobSub, aren't listed), as "In the file: {label}". Label (`trackLabel`, `core/mkv.ts`): name · language (English name of the code) · `forced`, empty parts and repeats skipped, or `Track {n}`. Choosing one reads the whole file for it in the background, cluster by cluster (`readTextTrack`), with the status `Reading the subtitles from the file… {n}%` (or `Couldn't read the subtitles from the file: {error}`); the cues are kept per file and track while the page is open. A frame is one cue from its time to time + BlockDuration; ASS/SSA frames drop the first 8 fields (ReadOrder … Effect) and get the ASS text cleanup; others the SRT tag and entity cleanup; zlib-compressed tracks are inflated. MP4 text tracks (`tx3g`, `wvtt`) aren't read. |
| **Shared by someone in the screen** | "Shared by {fromName}: {name}" for each shared file whose `itemId` is the current item (`MainWindow.Subtitles.cs:98-100`). | Same text (`Subtitles.tsx:151-161`). None when playing alone. |

Same-name rule on the web (`matchesVideo`, `subs.ts:100-106`): strip the last extension from both names and lower-case
them; they match when the bases are equal, or when the subtitle base with one trailing `.xx`, `.xxx`, `.xx-yy` or
`.xxx-yy` (letters only) removed equals the video base. `Film.srt`, `film.EN.srt`, `Film.pt-br.srt` match `Film.mkv`;
`Film.eng.forced.srt` and `Film.English.srt` don't. The first match in the kept list is offered.

**Android** (C-17.2, 2026-12-09; rules `core/.../media/Subtitles.kt` `BesideSubtitles`, `SubtitleChoices.options`;
`app/.../ui/screen/ScreenController.kt` `withoutSubtitles` / `keepBeside`, `player/FolderFiles.kt`,
`MediaController.kt` `setBeside`). The web's rule and texts: `Next to the video: {name}` after the shared files and
before `Your file`, never turned on by itself; choosing it reads the file as **Load a file…** does, so it becomes
`Your file: {name}` (and is shared when `Share with everyone` is ticked) and the offer goes. Only for a local item
whose file is loaded here. Android apps can't look next to a file they were given (a `content://` URI grants that one
file only), so the subtitle file must reach Kino with the video:
- picked together in **Open files…** or **Match my files…** (the picker also offers `application/x-subrip`,
  `text/vtt`, `text/x-ssa` and `text/x-ass` files; a provider that types `.srt` otherwise hides it there);
- in the folder of **Add folder…** or **Match a folder…** (top level, by extension `.srt .vtt .ass .ssa`);
- shared or opened with Kino together with the video (C-13.6).
Files are kept per screen (a later one with the same name replaces it; all forgotten on leaving). Only subtitle files
picked: `Subtitle files are offered under Subtitles when their video plays.` (6 s). **Choose file…** for one item and
playing alone take one video file, so they bring no subtitle file. libmpv's own `sub-auto` can't see next to a
`content://` file either.

### 1.3 Sharing a file with the screen

**Who:** the "Also share with viewers" check box is shown only with `subtitles.share` (Windows also needs a current
item) (`MainWindow.Subtitles.cs:113-114`, `Subtitles.tsx:116,199-204`). Sharing happens only at the moment a file is
loaded with the box ticked; an already loaded file can't be shared afterwards without loading it again. If the upload
fails, the file still shows for you.

**Upload** (both clients the same; `kino-enhanced-windows/src/Kino.Core/Net/TheatreApi.cs:35-45`,
`kino-enhanced-web/src/core/net.ts:157-168`):

1. Gzip the file's bytes (Windows `GZipStream`; web `CompressionStream("gzip")`).
2. If the gzip is over `MAX_SUBTITLE_BYTES = 1024 * 1024` (1 MiB), stop with a local error 413
   "subtitle file is too big (over 1 MB compressed)".
3. `POST /screens/<code>/subs?item=<itemId>&format=<format>&name=<file name>`, header
   `Authorization: Bearer <per-screen token>`, body = the gzip bytes. Timeout: web 20 s; Windows the shared `HttpClient`.
4. The reply (201) is the new `SubMeta`. Everyone, the sharer included, receives a `subs` message.

Only the file's name (`Path.GetFileName` on Windows, `File.name` on the web) and its contents are sent.

**Theatre rules** (`kino/theatre/src/subs.ts`, `kino/theatre/src/screen.ts:960-1011`):

| Rule | Value | Error (HTTP status, code) |
|---|---|---|
| Token | `Authorization: Bearer` + 16–128 hex chars (`subs.ts:53-57`); must be a member and not banned | 403 `forbidden` "missing token" / "join the screen first" |
| Permission (upload) | `subtitles.share` | 403 "you don't have permission: subtitles.share" |
| `item` | `^i[0-9]{1,9}$` and on the playlist | 400 "item must be an item id"; 404 "no such item" |
| `format` | `srt`, `vtt`, `ass`, `ssa` | 400 "format must be one of srt, vtt, ass, ssa" |
| `name` | control characters removed, whitespace collapsed, trimmed, 1–120 characters (`protocol.ts:245-253`) | 400 "name must be 1-120 characters" |
| Size | `MAX_SUB_BYTES = 1024 * 1024` compressed; checked from `Content-Length` and the body; body must not be empty | 400 "subtitle files must be at most 1 MB compressed" / "empty file" |
| Gzip | body starts `1f 8b` | 400 "upload must be gzip-compressed" |
| Per item | `MAX_SUBS_PER_ITEM = 20` | 400 "at most 20 shared subtitle files per item" |
| Per screen | `MAX_SUBS_PER_SCREEN = 100` | 400 "at most 100 shared subtitle files per screen" |

HTTP status mapping inside the screen: `forbidden` → 403, `not_found` → 404, others → 400 (`screen.ts:197-200`).

**Stored as** `SubMeta { id: "s<n>" (per-screen counter), itemId, name, format, size (compressed bytes), from (first 12
hex of the sharer's member key = their viewer id), fromName (their name then) }` in the screen's state, and the gzip
bytes under Durable Object storage key `sub:<id>` (`subs.ts:11-23`, `screen.ts:987-998`). The system message
`{name} shared subtitles: {file} (for {item name})` goes to chat (`screen.ts:1000`). Unsharing has no system message.

**Download:** `GET /screens/<code>/subs/<id>` with the same bearer token; members only. Reply: the gzip bytes,
`Content-Type: application/gzip`, `Cache-Control: private, max-age=86400` (`screen.ts:967-972`). Clients gunzip it
(Windows `GZipStream`, `TheatreApi.cs:48-58`; web `DecompressionStream("gzip")`, 20 s timeout, `net.ts:171-180`).

| | Windows | Web |
|---|---|---|
| When | When the shared file is chosen (or re-applied after a file load) | When chosen (`ScreenView.tsx:306-324`) |
| Cache | `%TEMP%\Kino\subs\<screen code>\<id>.<format>`, written once, never deleted (`MainWindow.Subtitles.cs:68-79`) | Parsed cues in memory, per id, for as long as the screen view is open |
| Format used | the shared `format` as the file extension, for libmpv | `srt`, `vtt`, `ass` as given; `ssa` is parsed as ASS; anything else as SRT (`ScreenView.tsx:316-318`) |
| On failure | Status line "Couldn't load the subtitles: {error}" | Toast "Couldn't load the subtitles: {message}" |

**Deleted** (`dropSubs`, `screen.ts:1004-1011`; each sends a new `subs` list to everyone):

- on `subs.unshare { id }` (id must match `^s[0-9]{1,9}$`, `kino/theatre/src/protocol.ts:394-396`);
- when its item is removed (`playlist.remove`, `screen.ts:566`);
- when the screen closes (`storage.deleteAll()`, `screen.ts:1109`).

**Who may unshare** (`screen.ts:495-506`): the sharer, always; anyone else needs `subtitles.share` and must outrank the
sharer (if the sharer is still a member; if not, `subtitles.share` alone is enough). Both clients show the unshare
button when the chosen shared file is yours or you have `subtitles.share`, and leave the rank check to the theatre; a
refusal comes back as an `error` notice (`MainWindow.Subtitles.cs:141-157`, `Subtitles.tsx:118,205-217`).

After a file disappears from `subs`, anyone showing it falls back to Off: Windows rewrites its choice and hides the
track (`MainWindow.Subtitles.cs:160-169`); the web treats a choice whose id is gone as Off (`ScreenView.tsx:217-218`)
and also sets Off at once when you press Stop sharing (`Subtitles.tsx:209-211`).

### 1.4 The viewer's choice per item

| | Windows | Web |
|---|---|---|
| Options | Off; In the file (track id); Shared (id); Your file (path) (`MainWindow.Subtitles.cs:17-21`) | Off; Embedded (track number, since 2026-12-09); Shared (id); Own (name + parsed cues) (`core/subChoice.ts`); "Next to the video" becomes Own when picked |
| Keyed by | the screen item id; when playing alone, the file's prefs key (`MainWindow.Subtitles.cs:30`) | the screen item id (`ScreenView.tsx:216,228`); when playing alone, the open file (`SoloPlayer.subChoice`, `player/solo.ts:22`) |
| Kept | in memory while the app runs; comes back when the item comes round again. Not saved to disk. | in memory while the screen view is open; alone, while the file is open (also while the lobby is shown). Not saved. |
| No choice yet | shows what libmpv selected (e.g. a default embedded track); the list highlights it if it is an embedded track, else "Off" (`MainWindow.Subtitles.cs:103-111`) | since 2026-12-09, the same idea: the file's first forced text track, else its first default one (Matroska's FlagDefault, which is on unless the file says otherwise), else Off (`effectiveSubChoice`, `core/subChoice.ts`). A chosen shared file that was unshared is Off; a chosen track the file doesn't have falls back to that default. Unit `test/subChoice.test.ts` |
| Own file per item | one; loading another replaces it (`_ownSubs[key]`) | one (held in the choice itself) |
| After a reload of the file | style, offset and choice are re-applied (external tracks vanish on reload) (`MainWindow.Subtitles.cs:40-44`) | n/a (Kino draws) |

The choice is never sent. A default or a lock chosen for everyone (feature `tracks.control`) comes first: §3.4.

### 1.5 Timing offset

Positive = lines appear later.

| | Windows | Web |
|---|---|---|
| Control | `NumberBox` "Timing offset (ms, + = later)", −10000 to 10000 ms, SmallChange 100, LargeChange 500, inline spin buttons (`MainWindow.xaml:681-683`) | Range slider −10 to 10 s, step 0.1, between `−` and `+` buttons (titles `0.1 s earlier`, `0.1 s later`; disabled at the ends) since 2026-12-09; label `Timing: {+x.x} s (+ = later)` (a real minus sign for negative values, `formatSubOffset`) |
| Stored value | whole ms (rounded) | seconds, rounded to 0.1 |
| Keyed by | the **video** file's prefs key (`_viewKey`) (`MainWindow.Subtitles.cs:46,200-207`) | the **subtitle file name** (own or shared); an embedded track counts as its own file: `{video item name}#{track number}` (`subOffsetName`, `core/subChoice.ts`) |
| Storage | `prefs.json` → `subtitleOffsets[<key>]`; removed when 0 | `kino.subOffset.<name>`; removed when 0 (`Subtitles.tsx:261-263`) |
| Read clamp | none beyond the NumberBox | ±10 s, rounded to 0.1 s, on save and on read (`clampSubOffset`, `core/subStyle.ts`); unreadable values are 0. Unit `test/subStyle.test.ts` |
| Disabled when | no file is loaded | no subtitle file is chosen: the slider and both buttons are disabled (since 2026-12-09) |
| Applied as | libmpv `sub-delay = ms / 1000` (`SubtitleStyle.cs:50`), so it also shifts embedded tracks | `t - offset` in `cuesAt` |

### 1.6 Style

Global (not per file), local only.

**Windows** (`kino-enhanced-windows/src/Kino.Core/Media/SubtitleStyle.cs`; controls `MainWindow.xaml:689-696`):

| Setting | Default | Range / options | Control |
|---|---|---|---|
| Font | `Segoe UI` | `Segoe UI`, `Arial`, `Verdana`, `Tahoma`, `Georgia`, `Consolas`, `Comic Sans MS`; blank → `Segoe UI` | ComboBox "Font" |
| Colour | `#FFFFFF` | White `#FFFFFF`, Yellow `#FFE34D`, Cyan `#7FE8FF`, Green `#8CF08C`, Pink `#FF9EDB` | ComboBox "Colour" (labels) |
| Size | 46 | 20–90 (libmpv `sub-font-size`, scaled to a 720-line video), step 1 | Slider "Size" |
| Outline width | 3 | 0–8, step 0.5 | Slider "Outline" |
| Outline colour | `#000000` | Black `#000000`, Dark grey `#404040`, Navy `#1A2A5A`, White `#FFFFFF`; anything not `#RRGGBB` → `#000000` (0.4.0, C-17.11, `SubtitleStyle.OutlineColours`) | ComboBox "Outline colour" (labels; disabled while the box is on) |
| Background box | off | on/off (box instead of outline) | ToggleSwitch "Background box" |
| Box opacity | 0.6 | 0–1, shown as 0–100 | Slider "Box opacity" |
| Vertical position | 100 | 0 (top) – 100 (bottom of the picture) | Slider "Position (100 = bottom)" |

libmpv properties set on every change and after every file load (`SubtitleStyle.cs:43-60`, `MpvPlayer.cs:198-201`);
numbers use invariant culture, format `0.###`; `AA` = round(opacity × 255) as two hex digits:

| Property | Box off | Box on |
|---|---|---|
| `sub-delay` | offset ms / 1000 | same |
| `sub-font` | font | same |
| `sub-font-size` | size | same |
| `sub-color` | colour | same |
| `sub-outline-color` (0.5.0; before, the deprecated alias `sub-border-color`) | outline colour | the box colour `#AA000000` |
| `sub-outline-size` (0.5.0; before, `sub-border-size`) | outline | max(2, outline) |
| `sub-back-color` | `#00000000` | `#AA000000` |
| `sub-border-style` | `outline-and-shadow` | `background-box` |
| `sub-pos` | position | same |

**Web** (since 2026-12-09, C-17.11: Windows' settings and options; `kino-enhanced-web/src/core/subStyle.ts`, panel and
layer in `src/ui/Subtitles.tsx`):

| Setting | Default | Range / options | Control |
|---|---|---|---|
| Font | `Default` (the page font) | `Default`, `Segoe UI`, `Arial`, `Verdana`, `Tahoma`, `Georgia`, `Consolas`, `Comic Sans MS`, each with CSS fallbacks for systems without it | Select "Font" |
| Colour | `#FFFFFF` | Windows' five: White `#FFFFFF`, Yellow `#FFE34D`, Cyan `#7FE8FF`, Green `#8CF08C`, Pink `#FF9EDB` | Select "Colour" (labels) |
| Size | 100 (%) | 50–250, step 10; font size `calc(clamp(14px, 3.2vmin, 34px) × size / 100)` | Slider `Size: {n}%` |
| Outline | 2 (CSS px) | 0–8, step 0.5. Drawn as 16 text shadows `width` px out in a circle, no blur; 0: a soft shadow `1px 1px 2px` in the outline colour at 80% | Slider `Outline: {n}` (disabled while the box is on) |
| Outline colour | `#000000` | Windows' four: Black `#000000`, Dark grey `#404040`, Navy `#1A2A5A`, White `#FFFFFF` | Select "Outline colour" (disabled while the box is on) |
| Background box | off | on/off: black at the box opacity, padding 2px 10px, radius 4px, no outline | Check box "Background box" |
| Box opacity | 0.65 | 0–1, shown 0–100%, step 5% | Slider `Box opacity: {n}%` (enabled only with the box) |
| Position | 100 | 0 (top) – 100 (bottom), step 1 | Slider `Position: {n} (100 = bottom)` |
| Weight, line height | 600, 1.25, centred, `white-space: pre-line` | no control | — |

Stored as JSON `{ font, colour, size, outline, outlineColour, background, boxOpacity, position }` under `kino.subStyle`
(`parseSubStyle`): each value is checked on read (unknown fonts and colours, out-of-range numbers fall back or are
clamped and rounded to their steps). The old web form `{ size, colour: "white" | "yellow", background }` reads as
White or Yellow with the new defaults for the rest. Unit `test/subStyle.test.ts`.

**Android 0.5.0** (core `media/SubtitleOptions.kt`, Windows' `SubtitleOptions` ported; `SubtitleStyle.isPictureCodec`):
the same three cases and reason texts in the Subtitles sheet (disabled controls, the reason under "Only on this device");
a picture track gets `sub-scale` = size / 46 (text tracks keep 1).

### 1.7 Where the lines are drawn

- **Windows:** libmpv draws them in the video window, at `sub-pos` (100 = bottom of the picture). In a window the
  player bars are separate rows above and below the video, so nothing covers the lines. In fullscreen the bottom bar is
  a popup over the video ([[Reference-Player-Layout]]); Kino doesn't move the subtitles up while it shows.
- **Web:** an absolutely placed band over the video box: `left: 5%; right: 5%; top: 5%; bottom: 7%`, `z-index: 3`; since 2026-12-09 the lines are placed in it by the style's position p: their top at p% of the band, moved up by p% of their own height (100 = their bottom at the band's bottom, 0 = their top at its top). Before: `bottom: 7%` only, centred,
  `pointer-events: none`, `aria-live="off"`. In fullscreen while the controls are shown (stage not `.idle`) it moves up
  to `bottom: calc(7% + 90px)`, above the controls, and its top to `calc(5% + 72px)`, below the top bar (`.subs-layer`, `.subs-place`). The layer follows the box, not the zoomed
  picture. Lines are re-read every 100 ms from the playback position (`Subtitles.tsx:61-72`). Not drawn for YouTube items
  (`ScreenView.tsx:660`).

### 1.8 The Subtitles panel: controls and texts

Opened from the Subtitles button in the bottom-right group ([[Reference-Player-Layout]]).

**Windows** — a flyout, width 320, scrolls past 560 px height (`MainWindow.xaml:665-701`). Button tooltip
"Subtitles: source, timing, look". Disabled during YouTube items (0.4.0, C-17.13; accessible name `Subtitles (not for YouTube videos)`, and an open flyout closes; `MainWindow.YouTube.cs:39-42`): YouTube's captions are in its own controls (Audio menu). In order:

1. Radio group header "Show": `Off` · `In the file: {label}` (each) · `Shared by {fromName}: {name}` (each, current item) · `Next to the video: {file name}` (0.4.0; hidden while that file is your file) · `Your file: {file name}`.
2. Row: button "Load a file…" · check box "Also share with viewers" (only with `subtitles.share` and a current item).
3. Button "Stop sharing this file" (only when the chosen shared file may be unshared), tooltip "Removes it for everyone; anyone showing it goes back to Off".
4. Status line (hidden until used).
5. "Only on this PC".
6. Timing offset NumberBox.
7. Row: Font · Colour.
8. Size · row: Outline · Outline colour (0.4.0; disabled while Background box is on) · Background box · Box opacity (enabled only while Background box is on, 2026-12-04) · Position (100 = bottom).

**Windows 0.6.0: only what applies is enabled** (owner 2026-12-13; `SubtitleOptions.For`, unit `PlayerRulesTests`): the
line after "Only on this PC" (`SubPictureHint`, secondary, polite live region) gives the reason. No subtitle track shown
(Off, or none chosen): timing and every look control disabled, "Turn on subtitles to change their timing and look." A
picture track: font, colour, outline, outline colour, background box and box opacity disabled; timing, Size (header
"Size (scales the pictures)") and Position enabled; "This subtitle track is made of pictures (as on Blu-ray and DVD), so
its font, colour, outline and box can't change. Its size and position can." Text: all enabled (outline colour not with
the box; box opacity only with it). YouTube: the button stays disabled as before. Updated when the flyout opens, when the
choice or style changes, and when libmpv's shown track changes.

The Windows Subtitles flyout starts with the title `Subtitles` and opens like Picture and sound: above its button, right-aligned, its height capped to the room above and scrolling ([[Reference-Player-Layout]] §8). The web card (`.subs-pop`) has the title `Subtitles` and a close icon button (`Close`); it closes on Esc or a press outside it and its button, and under 600 px it is a bottom sheet.

Status texts (`MainWindow.Subtitles.cs`): "Open a video first." · "Sharing…" · "Shared {file name} with everyone." ·
"Couldn't share: the file is over 1 MB compressed" (local 413) · "Couldn't share: {error}" · "Stopped sharing {name}." ·
"Couldn't load the subtitles: {error}".

**Web** — a card at `right: 12px; bottom: 96px; width: min(340px, 100% - 24px)`, `role="dialog"`,
`aria-label="Subtitles"` (`Subtitles.tsx:137-253`, `styles.css:1189-1198`). The button is disabled with title
"Subtitles: not for this item" when there is no item or it is YouTube, else titled "Subtitles: source, timing, look";
it is highlighted (class `on`, accent colour) while a choice other than Off is active (`ScreenView.tsx:975-983`). While the card (`.subs-pop`) is open, the fullscreen controls don't fade (`ScreenView.tsx:342`). In order:

1. Header "Subtitles" with a close button (✕, "Close").
2. Radio group (`aria-label="Show"`): `Off` · `In the file: {label}` (each text track, since 2026-12-09) · `Shared by {fromName}: {name}` · `Next to the video: {name}` (hidden while that file is your choice) · `Your file: {name}` (only while it is the choice).
3. Row: "Load a file…" · "Also share with viewers" (only with `subtitles.share`) · "Stop sharing" (title "Removes it for everyone; anyone showing it goes back to Off").
4. Status line.
5. "Only on this device".
6. (Since 2026-12-09) Timing row (`−`, slider, `+`) · Size slider · row: Font, Colour · row: Outline, Outline colour · row: Background box, Box opacity · Position slider. The reading status of an embedded track shows after the status line.

**Web, playing alone** (`SoloView.tsx:375-394`; the panel gets no session, `Subtitles.tsx:99,115-118`): the button is
always enabled, titled "Subtitles: source, timing, look"; the list has no shared files, and there is no "Also share
with viewers" and no "Stop sharing". Dropping one subtitle file on the player turns it on as "Your file: {name}"
(`SoloView.tsx:273-286`). Timing, size and colour work and are stored as in a screen.

Status texts: "Kino reads .srt, .vtt, .ass and .ssa subtitle files." · "No subtitle lines found in {name}." ·
"Shared {name} with everyone." · "subtitle file is too big (over 1 MB compressed)" · the theatre's error message ·
"Stopped sharing {name}.".

---

## 2. Picture

### 2.1 Settings, ranges and defaults

Same model on both clients (`kino-enhanced-windows/src/Kino.Core/Media/ViewSettings.cs`,
`kino-enhanced-web/src/core/view.ts:5-30`):

| Setting | Default | Range / options | Step | UI |
|---|---|---|---|---|
| Zoom | 1.0 (100%) | 0.5–4.0 (50–400%) | 5% (slider; the web also rounds to 0.05 on read) | slider 50–400 |
| Pan X, Pan Y | 0 | −1 to 1 (slider −100 to 100) | 1 | shown only while zoom > 100% |
| Aspect | `original` | `original`, `16:9`, `4:3`, `21:9`, `2.35:1`, `1:1` (label "Original" for the first) | — | drop-down "Aspect" |
| Fit | Fit | Fit, Fit width, Fit height, Stretch, Fill (crop) | — | drop-down "Fit" |

Fit values: Windows enum `FitMode { Fit, FitWidth, FitHeight, Stretch, Fill }`; web strings `fit`, `fitWidth`,
`fitHeight`, `stretch`, `fill`. Unknown aspect → `original`; unknown fit → `fit` (web) / enum default (Windows).

Windows: when zoom ≤ 100% the pan is saved as 0 (`MainWindow.Player.cs:96-105`). Web: pan keeps its value but the
sliders hide.

### 2.2 Defaults, "Remember for this file only", reset

Settings are either the device's **defaults** or a **per-file override**.

| | Windows | Web |
|---|---|---|
| File key | a link: the URL as-is (anything containing `://`); a file: `Path.GetFullPath(path).ToLowerInvariant()` (`LocalPrefs.cs:47-48`) | `mediaKey(item)`: a local item `"{name}\|{round(duration)}"` (empty after `\|` when unknown); otherwise `item.url ?? item.id` (`resume.ts:17-20`) |
| Which applies | the override if one exists, else the defaults; clamped (`LocalPrefs.cs:50-51`) | same (`view.ts:97-101`) |
| A change is saved to | the override if the box is ticked or one exists, else the defaults (`MainWindow.Player.cs:66-73`) | the override when ticked, else the defaults (`view.ts:104-110`) |
| Tick "Remember for this file only" | copies the current settings into an override | saves the current settings as the override |
| Untick | deletes the override; the defaults show again (`MainWindow.Player.cs:114-121`) | **saves the current settings as the defaults** and deletes the override |
| "Reset to defaults" | deletes the override **and** resets the defaults to Kino's (zoom 100%, centred, Original, Fit, sync offset 0) (`MainWindow.Player.cs:123-130`) | with an override: deletes it, the defaults show; without: deletes the defaults (Kino's show) (`view.ts:116-120`). Disabled when the view is Kino's default and there is no override (`ScreenView.tsx:1228`). |
| Tick box disabled | with no loaded file | n/a (the panel isn't shown without an item) |
| Applies to YouTube | no (YouTube is a separate WebView2 player; libmpv settings don't reach it) | no: the picture part of the panel is hidden for YouTube items (`ScreenView.tsx:194,724`) |
| Personal sync offset | **part of the view settings** (defaults or per file) | separate, global ([§4](#4-personal-sync-offset)) |

### 2.3 How it maps to the player

**Windows / libmpv** (`MpvPlayer.cs:127-138`, `ViewSettings.cs:40-64`), applied after each file load and whenever the
video area changes size (`MainWindow.xaml.cs:98-102`):

| Property | Value |
|---|---|
| `video-zoom` | log2(zoom): 0 = 100%, 1 = 200%, −1 = 50% |
| `video-pan-x`, `video-pan-y` | PanX, PanY as given (libmpv's unit: a fraction of the scaled video's size; positive moves the picture right/down) |
| `video-aspect-override` | `no` for Original (0.6.2; `-1` before, which libmpv 0.42 accepts but warns is deprecated, checked offscreen: `no` gives the file's own aspect back after a ratio), else the ratio string (`16:9`, `2.35:1` …) |
| `keepaspect`, `panscan` | from the fit mode, the picture's aspect (the override if set, else `video-params/aspect`, else 16:9) and the video area's width/height (16:9 if unknown) |

| Fit | `keepaspect` | `panscan` |
|---|---|---|
| Fit | yes | 0 |
| Fill (crop) | yes | 1 |
| Stretch | no | 0 |
| Fit width | yes | 0 if picture aspect ≥ area aspect (already fills the width), else 1 |
| Fit height | yes | 1 if picture aspect ≥ area aspect, else 0 |

**Web** (`view.ts:51-81`, `ScreenView.tsx:1277-1303`): the `<video>` gets `position: absolute; object-fit: fill` and a
computed box inside the video box (`w × h`), recomputed on box resize (`ResizeObserver`) and on the video's `resize` and
`loadedmetadata` events. With `va` = the override ratio, else `videoWidth / videoHeight`, else 16/9:

| Fit | Box width × height |
|---|---|
| Fit | `bw = min(w, h·va)`, `bh = bw / va` |
| Fill | `bw = max(w, h·va)`, `bh = bw / va` |
| Fit width | `bw = w`, `bh = w / va` |
| Fit height | `bh = h`, `bw = h·va` |
| Stretch | `bw = w`, `bh = h` |

Then `bw, bh *= zoom`; overhang `overX = max(0, (bw − w)/2)` (same for Y); `left = (w − bw)/2 − panX·overX`,
`top = (h − bh)/2 − panY·overY`. So pan moves the picture by at most its overhang, and positive pan shows more of the
right/bottom (the picture moves left/up). Windows moves the opposite way and by a different unit
([§11](#11-possible-bugs-and-windowsweb-inconsistencies)).

---

## 3. Sound: volume, mute, boost, audio track

### 3.1 Volume and mute

| | Windows | Web |
|---|---|---|
| Range | 0–200 (%) slider, width 100 (`MainWindow.xaml:639-641`); above 100 only after the boost is accepted | 0–1 slider, step 0.05 (`ScreenView.tsx:934-946`) |
| Slider step | 1 | 0.05 |
| Keys ↑ / ↓ | ±5 (`Shortcuts.VolumeStep = 5`); ↑ stops at 100, or 200 once boost is accepted; doesn't unmute (`MainWindow.Chrome.cs:545-548`) | ±0.05 (`VOLUME_STEP`, `core/shortcuts.ts:22`), rounded to 0.01; ↑ unmutes; ↓ to 0 mutes (`ScreenView.tsx:395-402`) |
| Mute | button and M; libmpv `mute`; not saved | button and M; `video.muted`; not saved. While muted the slider shows 0; moving it unmutes unless it lands on 0 |
| Icon | `VolumeMuted` if muted or ≤ 0, `VolumeLow` below 50, else `VolumeHigh`; tooltip "Mute (M)" / "Unmute (M)" (`MainWindow.Chrome.cs:197-204`) | `volumeMuted` if muted or 0, `volumeLow` below 0.5, else `volumeHigh`; title "Mute (M)" / "Unmute (M)" |
| Player | libmpv `volume` in percent, `volume-max=200` (`MpvPlayer.cs:54,116`) | `video.volume` |
| YouTube | `min(100, volume)`; mute passed through (`MainWindow.Player.cs:150,171`, `YouTubePlayer.cs:138-139`) | `round(clamp(volume, 0, 1) × 100)`, `mute()`/`unMute()` (`player/youtube.ts:178-183`) |
| Saved | `prefs.json` → `volume` (default 100), written with the next prefs save (resume timer every 5 s while playing, or on close) (`MainWindow.Player.cs:151`, `MainWindow.xaml.cs:113-120`). Launch option `--volume 0-200` overrides it (`MainWindow.xaml.cs:64`). | `kino.volume` on every `volumechange`: the value rounded to 0.01, or removed when ≥ 1 (`view.ts:124-133`); read clamped to 0–1, default 1 |

### 3.2 Volume boost (Windows only)

**Windows 0.6.0** (owner 2026-12-13, `VolumeRules`, `MainWindow.Volume.cs`, unit `PlayerRulesTests`): the yes lasts this
session only; `boostAccepted` is still read from old prefs but no longer used, since "never asked again" was why the
owner saw no warning when crossing 100. Title `Boost the volume above 100%?`, body `Above 100% can distort the sound and,
with headphones or earphones, harm your hearing or your speakers. Turn your system volume down first.`, buttons `Boost
anyway` (sets the value dragged to, 105–200 on the 5% grid) and `Keep at 100%` (accent). Kino starts at min(saved,
100). The slider marks the boost zone, the wheel and ↑/↓ stop at 100 until a yes; [[Reference-Player-Layout]] §7. The text
below is 0.5.0's.

Dragging the slider above 100 before the boost was accepted puts it back to 100 and opens a flyout on the slider
(`MainWindow.Player.cs:136-160`, texts `MainWindow.xaml:643-653`):

| Part | Text |
|---|---|
| Title | Boost volume above 100%? |
| Body | Going above 100% can distort the sound and, at high levels, damage your hearing or speakers. Turn your system volume down first. |
| Accept (accent) | Allow up to 200% |
| Decline | Not now |

"Allow up to 200%" saves `boostAccepted: true`, closes the flyout and sets the volume to 120. "Not now" closes it; the
flyout comes again the next time. Once accepted it is never asked again (no UI resets it). YouTube stays at 100% at
most. The web has no boost, by decision (owner, 2026-12-04): its volume stops at 100%.

**Android 0.5.0** (core `media/VolumeRules.kt`, a port of Windows' `VolumeRules`; `MediaController`, unit
`VolumeAndSubtitleOptionsTest`): the same rules and texts. The yes lasts until the process ends (a static flag); at start
the saved `boostAccepted` is reset and the volume brought to at most 100. The question is an AlertDialog with `Keep at
100%` as the tonal (safe) button and `Boost anyway` (sets the value dragged to, 105–200 on the 5% grid). A keyboard's
↑ / ↓ steps 5% and stops at 100 without the yes (`nudgeVolume`). The Audio sheet's slider marks the boost zone (a 2 × 12
dp tick at 100%, the track past it in the caution colour at 60%) and the value reads `150% (boost)` in the caution
colour. Up to 0.4.2 Android asked once for ever, as Windows 0.5.0.

### 3.3 Audio track

- **Windows 0.6.0:** the **Audio** flyout (sound-wave icon; [[Reference-Player-Layout]] §9): a `Track` radio group with the
  same labels (disabled with one track, "No audio track." with none; choosing sets `aid`), for YouTube the switch
  "YouTube's own controls (quality, captions)", then the personal sync offset (§4, moved from Picture and sound) and what
  boost means.
- **Windows 0.6.1:** `aid` and `sid` go back to `auto` for every file (per-file `loadfile` options): a track picked in one
  file used to stay picked for the next, which then had **no sound** when it had no track with that id. A track the file
  doesn't have is never selected; the item's pick comes back when its file loads again (only if it has it); `Switching
  the audio track…` (and `Loading the subtitles…` in Subtitles for a subtitle file) shows until libmpv's track list has
  it. Every change is sent to libmpv asynchronously, so the window never waits for it (it froze on links). The sound
  output falls back to WASAPI, then libmpv's default, then says so ([[Reference-Player-Layout]] §9).
- **Windows up to 0.5.0:** the Audio track button (tooltip "Audio track") opens a menu (`MainWindow.Chrome.cs:210-236`). One radio
  item per libmpv `audio` track, label `title · LANG · codec · {n} ch` (empty parts skipped) or `Track {id}`, the
  selected one checked; items are disabled when there is only one track; "No audio track" (disabled) when there are
  none. Choosing sets libmpv `aid`. Not saved; not sent. During YouTube items the menu holds only the toggle
  "Show YouTube's controls (quality, captions)".
- **Web:** the button is disabled with title "Audio track: browsers don't list a file's audio tracks yet (WEB-12.P4)". A rewrapped MKV ([[Reference-Playlist-and-Media]], C-15.4) plays its default audio track if this browser can, else the first that it can; Chromium playing an MKV itself plays only its first audio track.
  During YouTube items it is replaced by a gear button titled "YouTube's own controls on this device: its gear sets the
  quality (YouTube doesn't let other sites set it)" (`ScreenView.tsx:955-974`).
- **YouTube played natively** (spec 2026-12-13, [[docs]] §15.6; Windows 0.7.0): the Audio panel lists YouTube's audio
  languages like a file's tracks (automatic choice: the one YouTube marks as original, else the first) and has no
  "YouTube's own controls" switch; that switch is there only while an item plays in the IFrame player (fallback).
  Windows 0.7.0: the languages are libmpv's tracks of the `edl://` address ([[Reference-Playlist-and-Media]] §14.6),
  labelled `{YouTube's name} · {LANG}` (no codec or channels); switching sets `aid` and keeps the position.

- **Android 0.5.0:** the **Audio** sheet (the wave icon): the tracks (labels as Windows; the one playing ticked; a tap on it
  does nothing and the sheet stays open, Windows 0.6.2), the tracks-for-everyone lines and part (§3.4), the personal sync
  offset (with Windows' "Plays you a little later (+)…" text), then the volume, mute and what the boost means. For
  YouTube's own player (the fallback) only `YouTube's own controls (quality, captions)`. A track picked for an item comes
  back when that item plays again.

### 3.4 Tracks for everyone (feature `tracks.control`)

Spec [[docs]] §13.8 (owner decision 2026-12-13). The theatre side is live (feature `tracks.control`, message
`item.tracks`, `Item.tracks`: [[Reference-Protocol]] §7.5 and §9.2); **Windows 0.7.0** implements it (notes at the end
of this section); the web and Android not yet. These are the rules every client follows.

**Describing a track (the setter's client).** For the item's audio or subtitle tracks *that come with the video*
(inside the file, or delivered with the link or by YouTube; not a file someone added, not a shared subtitle file):

| Field | From | Rule |
|---|---|---|
| `index` | the track's position among those tracks of its kind, in the player's order, from 1 | always |
| `lang` | the track's language tag (libmpv `track-list/N/lang`; the web: the header's language; YouTube: its language code) | left out when empty or `und` |
| `title` | the track's title (libmpv `title`; YouTube: its name for the track) | left out when empty; at most 100 characters (cut) |
| `codec` | libmpv `codec` (e.g. `aac`, `eac3`, `subrip`, `hdmv_pgs_subtitle`); the web: the header's codec | left out when unknown; at most 32 of `A-Z a-z 0-9 . _ + -` |
| `channels` | audio only: libmpv `demux-channel-count`; the web: the header's channel count | left out when unknown |
| `forced` | subtitles only: libmpv `forced` | left out when unknown |

Libmpv's `external` tracks are never sent, except YouTube's captions and audio in native playback (libmpv adds them as
external tracks, but they come with the video): those count, in yt-dlp's order.

**Applying (every client).** Keep, per item id and part (`audio`, `subtitle`): `applied` (the last `rev` applied) and
the viewer's own pick with the `rev` it was made under. All in memory for the session.

```
onItemLoaded(item):                       # also after a reconnect or a reload of the same file
  for part in [audio, subtitle]:
    p = item.tracks?.[part]
    if p == null: use the own pick if there is one, else the automatic choice
    else if own pick exists and own.rev == p.rev and allowed(p, own.track): use it
    else if p.default != null: m = match(p.default); if m: select m else keep automatic + note "no match"
    else (lock only): keep the current track if allowed, else select the first allowed entry that matches
    applied[item.id][part] = p?.rev

onPlaylistOrItem(items):                  # every `playlist` and `item` message
  it = the loaded item in items
  for part: p = it.tracks?.[part]
    if p != null and p.rev > applied[it.id][part]: apply as above, ignoring the own pick; show the notice
    if p == null and applied had a rev: forget the lock (keep the current track); applied = null
```

Notices (toast, 4 s): `{by} chose the audio track for everyone: {label}`, `{by} chose the subtitles for everyone:
{label}` (or `Off`), `{by} limited the audio tracks; switched to {label}` (lock only, when the track had to change), and
the no-match texts of [[docs]] §13.8. No notice for the setter's own change.

**Matching** (`match(R)` over this device's tracks of that kind that come with the video):

```
norm(tag)   = primary subtag, lower case; ISO 639-2 (B or T) → ISO 639-1 where one exists; und/mul/zxx/"" → none
candidates  = R.lang ? tracks where norm(lang) == norm(R.lang)
                       or, if there are none, tracks with no language and title ≈ R.title
            : R.title ? tracks with title ≈ R.title          # ≈: case-insensitive, whitespace runs collapsed, trimmed
            : tracks with index == R.index
score(t)    = 4·[title ≈] + 2·[codec equal, case-insensitive] + 2·[channels equal] + 1·[forced equal]
              + 1·[full lang tag equal, case-insensitive, after norm of the primary subtag] + 1·[index equal]
              (a term counts only when both sides have the field)
match(R)    = "off" if R == "off"; else the highest score, ties → lowest index; none → no match
allowedSet  = ∪ match(e) for e in allowed (+ Off if "off" in allowed); empty → the lock doesn't apply here
```

ISO 639-2 → 639-1: use the standard table (e.g. `eng en`, `jpn ja`, `ger/deu de`, `fre/fra fr`, `spa es`, `ita it`,
`por pt`, `rus ru`, `chi/zho zh`, `kor ko`, `hin hi`, `tam ta`, `tel te`, `ara ar`, `dut/nld nl`, `swe sv`, `pol pl`,
`tur tr`, `per/fas fa`, `gre/ell el`, `cze/ces cs`, `rum/ron ro`, `hun hu`, `heb he`, `tha th`, `vie vi`, `ind id`,
`may/msa ms`).

**Showing it.** Audio and Subtitles panels, under the track list:
- `For everyone: {label} (chosen by {by})` when a part has a default; `Viewers may choose: {labels}` with a lock.
- With a lock, the tracks outside it are disabled, tooltip `Locked by {by}`; Off only if allowed. A subtitle lock also
  disables `Load a file…`, `Your file`, `Next to the video` and the shared files (the host can unlock).
- Holders of `tracks.control` aren't held by the lock on their own device; they see `Locked for viewers`.
- Label: `title · LANG · codec · {n} ch` (empty parts left out; LANG upper case), `· Forced` for forced subtitles, or
  `Track {index}`.

**Setting it** (only with `tracks.control` in your own `permissions`, the theatre listing `tracks.control`, and an item
whose tracks this device knows): a `For everyone` part in the Audio and Subtitles panels: `Default for everyone`
(`No default`, each track, `Off` for subtitles), `Viewers may choose` (`Any track` / `Only these`, then a check box per
track and `Off`), `Apply to everyone` (sends `item.tracks` with that part, and selects the default here too) and `Let
everyone choose` (sends `null` for the part). The default must be among the checked tracks (the client checks it, so
the theatre's error never shows). Theatre errors show under the part.

**Windows 0.7.0** (`Kino.Core/Media/TrackMatch.cs`, `TrackPolicy.cs`, `Kino.App/MainWindow.Tracks.cs`; units
`TracksForEveryoneTests` and `TrackVectorTests`, which run the main repo's `protocol/track-vectors` (C-12.18)):
- Known tracks: libmpv's non-external tracks of the kind in id order (index 1…); natively played YouTube: the audio
  languages (libmpv's tracks of the `edl://` address, described by language and name only) and yt-dlp's caption list.
- Applied once per load when the track list is known (also after a reload: a quality change, a retry, a reconnect), before
  the viewer's earlier audio pick is put back (a default replaces it); on every `playlist` and `item` message the loaded
  item's part (from whichever carries the higher `rev`) goes through `OnUpdate`. The setter's own change (its `by` is
  this viewer's name and they sent that part in the last 15 s) gives no notice. Notices are the normal 4 s toast; notes
  stay in the panel. Own picks (a click in either list, `Load a file…`) are recorded with the applied `rev`.
- Applying never selects the track already playing (0.6.2); a subtitle default selects the embedded track (files) or
  fetches the caption (YouTube); Off turns subtitles off. Nothing is applied in YouTube's own player.
- Matching details as above; the language-tag table is ISO 639-2 B and T → 639-1 for every 639-1 language.
- Roles and overrides: `Choose tracks for everyone` in the Screen group (after `Share subtitles`); saving keeps
  permissions Windows doesn't know (`Permissions.KeepUnknown`).

**The web.** It can't switch audio tracks (Safari only; not used): it shows the audio part as information, `For
everyone: {label} (chosen by {by}). This browser plays the file's default audio.`, and never changes audio. The
subtitle part applies to its embedded text tracks (§1.4). A web host may set parts only for files and links whose
header the web has read (MP4, MOV, MKV, WebM track lists: [[Reference-Playlist-and-Media]] §12.2), never for YouTube
items. YouTube items in the IFrame player (web or fallback) show the parts as information only.

**Android 0.5.0** (core `media/TrackMatch.kt`, `TracksForEveryone.kt`; `MediaController`, `TracksUi.kt`; units
`TracksForEveryoneTest` and `TrackVectorTest`, which replays `protocol/track-vectors`; Robolectric `TracksForEveryoneUiTest`):
these rules as written. "Come with the video" is libmpv's non-external tracks, plus, while YouTube plays natively, the
external tracks libmpv reads from links (YouTube's captions and audio languages; `MediaTrack.remote`). The applying
runs when the item's file loads and on every `currentItem` change of the loaded item; notices are timed (the screen's
notice stack). The For everyone part sits under the track list in the Audio and Subtitles sheets; the editors' tri-state
lists include `tracks.control` ("Choose tracks for everyone") and keep permissions Android doesn't know when saving.

### 3.5 YouTube quality (feature `youtube.quality`)

Spec [[docs]] §15.6. Theatre side live (`ScreenInfo.youtubeQuality`, `settings.update` field; [[Reference-Protocol]]
§7.9, §9.4); **Windows 0.7.0** (`Kino.Core/Media/YouTubeQuality.cs`, `MainWindow.YouTubeNative.cs`); web and Android not yet.

- Values: 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320 or `auto`; default 1080; absent on older theatres → 1080.
- Native playback picks with yt-dlp format `bv*[height<=H]+ba/b[height<=H]/wv*+ba/w` (H = the cap); `auto` → H = the
  height of the display the window is on, rounded up to the next value of the list.
- The viewer's own choice, in the Picture panel during YouTube items: `Quality` drop-down with `Screen default ({n}p)`
  (or `Screen default (Auto)`), `Auto (this device decides)` and every height the video has, highest first; 2160 reads
  `2160p (4K)`, 4320 `4320p (8K)`. Status line and the player bar's tooltip: `Quality: 1080p (screen default)`,
  `Quality: 720p (your choice)`, `Quality: 720p (the highest this video has)`, `Quality: Auto (1440p)`.
- Kept on the device (Windows and Android preferences key `youtubeQuality`: `screen`, `auto` or a height) for every
  screen and video, until `Screen default` is chosen.
- A change reloads the stream at the shared position (the sync engine catches up; no notice).
- Settings pages (Windows, Android, web) get `YouTube quality` with the values above (`Auto`, `144p` … `4320p (8K)`),
  only where the screen info has `youtubeQuality`; sent only when changed. The web's adds: `For Kino on Windows and
  Android. In browsers, YouTube chooses the quality.`
- Windows 0.7.0: Auto's height is the height in pixels of the display the window is on (`DisplayArea`, nearest); a
  stored height the video doesn't have stays the choice and is listed as itself; `Quality: 240p (the lowest this video
  has)` when nothing is that small. A change reloads only if another video format would play (`start=` at the screen's
  position; the links are asked for again when the answer is over 3 h old); the screen's change does the same when a
  `screen` message arrives.

- **Android 0.5.0** (core `YouTubeQuality.kt`, `YouTubeStreams.kt`; `YouTubeQualityUi.kt`; unit and Robolectric
  `YouTubeQualityTest`): these texts; the preference key `youtubeQuality` in the profile's player preferences; `auto` is
  the display's shorter side in pixels (its height in landscape) rounded up to the next step. The choice (§15.6 format rule) is
  NewPipe Extractor's streams: the tallest picture at most H, then H.264, VP9, AV1, then ≤ 60 fps, then bitrate, DASH
  video-only before muxed; nothing that small: the smallest. The Screen settings field shows only where the theatre's
  screen info has `youtubeQuality` (and for whoever may change settings).

---

## 2a. HDR (Windows 0.6.0)

Owner request 2026-12-13 (`Kino.Core/Media/Hdr.cs`, `Kino.Player/DisplayHdr.cs`, `MainWindow.Hdr.cs`, unit `PlayerRulesTests`).
libmpv renders with `vo=gpu-next` (gpu-api: its default, Direct3D 11 on Windows). In libmpv 0.42 `target-colorspace-hint`
defaults to `auto`: on D3D11 it sets the swap chain's colour space from the display's parameters, so on a display with
Windows' "Use HDR" on, HDR video is output as HDR10 (passthrough with the display's capabilities, `target-colorspace-hint-mode=target`).
Kino keeps `auto` for **HDR on** (`yes` would force the hint even when the display's parameters aren't known) and sets
`no` for **HDR off**: an SDR swap chain, so gpu-next tone-maps the picture to SDR with its default tone mapping. Both are
set as properties at run time (checked: libmpv 0.42 takes both, return 0) and logged.

- **The video:** `video-params/gamma` `pq` → HDR10, `hlg` → HLG, the video track's `dolby-vision-profile` present → Dolby
  Vision (it wins; profile 5 has no HDR10 base), anything else → SDR, nothing yet → unknown (`Hdr.Detect`). `video-params/gamma`
  is observed, so it's read again when a new picture starts.
- **The display:** DXGI: the output whose `HMONITOR` is the window's (`MonitorFromWindow`, nearest), its
  `IDXGIOutput6::GetDesc1().ColorSpace` = `DXGI_COLOR_SPACE_RGB_FULL_G2084_NONE_P2020` (12) means Windows' HDR is on; any
  failure (no DXGI 1.6, a remote session) means off. Read at start, when the window moves to another monitor
  (`AppWindow.Changed`, compared by `HMONITOR`), and every 5 s while an HDR video is loaded (Windows' HDR switched); a few
  milliseconds each. **0.6.2** (the owner's fullscreen hitches; `Kino.Core.Media.HdrChecks`, unit `Fixes062Tests`): read on
  the thread pool, never the UI thread, one read at a time (a request during one reads once more after it); asked at
  start, when the window's monitor changes, when Windows says the display's colour changed
  (`Microsoft.Graphics.Display.DisplayInformation.CreateForWindowId(...).AdvancedColorInfoChanged`: HDR switched, another
  display), when an HDR video starts, and every 30 s (`HdrChecks.FallbackSeconds`) while one is loaded in case that event
  never comes.
- **The Picture panel** ([[Reference-Player-Layout]] §8): the format line; the HDR switch only for an HDR video on an HDR
  display; the reason line. The choice is global (prefs `hdr`, default on).
- **Log** ("hdr" lines in the diagnostics): the display's HDR on or off when it changes, and 2 s after an HDR video starts or
  the switch changes, what libmpv reports: `video-params` gamma and primaries, the Dolby Vision profile, `current-vo`,
  `video-target-params` gamma and primaries, and the hint.
- Not checked on an HDR display by the developer (none at hand): the release checklist has the hand check.

**Android:** no HDR switch (C-16.8 skipped). libmpv on Android renders with `vo=gpu` on OpenGL ES through a Surface
(`gpu-context=android`), which has no HDR output path in mpv (no colour-space hint to the display as D3D11 has); an
HDR video is tone-mapped to SDR by libmpv. The Picture sheet shows no format line either.

## 4. Personal sync offset

A local nudge so this device plays at a shifted point of the shared timeline (for output delay such as Bluetooth
headphones). Never sent.

| | Windows | Web |
|---|---|---|
| Range | −2000 to 2000 ms, rounded to whole ms (`ViewSettings.cs:23-27`) | same (`ScreenView.tsx:1005-1033`) |
| Control (Windows 0.6.0: in the Audio flyout) | `NumberBox` "Personal sync offset (ms)", SmallChange 50, LargeChange 250, inline spin buttons, tooltip "Positive plays later, e.g. +200 for Bluetooth headphones" (`MainWindow.xaml:741-744`); disabled outside a screen | slider step 10, buttons "−50", "+50", "Reset" (disabled at 0); value shown as `{+n} ms`; the Picture and sound button shows ` +n` next to its icon when not 0. Not shown when playing alone: the panel says "The personal sync offset is only for screens." |
| Stored | inside the view settings: `defaults.syncOffsetMs` or `perFile[<key>].syncOffsetMs` | `kino.offsetMs` (removed when 0), global |
| Applied | `SyncEngine.PersonalOffsetMs` set from the file's view settings whenever they are applied (`MainWindow.Player.cs:58-64`) | `engine.personalOffsetMs` from storage when the screen view opens, and on each change (`ScreenView.tsx:107-108`) |

The engines use it identically (`kino-enhanced-windows/src/Kino.Core/Sync/SyncEngine.cs:147,174-176,189`,
`kino-enhanced-web/src/core/sync.ts:301,324-325,342`): `expected = expectedAt(anchor, now) + offset / 1000`; while a
scheduled start is pending the player waits at `anchor.position + offset`; while paused it holds at `anchor.position`
(no offset). So a positive value keeps this device that far *ahead* on the media timeline, which makes its sound arrive
earlier. Details: [[Reference-Sync]].

---

## 5. The Picture and sound panel: order and texts

**Windows 0.6.0** (owner 2026-12-13): split in two. **Picture** (tooltip "Picture: zoom, aspect, fit, HDR"): "Only on this
PC", the format line and HDR switch (§2a), zoom, pan, aspect, fit, "Show sync details over the video", "Remember for this file
only", "Reset to defaults". **Audio** (tooltip "Audio: track, sync offset, boost"): the tracks, the personal sync offset
(same control, enabled in a screen, with "Plays you a little later (+) or earlier (−) than the others, e.g. +200 for Bluetooth
headphones.") and the boost text (§3.2, §3.3); [[Reference-Player-Layout]] §8–9. The list below is 0.5.0.

**Windows** — flyout from the Picture and sound button, width 300, tooltip "Picture and sound: zoom, aspect, fit, sync
offset" (`MainWindow.xaml:714-751`):

1. "Only on this PC"
2. Slider "Zoom" (50–400, step 5)
3. Row (only while zoom > 100%): "Pan ↔" · "Pan ↕" (−100 to 100)
4. Row: "Aspect" · "Fit"
5. "Personal sync offset (ms)"
6. Check box "Show sync details over the video"
7. Check box "Remember for this file only"
8. Button "Reset to defaults"

**Web** — pop-up card (`.offset-pop`, `role="dialog"`, `aria-label="Picture and sound"`), button title "Picture and
sound: zoom, aspect, fit and personal sync offset", highlighted while the offset isn't 0 or the picture isn't Kino's
default (`ScreenView.tsx:1035-1101,1159-1235`):

0. Title "Picture and sound" (2026-12-04; closes on Esc or a press outside, [[Reference-Player-Layout]] §8).
1. Picture part (files and links only): "Zoom" with `{zoom}%`; zoom slider (`aria-label="Zoom in percent"`); while
   zoom > 100%: "Pan left–right" · "Pan up–down"; row "Aspect" · "Fit"; row "Remember for this file only" ·
   "Reset to defaults"; "Only on this device. Unless remembered for this file, they are your defaults for every file."; a rule.
2. "Personal sync offset" with `{+n} ms`; slider; "Only for you, never sent. Plus plays later (for example to match
   Bluetooth headphones)."
3. Check box "Show sync details (drift and speed)"
4. Row "−50" · "+50" · "Reset"

While this pop-up is open the fullscreen controls don't fade (`ScreenView.tsx:342`).

**Web, playing alone** (`SoloView.tsx:556-572`): the button is titled "Picture and sound: zoom, aspect and fit" and
highlighted only while the picture isn't the default. The card holds the picture part (under the file's media key, once
its length is known; before that "Available once the file is ready."), then "The personal sync offset is only for
screens." There is no offset and no "Show sync details" check box.

---

## 6. Sync details and production defaults (C-20.8)

Both clients have one switch for the final release:

| | Windows | Web |
|---|---|---|
| Switch | `ReleaseDefaults.Production = true` (`kino-enhanced-windows/src/Kino.Core/ReleaseDefaults.cs`; from 0.2.0) | `PRODUCTION_DEFAULTS = true` (`kino-enhanced-web/src/core/release.ts`; from 2026-12-07) |
| Default for sync details | `ShowSyncDetails => !Production` | `!production` |
| Viewer's choice | `prefs.json` → `showSyncDetails` (`true`/`false`, absent until chosen); shown = choice ?? default (`LocalPrefs.cs:31-34`) | `kino.syncDetails` = `"1"` / `"0"`, absent until chosen (`release.ts:8-14`) |
| Where chosen | "Show sync details over the video" (Picture and sound) | "Show sync details (drift and speed)" (Picture and sound) |
| What it shows | the overlay popup over the video, title `{Host\|Viewer} · {zone in words}` and line `drift {±0.000} s · {rate 0.0000}× · rtt {n} ms` (`MainWindow.xaml.cs:322-338`); open only on the video page (`MainWindow.xaml.cs:454-458`). Off: the title and line are hidden, and the overlay opens only when there is a hint for the viewer (pick your file, loading, waiting for the others, a length mismatch), with the hint alone | the bar's sync readout: off → hidden entirely while in sync or leading, else the zone text only; on → zone text plus ` · {±n} ms` drift (in sync, correcting, leading, settling) and ` · {rate×100:0.0}%` when the rate isn't 1 (`ScreenView.tsx:820-825,947-953`) |

The diagnostics log ([§8](#8-diagnostics-log)) is recorded whatever the switch says. With `Production = true`, a viewer
who never chose sees no sync details; one who chose keeps the choice. Zone names and texts: [[Reference-Sync]].

---

## 7. What each client stores locally

### 7.1 Windows

Data root (`kino-enhanced-windows/src/Kino.Core/KinoPaths.cs`): `%LOCALAPPDATA%\Kino`; in the portable edition (a file
named `portable` next to `Kino.exe`) a `Data` folder next to `Kino.exe`. `<profile>` is `default` unless `--profile`
is given (several instances on one PC, for testing).

| What | Path | Format | Limits / eviction |
|---|---|---|---|
| App settings (all profiles) | `<root>\settings.json` | JSON, camelCase, indented: `checkForUpdates` (default true), `skippedVersion`, `lastVersion` (`Kino.Core/Chat/GifSearch.cs`, `KinoSettings`). A `giphyApiKey` left from before 2026-12-08 is removed on load | — |
| Device secret | `<root>\<profile>\device.key` | 32 raw random bytes; recreated if missing or not 32 bytes (`Kino.Core/Identity/DeviceIdentity.cs:17-32`) | — |
| Preferences | `<root>\<profile>\prefs.json` | JSON (below); written to `prefs.json.tmp` then moved over; unreadable → fresh defaults (`LocalPrefs.cs:147-174`) | see below |
| Theatre directory cache | `<root>\servers.json` | the directory file ([[Reference-Lobby-and-Screens]]) | — |
| WebView2 data (YouTube player) | `<root>\WebView2\` | WebView2 user data folder | — |
| Shared subtitle cache | `%TEMP%\Kino\subs\<code>\<id>.<format>` | the decompressed file | never deleted by Kino |
| Chapter pictures (0.6.0) | `<root>\cache\chapters\<hash>-<index>-<ms>.jpg` | 160 × 90 JPEG ([[Reference-Player-Layout]] §9a) | at most 64 MB, least recently written first |
| Log files (0.6.1) | `<root>\Logs\kino-<yyyyMMdd-HHmmss>-<pid>.log` (default profile; another profile `<root>\Logs\<profile>\…`), crash and hang dumps `…-crash.dmp`, `…-hang.dmp` beside them | text ([§8.2a](#82a-windows-log-file-061)) | the last 10 runs and at most 50 MB in all (oldest first), 20 MB a file, 3 dumps |
| Sync test log | path given by `--synclog` | text | test hook only |
| yt-dlp (0.7.0) | `<root>\yt-dlp\yt-dlp.exe`, `update.json` (`lastCheck`, `version`), `cache\` (yt-dlp's own) | the program; JSON | replaced by an update or a newer shipped copy |
| YouTube captions (0.7.0) | `%TEMP%\Kino\captions\<video id>.<n>.<lang>.<vtt\|srt>` | the file YouTube sent | never deleted by Kino |

`prefs.json` (`System.Text.Json` web defaults: camelCase names; enums as numbers):

| Key | Type | Default | Notes |
|---|---|---|---|
| `defaults` | ViewSettings | `{ zoom: 1, panX: 0, panY: 0, aspect: "original", fit: 0, syncOffsetMs: 0 }` | `fit`: 0 Fit, 1 FitWidth, 2 FitHeight, 3 Stretch, 4 Fill |
| `perFile` | `{ <file key>: ViewSettings }` | `{}` | no limit |
| `volume` | number 0–200 | 100 | |
| `displayName` | string or null | null | trimmed, ≤ 32 characters ([[Reference-People-and-Roles]]) |
| `showSyncDetails` | bool or null | null | [§6](#6-sync-details-and-production-defaults-c-208) |
| `boostAccepted` | bool | false | unused since 0.6.0 (boost is accepted per session) |
| `showRemaining` | bool | false | 0.6.0: the time left of the seek bar shows the time remaining |
| `hdr` | bool | true | 0.6.0: the HDR switch (`target-colorspace-hint` `auto` / `no`) |
| `ownLinks` | `{ <screen id>: { <item id>: { url, name } } }` | `{}` | 0.6.0: your own link for a link item ([[Reference-Playlist-and-Media]] §4.4); at most 500 per screen, 200 screens (least recently changed go), removed with the item |
| `ownLinksUsed` | `{ <screen id>: time }` | `{}` | for that eviction |
| `resume` | `{ <file key>: { position, duration, updatedAt } }` | `{}` | position rounded to 0.1 s; ignored under 10 s; removed within 15 s of the end; at most 500 (oldest `updatedAt` go) (`LocalPrefs.cs:11-14,56-73`) ([[Reference-Playlist-and-Media]]) |
| `subtitles` | `{ font, size, colour, outlineColour, outline, background, backgroundOpacity, position }` | [§1.6](#16-style) | |
| `subtitleOffsets` | `{ <file key>: ms }` | `{}` | 0 is removed; no limit |
| `chatQuiet` | `{ <screen id>: { <viewer id>: "mute" \| "hide" } }` | `{}` | at most 200 screens, least recently changed go first (`LocalPrefs.cs:77-136`) ([[Reference-Chat-and-Notices]]) |
| `chatQuietUsed` | `{ <screen id>: time }` | `{}` | for that eviction |
| `youtubeQuality` | string | `"screen"` | 0.7.0: `screen`, `auto` or a height (§3.5); anything else reads as `screen` |
| `joinedScreens` | `[ <screen id> ]` | `[]` | screens joined or created on this device, newest first, at most 100 (`MaxJoinedScreens`); private ones are rejoined without the password (`LocalPrefs.cs:85-102`) ([[Reference-Lobby-and-Screens]]) |

### 7.2 Web

All in `localStorage` through `load`/`store` (`kino-enhanced-web/src/core/net.ts:369-384`), which never throw;
`store(key, null)` removes the key. If storage is blocked (`storageWorks()` writes and removes `kino.probe`,
`net.ts:357-366`), the app warns: "This browser is blocking storage for this site, so Kino can't remember you: you'll
join as a new viewer each time, and your name and settings won't be kept. Allow site data for this site to fix it."
(`ui/App.tsx:24-26`). Only the device key depends on `?profile=`; every other key is shared by all profiles of a browser.

| Key | Value | Limits / eviction | Source |
|---|---|---|---|
| `kino.device` / `kino.device.<profile>` | 64 hex chars (32 random bytes) | recreated if not `^[0-9a-f]{64}$` | `core/identity.ts:15-22` |
| `kino.name` | the display name | — | `ui/App.tsx:20,54,293` |
| `kino.member` | JSON array of screen ids joined before, newest first | 100 | `ui/App.tsx:28-43` |
| `kino.servers` | cached directory | — | `core/net.ts:28` |
| `kino.giphyKey` | removed when the chat loads (each viewer's own GIPHY key until 2026-12-08; Kino's key is now the Worker's secret) | — | `ui/Chat.tsx` |
| `kino.view` | JSON ViewSettings `{ zoom, panX, panY, aspect, fit }` (defaults) | — | `core/view.ts:85` |
| `kino.view.file.<media key>` | JSON ViewSettings (override) | no limit | `core/view.ts:86` |
| `kino.volume` | `"0.35"` etc. | absent at 1 | `core/view.ts:124-133` |
| `kino.offsetMs` | integer ms | absent at 0 | `ui/ScreenView.tsx:1005-1033` |
| `kino.syncDetails` | `"1"` / `"0"` | absent until chosen | `core/release.ts:9` |
| `kino.subStyle` | JSON `{ size, colour, background }` | — | `ui/Subtitles.tsx:19` |
| `kino.subOffset.<subtitle file name>` | seconds, e.g. `"-1.5"` | absent at 0; no limit | `ui/Subtitles.tsx:20` |
| `kino.resume` | JSON `{ <media key>: { pos, at } }` (`at` = ms since epoch) | same rules as Windows: 10 s, 15 s, 500 | `core/resume.ts:7-63` |
| `kino.quiet.<screen id>` | JSON `{ <viewer id>: "mute" \| "hide" }` | no limit on screens | `core/quiet.ts:16-50` |
| `kino.probe` | `"1"`, removed at once | — | `core/net.ts:360` |

Playing alone (C-13.22) stores nothing of its own. It uses the same keys as a screen: `kino.resume` and
`kino.view.file.<media key>` under the same media key as a screen item (`soloKey`, `core/solo.ts:20-22`), and
`kino.view`, `kino.volume`, `kino.subStyle` and `kino.subOffset.<name>` (`player/solo.ts:125-130`,
`ui/SoloView.tsx`). So a file resumes alone where it was left in a screen, and the other way round.

Not storage but per profile: the `BroadcastChannel` `kino.tabs.<profile>` (`core/tabs.ts:13`). Local files themselves
are not kept: after a reload the viewer picks them again.

### 7.3 Never sent

No protocol message carries: picture settings, volume, mute, boost acceptance, the audio track, the personal sync
offset, the subtitle choice, timing offset or style, resume positions, chat mute/hide choices, the sync-details choice,
Kino's GIPHY key (it goes only to GIPHY; on the web it never leaves the Worker), the update-check setting, or the device secret (the theatre only ever sees
per-screen tokens derived from it: hex HMAC-SHA256(secret, screenId)). The diagnostics log is never uploaded.

What is shared, as the web About says: "Your name, the kind of device, your sync status and ping, chat and reactions,
the names and lengths of files you add to the playlist, links you add, and subtitle files you choose to share."

---

### 7a. Android (2026-12-08)

`kino-enhanced-android`: `app/.../ui/screen/MediaController.kt`, `MediaUi.kt`, `data/MediaPrefs.kt`; rules in
`core/.../media/` (`SubtitleStyle.kt`, `ViewSettings.kt`, `PlayerPrefs.kt`, `Subtitles.kt`) and
`core/.../sync/SyncReadout.kt`. Bottom sheets `Subtitles`, `Audio track`, `Picture and sound` (C-23.6.3).

- **Stored:** SharedPreferences `kino` (`kino.<profile>` for a profile other than the default, C-3.9), key `player`: JSON with `defaults`, `perFile`, `syncOffsetMs` (one global
  value, as the web), `volume`, `boostAccepted`, `showSyncDetails` (absent until chosen; the release default is off,
  `ReleaseDefaults.PRODUCTION = true` in core), `subtitles` and `subtitleOffsets`. `perFile` is keyed by the web's
  media key `{name}|{round(duration)}` (a link: its URL; else the item id); `subtitleOffsets` by `file:{subtitle name}`
  or `track:{mediaKey}#{id}`; a 0 offset is removed; each map keeps at most 500 entries. Never backed up or sent.
- **Subtitle files:** shared ones are cached at `cacheDir/subs/<code>/<id>.<format>`, your own at
  `cacheDir/subs/own/<itemId>/<name>`; the `subs` folder is deleted on leaving. The choice is kept in memory per
  item. Re-choosing your own file selects its track again instead of adding a duplicate (§11 #15 avoided).
- **Look:** no font choice; libmpv gets a `subfont.ttf` copied once into `filesDir/mpv` (a system Roboto or Noto,
  else Lexend), with `config=yes` and `config-dir`, because libass on Android may have no font otherwise. Timing
  label `Timing (+ = later)` with −0.1 s / +0.1 s / Reset.
- **Picture:** `video-zoom`, `video-aspect-override`, `keepaspect`, `panscan`, `video-pan-x/y` (the web's overhang
  rule, §11 #3), applied again when the surface size or the picture's aspect changes. "Reset to defaults" follows the
  spec (Windows' §11 #5 avoided); unticking "Remember…" works as on Windows (the web's §11 #4 avoided).
- **Sound:** Kino's own level (0–200, above 100% only after the boost question, Windows' texts) on top of the phone's
  volume keys, which are untouched; mute in the sheet (not saved). Note: `Kino's own level, on top of the phone's
  volume buttons. Above 100% only after you allow it.` A call or another app's sound mutes Kino here and unmutes it
  after, without undoing the viewer's own mute.
- **Sync details** over the video (top left; in fullscreen under the top bar while it shows): `Viewer · In sync`,
  `drift +0.012 s · 1.0040× · rtt 61 ms`.

## 8. Diagnostics log

Used to trace sync problems after the fact: anyone in a screen saves one from each device.

### 8.1 Recording

| | Windows (`Kino.Core/Diag.cs`) | Web (`core/diag.ts`) |
|---|---|---|
| Ring size | `Max = 3000` lines; oldest dropped | `DIAG_MAX = 3000` entries; oldest dropped |
| Kept | in memory only, for the whole process; never cleared | in memory only, for the page's life; `clear()` exists but nothing calls it |
| Starts | at app start (also outside screens) | at page load |
| Line | `{UTC yyyy-MM-ddTHH:mm:ss.fffZ} {seconds since app start, width 9, 0.000} {kind padded to 7} {text}` (`Diag.cs:26`) | `{UTC HH:mm:ss.sss} {performance.now()/1000, 3 decimals, width 9} {kind padded to 7} {text}` (`diag.ts:32-38`) |
| JSON in lines | `Diag.Short(value, max = 300)`: compact JSON; every key in `ScrubbedKeys` at any depth becomes `"…"`; cut to `max − 1` characters plus `…` (`Diag.cs:46-84`) | `short(value, max = 300)`: compact JSON; every key in `SCRUBBED_KEYS` at any depth becomes `"…"`; cut to `max` characters plus `…` (`core/diag.ts:44-59`). Sent commands also go through `withoutNames` first (`core/session.ts:619-625`) |
| Scrubbed keys (both, case-insensitive) | `name`, `fileName`, `fromName`, `by`, `text`, `title`, `password`, `claim`, `token`: names of people and files, chat text, GIF titles, ready-check starters and secrets (`Diag.cs:62-67`) | the same list, lower-cased (`diag.ts:48`) |

Kinds and what is logged:

| Kind | Windows | Web |
|---|---|---|
| `recv` | anchor (JSON + `theatreNow`), item (`id kind duration`), playlist (`id:kind:duration` each), subs (count only: their names are file names), viewers (`id6(host\|acting):device:status:on\|away`, only when changed), any other message as scrubbed JSON (200) (`ScreenSession.cs:452-480`) | same, plus `screen autoAdvance=… buffering=…`; other messages as scrubbed JSON (200) (`core/session.ts:353-389`) |
| Not logged on receipt | `pong`, `chat`, `react`, `roles` | same |
| `send` | every command except `ping`, `chat.send`, `chat.gif`, as scrubbed JSON (200) (`Net/ScreenConnection.cs:47`) | same with `withoutNames` (`session.ts:517`) |
| `conn` | — | `welcome self=… host=… item=… anchor … autoAdvance=… buffering=…`; `closed {code} {reason}` (`session.ts:266-270,291`) |
| `clock` | `offset=… rtt=…`; `rtt jumped to … (was …): full burst` | same, with the sample count |
| `zone` (Win) / `sync` (web) | `{old} → {new} drift=… rate=…` | same; `tick gap {n} ms` over 3000 ms |
| `tick` (Win) | `late by {n} ms` when a tick is over 1000 ms late | — |
| `player` | `load a link` / `load a file`, `play`/`pause at {pos}`, `seek {from} → {to}`, `speed {rate}` (steps ≥ 0.005 or back to 1), `file loaded`, `end of file (error …)` (`MpvPlayer.cs:84-110,255-260`) | play/pause, `play() refused: {error}`, seek, speed (same rule) (`player/html5.ts:38-61`) |
| `JUMP` | the position moved > 1.5 s from where it should be with no Kino seek or load in the last 2 s (`MpvPlayer.cs:297-309`); since 0.6.2 the expected position restarts from each pause or play, asked or reported, a wait for data (`paused-for-cache`) counts as a pause and a new file starts afresh (`Kino.Core.Media.JumpWatch`): before, Play after a pause counted the pause as time played and logged a false jump every time | the same test (expected advance × `playbackRate`), plus `seeking`/`emptied` without Kino asking (`diag.ts:62-114`) |
| `video` | — | the `<video>` events `loadstart emptied loadedmetadata canplay play playing pause seeking seeked waiting stalled ended error` with `t`, `paused`, `readyState`, `networkState` |
| `page` | — | `visibility {state}` |
| `media` | item loads (id, kind, state), drops, "no system media controls" | item loads, `loaded …`, `error code=…`, `format: {problem}` |
| `youtube` | — | `cue {videoId}`, `error {code} for {videoId}` |
| `ui` | — | play/pause (via what), `seek by {d} s → {t}`, `restart (key home)`, `resume from {s}` |

Chat text is never logged (chat messages aren't logged, and `text` is scrubbed anywhere else). Local file names, people's
names, GIF titles and secrets are kept out as described; theatre names, screen codes, viewer id prefixes (6 hex) and
YouTube video ids do appear.

### 8.2 Saving

| | Windows | Web |
|---|---|---|
| Where | Screen settings page, section "Diagnostics" (only reachable in a screen) (`MainWindow.xaml:518-521`) | Screen settings dialog, field "Diagnostics" (`ui/Settings.tsx:189-208`) |
| Text | "A text log of what this PC received, sent and did in this screen (no chat, no file names). It stays on this PC until you save it." | "A log of what this device received, sent and did with the video, for reporting a sync problem. It stays on this device until you download it, and doesn't include file names." |
| Button | "Save diagnostics…" → `FileSavePicker` (starts on the Desktop, type "Text" `.txt`) | "Download diagnostics" → a `text/plain` blob download |
| File name | `kino-diagnostics-{code or "none"}-{local yyyyMMdd-HHmmss}.txt` | `kino-diagnostics-{code}-{UTC YYYY-MM-DD-HH-MM-SS}.txt` |
| Header lines (each `# `) | `Kino for Windows {version} ({OS description})` · `WebView2 Runtime {version or "not installed"}` · `screen {code} · theatre {name} · me {id6} ({host\|acting host\|viewer\|not in a screen})` · `clock offset {0.0} ms · rtt {0.0} ms · personal offset {0} ms` · (0.6.1) `log file {path, %LOCALAPPDATA% not expanded} (this run; the last ten runs are in that folder)` (`MainWindow.Screen.cs:26-45`) | `Kino web ({bundle file name or "dev"}) · {user agent}` · `screen {code} · me {id6} ({host\|acting host\|viewer})` · `clock offset {0.0} ms · rtt {0.0} ms · personal offset {n} ms` |
| After | "Saved {count} entries to {file name}." Windows 0.6.1: `Saved {count} entries to {file name}. Kino's log of this run is {log file name}, in %LOCALAPPDATA%\Kino\Logs.` | — |

### 8.2a Windows log file (0.6.1)

Owner request 2026-12-13: the owner reported crashes and freezes (switching tracks on a link, opening then closing the
chat, a Google Drive link) that left nothing to send. Kino for Windows now keeps a **log file per run**, never shown in
the UI (`Kino.Core/Log.cs`, `Kino.App/AppLog.cs`, `MainWindow.Logging.cs`; unit `LogTests`).

| | |
|---|---|
| Where | `%LOCALAPPDATA%\Kino\Logs\` (portable: `Data\Logs\` next to `Kino.exe`); another `--profile` writes to `Logs\<profile>\` (profiles keep separate data and can run at once) |
| File | `kino-<local yyyyMMdd-HHmmss>-<pid>.log`, UTF-8, one per run (the dump helper and a launch that hands over to a running Kino write none / a two-line one) |
| Kept | the newest 10 runs, then the oldest files go until the folder is under 50 MB; at most 3 dumps; a file stops at 20 MB with `this file reached 20 MB: only errors are written from here on` (errors go on for 1 MB more) |
| Line | `2026-12-13T10:15:42.123Z +05:30 WARN  player   text`: UTC with milliseconds, the local offset, the level (`DEBUG` `INFO` `WARN` `ERROR` `FATAL`), the area padded to 8, the text; more lines (a stack) are indented 4 under it |
| Writing | a background thread (`kino-log`) from a queue of at most 20 000 lines (when full, quiet lines are counted and dropped, then `<n> lines dropped (too many at once)`; warnings never are), written at least once a second and at once for warnings, errors and crashes, and (0.6.2, `Log.FlushesAtOnce`) for the `ui` and `use` lines (what the person did and what the window showed: a few a minute), so a fail-fast that runs no handler still leaves them on disk; never waits on the UI thread or libmpv's threads |
| Clean end | the last line of a normal close is `exit: done`; the next run copies a run's last 8 lines when they don't have it, and Windows' own record since then (Application Error 1000, .NET Runtime 1026, Application Hang 1002 for `Kino.exe`, via `wevtutil`, 5 s at most) |

**What it has:** the version, architecture, portable or not, pid; Windows' version, .NET, CPUs and memory; the profile and
the command line's flags without their values (`--profile` with its value; a media argument only as `(a file (.mkv))` or
the link's host and path; an invite link as `(an invite link)`); each graphics adapter (name, vendor and device ids, video
memory) with its displays (`\\.\DISPLAY1 2560x1440 HDR on 10 bit`), the window's display HDR state and scale, animations,
WebView2; page (`home` / `video`), dialog and side panel changes; **the controls used** (`click: Join (Button)`, `key Enter:
…`: the control's accessible name, else its text or `x:Name`; never what's typed; 0.6.2: the name as it was when pressed, so
`click: Check for updates` not `Checking…`; the fullscreen bars' and the flyouts' controls too; a list row as `Playlist row
3: <its accessible name>`, now set on the row itself for screen readers, but a chat message only as `Messages row <n>`;
the track lists' radio buttons not by their words but as `audio choice: audio track 2 (eng)` / `subtitle choice: …`);
0.6.2: **menus** made in code (`menu opens: viewer`, `menu viewer: Make co-host`, a person's or role's name in an item's
words as `…`) and the playlist's Add menu; **flyouts** opening and closing (`flyout opens: GIF picker`); `fullscreen on/off`;
`reaction layer opens/closes`; **chat arriving** as its kind only (`message received: text` / `GIF` / `notice`) and
**reactions** as one line a second (`reactions received: 4 in the last second, 4 shown, 4 in flight`); joins and creates (theatre, role, the
error); every link loaded and probed as `scheme://host/path?query` with the values of `at`, `token`, `key`, `sig`,
`signature`, `password`, `uuid`, `api_key`, `access_token`, `auth` and `claim` replaced by `***` (`id` kept), a local file as
`a file (.mkv)`; the probe's HEAD and ranged GET (status, type, length, the host it ended at) and the Google Drive steps;
libmpv's version and its messages at `info` and above (verbose `v` ones only during a track change, for 12 s, from `ffmpeg`,
`stream`, `demux`, `vd`, `ad`, `ao`, `sub`, `cplayer`, `lavf`, `file`, `cache`); every property and command Kino sends
libmpv with its result and time (`set aid=2 → ok (3 ms)`, `loadfile https://… → ok`; the sync engine's speed and seek steps
only when they fail or take over a second); start, load, end (with its reason) of each file, the tracks when they change
(`audio 2 (eng, ac3, 6 ch, selected)`, no titles), video and audio reconfiguration (0.6.2: a video line only when it says something new for the file), waiting for data; everything the
diagnostics ring records ([§8.1](#81-recording)), zone changes at most one line every 2 s; every caught exception with its
stack where it matters (a slide, a background read, a GIF search); and the closing steps.

**Never in it:** device keys or tokens, passwords, invite codes (`/screens/<code>/`, `/resolve/<code>`, `kino://join/…/<code>`,
`"code":"…"` are replaced by `***`), the GIPHY key, chat text, `Bearer` values; Windows folder names (they hold the user
name) are cut to the last part (`…\film.mkv`). People's names are allowed (the owner's rule) but the diagnostics ring
already leaves them out.

**Not catchable (0.6.2):** some of WinUI's own errors end the process with a fail-fast (`0xc000027b`, a stowed
exception, in `Microsoft.UI.Xaml.dll`; a layout cycle is one): it skips `Application.UnhandledException` and the
unhandled-exception filter, and a WinUI desktop app has no `CoreApplication` error event to hook, so no Kino line or dump
is written. Kino sets `DebugSettings.LayoutCycleTracingLevel = High` (a cycle's details go to the debug output: DebugView
or a debugger) and logs `XamlResourceReferenceFailed`; the README's **Crash dumps** has the evidence route: Windows
Error Reporting's `LocalDumps` for `Kino.exe` (HKLM, `DumpType` 2 full, `DumpCount` 3, the default folder
`%LOCALAPPDATA%\CrashDumps`). Save diagnostics' header says so.

**Crashes:** .NET's unhandled exceptions (`AppDomain.UnhandledException`), XAML's (`Application.UnhandledException`) and
unobserved tasks (a warning; Kino goes on) are written as `FATAL crash …` with their stack and flushed before the process
ends (`crash.log` in the data folder is still written as before). A **native crash** (an access violation in libmpv or a
driver) never reaches .NET: Kino sets Windows' unhandled-exception filter (again after XAML starts), which logs
`native crash 0xC0000005 at libmpv-2.dll+0x1a2b3c on thread …`, has a second Kino.exe (`Kino.exe --kino-dump <pid> <thread>
<exception pointers> <path>`, which only writes the dump and exits, no window) write a minidump
(`MiniDumpWithIndirectlyReferencedMemory | MiniDumpScanMemory | MiniDumpWithThreadInfo | MiniDumpWithUnloadedModules`, a few
hundred KB) to `…-crash.dmp`, and then hands over to the filter that was there before (Windows Error Reporting). A process
can't safely dump itself, so it is always the helper (`CrashDump`; checked offscreen: a native thread's access violation
→ the filter → a 320 KB dump with the exception). **A frozen UI:** a watchdog thread posts a heartbeat to the UI thread every
second; 8 s without it logs `the UI thread hasn't answered for <n> s` (again every 10 s while it lasts), and the first time
in a run the helper writes `…-hang.dmp`; `the UI thread answers again` when it does. A PC that slept isn't a hang.

**0.7.0:** `youtube` lines (yt-dlp's runs, the stream choice, the fallback and its reason, the daily update check) and
`tracks` lines (tracks for everyone applied, cleared, the notes), [[Reference-Playlist-and-Media]] §14.6; googlevideo
and `youtube.com/api/timedtext` links lose their whole query (`…/videoplayback?…`).

**Save diagnostics** names the log (§8.2). There is no log viewer in Kino; the owner sends the folder's newest files.

---

### 8.3 Android

The same ring (`kino-enhanced-android/core/src/main/kotlin/me/sriharan/kino/core/Diag.kt`: 3000 entries, in memory, Windows' line format and scrubbed keys), kept from app start. **Save diagnostics…** is at the end of Screen settings under `Diagnostics`, for everyone, with the text `A text log of what this phone received, sent and did in this screen (no chat, no file names). It stays on this phone until you save it.` It opens the system's save dialog (`CreateDocument`, `text/plain`) with Windows' file name `kino-diagnostics-{code}-{local yyyyMMdd-HHmmss}.txt` and writes the log with four header lines (`DiagReport`): `Kino for Android {version} (Android {release}, API {sdk}, {manufacturer} {model})` · `Android System WebView {version or "not available"}` · `screen {code} · theatre {name} · me {id6} ({host|acting host|viewer})` · `clock offset {0.0} ms · rtt {0.0} ms · personal offset {0} ms`. Then the notice `Saved {count} entries to {file name}.` (or `Couldn't save the diagnostics ({reason}).`). Checked by unit and screenshot tests, not by hand.

**Android 0.5.0 log file** (Windows 0.6.1's, ported; core `log/LogText.kt`, `log/KinoLog.kt`, app `AppLog.kt`, unit
`LogTest`): one file per run in the app's private `files/logs`, `kino-<yyyyMMdd-HHmmss>-<pid>.log`; the newest 10 runs
kept, at most 50 MB in all and 20 MB per file (after that only errors). A background thread writes it from a queue,
flushed every second and at once for warnings, errors, crashes and `ui` lines; every Diag line goes in too. An uncaught
exception is written and flushed as `FATAL crash` before the previous handler runs. Never written: invite codes (in
paths, `/join#…` links, `"code"` fields), secret query values (`token`, `key`, `sig`, `confirm`, `uuid`, …), Bearer
values, cookies, the GIPHY key, YouTube stream queries; links as host and path; a local file as "a file (.mkv)". Android
has no reliable clean exit: a run counts as abnormal from Android's exit record (Android 11+, also logged at the next
start) or, before 11, from a `FATAL` line in its log; then its last 40 lines go with the next saved diagnostics. Save
diagnostics names the log and adds this run's last 300 lines. It isn't shown anywhere else.

---

## 9. Versions, update checks and About

### 9.1 Windows

- **Version** comes from `<Version>` in `Directory.Build.props` (now `0.1.0`), read at run time from the entry
  assembly's informational version with any `+metadata` cut off; `0.0.0` if missing (`Kino.Core/Updates.cs:17-20`).
  Releases are tagged `v<Version>`.
- **Shown** in the lobby under Join/Create, small and dimmed: `Kino {version}` (`MainWindow.xaml:410`,
  `MainWindow.Updates.cs:13`).
- **Update check** (`MainWindow.Updates.cs:11-22`, `Updates.cs:25-51`): once per launch, 5 s after the window loads,
  only if `settings.json` → `checkForUpdates` is true (no UI for it). `GET https://api.github.com/repos/Sriharan-S/kino-enhanced-windows/releases/latest`,
  `User-Agent: Kino/{version}`, `Accept: application/vnd.github+json`. Ignored: non-success replies (404 before the first
  release), network errors, timeouts, bad JSON, drafts, pre-releases, unparseable tags, and versions not newer.
- **Comparison:** Semantic Versioning 2.0 precedence; a leading `v`/`V` and `+build` are ignored; a release beats its
  pre-releases; numeric identifiers compare as numbers and sort before text ones; unparseable versions sort lowest
  (`Updates.cs:55-86`).
- **Notice:** an info bar at the top of the lobby's Join/Create column, closable: title `Kino {new} is available`,
  message `You have {current}.`, button "Download" opening the release page (`html_url`, else
  `https://github.com/Sriharan-S/kino-enhanced-windows/releases/latest`) (`MainWindow.xaml:364-369`). The version line
  becomes `Kino {current} · {new} available`.
- **About** (0.4.0, C-20.7, `MainWindow.About.cs`): `About` in the lobby's footer, after `Check for updates` (tooltip
  `Version, licence, privacy and credits`). A `ContentDialog` `About Kino` (in the lobby, where the video window is
  hidden; at most one dialog: not while the update dialog is open, and the update offer waits for it), scrolling past
  440 px: `Kino for Windows, version {version}.`; `Free software under the GNU GPL, version 3 or later` (the repo's
  `LICENSE`)`. Source: kino-enhanced-windows; theatres and docs: kino-enhanced. What's new` (`CHANGELOG.md`);
  `Stays on this PC` (the web's text plus `where you left each video`); `Shared with the theatre and your screen` (the
  web's); `Credits`: mpv and FFmpeg through libmpv (libmpv GPL v2 or later); .NET and the Windows App SDK (WinUI 3) and
  Fluent System Icons by Microsoft (MIT); YouTube's own player in Microsoft Edge WebView2 and GIF search by GIPHY;
  theatres on Cloudflare Workers. **Close**. 0.7.0: the YouTube credit reads `YouTube videos play through yt-dlp
  (Unlicense, public domain) with the QuickJS-ng JavaScript engine (MIT licence), or in YouTube's own player (in Microsoft
  Edge WebView2) when Kino can't open them directly, under YouTube's terms · GIF search by GIPHY` (the About dialog and the
  home page's Credits); the licences ship in `yt-dlp\THIRD-PARTY-NOTICES.txt` and the portable README lists them.

### 9.2 Web

- **Version** (`vite.config.ts:9-32`, `core/version.ts`): `VERSION` = `package.json` `version` (now `0.1.0`); `COMMIT`
  = `git rev-parse --short HEAD` at build, or `dev`; `BUILT` = build time (ISO). A build writes `/version.json`
  `{ "version", "commit", "built" }`.
- **Update check:** every `UPDATE_CHECK_MS = 10 min` while the tab is visible, and whenever the tab becomes visible:
  `GET /version.json` (`cache: "no-store"`). Newer = its `commit` is a non-empty string, not `dev`, and differs from
  this build's. Never with a `dev` build; failures count as "not newer". After the first hit it stops checking.
- **Notice** (`ui/App.tsx:334-350`): a bar "A new version of Kino is out." with "Reload" (leaves the screen with
  `leave`, then reloads; the address rejoins the screen) and "Later" (hides the bar). It never reloads by itself.
- **About** (`ui/About.tsx`): opened from "About" in the lobby footer (`ui/Lobby.tsx:278-291`). Dialog "About Kino":

| Part | Text |
|---|---|
| Version | **Kino** for the web, version {VERSION} ({COMMIT} linked to `https://github.com/Sriharan-S/kino-enhanced-web/commit/{COMMIT}`, {built date YYYY-MM-DD}). — the bracket only when the commit isn't `dev` |
| Licence | Free software under the GNU GPL, version 3 or later (link to the repo's `LICENSE`). Source: kino-enhanced-web; theatres and docs: kino-enhanced. What's new (link to `CHANGELOG.md`) |
| Stays on this device | The files you play (Kino never sends video), a random device key (screens get a different token made from it, so they can't link you), your name, the screens you've joined, and your settings: sync offset, picture, volume and subtitles. |
| Shared with the theatre and your screen | Your name, the kind of device, your sync status and ping, chat and reactions, the names and lengths of files you add to the playlist, links you add, and subtitle files you choose to share. |
| Credits | React (MIT licence) · Material Symbols by Google (Apache licence 2.0) · Lexend by Bonnie Shaver-Troup and others (SIL Open Font Licence) · YouTube videos play in YouTube's own player, under YouTube's terms · Theatres run on Cloudflare Workers |
| Button | Close |

Lobby footer text: "Kino syncs playback only; video never leaves your device. Prefer an app? Download Kino for Windows ·
Source · About".

---

### 9.3 Android About

The lobby's footer has **About** (next to the version line and **Check for updates**, [[Reference-Lobby-and-Screens#17a-android-2026-12-08]]); it opens `About Kino` (`ui/lobby/AboutUi.kt`), the web's dialog: `Kino for Android, version {version}.`; the licence (GNU GPL 3 or later), source (`kino-enhanced-android`), theatres and docs (`kino-enhanced`) and `What's new` links; `Stays on this device` (the web's text plus `where you left each video`); `Shared with the theatre and your screen` (the web's); `Credits`: mpv and FFmpeg through libmpv; Jetpack Compose and AndroidX, OkHttp, kotlinx.serialization and Coil (Apache 2.0); Material Symbols and Lexend; YouTube's own player and GIF search by GIPHY; theatres on Cloudflare Workers. **Close**. Not reachable from a screen, as on the web.

## 10. Differences from the spec

Compared with [[docs]] §14.15, §15.3, §16, §17, §18a and §19b. **Spec updated 2026-12-09 (C-0.10):** item 6's share
line (`(for {item})`) and the subtitle timing offset (±10 s in 100 ms steps, per file, §17.4) are in the spec; §15.3
says Windows observes only `paused-for-cache` for buffering (C-12.9).

1. **§16 Reset to defaults.** The spec describes the web's rule (drop the override, or without one reset the defaults).
   Windows always drops the override *and* resets the defaults (`MainWindow.Player.cs:123-130`).
2. **§16 per-file overrides.** On Windows the personal sync offset is part of the view settings, so it can be
   per file; on the web it is one global value. On the web, unticking "Remember for this file only" makes the file's
   settings the new defaults; on Windows it reverts to the defaults.
3. **§16 Volume 0–100% / boost.** Windows: 0–200% with the disclaimer; the web: 0–100%, no boost (the spec says so).
4. **§15.3 fit modes** list `video-unscaled`; Windows uses only `keepaspect` and `panscan`. It also sets
   `sub-border-style`.
5. **§17.1** "ASS/SSA" — the web keeps only the text (no styling, positioning or drawings). Embedded tracks: Windows
   (libmpv, every container) and, since 2026-12-09, the web for Matroska text tracks only.
6. **§17.2** The system message is `{name} shared subtitles: {file} (for {item})`, not `{name} shared subtitles: {file}`.
   The theatre also limits 20 files per item and 100 per screen and file names to 120 characters; the spec doesn't say.
   Over-size uploads are refused with 400 (`bad_request`), not 413; the 413 is the clients' own pre-check.
7. **§17.3** The web has no embedded option and adds "Next to the video" (Windows too from 0.4.0, looking in the video's folder itself). Before 0.4.0 Windows didn't offer a same-named file by
   name (libmpv may show it by itself). The choice is kept in memory only on both.
8. **§17.4** Windows has an outline colour control from 0.4.0; the web has only size, yellow/white and a background box (no
   font, outline, opacity or position). The timing offset is per video file on Windows and per subtitle file name on
   the web (the master roadmap's C-17.10 says per subtitle file); its range is ±10 s on both.
9. **§18a** The Windows text says "in this screen", but neither client clears the log between screens. "The same
   format" is not quite true: Windows lines start with a full UTC date and time, the web's with the UTC time only. The
   web's header names the bundle file, not the version.
10. **§19b** Windows: the check runs 5 s after launch, can be turned off only in `settings.json`, and there is no About
    page on Windows before 0.4.0 (C-20.7; [§9.1](#91-windows)).
11. **§14.15 / labels** "Positive plays later" (both clients' texts): the engines put a positive offset *ahead* on
    the media timeline (`expected + offset`), which is what compensates a Bluetooth delay; "later" reads as the
    opposite.

---

## 11. Possible bugs and Windows/Web inconsistencies

| # | What | Where |
|---|---|---|
| 1 | ~~Windows: a same-named subtitle that libmpv auto-loads is external, so it isn't listed, and the Subtitles flyout shows "Off" while it is on screen.~~ Fixed in 0.4.0: `sub-auto=no`, and the file is offered (C-17.2). | `MpvPlayer.cs:62` |
| 2 | Windows: the shared-subtitle cache `%TEMP%\Kino\subs\<code>\<id>.<format>` is never cleared; a later screen that gets the same code would reuse an old file for the same id (`s1`, `s2`…). | `MainWindow.Subtitles.cs:71-77` |
| 3 | Pan: Windows passes −1…1 straight to `video-pan-x/y` (a fraction of the whole picture; positive moves it right/down, so ±100% can push it largely off screen); the web moves by at most the overhang, and positive moves the picture left/up. Same slider, opposite direction and different reach. | `Kino.Player/MpvPlayer.cs:131-132`; `kino-enhanced-web/src/core/view.ts:78-80` |
| 4 | Web: unticking "Remember for this file only" overwrites the device defaults with that file's settings. | `core/view.ts:104-109`, `ui/ScreenView.tsx:1225` |
| 5 | Windows: "Reset to defaults" on a file with an override also wipes the global defaults (and the sync offset). | `MainWindow.Player.cs:123-130` |
| 6 | Web: a pan set while zoomed stays saved when zoom returns to 100% and still applies in Fill (which has an overhang) with no slider shown. Windows zeroes pan at ≤ 100%. | `ui/ScreenView.tsx:1177`, `core/view.ts:78-80` |
| 7 | Windows: subtitles aren't lifted above the fullscreen controls (the web lifts them 90 px). | `SubtitleStyle.cs:58`; `kino-enhanced-web/src/ui/styles.css:1170-1172` |
| 8 | ~~Windows: the Subtitles flyout (and its share box) stays usable on YouTube items.~~ Fixed in 0.4.0 (C-17.13): the button is disabled for them. | `MainWindow.YouTube.cs:39-42` |
| 9 | ~~Web: ASS vector drawings (`{\p1}m 0 0 l …{\p0}`) show as text, since only the `{…}` tags are removed.~~ Fixed 2026-12-09: the drawing is removed. | `core/subs.ts` |
| 10 | ↑ unmutes on the web, not on Windows. | `ScreenView.tsx:395-398`; `MainWindow.Chrome.cs:545-547` |
| 11 | Windows saves a volume change only with the next prefs write; after a crash with nothing playing it can be lost. | `MainWindow.Player.cs:151` |
| 12 | Unbounded growth: Windows `perFile`, `subtitleOffsets`; web `kino.view.file.*`, `kino.subOffset.*`, `kino.quiet.*` (Windows caps quiet at 200 screens). | `LocalPrefs.cs:17,43`; `view.ts:86`, `Subtitles.tsx:20`, `quiet.ts:17` |
| 13 | Subtitle colours differ slightly: yellow is `#FFE34D` on Windows, `#ffe14d` on the web. | `SubtitleStyle.cs:31`; `Subtitles.tsx:78` |
| 14 | Neither client checks the 120-character name limit before uploading, so a long file name fails with the theatre's 400 "name must be 1-120 characters". | `TheatreApi.cs:39`; `net.ts:161`; `kino/theatre/src/subs.ts:31` |
| 15 | Windows re-runs `sub-add` every time "Your file" is applied, so repeated choices add duplicate external tracks (not visible in the list). | `MainWindow.Subtitles.cs:56` |

Fixed on 2026-12-03:

- A shared `.ssa` file was parsed as SRT on the web: it is now read as ASS (`kino-enhanced-web/src/ui/ScreenView.tsx:316-318`).
- Web diagnostics logged received messages without scrubbing names: `short()` now scrubs the same keys as Windows in every value (`core/diag.ts:44-59`; Windows `Kino.Core/Diag.cs:62-67`).

Not determined from the code: whether libmpv actually *selects* an auto-loaded same-named subtitle by default on
Windows (that depends on libmpv's track selection); what the Windows Subtitles flyout lists during YouTube items
(libmpv's tracks of whatever it last loaded); and how libmpv positions text subtitles when zoomed (Kino sets no
`sub-use-margins`/`sub-ass-force-margins`).

---

## 12. Checklist for a new client

- Subtitles: formats by extension (`srt vtt ass ssa`); the choice per item (Off, embedded if the engine has them,
  shared, your own, "Next to the video" when files arrive together); upload exactly as in [§1.3](#13-sharing-a-file-with-the-screen)
  (gzip, 1 MiB pre-check, query `item`/`format`/`name`, bearer token); download once and cache per screen (clear the
  cache when leaving); fall back to Off when a shared id leaves `subs`; offset ±10 s in 0.1 s / 100 ms steps; lines
  above the controls when they overlay the video. Prefer the per-subtitle-file offset key of the roadmap.
- Picture: zoom 50–400% in 5% steps, pan only above 100% (use the web's overhang rule), the six aspects, the five fits
  with Fit width/height depending on the window's shape; defaults plus a per-file override; reset as in the spec.
- Sound: volume, mute (not saved), boost to 200% with the exact disclaimer texts if the engine allows, YouTube capped
  at 100%; audio track list labelled `title · LANG · codec · n ch`.
- Tracks for everyone (feature `tracks.control`): describe, apply by `rev`, match and lock exactly as [§3.4](#34-tracks-for-everyone-feature-trackscontrol);
  offer setting it only with the permission and known tracks.
- YouTube quality (feature `youtube.quality`) for native YouTube playback: [§3.5](#35-youtube-quality-feature-youtubequality).
- Personal sync offset ±2000 ms, applied as `expected + offset` ([[Reference-Sync]]).
- Sync details default from a production switch, the viewer's choice stored separately.
- Storage: one local store per profile; nothing in [§7.3](#73-never-sent) ever sent.
- Diagnostics: 3000-entry ring, the line format and kinds above, the keys `name`, `fileName`, `fromName`, `by`, `text`, `title`, `password`, `claim` and `token` scrubbed (case-insensitive) from every JSON value, saved by the
  user with the header lines; never uploaded.
- Versions: show the version; check for a newer release in the platform's way, quietly on failure; an About with
  version, licence, source, credits, and what stays and what is shared.
