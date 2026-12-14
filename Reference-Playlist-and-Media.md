# Reference: Playlist, files and media

This page describes the screen playlist and everything about media as the code implements it on 2026-12-03. It covers the three item kinds and their fields, what leaves the device, how files, folders, links and YouTube videos are added, how each viewer's own files are matched to local items, the playlist tab on Windows and Web, drag and drop, reorder, remove, play, previous and next, the current item's loading states, the end of an item and auto-advance, resume positions, format and codec checks, link items, the YouTube player, and playing alone (outside a screen) on both clients. It is written so that an Android or Linux client can be built from it. Sync maths (drift, rate, hard seeks) is in [[Reference-Sync]]. The wire envelope and every message are in [[Reference-Protocol]]. The bar layout is in [[Reference-Player-Layout]]. Subtitle files given with videos are in [[Reference-Subtitles-View-and-Storage]]. The product spec is [[docs]], §13–§15.

Source roots used in citations:

| Prefix | Repository |
|---|---|
| `kino-enhanced-windows/` | Windows client (C#, WinUI 3, libmpv) |
| `kino-enhanced-web/` | Web client (TypeScript, React) |
| `kino/theatre/src/` | Theatre (Cloudflare Worker, Screen Durable Object) |
| `kino/directory/public/` | Directory site; serves the YouTube player page at `/yt` |

## Contents

1. [Item kinds and fields](#1-item-kinds-and-fields)
2. [What is shared and what stays on the device](#2-what-is-shared-and-what-stays-on-the-device)
3. [Theatre playlist operations](#3-theatre-playlist-operations)
4. [Adding media](#4-adding-media)
5. [Matching items to your own files](#5-matching-items-to-your-own-files)
6. [The playlist tab](#6-the-playlist-tab)
7. [Drag and drop](#7-drag-and-drop)
8. [Reorder, remove, play, previous and next](#8-reorder-remove-play-previous-and-next)
9. [The current item: loading states and what the video area says](#9-the-current-item-loading-states-and-what-the-video-area-says)
10. [End of an item and auto-advance](#10-end-of-an-item-and-auto-advance)
11. [Resume positions](#11-resume-positions)
12. [Supported files, format checks and playback errors](#12-supported-files-format-checks-and-playback-errors)
13. [Link items](#13-link-items)
14. [YouTube items](#14-youtube-items)
15. [Playing alone (outside a screen)](#15-playing-alone-outside-a-screen)
16. [Windows and Web side by side](#16-windows-and-web-side-by-side)
17. [Differences from the spec](#17-differences-from-the-spec)
18. [Possible bugs and open questions](#18-possible-bugs-and-open-questions)

---

## 1. Item kinds and fields

A playlist item on the wire (`kino/theatre/src/protocol.ts:39-46`, `kino-enhanced-windows/src/Kino.Core/Protocol/Messages.cs:26-30`):

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Assigned by the theatre: `i` followed by a counter (`i1`, `i2`, …), matching `^i[0-9]{1,9}$` (`kino/theatre/src/screen.ts:1166-1171`, `protocol.ts:281-284`). Unique within one screen only. |
| `kind` | `"local"` \| `"url"` \| `"youtube"` | See below. |
| `name` | string | Shown in the playlist and the title bar. 1–260 characters after cleaning. |
| `duration` | number \| null | Seconds. The adder's file length (the reference for the mismatch check). `null` if unknown. Range 0–10,000,000. |
| `url` | string, optional | Only for `url` and `youtube`. At most 2,048 characters. |
| `tracks` | object, optional | Since 2026-12-13 (feature `tracks.control`): the audio and subtitle tracks chosen for everyone and any lock, set with `item.tracks` by `tracks.control` holders, for any kind. Absent while nothing is set. Shape and validation: [[Reference-Protocol]] §7.5 and §9.2; client rules: [[Reference-Subtitles-View-and-Storage]] §3.4. Not accepted in `load` or `playlist.add`. |

| Kind | Source | Who plays what | `url` |
|---|---|---|---|
| `local` | A file on the adder's device | Each viewer plays **their own copy**, matched by length then name ([§5](#5-matching-items-to-your-own-files)) | absent |
| `url` | A direct `http://` or `https://` link to a media file | Every viewer streams the link directly. The theatre never proxies it. | the link, as given (trimmed) |
| `youtube` | A YouTube video | Every viewer plays it in the official YouTube IFrame player ([§14](#14-youtube-items)) | always canonical `https://www.youtube.com/watch?v=<id>` |

**Validation in the theatre** (`kino/theatre/src/protocol.ts:296-308`):

- `name` is cleaned by `cleanName` (`protocol.ts:245-253`): trimmed; control characters U+0000–U+001F and U+007F removed; runs of whitespace become one space; must then be 1–260 characters. The raw string may be up to 4 × 260 characters before cleaning.
- `kind: "youtube"`: the `url` must parse as a YouTube link or bare id with the same rules as the clients ([§14.1](#141-video-id-parsing)); the theatre rewrites it to the canonical watch URL. Error: `not a YouTube video link`.
- `kind: "url"`: `url` must start with `http://` or `https://` (case-insensitive). Error: `url must be http(s)`.
- Any other kind: `kind must be local, url or youtube`.
- `duration`: `null`, absent, or a finite number in [0, 1e7].

The client-side item record on Windows exposes `IsLocal` (`kind == "local"`) and `IsYouTube` (`kind == "youtube"`). Everything that is neither is treated as a link.

## 2. What is shared and what stays on the device

| Data | Leaves the device? | Where it goes |
|---|---|---|
| A local file's **name** (file name only, no folder) | Yes | Theatre, then every viewer, as `name` |
| A local file's **length** | Yes | As `duration` |
| A local file's path, folder, size, modification date, contents | **Never** | — |
| A link's address | Yes | As `url` |
| A link's display name | Yes | Derived from the address ([§4.4](#44-links-and-youtube)) |
| A YouTube video id and title | Yes | `url` (canonical) and `name` (from oEmbed) |
| Which of your files is mapped to which item | Never | Memory only |
| Resume positions | Never | `%LOCALAPPDATA%\Kino\<profile>\prefs.json` (Windows), `localStorage` key `kino.resume` (Web) |
| Your playback status (in sync, no file, mismatch, …) | Yes | Reported to the theatre; see [[Reference-People-and-Roles]] |
| The link's length, measured by the host's player | Yes, host only | `item.duration` ([§13](#13-link-items)) |

Windows: `LocalFile(Path, Duration)` keeps the path in memory; `Name` is `Path.GetFileName(Path)` (`kino-enhanced-windows/src/Kino.Core/Media/MediaMatch.cs:8-11`). Web: `LocalFile { key, name, duration, file? }` where `key = "${name}|${size}|${lastModified}"` (`kino-enhanced-web/src/core/media.ts:6-11`, `kino-enhanced-web/src/player/controller.ts:22`). The `key` never leaves the page.

## 3. Theatre playlist operations

The Screen Durable Object owns the playlist (an array, at most **200** items, `kino/theatre/src/playlist.ts:4`). After every change it broadcasts the full list as `{type:"playlist", data: Item[]}`. A change of the current item broadcasts `{type:"item", data: Item|null}`, a system chat line `Now playing: <name>`, then the new `anchor` (`kino/theatre/src/screen.ts:1141-1155`). The `welcome` snapshot carries `playlist`, `item`, `anchor` and the screen's `autoAdvance` flag.

| Client → theatre | Data | Permission | Effect | Source |
|---|---|---|---|---|
| `playlist.add` | `{items: NewItem[1..200], at?: 0..1000}` | `playlist.add` if any item is `local`; `playlist.add_external` if any is `url` or `youtube` (both if mixed) | Inserts at `at` (rounded, clamped to 0…length), else at the end. If there is no current item, the **first added item becomes current, paused at 0**. | `screen.ts:549-557`, `playlist.ts:7-10` |
| `load` | one `NewItem` | as above, by kind | "Open now": inserts **right after the current item** (index 0 if none) and makes it current, **paused at 0**. | `screen.ts:538-545` |
| `playlist.remove` | `{id}` | `playlist.remove` | Removes it and drops shared subtitles for it. If it was current, the next item takes its place, else the previous, else nothing; it plays only if the anchor was playing. | `screen.ts:559-569`, `playlist.ts:37-41` |
| `playlist.move` | `{id, to: 0..1000}` | `playlist.reorder` | Takes the item out, then inserts it at index `to` of the remaining list (clamped). `to` is therefore the item's new index. | `screen.ts:571-578`, `playlist.ts:17-23` |
| `playlist.play` | `{id}` | `playback.skip` | Makes it current at 0, **playing** (scheduled start). | `screen.ts:580-585` |
| `skip` | `{direction: "next"\|"previous"}` | `playback.skip` | Neighbour of the current item. With no current item, `next` gives the first item and `previous` gives none. It **plays** if the anchor was playing, and **always** for `next`. | `screen.ts:587-592`, `playlist.ts:30-34` |
| `item.ended` | `{id}` | none | YouTube only: records that this viewer reached the end ([§10](#10-end-of-an-item-and-auto-advance)). | `screen.ts:430-436` |
| `item.duration` | `{id, duration: 0.1..1e7}` | host or acting host only | Sets a link's unknown length; the first answer stands. | `screen.ts:438-452` |

Errors (all `ProtocolError`, shown by the client as an action error):

| Text | When |
|---|---|
| `you don't have permission: <permission>` | Missing permission (`screen.ts:838-842`) |
| `playlists hold at most 200 items` | The add would exceed 200 (`screen.ts:1166-1171`) |
| `items must be 1-200 items` | Bad `playlist.add` array (`protocol.ts:354-355`) |
| `no such item` | Unknown id for remove, move, play, duration |
| `this is the last item` / `this is the first item` | `skip` with no neighbour |
| `only the host can set an item's length` | `item.duration` from anyone else |

Clients send at most 100 items per `playlist.add` (Windows `MainWindow.Playlist.cs:176-177`, Web `controller.ts:379-380`).

Default roles (`kino/theatre/src/rbac.ts:59-70`): the host and co-hosts have every permission; the built-in Viewer role has only `chat.send`, `chat.gif`, `chat.react`. So by default only the host and co-hosts can add, remove, reorder or skip. See [[Reference-People-and-Roles]].

## 4. Adding media

### 4.1 Files

**Windows** (`kino-enhanced-windows/src/Kino.App/MainWindow.Playlist.cs`)

- **Add files…** (`OnAddFilesClick`, :189-196): system multi-file picker, start location Videos library, filter `*` (any file). All picked files go to `OfferFilesAsync(paths, addToPlaylist: true)`.
- `OfferFilesAsync` (:148-183), step by step:
  1. Sort the paths by file name with the natural comparer ([§4.5](#45-natural-sort)).
  2. For each file, show the status `Reading {i} of {n}: {name}` (several files) or `Reading {name}…` (one file), and probe its length ([§4.3](#43-probing-lengths)). A file already probed in this app run (same path, case-insensitive) is reused (`ProbeAsync`, :133-141). Every probed file is kept as a match candidate for the rest of the run.
  3. Clear the status. Stop if the screen changed meanwhile.
  4. If adding is wanted and the viewer has `playlist.add`: run auto-matching over the whole playlist with all candidates ([§5](#5-matching-items-to-your-own-files)). A file that is now mapped to a local item **with the same name** (`MediaMatch.NameMatches`, [§5.1](#51-comparison-rules)) is already on the playlist and is **not added again** (de-duplication, `MediaMatch.AlreadyOnPlaylist`, `kino-enhanced-windows/src/Kino.Core/Media/MediaMatch.cs:112-122`; called at :166). A file mapped to an item only by length is added. The rest ("fresh" files) are sent in chunks of 100 as `local` items with `name` = file name and `duration` = probed length. With `openNow` and exactly one fresh file, a `load` is sent instead.
  5. Re-match and re-render.
- No extension filter is applied to picked files: a non-media file is probed (length `null`) and added. Only folder and drop paths are filtered by extension.

**Web** (`kino-enhanced-web/src/player/controller.ts:331-383`, `kino-enhanced-web/src/ui/ScreenView.tsx:444-451`)

- Picker: a hidden `<input type="file">`, `accept="video/*,audio/*,.mkv,.mov,.avi,.ts,.m2ts,.flac,.opus"`, multiple or single.
- `offerFiles(files, addToPlaylist, openNow)`:
  1. Media = files whose extension is in the media list ([§12.1](#121-media-extensions)) **or** whose MIME type starts with `video/` or `audio/`. Subtitle files (`.srt`, `.vtt`, `.ass`, `.ssa`) are kept aside for subtitle matching; if only subtitles were given, stop quietly.
  2. No media: show the error `Those aren't video or audio files.` and stop.
  3. Sort by natural order. For each file not read before (same `key`), set the notice `Reading {i} of {n}: {name}` / `Reading {name}…`, then read its length **and** its format in parallel ([§12.2](#122-web-format-check-formatsts)).
  4. Clear the notice. If any offered file has a format problem, set the format warning: one file → the problem text; several → `{k} of these files may not play in this browser. {first file name}: {problem}`.
  5. If adding is wanted and the viewer has `playlist.add`: auto-match, then drop files mapped to a local item with the same name (de-duplication, `alreadyOnPlaylist`, `kino-enhanced-web/src/core/media.ts:41-54`; called at `controller.ts:371`). A file mapped only by length is added. Then:
     - `openNow`, exactly one file offered, and it is already on the playlist (same name) → **play that item** (`playlist.play`) if the viewer has `playback.skip` and it isn't current; nothing is added.
     - `openNow` and exactly one fresh file → `load`.
     - otherwise → `playlist.add` in chunks of 100.
  6. Re-match.
- Browsers forget picked files on reload. Candidates live in the `MediaController` of the current screen view only.

### 4.2 Folders

| | Windows | Web |
|---|---|---|
| Button | **Add folder…** | **＋ Folder** (tooltip `Adds the folder's videos (not its subfolders)`) |
| Picker | `FolderPicker`, Videos library (`MainWindow.Playlist.cs:221-233`) | `<input webkitdirectory>` (`ScreenView.tsx:454-464`) |
| Files taken | Top level only, extension in the media list | Top level only (relative path has at most 2 segments), media extension, natural order (`media.ts:192-196`); plus top-level `.srt/.vtt/.ass/.ssa` files for subtitles |
| Empty | Status `No media files in that folder.` | Error `Those aren't video or audio files.` (from `offerFiles`) |

**Android** (`ScreenController.offerFolder`, `player/FolderFiles.kt`, `core/media/FolderMedia.kt`). **Add folder…** (with `playlist.add`) and **Match a folder…** (everyone) open the system folder picker (a document tree). Top level only; a file counts when its extension is in the media list ([§12.1](#121-media-extensions)) or its MIME type starts with `video/` or `audio/` (the web's rule); natural order. Empty: notice `No media files in that folder.` Files are then offered as Windows' `OfferFilesAsync` ([§4.1](#41-files)): sorted by name, `Reading {i} of {n}: {name}` / `Reading {name}…` while read (a file read before in this screen is reused), all kept as candidates, the playlist matched at once, files mapped to an item of the same name not added again, the rest added in chunks of 100. **Match my files…** (a multi-file picker) and **Match a folder…** only match: notice `Matched {m} of {l} items.` or `There are no files on the playlist to match yet.`, cleared after 6 s if unchanged (the web). Both sit in the Playlist tab's `Your copies:` row, shown once the playlist has local items. The folder grant lasts while Kino runs; nothing is kept. Checked by unit and screenshot tests, not by hand.

### 4.3 Probing lengths

| | Windows `MediaProbe` | Web `probeDuration` |
|---|---|---|
| How | A headless libmpv instance: `vo=null`, `ao=null`, `idle=yes`, `pause=yes`, `load-scripts=no`, `ytdl=no`, `audio-display=no`, `sub-auto=no`, `audio-file-auto=no`, `cover-art-auto=no`, `input-default-bindings=no`, `terminal=no` (`kino-enhanced-windows/src/Kino.Player/MediaProbe.cs:19-24`). `loadfile <path> replace`, wait for `FILE_LOADED`, read `duration`, then `stop` and drain events. | A throwaway `<video preload="metadata" muted>` on an object URL; `loadedmetadata` gives `duration` (`kino-enhanced-web/src/core/media.ts:143-167`). |
| Timeout | 10 s per file (`MediaProbe.cs:11`) | 15 s per file |
| Rounding | 3 decimals | to the millisecond |
| Unknown | `null` if not finite, ≤ 0, `END_FILE` first, or timeout | `null` if not finite, ≤ 0, error, or timeout |
| Concurrency | One file at a time (semaphore) | Sequential loop over the files |

### 4.4 Links and YouTube

**Windows** (`MainWindow.Playlist.cs:246-292`). **Add link…** (visible with `playlist.add_external`) shows an inline row under the list: a text box (placeholder `https://…/video.mp4`), **Add link** (accent), **Open now** (0.4.0, C-13.10; tooltip `Play it now, after the current item`) and **Cancel**. Enter in the box adds; **Open now** acts only when clicked.

1. Trim the text. It must parse as an absolute URI with scheme `http` or `https`; otherwise show the status `Enter a full https link: a YouTube video or a video file.` and keep the row open.
2. Hide the row.
3. If it is a YouTube link ([§14.1](#141-video-id-parsing)): look up the title ([§14.2](#142-title-lookup)); the item is `{kind:"youtube", name:title, duration:null, url:watch URL}`.
4. Otherwise (0.4.1; Windows 0.6.1: the **Add link** or **Open now** button pressed shows a small ring and `Checking…` and both are disabled until the check ends): a link longer than 2048 characters (the theatre's `LIMITS.url`, `LinkName.TheatreMaxUrl`) is refused here with the playlist status `That link is too long (over 2048 characters). Use a shorter link to the video.` Else the server is asked once (`LinkProbe.ProbeAsync`, [§13.1](#131-asking-the-server-web)'s two steps, at most 4 s, the playlist status `Checking the link…` meanwhile) and `name` = the file name its `Content-Disposition` gives, else the last non-empty path segment (URL-decoded), else the host name, else `Link`, cleaned and at most 200 characters (`LinkName.For`, [§13.2](#132-the-name-of-a-link)). Offline or slow, the path or host. The probe never refuses a link. The item is `{kind:"url", name, duration:null, url}` with `url` = `Uri.AbsoluteUri` (before 0.4.1 `Uri.ToString()`, which turned `%20` into a space). A link opened from outside (`--media`, a forwarded launch) in a screen is added the same way (before: named by the whole address). The length is filled in later by the host's player ([§13](#13-link-items)).

   Every item name Windows sends is safe (`ScreenSession.NewItem`'s factories, 0.4.1): control characters out, white space collapsed, trimmed, never empty (`Video file`, `YouTube video`, the link's own name), at most 200 characters for links and YouTube titles and 260 (the theatre's `LIMITS.itemName`) for local file names, so matching by name is unchanged (`LinkName.Safe`, unit `LinkNameTests`).
5. **Open now** → `load` with the item (right after the current one, current, paused at 0; `ScreenSession.LoadAsync`); **Add link** → `playlist.add` at the end. Live test `Open_now_plays_a_link_or_a_YouTube_video_right_after_the_current_item`.

Before 0.4.0 Windows had no "Open now" for links and always added them at the end.

**Windows 0.6.0: Google Drive share links** (owner 2026-12-13; `Kino.Core/Media/GoogleDrive.cs`, unit `GoogleDriveTests`).
Before step 4's probe, a Drive *share* link is converted (`GoogleDrive.DirectLink`): `https://drive.google.com/file/d/<id>/…`
(`/view`, `/preview`, `/edit`, nothing, also `/file/u/<n>/d/<id>`), `drive.google.com/open?id=<id>`,
`drive.google.com/uc?id=<id>&export=download` (either order) and the same on `docs.google.com` (`/uc`, `/file/d/<id>`) become
`https://drive.usercontent.google.com/download?id=<id>&export=download&confirm=t`, with `&resourcekey=<key>` kept when the
link had one; ids are `[A-Za-z0-9_-]{10,200}`. Other links, Docs documents and the direct host itself are left as they
are; a folder (`…/folders/…`) is refused with `That's a Google Drive folder. Add a link to one video file in it instead.`
The direct link is probed (§13.1's two steps, 6 s, reading up to 64 KB of a page and where the GET ended up) and
classified (`GoogleDrive.Classify`): the file (or no answer) → added, named by `Content-Disposition` (else `Google Drive
video`), and **the converted link is what's shared**, so every client plays it; a sign-in page (ended on
`accounts.google.com`, or the words of a sign-in / request-access page) or 401/403 → `This Google Drive file isn't public.
In Google Drive, share it with "Anyone with the link" (Viewer), then add the link again.`; "Quota exceeded" / "Too many
users have viewed or downloaded this file recently" or 429 → `Google Drive won't serve this file right now (download
limit). Try again later, or use a copy of the file somewhere else.`; the virus-scan page: its "Download anyway" form
(hidden `id`, `export`, `confirm`, `uuid` posting to `drive.usercontent.google.com/download`) is followed once, and that
link is used if it is the file, else `Google Drive wants a confirmation before it downloads this file (it's too big to scan
for viruses), and Kino couldn't confirm it. Try the link again later.`; 404/410 or "doesn't exist" → `This Google Drive file
doesn't exist or was deleted. Check the link.`; any other page → `Google Drive answered with a web page instead of the video.
Check that the link is to a video file shared with "Anyone with the link".` The reason shows in the playlist status and the
link row stays open to fix it (nothing is added). A link opened from outside is checked the same (the reason as a
toast), and a Drive share link opened alone plays its direct link.

**Windows 0.6.1** (owner report: a Drive link "gives some error"; `GoogleDrive`, `MpvRules.UserAgentFor`, unit
`DriveConfirmFormTests`, `MpvRulesTests`): a playlist item whose `url` is a Drive *share* link (added by another app or an
older Kino) is played through its direct link too (`EnsureCurrentLoaded`), so libmpv never gets Drive's web page. Google's
hosts (`drive.google.com`, `docs.google.com`, `drive.usercontent.google.com`, `*.googleusercontent.com`) get a browser's user
agent (`Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/131.0.0.0 Safari/537.36`) from the probe, the player (a per-file
`user-agent` option) and the chapter pictures' hidden player alike; every other link keeps `libmpv`. The virus-scan page's
"Download anyway" form is read whatever the attribute order or quotes (only a form posting to
`https://drive.usercontent.google.com/download`, its hidden fields in order), and a page with `uc-download-link` or "scan this
file for viruses" counts as that page. When a Drive link doesn't play, the notice says Drive's own reason (the probe reads the
page: private, download limit, virus scan, gone) rather than the general text. Every step (the conversion, HEAD and the
ranged GET with status, type, length and the host it ended at, the outcome, the confirm form) is in the log file
([[Reference-Subtitles-View-and-Storage]] §8.2a).

**Windows 0.6.0: your own link for a link item** (owner 2026-12-13; `MainWindow.Playlist.cs`, `LocalPrefs.OwnLink`, unit
`OwnLinksAndChaptersTests`). A `url` item's menu (not YouTube) has **Use my own link…** (**Use a different link of my
own…** once set) and **Use the shared link** (once set). It opens the same link row titled `Your own link for “<name>”`
with **Use this link** (no Open now). The link is checked as Add link checks it (Drive conversion, probe, name; a YouTube
link is refused: `A YouTube link can't stand in for a video link. Use a direct link to the video file.`), then stored in
this profile's prefs per screen id and item id (`OwnLinks`, at most 500 per screen and 200 screens, the least recently
changed first; removed with the item) and the status says `You play “<name>” for this item. Everyone stays on the same
item.` Only the source this viewer's libmpv loads changes (`EnsureCurrentLoaded`: own link, else the item's `url`); the
item, its place, the anchor and sync are the screen's; nothing is sent. A current item reloads at once. When a link item
fails to play, its sticky notice (§13) has the action **Use my own link…** (or **Use the shared link** when the own link
failed).

**Web** (`ScreenView.tsx:1623-1673`, `:467-474`). **＋ Link** (disabled without `playlist.add_external`) or **Add a link…** on the empty-screen overlay opens a dialog:

| Element | Text |
|---|---|
| Title | `Add a link` |
| Help | `A direct video link (MP4, WebM…) or a YouTube video. Everyone streams it from the source.` |
| Input placeholder | `https://…` |
| Without permission | `You don't have permission to add links in this screen.` |
| When a YouTube id is recognised | `It plays in YouTube's own player, so YouTube's rules apply (some owners don't allow other sites).` |
| Buttons | **Cancel** · **Open now** (tooltip `Play it now, after the current item`) · **Add** (primary) |

The buttons are enabled when the viewer may add links and the text is a YouTube link/id or matches `^https?://\S+$` (case-insensitive). On submit:

1. YouTube → `{kind:"youtube", name:"YouTube video <id>", url: watch URL}`. Otherwise a `url` item, its name found in step 2.
2. Close the dialog. For a `url` item (both **Add** and **Open now**), ask its server first ([§13.1](#131-asking-the-server-web)):
   the name is the file name its server gives in `Content-Disposition` (through the app's `/api/link`), else the last
   non-empty path segment (URL-decoded), else the host name, cleaned ([§13.2](#132-the-name-of-a-link)); the length
   comes from a Matroska header read in byte ranges when there is one, else from a throwaway `<video>` (CORS mode when
   the server allows the page), up to 10 s ([§13](#13-link-items)). For YouTube, look up the title (up to 5 s).
3. If **Open now** was clicked **or there is no current item** → `load`; else `playlist.add` at the end.

Enter in the input submits the form, which acts as **Add**. **Open now** is a plain button (`type="button"`) and acts only when clicked (`ScreenView.tsx:1633-1669`).

**Android** (`kino-enhanced-android/app/src/main/kotlin/me/sriharan/kino/ui/screen/AddLinkDialog.kt`, `ScreenController.addLink`). The web's dialog and rules: **Add a link…** in the Playlist tab (next to **Open files…**) and on the empty-screen overlay, both shown only with `playlist.add_external`. The dialog has the web's title, help, placeholder, permission and YouTube texts; its buttons are **Cancel** · **Open now** · **Add** (primary), enabled when the text is a YouTube link or id or matches `^https?://\S+$` (`LinkItems.isAddable`); the keyboard's Done acts as **Add**. On submit: YouTube → the title is looked up first ([§14.2](#142-title-lookup), 10 s; the notice `Looking up the YouTube video…` shows meanwhile), then `{kind:"youtube", name:title, url: watch URL}`; otherwise (0.4.2, as Windows 0.4.1) a link longer than 2048 characters is refused with the notice `That link is too long (over 2048 characters). Use a shorter link to the video.`; else the server is asked once (`LinkProbe.probe`, [§13.1](#131-asking-the-server-web)'s two steps with libmpv's user agent, at most 4 s, `Checking the link…` in the progress line meanwhile) and `name` = the file name its `Content-Disposition` gives, else the last non-empty path segment (URL-decoded), else the host, else `Link`, cleaned and at most 200 characters (`LinkName.forUrl`, [§13.2](#132-the-name-of-a-link)); offline or slow, the path or host; never refused for the probe. `duration` is `null` (the host's player fills it in, [§13](#13-link-items)). A link shared to Kino in a screen is added the same way. Before 0.4.2 the name came from the path alone (`LinkItems.name`), so a Google Drive link was named `download`.

   Every item name Android sends is safe (0.4.2, `ScreenSession.NewItem.safe`, applied in `playlist.add` and `load`): control characters out, white space collapsed, trimmed, never empty (`Video file`, `YouTube video`, the link's own name), at most 260 characters for local file names and 200 for links and YouTube titles (unit `LinkNameTest`). **Open now**, or no current item → `load`; else `playlist.add` at the end. A refusal shows in the notice under the video. Checked by unit and screenshot tests, not by hand.

### 4.5 Natural sort

Used for the order of picked files, folder contents and drops. Only the files of one batch are sorted. The theatre always appends a batch at `at` (default the end) and never re-sorts the playlist.

- **Windows** `MediaMatch.NaturalCompare` (`MediaMatch.cs:136-162`): walk both strings. When both current characters are ASCII digits, take the whole digit runs, drop leading zeros, compare by length then ordinally (so `2` < `10`, and `02` equals `2` here); continue if equal. Otherwise compare one character with the current culture, ignoring case. At the end, the string with fewer characters left comes first. `null` sorts first.
- **Web** `naturalCompare` = `new Intl.Collator(undefined, {numeric: true, sensitivity: "base"}).compare` (`media.ts:88`). This also ignores accents, and punctuation follows the locale's collation rules, so ties and some orders can differ from Windows.

## 5. Matching items to your own files

Every viewer, the adder included, maps each `local` item to one of their own **candidate** files. Candidates are every file the viewer has offered: added, opened, dropped, "matched" or picked for an item. Matching runs again after every playlist change and every new candidate (`Remap`, `MainWindow.Playlist.cs:55-63`; `remap`, `controller.ts:175-184`).

### 5.1 Comparison rules

| Rule | Value | Source |
|---|---|---|
| Duration tolerance | `|d_host − d_mine| ≤ max(2 s, 0.005 × d_host)` | `MediaMatch.cs:37`, `media.ts:15` |
| Duration match | Both lengths known and within tolerance | `MediaMatch.cs:39-40`, `media.ts:17-18` |
| Name normalisation | Strip the extension when it is 2–6 characters long including the dot and has no space; lower-case; every run of whitespace, `.`, `_`, `-` becomes one space; no leading or trailing space | `MediaMatch.cs:43-60`, `media.ts:21-30` |
| Name match | Normalised names are equal | |

Examples: `The.Show_S01E02.mkv` and `the show s01e02.mp4` both normalise to `the show s01e02`. `Movie (2020).mkv` → `movie (2020)`.

`Compare(item, file)` gives the **match kind** (`MediaMatch.cs:65-71`, `media.ts:34-38`):

| Item length known? | File length known? | Within tolerance? | Name matches? | Kind |
|---|---|---|---|---|
| No or — | — or No | — | Yes | `Match` |
| No or — | — or No | — | No | `Mismatch` |
| Yes | Yes | Yes | Yes | `Match` |
| Yes | Yes | Yes | No | `LikelyMatch` |
| Yes | Yes | No | either | `Mismatch` |

A mismatch only warns. It never blocks playback.

### 5.2 Auto-matching algorithm

`AutoMap(items, candidates, existing)` (`MediaMatch.cs:77-110`, `media.ts:56-85`):

1. Take the `local` items, in playlist order.
2. For each item with an entry in `existing` (the viewer's manual picks), keep that file and mark it used.
3. For every remaining item × candidate pair, compute a score: **3** = duration and name match, **2** = duration only, **1** = name only, **0** = neither. Drop score 0.
4. Sort pairs by score (high first), then by the absolute duration gap (small first; unknown lengths count as infinite). The sort is stable, so ties keep playlist order, then candidate order.
5. Walk the sorted pairs. Assign a pair if the item has no file yet and the file is not used yet (Windows compares paths case-insensitively; Web compares `key`). Mark the file used.
6. Items left over stay unmapped.

Best pairs go first so that a weaker match can't take a file that is a perfect match for a later item. Each file is used for at most one item.

Manual picks for items that left the playlist are forgotten before each run. Windows also clears all manual picks when attaching to a new screen (item ids are per screen) (`MainWindow.Playlist.cs:46-52`). On Web the controller, and with it all picks and candidates, is per screen view.

### 5.3 Manual overrides

| | Windows | Web |
|---|---|---|
| Pick a file for an item | Row menu **Choose my file…** (unmapped) or **Choose a different file…** (mapped); single-file picker, filter `*` | Row button **Choose copy…** (unmapped; tooltip `Choose your copy of this file`) or **Change copy…** (mapped; tooltip `Use a different file on this device for this item`); also **Choose file…** on the "Choose your copy" overlay and **Choose another copy…** on the "Can't play here" overlay |
| What it does | `UseFileForAsync` (:366-373): probe, store as manual pick, re-match. If the pick is a `Mismatch`, status: `⚠ {file} isn't the same length as the host's file. It will play anyway, but may drift out of step.` | `pickFor` (:432-443): read (notice `Reading {name}…`), store as manual pick, re-match. No message at once; the mismatch banner shows if it is the current item. |
| Undo a manual pick | Row menu **Use the automatic match** (shown only when a manual pick exists) | Not available |
| Match without adding | **Match my files…** (always visible; tooltip `Pick a folder with your copies; Kino matches them to the playlist`): folder picker; afterwards status `Matched {m} of {l} items.` Windows 0.6.1: while the files are read the button shows a small ring and `Matching…`. | **Match my files…** (multi-file picker) and **Match a folder…** (folder picker), for everyone. Afterwards notice `Matched {m} of {l} items.`, or `There are no files on the playlist to match yet.` when the playlist has no local items; the notice clears after 6 s if unchanged (`controller.ts:398-411`) |

`m` counts local items with a file, `l` counts local items.

### 5.4 Mismatch indicators and texts

The current item's state is also reported to the theatre as `fileMismatch` (Windows `s.FileMismatch`, Web `s.fileMismatch`) when the current item is local, mapped, and `Compare` gives `Mismatch` (`MainWindow.Playlist.cs:60`, `controller.ts:179-181`).

| Kind | Windows row detail (`PlaylistRow.cs:21-46`) | Web row detail (`ScreenView.tsx:1480-1494`) |
|---|---|---|
| No file | `{len} · Pick your file` (caution colour) | `{len} · no file` |
| Match | `{len} · ✓ your copy` (the name is the title's, so not repeated; 2026-12-04) | `{len} · your copy ✓` |
| LikelyMatch | `{len} · ✓ same length, different name: {file name}` | `{len} · matched: {file name}` |
| Mismatch | `{len} · ⚠ length differs: yours {m:ss or "unknown"} ({file name})` (caution colour) | `{len} · length differs: {file name}` (mismatch colour) |

`{len}`: Windows writes `m:ss` or `h:mm:ss` and leaves out both the length and the ` · ` when the length is unknown (`PlaylistRow.cs:61-65`). Web writes `m:ss` or `h:mm:ss`, and `--:--` when unknown (`kino-enhanced-web/src/ui/common.tsx:34-41`).

Current item with a mismatch:

- Windows: the line `⚠ Your file's length differs from the host's` in the sync overlay, shown with the sync details on or off (`MainWindow.Playlist.cs:397-398`).
- Web: a bottom banner `⚠ Your file's length differs from the host's; it may not line up.`, hidden while an error is shown, at the bottom of the `.bottom-banners` column (`ScreenView.tsx:640-644`).

## 6. The playlist tab

### 6.1 Windows

The side panel sits to the right of the video (never over it). It has a `SelectorBar` with **Viewers | Playlist | Chat** (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:120-124`). The bottom bar's **Playlist** button (icon `Playlist`, tooltip and name `Playlist`) opens this tab (`MainWindow.xaml:710-713`, `MainWindow.Chrome.cs:147`).

**Windows 0.6.0 relayout** (owner 2026-12-13; `MainWindow.xaml` `PlaylistSection`, `PlaylistRow.cs`, `PlaylistLine`, unit
`PlayerRulesTests`), top to bottom: a toolbar: **Add** (`DropDownButton`, `Add` icon; a menu **Files…**, **A folder…** with
`playlist.add`, **A link…** with `playlist.add_external`; hidden with neither) and **Match my files** (`Match` icon, always);
the status line (secondary, polite live region); the link row (`Add a link`, placeholder `https://…/video.mp4, YouTube or
Google Drive`); the list. A row (padding 0,6,4,6, corner 4): a 3 × 28 accent bar (current item only, which also has the
`SubtleFillColorSecondary` fill), then line 1 `{n}. {name}` on one line with an ellipsis (SemiBold when current; the whole
name in the tooltip), line 2 (12): the kind's icon (`File` / `Link` / `YouTube`, 14), the length (`m:ss` or `h:mm:ss`) and
`·`, and the state: `Your copy`, `Your copy: <file>` (same length, other name), `Length differs: yours <len>` and `Pick your
copy` (both in the caution colour, counted in the title), `Shared link`, `Your link: <name>`, `YouTube`. While the pointer
is on a row, 30 × 30 flat buttons at its right: **Play now** (`playback.skip`, not current), **Move up** / **Move down**
(`playlist.reorder`, not first / last), **Remove from the playlist** (`playlist.remove`); they take no focus (Enter on a
row opens its menu, which has them all). Drag to reorder as before. Screen readers hear `Now playing: 2. Film.mkv. File,
1:58:02, Your copy`.

Before 0.6.0, layout of the Playlist section, top to bottom (`MainWindow.xaml:240-280`):

| Row | Content |
|---|---|
| Header (the side panel's title since 2026-12-04, not repeated inside) | `Playlist (empty)`, or `Playlist ({n})`, or `Playlist ({n}) · {w} need attention` where `w` counts rows with a warning (unmapped local items and mismatches) (`MainWindow.Playlist.cs:287-290`) |
| List | One row per item, no selection; a click opens the row menu. Drag to reorder when allowed. |
| Add-link row | Hidden until **Add link…**: text box `https://…/video.mp4`, **Add link**, **Cancel** |
| Status | Small text, hidden when empty; holds the last status message until replaced |
| Buttons 1 | **Add files…** · **Add folder…** (both collapsed without `playlist.add`) |
| Buttons 2 | **Add link…** (collapsed without `playlist.add_external`) · **Match my files…** (always) |

Row layout (`PlaylistRow.cs:14-50`, `MainWindow.xaml:252-258`):

- Line 1: `▶ ` if current, then `{position}. {name}` (1-based). Semi-bold when current. Trimmed with an ellipsis.
- Line 2 (size 12, 75% opacity, wraps): the detail text from [§5.4](#54-mismatch-indicators-and-texts), or `{len} · YouTube: everyone streams it` / `{len} · Link: everyone streams it`. Caution brush when the row warns.

Row menu (`MainWindow.Playlist.cs:325-358`), in this order, each only when its condition holds:

| Item | Condition | Action |
|---|---|---|
| **Play now** | `playback.skip`, and not the current item | `playlist.play` |
| **Choose my file…** / **Choose a different file…** | local item (unmapped / mapped) | manual pick |
| **Use the automatic match** | local item with a manual pick | forget the pick, re-match |
| **Move up** | `playlist.reorder`, not first | `playlist.move` to index − 1 |
| **Move down** | `playlist.reorder`, not last | `playlist.move` to index + 1 |
| separator | before Remove, when something is above it | |
| **Remove from playlist** | `playlist.remove` | `playlist.remove` |
| **No actions available** (disabled) | nothing else applies | |

Without `playlist.add` the Add buttons are hidden, not disabled. The top bar's **Open a file** button (icon `OpenFile`) is always there ([§15](#15-playing-alone-outside-a-screen)). The screen's auto-advance switch is in Screen settings: header `When an item ends`, on `Play the next one`, off `Stop` (`MainWindow.xaml:509-510`).

### 6.2 Web

The side panel has tabs **Viewers ({n}) | Playlist ({n}) | Chat** (`ScreenView.tsx:733-735`). The bottom bar's playlist button (icon `playlist`, tooltip and label `Open playlist`) leaves fullscreen first, then opens the tab (`ScreenView.tsx:230-234`, `:993-995`).

Layout of the tab (`ScreenView.tsx:1403-1536`):

| Row | Content |
|---|---|
| Actions | **＋ Files** · **＋ Folder** · **＋ Link** · **Open now…** (tooltip `Play one file now, after the current item`) · spacer · **Auto-advance** checkbox (only with `screen.settings`; sends `settings.update {autoAdvance}`) |
| Your copies | `Your copies:` · **Match my files…** · **Match a folder…** |
| List or empty text | `The playlist is empty.` |
| Footer | `Local files are matched to your own copies by length, then name. Only names and lengths are shared.` |

**＋ Files**, **＋ Folder** and **Open now…** are disabled without `playlist.add`; **＋ Link** without `playlist.add_external`. **Open now…** is a single-file picker that calls `offerFiles(file, true, openNow: true)`.

Row layout: line 1 = `▶ ` if current, `▷ ` for YouTube or `🔗 ` for links, then the name (full name in the tooltip). Line 2 = `{len}` and, for local items, the match text from [§5.4](#54-mismatch-indicators-and-texts). Buttons on the right, in this order:

| Button | Tooltip | Condition |
|---|---|---|
| **Choose copy…** / **Change copy…** | see [§5.3](#53-manual-overrides) | local item |
| **↑** | `Move up` | `playlist.reorder`, not first |
| **↓** | `Move down` | `playlist.reorder`, not last |
| **▶** | `Play now` | `playback.skip`, not current |
| **✕** | `Remove` | `playlist.remove` |

Rows are `draggable` with `playlist.reorder` ([§8.1](#81-reorder)).

## 7. Drag and drop

### 7.1 Windows

Sources: `kino-enhanced-windows/src/Kino.App/MainWindow.Drop.cs`, `kino-enhanced-windows/src/Kino.Core/Media/DropPlan.cs`.

Files dragged from Explorer can be dropped anywhere in the window. Over the native video window, an OLE drop target takes the drag (`kino-enhanced-windows/src/Kino.Player/FileDropTarget.cs`) and a hint pill is shown centred near the top of the video area, 24 px below the top bar (`MainWindow.Drop.cs:92-104`). Everywhere else XAML takes it and the drag caption says the same words. The hint hides 200 ms after leaving, so moving between drop targets doesn't flicker (:112-123).

Media in a drop (`DropPlan.MediaPaths`, `kino-enhanced-windows/src/Kino.Core/Media/DropPlan.cs:42-57`): every dropped path whose extension is in the media list, plus the top-level media files of every dropped folder; duplicates removed (case-insensitive); sorted by file name, naturally.

Decision (`DropPlan.For`, `DropPlan.cs:29-36`), first rule that applies:

| # | Condition | Action | Caption |
|---|---|---|---|
| 1 | no media files | None (drop refused, hint at 70% opacity) | `No video or audio files here` |
| 2 | not in a screen | PlayHere: play the first file alone | `Play {first file name} here` |
| 3 | exactly 1 file, and the current item is local with no file mapped here | UseAsCopy: manual pick for the current item | `Use as your copy of {item name}` |
| 4 | may `playlist.add` | Add (files already on the playlist are only matched) | `Add to the playlist` / `Add {n} files to the playlist` |
| 5 | otherwise | Match only | `Match with the playlist` / `Match {n} files with the playlist` |

After the drop (`MainWindow.Drop.cs:57-88`), with the state at drop time:

| Action | Toast |
|---|---|
| None | `Nothing to add: drop video or audio files (or a folder of them).` |
| UseAsCopy | `Using {file} as your copy of {item}.` (plus the mismatch status from [§5.3](#53-manual-overrides) if it applies) |
| Add | All added: `Added {file}.` (one file) / `Added {n} files.`. Some only matched (already on the playlist): `Added {n} file; {k} already on the playlist.` (`files` when *n* > 1). None added: `Already on the playlist: matched as your copy.` (one file) / `Already on the playlist: matched as your copies.` (`MainWindow.Drop.cs:74-80`; the count comes from `OfferFilesAsync`, `MainWindow.Playlist.cs:148-183`) |
| Match | `Matched {m} of {l} items.` |

Dropping on the YouTube view can't replace the player page: its navigation guard cancels it ([§14.4](#144-the-player-page-and-the-windows-webview2)).

### 7.2 Web

Sources: `kino-enhanced-web/src/ui/ScreenView.tsx:431-442`, `:485-495`, `:646-659`, `:1679-1700`.

The whole screen (`.screen`: the stage with its bars, and the side panel) accepts drops of files. A drag without files
(a playlist row being reordered, text) is ignored. While files are dragged over it, a full overlay on the video shows
one of (*n* = `dataTransfer.items.length`, so a folder counts as one):

- `Drop to use as your copy` (the current item needs your copy here and *n* is 1),
- `Drop to add {n} to the playlist` (may add, *n* > 1) or `Drop to add to the playlist` (may add),
- `Drop to match with the playlist`.

The overlay hides when the drag leaves `.screen`. On drop:

1. Ignore a playlist row being reordered (drag type `application/x-kino-item`).
2. Collect files: if no folder was dropped, all dropped files; otherwise the loose files plus each folder's top-level media files.
3. None → nothing happens.
4. The current item is local, needs a file here, exactly one file was dropped, and it is a video or audio file by
   extension (`isMediaFile`) → `pickFor(current item, file)`. A lone subtitle (or any other file) goes to step 5.
5. Otherwise → `offerFiles(files, addToPlaylist: may add, openNow: there is no current item)`.

### 7.3 Android: Open with Kino and Share to Kino

Sources: `kino-enhanced-android/core/.../media/Incoming.kt` (the rules and texts, unit-tested),
`app/.../Received.kt` (reading the intent), `MainActivity.kt` `KinoApp`, `ScreenController.kt` `receiveFiles` /
`receiveLink`, `AndroidManifest.xml` (C-13.6, 2026-12-09). A phone has no drag and drop from a file manager, so
Android takes files and links from other apps instead:

- **Ways in:** `VIEW` of a `content:` video or audio file (**Open with**), `SEND` of one video or audio file or of
  `text/plain`, `SEND_MULTIPLE` of video or audio files (**Share**). The URIs come from `EXTRA_STREAM`, else the
  intent's ClipData. `MainActivity` is `singleTask`: Kino is one task, so what is shared while it runs reaches the
  screen it is in (`onNewIntent`); otherwise Kino starts with it. Several files of mixed types (a video and its
  `.srt`) are usually shared as `*/*`, which Kino doesn't claim, so they can't be shared together.
- **Files** follow Windows' drop rules ([§7.1](#71-windows), `Incoming.decide`), first that applies, counting the media
  files (by extension or a `video/` / `audio/` type; subtitle files among them are kept for "Next to the video",
  C-17.2): none → in a screen the notice `Nothing to add: share video or audio files with Kino (or a link).` (or, with
  only subtitle files, `Subtitle files are offered under Subtitles when their video plays.`), in the lobby the
  message `Those aren't video or audio files.`; not in a screen → the first (natural order) plays alone
  ([§15.3](#153-android)); one file while the current item is local with no file here → it becomes your copy (as
  **Choose file…**), notice `Using {file} as your copy of {item}.`; with `playlist.add` → added (files already on
  the playlist only matched), notice `Added {file}.` / `Added {n} files.` / `Added {n} file(s); {k} already on the
  playlist.` / `Already on the playlist: matched as your copy.` (`…copies.`); otherwise matched only, `Matched {m}
  of {l} items.`.
- **Text:** an invite in it (any form the join box takes, also inside a message such as Kino's own invite text) joins
  it, as an invite link does; else its first `http`/`https` link (trailing `.,);!?` left off): in a screen, with
  `playlist.add_external`, it is added as **Add a link…** does (played at once when nothing plays; YouTube with its
  title), notice `Added {name} to the playlist.`; without it `You don't have permission to add links in this
  screen.`; alone, a direct link plays here and a YouTube link says `YouTube videos play only in a screen. Create
  one; it can be just you.` in the lobby. Neither: `Kino can open video links and invites; there's neither in what
  was shared.`
- **Access:** a shared file can be read while Kino's activity lives (Android's grant for that intent); nothing is
  copied, and the grant isn't kept, so after Kino is closed the file must be shared or picked again.

**Android 0.6.0: Open with Kino (docs §13.9, C-13.23).** Ways in also include `VIEW` of `file:` addresses, of files with
no or a generic type (by the 25 extensions, [§12.1](#121-media-extensions); `pathPattern` plus `pathSuffix` on Android 12+),
and of http(s) links typed `video/*` or `audio/*` (a browser's download, a media link); plain web pages are never
claimed, and Kino never makes itself the default (Android asks). A file opened with Kino (`Received.Files.opened`) plays
alone at once, replacing what played alone (also from the lobby), with its resume position, every local option, and
same-named subtitle files that were shared with it or sit beside a readable `file://` video (a `content://` address has
no folder to look in, so Android can't find them there). A media link opened with Kino plays alone as **Play a link**
does. In a screen, one opened file is Open now with `playlist.add`. One file, opened or shared, that can't be added and
matches no item shows the sticky notice `{file} can't play for everyone: you can't add to this screen's playlist.` with
**Play alone instead** (notices carry one action since 0.6.0, `NoticeStack.Notice.action`), which leaves the screen (no
question) and plays it alone. A YouTube link outside a screen waits as `pendingYouTube` and **Make it a screen** opens
straight away (the lobby's Create form, "Starts with {title}"); the new screen starts with that video. Checked by unit,
Robolectric (`OpenWithTest`: `Received.from` and which intents Android offers Kino) and emulator tests
(`OpenWithDeviceTest`), not on a phone.

## 8. Reorder, remove, play, previous and next

### 8.1 Reorder

| | Windows | Web |
|---|---|---|
| Drag | `ListView` with `CanDragItems`/`CanReorderItems`/`AllowDrop` set to `playlist.reorder`. After the drop the row's new index is sent as `playlist.move {id, to}`; if unchanged, the list is redrawn (`MainWindow.Playlist.cs:303-317`). | Rows `draggable` with `playlist.reorder`. A row under the pointer is marked `drop-here`. Dropping on row `i` sends `playlist.move {id, to: i}` (`ScreenView.tsx:1449-1472`). |
| Buttons | Row menu **Move up** / **Move down** | Row buttons **↑** / **↓** |

The theatre's broadcast list is the truth; both clients redraw from it.

### 8.2 Remove

Windows row menu **Remove from playlist**; Web row button **✕**. Both need `playlist.remove`. The theatre picks the successor ([§3](#3-theatre-playlist-operations)). There is no confirmation.

### 8.3 Play an item

Windows **Play now** (row menu); Web **▶** (row). Both need `playback.skip` and are hidden for the current item. The item starts playing for everyone with a scheduled start.

### 8.4 Previous and next

Bottom bar buttons with icons `Previous` / `Next`, tooltips `Previous item (P)` / `Next item (N)` (Windows `MainWindow.xaml:627-634`; Web `ScreenView.tsx:908-925`). Shortcuts N and P, and the system media keys, follow the same enabled state (`MainWindow.Chrome.cs:552-553`).

| Button | Enabled when |
|---|---|
| Previous | `playback.skip` and the current item's index > 0 |
| Next | `playback.skip` and the current item exists and is not the last |

Both send `skip`. Next always starts playing; Previous keeps the play/pause state ([§3](#3-theatre-playlist-operations)).

## 9. The current item: loading states and what the video area says

Both clients set `engine.RequireLoadedItem = true`. The sync engine drives the player only when `LoadedItemId` equals the anchor's `itemId`. Otherwise its zone is **NoFile**: it pauses the player (so the previous file never plays on) and resets the rate (`kino-enhanced-windows/src/Kino.Core/Sync/SyncEngine.cs:137-142`). See [[Reference-Sync]].

### 9.1 Load procedure

`EnsureCurrentLoaded` (Windows `MainWindow.Playlist.cs:66-105`; Web `controller.ts:186-277`), run after every re-match and item change:

1. No current item → `LoadedItemId = null`.
2. YouTube item → switch to the YouTube player and YouTube sync settings ([§14](#14-youtube-items)).
3. Otherwise switch back to the file player (Windows: hide the YouTube view, stop YouTube; Web: `PlaybackSwitch.use(false)`) and the default sync settings.
4. Source: local → the mapped file (none → NoFile; the UI asks for a file); link → its `url`.
5. Web only: a source that failed before is not retried; the error is shown again.
6. Already loading this item and source → wait.
7. Already loaded this source and the player has media → `LoadedItemId = item.id` at once (this is how a file opened before joining is kept, [§15](#15-playing-alone-outside-a-screen)).
8. Otherwise: remember item and source as loading, `LoadedItemId = null`, pause, load the source (Windows `loadfile <src> replace`; Web set `video.src` to a fresh object URL or the link and call `load()`).
9. On load complete (Windows `FILE_LOADED`; Web `loadedmetadata`): if the current item is still the one loading, set `LoadedItemId`; for a `url` item with unknown length, the timeline authority (host or acting host) sends `item.duration` with the player's length, rounded to 3 decimals. If the current item changed meanwhile, start again at step 1 (`MainWindow.Playlist.cs:108-129`, `controller.ts:279-296`).

### 9.2 What the video area says

**Windows.** The hint below is shown in the sync overlay (`MainWindow.Playlist.cs:391-400`, `MainWindow.xaml.cs:332-336`). The overlay opens whenever there is a hint, whether or not **Show sync details over the video** is on (`MainWindow.xaml.cs:454-458`). With the sync details on, the title line `{Host|Viewer} · {zone in words}` shows and the hint goes above the drift line; with them off, the hint shows alone. The sync details default to on until `ReleaseDefaults.Production` is set to `true` (`kino-enhanced-windows/src/Kino.Core/ReleaseDefaults.cs:11-14`).

| State | Text |
|---|---|
| NoFile, local item without a mapped file | `Pick your file for “{name}” (Playlist tab), or drop it here` |
| NoFile, otherwise (loading) | `Loading “{name}”…` |
| Waiting (your copy ended first) | `Your copy has ended. Waiting for the others…` |
| Playing a mismatched copy | `⚠ Your file's length differs from the host's` |

**Web.** Overlays in the video box, first match wins (`ScreenView.tsx:549-617`):

| Condition | Heading | Body | Buttons |
|---|---|---|---|
| No current item, may add files or links | `Pick something to watch` | `Open a video file from this device (or drop it here), or paste a link. Everyone plays their own copy.` | **Open files…** (with `playlist.add`; multi-select; Open now if exactly one file) · **Add a link…** (with `playlist.add_external`) |
| No current item, may not add | `Waiting for the host` | `Nothing is playing yet.` | — |
| An error for the current item | `Can't play here` | the error text | **Choose another copy…** (local items) |
| Current item is local and has no file here | `Choose your copy` | **{name}** ` · {m:ss}` (if known), `Kino never sends video. Pick your own copy of this file, or drop it here.`, `Browsers forget the files you chose when the page reloads, so choose it again after a reload.` | **Choose file…** |
| The browser blocked playback | `▶ Click to start` | `Your browser needs a click before it plays sound.` | the whole overlay is clickable |

Bottom banners (several can show; they stack top to bottom in one centred column, `.bottom-banners`, `ScreenView.tsx:619-645`): the controller notice ([§4.1](#41-files)); the resume offer ([§11](#11-resume-positions)); the format warning with **✕** ([§12.2](#122-web-format-check-formatsts)); the mismatch banner. The bottom bar's sync readout shows `No file` in the NoFile zone (also while loading) and `Waiting for others` in the Waiting zone (`ScreenView.tsx:1345-1371`).

## 10. End of an item and auto-advance

### 10.1 Files and links

The theatre ends the item itself. `endsAt(anchor, item)` (`kino/theatre/src/playlist.ts:50-62`) is `anchor.at + (max(0, duration − position) × 1000) / rate` when the item is current, playing, not YouTube, has a known duration and `rate > 0`; otherwise there is no end. The end time is one of the alarm deadlines (`screen.ts:299-300`). The alarm treats the item as ended at `now ≥ end − 50 ms` (`screen.ts:278-279`).

`itemEnded()` (`screen.ts:1158-1164`):

1. If auto-advance is on (default `true`) and there is a next item → make it current at 0, **playing** with a scheduled start.
2. Otherwise → pause at `item.duration` (or the expected position if unknown).

The host's file length is the reference. A link added without a length can't end until the host's player reports it ([§13](#13-link-items)).

A viewer whose copy is **shorter** reaches its end first. When the expected position is within 0.25 s of the copy's length, the engine pauses at `length − 0.25 s` (seeking there first if it is more than 0.5 s before the end and playing) and enters the **Waiting** zone until the next anchor (`SyncEngine.cs:191-203`, `EndMargin` :269; Web `kino-enhanced-web/src/core/sync.ts:209`, :346-347). A **longer** copy is simply moved on by the next anchor. libmpv runs with `keep-open=yes`, so it stays on the last frame.

### 10.2 YouTube

`endsAt` ignores YouTube items: ads and buffering make their end unpredictable. Instead every viewer reports the end:

- Client: when the YouTube player's state becomes `ENDED` (0) for the current item, send `item.ended {id}`. Both send it at most once per item: Windows through `ReportYouTubeEndedOnceAsync` (`MainWindow.YouTube.cs:96-100`, `:115-123`), Web through its own guard (`controller.ts:132-137`).
- Both also send `item.ended` when the YouTube item can't play here, so such a viewer never holds the screen up. Web: invalid link, IFrame API error, API script blocked (`controller.ts:140-151`, `:199-208`). Windows: invalid link, a YouTube player error, or no WebView2 Runtime; it also clears the loaded-item id, so the others see `no file` for this viewer (`MainWindow.YouTube.cs:73-78`, `:106-113`).
- Theatre (`screen.ts:430-436`, `:872-878`): ignore it unless it names the current item and that item is YouTube. Add the sender's key to `ended`. When every **connected** viewer is in `ended`, call `itemEnded()`. This check also runs when someone disconnects (`screen.ts:1195`). `ended` is cleared whenever the current item changes.
- Anyone with `playback.skip` can move on at any time.

## 11. Resume positions

Each client remembers where each file or link was left, on this device only.

| Constant | Windows (`kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs`) | Web (`kino-enhanced-web/src/core/resume.ts`) |
|---|---|---|
| Storage | `Resume` map in `%LOCALAPPDATA%\Kino\<profile>\prefs.json`, written via a `.tmp` file and a move | `localStorage["kino.resume"]`, JSON `{key: {pos, at}}` (:7) |
| Save every | 5 s (timer, `MainWindow.Player.cs:32-35`) | 5 s (`SAVE_EVERY_MS`, :8) |
| Minimum | 10 s (`ResumeMinSeconds`, :14) | 10 s (`MIN_RESUME_S`, :10) |
| Finished margin | within 15 s of the end (`ResumeEndMarginSeconds`) | within 15 s of the end (`END_MARGIN_S`, :12) |
| Max entries | 500, oldest `UpdatedAt` removed first (:11, :70-72) | 500, oldest `at` removed first (:13, :45-48) |
| Rounding | 0.1 s | 0.1 s |
| Key | Local file: full path, lower-cased. Link: the URL as-is (`KeyFor`, :48). | Local item: `"{name}|{round(duration)}"` (empty after `|` if unknown). Link and YouTube: `url` (else the item id) (`mediaKey`, :18-20). The same key is used for per-file picture settings. |

`SetResume` / `savePosition` rules:

1. Ignore a non-finite position.
2. If the length is known and `position ≥ length − 15` → delete the entry (finished).
3. If `position < 10`: keep whatever was saved before (Web; Windows from 0.4.0, before which it deleted the entry).
4. Otherwise store it with the current time, then trim to 500.

`ResumeAt` / `resumePosition` return the stored position only if it is ≥ 10 s.

**When it is saved.**

- Windows (`RememberPosition`, `MainWindow.Player.cs:216-225`): every 5 s, whenever a file or link is loaded in libmpv (`_viewKey` set) and libmpv is not paused; in a screen only once the current item's own file is the one loaded (0.4.0). YouTube positions are not saved.
- Web, alone (`SoloPlayer.save`, `kino-enhanced-web/src/player/solo.ts:125-130`): every 5 s while the `<video>` is not paused, once its key is known (a file's key needs its length, so from `loadedmetadata`); length = the `<video>`'s. Also once when the lobby is shown and when it is closed or handed to a screen, if it is playing then (`:98-103`, `:111-123`). YouTube can't play alone on the web.
- Web, in a screen (`useResume`, `ScreenView.tsx:1242-1277`): every 5 s while the screen's anchor is playing and the current item is loaded here; length = the player's length, else the item's. YouTube items are saved too.

**When it is used.**

- Windows, alone: when the file finishes loading, seek to the stored position and toast `Resumed at {m:ss} · Home restarts` (`MainWindow.Player.cs:46-56`). Home seeks to 0.
- Windows, in a screen (0.4.0, C-13.21, the web's rule): never applied by itself. Offered when the current item (not YouTube) is loaded here, its file (`KeyFor(path)`) has a stored position, the viewer has `playback.seek`, they haven't answered the offer for this file in this screen, and the timeline's expected position is under 10 s (`LocalPrefs.ResumeOffer`, unit-tested). A sticky toast: `You were at {m:ss} last time.` · **Resume from {m:ss}** (accent; sends `seek` for everyone) · **Dismiss** ([[Reference-Chat-and-Notices]] §12.2). Re-checked on every sync tick (250 ms), so it goes once the item passes 10 s or the permission goes (`UpdateResumeOffer`, `MainWindow.Player.cs:227-262`). An item change clears it; leaving forgets the answers.
- Web, alone: when the `<video>` has its metadata (`loadedmetadata`), the key is made (`soloKey`, `kino-enhanced-web/src/core/solo.ts:20-22`: `"{file name}|{round(length)}"` or the link, the same key as a screen item's, so a file left in a screen resumes alone and the other way round), and a stored position is applied unless it is within 15 s of the end (`soloResume`, `core/solo.ts:58-62`). The toast `Resumed at {m:ss} · Home restarts` shows for 5 s (`resumedNotice`, `core/solo.ts:65`; `kino-enhanced-web/src/player/solo.ts:133-143`; `kino-enhanced-web/src/ui/SoloView.tsx:95-101`). The time is `m:ss`, or `h:mm:ss` from an hour. Home seeks to 0.
- Web, in a screen: never applied by itself. A bottom banner is offered when there is a stored position for the current item's key, the viewer has `playback.seek`, they haven't dismissed it for this key, the timeline's expected position is under 10 s, and no error is shown. Text: `You were at {m:ss} last time.` · **Resume from {m:ss}** (primary) · **✕** (`aria-label` `Dismiss`), in the `.bottom-banners` column (`ScreenView.tsx:621-631`). The condition is re-checked every second, so the offer disappears once the item passes 10 s. **Resume from** sends `seek` for everyone and hides the offer for this key.

## 12. Supported files, format checks and playback errors

### 12.1 Media extensions

The same 25 extensions on both clients (`MediaMatch.cs:30-34`, `media.ts:90-94`), compared case-insensitively:

`.mkv .mp4 .m4v .avi .mov .webm .wmv .flv .ts .m2ts .mts .mpg .mpeg .ogv .3gp .vob .divx .rmvb .mp3 .flac .m4a .aac .ogg .opus .wav`

Windows 0.7.1 adds `.mka` and `.wma` (27), so every type Kino registers for Open with
([[Reference-Lobby-and-Screens#114-open-with-kino-windows-071]]) also counts in a drop or a folder (unit
`OpenWithTests.EveryTypeKinoRegistersIsMediaForDropsAndFolders`).

They decide what a folder and a drop contribute. On Windows libmpv plays far more than this list; picked files are not filtered at all. On Web, picked and dropped files also count as media when their MIME type starts with `video/` or `audio/`.

### 12.2 Web format check (`formats.ts`)

When a file is read (added, matched, dropped or picked), its header is inspected next to the length probe (`controller.ts:414-421`). `probeMedia` reads slices of the file, never the whole file (`kino-enhanced-web/src/core/formats.ts:39-51`):

1. Read the first 4,096 bytes. Fewer than 12 → `unknown`.
2. Bytes 4–7 are `ftyp`, `moov`, `mdat`, `free`, `wide` or `skip` → MP4 family. `ftyp` with brand `qt  ` → `mov`, else `mp4`. Walk top-level boxes (64-bit sizes and size 0 = to end handled; at most 10,000 boxes) until `moov`; skip if `moov` is larger than 16 MiB. In each `trak`: the `hdlr` handler (`vide`/`soun`) and the first sample entry's fourcc in `mdia/minf/stbl/stsd`. For `mp4a`, the `esds` object type refines it: `0x6B`/`0x69` → MP3, `0xA5` → AC-3, `0xA6` → E-AC-3, `0xA9` → DTS.
3. First 4 bytes `1A 45 DF A3` → Matroska. Read up to 4 MiB from the start. EBML `DocType` `webm` → `webm`, else `mkv`. In `Segment` → `Tracks` (stop at the first `Cluster`): each `TrackEntry`'s `TrackType` (1 video, 2 audio) and `CodecID`.
4. `RIFF....AVI ` → `avi`; byte 0 and byte 188 are `0x47` → `ts`; ASF GUID `30 26 B2 75 8E 66 CF 11` → `wmv`; `FLV` → `flv`. No track list for these.
5. Otherwise `unknown`.

Codec tables (name used in messages, and the MIME type asked of the browser; `null` = no browser plays it):

| MP4 fourcc | Name | MIME |
|---|---|---|
| `avc1` / `avc3` | H.264 | `video/mp4; codecs="avc1.640028"` / `"avc3.640028"` |
| `hvc1` / `hev1` | HEVC (H.265) | `video/mp4; codecs="hvc1.1.6.L120.90"` / `"hev1.1.6.L120.90"` |
| `vp09` | VP9 | `video/mp4; codecs="vp09.00.40.08"` |
| `av01` | AV1 | `video/mp4; codecs="av01.0.08M.08"` |
| `mp4v` | MPEG-4 Part 2 | null |
| `apcn` `apch` `apcs` `apco` `ap4h` | Apple ProRes | null |
| `mjpa` `jpeg` | Motion JPEG | null |
| `mp4a` | AAC | `audio/mp4; codecs="mp4a.40.2"` |
| `ac-3` | AC-3 (Dolby Digital) | `audio/mp4; codecs="ac-3"` |
| `ec-3` | E-AC-3 (Dolby Digital Plus) | `audio/mp4; codecs="ec-3"` |
| `dtsc` / `dtsh` / `dtsl` / `dtse` | DTS / DTS-HD / DTS-HD Master Audio / DTS Express | `audio/mp4; codecs="<fourcc>"` |
| `Opus` | Opus | `audio/mp4; codecs="opus"` |
| `fLaC` | FLAC | `audio/mp4; codecs="flac"` |
| `.mp3` | MP3 | `audio/mpeg` |
| `alac` | Apple Lossless | null |
| `mlpa` | Dolby TrueHD | null |

| Matroska CodecID prefix | Name | MIME |
|---|---|---|
| `V_MPEG4/ISO/AVC` | H.264 | `video/mp4; codecs="avc1.640028"` |
| `V_MPEGH/ISO/HEVC` | HEVC (H.265) | `video/mp4; codecs="hvc1.1.6.L120.90"` |
| `V_VP8` / `V_VP9` | VP8 / VP9 | `video/webm; codecs="vp8"` / `"vp9"` |
| `V_AV1` | AV1 | `video/mp4; codecs="av01.0.08M.08"` |
| `V_MPEG2` | MPEG-2 | null |
| `V_MPEG4/ISO/ASP`, `SP`, `AP` | MPEG-4 Part 2 (Xvid, DivX) | null |
| `V_MS/VFW` | a Video for Windows codec | null |
| `V_THEORA` | Theora | `video/ogg; codecs="theora"` |
| `A_AAC` | AAC | `audio/mp4; codecs="mp4a.40.2"` |
| `A_AC3` / `A_EAC3` | AC-3 / E-AC-3 | as MP4 |
| `A_DTS/EXPRESS`, `A_DTS/LOSSLESS`, `A_DTS` | DTS Express, DTS-HD Master Audio, DTS | `dtse`, `dtsl`, `dtsc` |
| `A_TRUEHD` | Dolby TrueHD | null |
| `A_OPUS` / `A_VORBIS` | Opus / Vorbis | `audio/webm; codecs="opus"` / `"vorbis"` |
| `A_FLAC` | FLAC | `audio/mp4; codecs="flac"` |
| `A_MPEG/L3` | MP3 | `audio/mpeg` |
| `A_MPEG/L2` | MPEG audio layer II | null |

An unknown fourcc or CodecID gets `mime: undefined` and is given the benefit of the doubt.

`thisBrowser()` (`formats.ts:305-313`): a type is supported if `MediaSource.isTypeSupported(t)` or `video.canPlayType(t) !== ""`. The browser counts as Chromium if `navigator.userAgentData.brands` contains "Chromium" or the user agent contains `Chrome/`.

`playProblem` (`formats.ts:333-356`), first rule that applies (only the **first** video and **first** audio track are checked):

| Condition | Message |
|---|---|
| Container AVI, MPEG-TS, WMV or FLV | `Browsers can't open {AVI\|MPEG-TS\|WMV\|FLV} files. Use an MP4 or WebM copy, or Kino for Windows.` |
| MKV, not Chromium, and `video/x-matroska` unsupported (and Kino can't rewrap it, below) | `This browser can't open MKV files. Chrome and Edge can, and Kino for Windows plays it.` |
| First video codec fails, HEVC | `This file's video is HEVC (H.265), which this browser can't decode. HEVC plays only in Chrome or Edge on a PC with HEVC decoding. Use an H.264 copy, or Kino for Windows.` |
| First video codec fails, other | `This file's video is {name}, which this browser can't decode. Use an H.264, VP9 or AV1 copy, or Kino for Windows.` |
| First audio codec fails | `This file's audio is {name}, which this browser can't decode{ (the browser plays only the first audio track)}, so it may play without sound. Use a copy with AAC or Opus audio, or Kino for Windows.` The bracketed part is added when a later audio track would play. |

"Fails" means `mime === null`, or a known MIME type the browser doesn't support. A read error gives no problem.

**Rewrapping MKV as MP4 (since 2026-12-09, C-15.4).** For a Matroska file Kino also reads the header itself
(`readMkvHeader`, `kino-enhanced-web/src/core/mkv.ts`: EBML DocType, Info (TimecodeScale, Duration), Tracks, Cues and
Chapters, following the SeekHead to those after the clusters) and decides (`planRemux`, `core/remux.ts`):

1. No Media Source Extensions (`MediaSource`, or Safari's `ManagedMediaSource`): leave it to the browser.
2. The video: the first enabled video track. It must rewrap and the browser must take its MP4 type
   (`MediaSource.isTypeSupported`): H.264 (`V_MPEG4/ISO/AVC`, avcC as CodecPrivate; codec `avc1.PPCCLL` from it),
   HEVC (`V_MPEGH/ISO/HEVC`, hvcC; `hvc1.…` per RFC 6381) or AV1 (`V_AV1`, av1C; `av01.P.LLT.DD`). Otherwise: leave
   it to the browser (its message above applies).
3. The audio: the viewer's pick if any, else the default-flagged tracks first, then file order; the first that rewraps
   and plays: AAC (`A_AAC…`; the AudioSpecificConfig from CodecPrivate, or built from the codec id and rate for old
   `A_AAC/MPEG4/LC`-style tracks; `mp4a.40.{object type}`), Opus (`A_OPUS`, OpusHead → dOps; `opus`) or MP3
   (`A_MPEG/L3`; `mp3`, else `mp4a.6B`, `mp4a.69`). Others (AC-3, E-AC-3, DTS, TrueHD, FLAC, Vorbis) can't be
   rewrapped (C-15.5 isn't built).
4. A browser that can't open MKV (not Chromium, `video/x-matroska` unsupported, and for a `webm` DocType WebM
   unsupported): rewrap (`why: container`). Chromium opens MKV itself: rewrap only when its first audio track can't play
   there (neither rewrappable nor one Chromium's own reader plays: Vorbis, Opus, FLAC, or AC-3/E-AC-3/DTS where the
   platform decodes them) and another track can (`why: audio`), or with the test switch `localStorage["kino.remux"] =
   "always"` (`why: forced`, the browser test).
5. Tracks encrypted or compressed (other than header stripping) don't rewrap.

A rewrapped file's warning: none, unless no audio track can play: `This file's audio is {name}, which this browser
can't decode, so it plays without sound. Use a copy with AAC or Opus audio, or Kino for Windows.` (`remuxProblem`).
Its length is the browser's if it can read it, else the header's Duration (rounded to ms), so it can be added and
matched. It plays through `player/remux.ts` (`MkvRemux`): a MediaSource with one SourceBuffer per track
(`video/mp4; codecs=…`, `audio/mp4; codecs=…`), its duration from the header, an init segment each (ftyp + moov
with one track, mvex/trex; `core/fmp4.ts`), then clusters read one at a time (`readCluster`: SimpleBlocks and
BlockGroups, Xiph, EBML and fixed lacing, header stripping put back, unknown-size clusters up to the next top-level
element) and appended as moof + mdat fragments: video cut at keyframes (a fragment is a whole GOP; timescale 90 kHz;
decode times are the GOP's sorted presentation times, composition offsets signed in a version 1 trun), audio one
fragment per cluster at its sample rate with each frame's length (AAC 1024, MP3 1152 or 576, Opus from each packet's
TOC). It keeps about 30 s buffered ahead of the playhead; past 60 s behind it drops what is over 20 s behind; when the
browser's buffer is full it drops that, or what lies over 60 s ahead, or waits. A seek outside what is buffered reads
on from the last cue at or before the target (`cueBefore`; the first cluster without cues), and video waits for a
keyframe. At the end of the file it ends the stream; a later seek back reopens it. The `<video>` has
`data-remux="mp4"` while it plays a rewrapped file; diagnostics log `rewrap as MP4 ({why})` and the MIME types.
Unit `test/mkv.test.ts` (files written by `scripts/mkv-writer.mjs`); the browser test rewraps an H.264 + Opus MKV
from WebCodecs (forced), plays it with its header's length, seeks past the buffer and shows its text track.

The warning (`⚠ {text}`, bottom banner with **✕**) shows for the batch just offered, or else for the current item's mapped file. **✕** remembers the dismissal per file key for the rest of the screen view (`controller.ts:423-439`). It is hidden while an error is shown.

### 12.3 Web playback errors (`controller.ts:24-69`, `:298-325`)

When the `<video>` reports an error (it must have a `src`), the message depends on the item and `MediaError.code`:

| Item | Code | Message |
|---|---|---|
| local, format problem known | any | the `playProblem` text |
| local | 4 | `This browser can't play this file (format or codec not supported). Try Chrome or Edge, an MP4/WebM copy, or Kino for Windows.` |
| local | 3 | `This file couldn't be decoded in this browser (damaged, or a codec it doesn't support). Try Chrome or Edge, an MP4/WebM copy, or Kino for Windows.` |
| local | other | `The video couldn't be loaded.` |
| link | 2 | `The link stopped loading (network error). Check the connection and try again.` |
| link | 3 | `This video couldn't be decoded in this browser. Try Chrome or Edge, an MP4/WebM copy, or Kino for Windows.` |
| link | other | `This link didn't play here. The server may refuse it (private, expired, or blocked on your network), it may be a web page rather than a video file, or the format isn't supported in this browser.` |

The failed source is remembered and not retried until the viewer picks another copy. For links, the server is asked again ([§13](#13-link-items)) and may replace the message with a more precise one.

### 12.4 Windows codec and playback errors

libmpv runs with `hwdec=auto-safe` and log messages at level `warn` (`kino-enhanced-windows/src/Kino.Player/MpvPlayer.cs:49-62`). Errors become toasts (`MpvPlayer.cs:258-265`, `:312-318`):

| Trigger | Toast |
|---|---|
| `END_FILE` with an error code < 0 | `Can't play this file: {mpv_error_string}` |
| Log line contains `Failed to initialize a decoder for codec '<x>'` | `This file uses the {x} codec, which Kino can't decode on this PC. Try another copy of the file.` |
| Log line contains `Could not open codec` (any case) | `A codec in this file couldn't be opened. Try another copy of the file.` |

A toast is sticky (stays until dismissed or the item changes) when its text starts with `Can't play` or contains `codec` (`kino-enhanced-windows/src/Kino.App/MainWindow.Toasts.cs:150-152`). Sticky toasts are cleared on every item change. Windows has no up-front format check. A link that ends in an error shows the link texts instead ([§13](#13-link-items), 0.4.0).

### 12.5 Android codecs and playback errors

Sources: `kino-enhanced-android/core/.../media/PlaybackProblems.kt` (the rules, unit-tested), `app/.../player/MpvPlayer.kt`
(libmpv's log observer and end-of-file event), `app/.../ui/screen/ScreenController.kt` and `ScreenUi.kt` `VideoMessage`.

- **Decoding (C-15.1):** libmpv `dev.jdtech.mpv:libmpv` 1.1.0, whose FFmpeg has the decoders for H.264, HEVC, AV1
  (also dav1d), VP8, VP9, MPEG-2, MPEG-4, VC-1, AAC, AC-3, E-AC-3, DTS, TrueHD, FLAC, Opus, Vorbis and MP3, and the
  Matroska/WebM, MP4/MOV, AVI, MPEG-TS, FLV, ASF, Ogg and HLS demuxers (checked in the library's `libavcodec.so` and
  `libavformat.so`). `hwdec=mediacodec,mediacodec-copy` for `h264,hevc,mpeg4,mpeg2video,vp8,vp9,av1`, falling back
  to software when the phone's decoder won't take the file. Not every codec has been played on a device.
- **Log:** libmpv's messages at `warn` and above are read while a source loads. `Failed to initialize a decoder for
  codec '<x>'` (every decoder failed) names the codec at once in a notice that stays until **OK** (or, from C-19.4, the
  next item): `This file's picture uses` (module `vd`) / `This file's sound uses` (`ad`) / `This file uses` + ` the
  <name> codec, which Kino can't decode on this device. Try another copy of the file.` The rest of the file may still
  play. FFmpeg names are shown as people know them (`hevc` → `HEVC (H.265)`, `eac3` → `E-AC-3 (Dolby Digital
  Plus)`, `truehd` → `Dolby TrueHD`, `dts`/`dca` → `DTS`, …; others as they are). `Could not open codec` is only
  remembered, and forgotten on `Falling back to software decoding`: a hardware decoder that won't open logs it before
  libmpv falls back (unlike Windows, which shows it at once).
- **End of file with an error:** the video area's `Can't play here` (with `Choose another copy…` for a local item)
  shows, first that applies: the codec message above; `A codec in this file couldn't be opened. Try another copy of the
  file.`; for a link the web's link text (C-14.11), replaced by the server's answer when it says more (0.4.2, §13); `MPV_ERROR_UNKNOWN_FORMAT` (−17): `Kino doesn't recognise this
  file's format: it may not be a video, or it may be damaged. Try another copy of the file.`; −16: `This file has no
  picture or sound Kino can play. Try another copy of the file.`; −13: `This file couldn't be opened. Try another copy
  of it.`; otherwise `This file couldn't be played (<mpv_error_string>). Try another copy of it.` The item is then not
  loaded here, so this viewer reports `nofile`.
- **Playing alone:** the end-of-file text in `Can't play here`; the codec notice isn't shown there yet.

## 13. Link items

- **Adding**: [§4.4](#44-links-and-youtube). Links need `playlist.add_external`.
- **Playback**: every viewer streams the URL directly. Windows hands it to libmpv (`loadfile`), so CORS does not apply. Web (since 2026-12-12, `kino-enhanced-web/src/player/links.ts`): before the `<video>` gets a link, its server is asked ([§13.1](#131-asking-the-server-web)); then
  - a Matroska file the browser can't open, when the server allows the page (CORS) and its size is known, is read in byte ranges (`httpReader`: `Range` GETs that must answer 206; reads under 256 KB come from 256 KB blocks, the last 16 kept; larger reads go straight; one retry on a network error) and rewrapped as MP4 like a local file ([§12.2](#122-web-format-check-formatsts), C-15.4);
  - otherwise the link itself is the `src`: with `crossOrigin="anonymous"` (CORS mode) when the server allows the page, else without (no-cors, as before). CORS mode is not subject to `Cross-Origin-Resource-Policy`, which blocks a cross-site no-cors load (Google Drive sends `same-site`). If a CORS-mode load fails anyway, the link loads once more without it, and stays so for the session (`dropCors`);
  - the format check of a local file ([§12.2](#122-web-format-check-formatsts)) runs on the bytes read the same way, so a codec this browser can't decode is named (for example an AC-3 track: `…plays without sound…` when rewrapped, `…may play without sound…` when the browser opens the file itself), and the warning can be dismissed as a file's. A Matroska link's chapters show; its embedded subtitle tracks don't (they need the file).
  - Files never get `crossOrigin` (it is removed when a file loads). YouTube has its own player. Nothing draws the video on a canvas.
- **Length**:
  - Web, when adding: from the Matroska header read for the format check when there is one, else `probeLinkDuration(url, cors)` loads metadata in a throwaway `<video>` (CORS mode when the server allows the page) for at most 10 s; the result (or `null`) is sent as `duration` (`media.ts`).
  - Windows, when adding: none; `duration` is `null`.
  - Afterwards: when the timeline authority's player has loaded a `url` item whose `duration` is still `null`, it sends `item.duration` with the player's length (Windows `MainWindow.Playlist.cs:123-125`; Web `controller.ts:290-293`). The theatre accepts only the first value, re-broadcasts the playlist and the item, and schedules the end. Until then the item can't end by itself, so auto-advance stops there.
- **Why it failed (Web)**: when a link doesn't play, `probeLink(url)` asks its server again ([§13.1](#131-asking-the-server-web)) and its answer replaces the first message:

| Answer | Message |
|---|---|
| 404 or 410 (from the GET; or from `HEAD` when the GET doesn't get through) | `The link answered {status} {statusText}: the video isn't there any more.` |
| other ≥ 400 (the same way; a `HEAD` 405 or 501 alone says nothing) | `The link answered {status} {statusText}: it may be private, expired, or blocked on your network.` |
| a web page: the GET's `Content-Type` is `text/html` or `application/xhtml+xml` (a `HEAD` saying so is not enough) | `That link is a web page, not a video file. Use a direct link to the video itself (for example one ending in .mp4 or .webm).` |
| CORS refusal, network error, timeout | none |

**Android 0.5.0** (core `media/GoogleDrive.kt` with Windows' rules and tests, `LinkProbe`, `media/OwnLinks.kt`; unit
`GoogleDriveTest`, `OwnLinksTest`, Robolectric `LobbyAndLinksTest`): **Drive share links** (C-14.12) as Windows 0.6.0/0.6.1:
view, preview, `open?id` and `uc?id` links (resource key kept) become the direct download link, probed as a browser asks
(Google's hosts get a browser's user agent in the probe and in libmpv; every other link libmpv's), named after the file;
a folder, a private file, the download limit, the virus-scan page (its Download anyway form followed once) and a deleted
file say why; a Drive link that fails to play shows Drive's reason. For Add a link, Open now, Share to Kino and playing
alone; the Add a link dialog stays open while it checks ("Checking…" with a spinner in the button pressed) and shows why
a link can't be added. **Your own link** (C-14.13): a link row's menu has `Use my own link…` (`Use a different link of
my own…`) and `Use the shared link`; the row says `Your link: …`; "Can't play here" offers it too. Kept per screen
and item in the profile's preferences (at most 500 per screen, 200 screens), dropped when the item leaves the playlist.

### 13.1 Asking the server (Web)

`probeLinkHttp(url)` (`kino-enhanced-web/src/player/links.ts`), each request `mode: "cors"`, `cache: "no-store"`, no
referrer, 5 s timeout:

1. `HEAD`. If it answers 2xx with a `Content-Type` that is not a web page, and a `Content-Length` that is not `0`,
   that is the answer: CORS allowed, its type and length.
2. Otherwise (no answer, not 2xx, a web page, no type, or length 0; Google Drive answers `HEAD` with
   `200 text/html`, length 0): `GET` with `Range: bytes=0-15`; the body is cancelled as soon as the headers are in.
   Its status and type decide (the table above); the size is from `Content-Range` when the page may read it.
3. "CORS allowed" = either request got an answer the page could read (the browser only hands the page an answer
   whose `Access-Control-Allow-Origin` is `*` or the app's origin).

Together with it (`linkFacts`, kept 5 minutes per URL), the app's own Worker is asked about the link:
`GET /api/link?url=<encoded>` (`kino-enhanced-web/worker/link.ts`; same origin only, 403 cross-site; GET only, 405
otherwise; 400 for anything but http(s), more than 2048 characters, a user or password, a private, loopback or
link-local host, or a port that isn't the default, except for a request from this machine: `CF-Connecting-IP`
loopback, as under `wrangler dev`, never in production). The Worker sends `GET` with `Range: bytes=0-0`, following redirects, 5 s timeout, cancels the body
unread and answers `{ name, type, size, status }`: the file name from `Content-Disposition` (cleaned, or `null`),
the type without parameters, the whole size (from `Content-Range`, or a 200's `Content-Length`) and the status;
`{ "error": "upstream" }` with 502 when the server can't be reached. Never the content. The answer is cached 5 minutes
(per data centre; the browser `private, max-age=300`). The file's size is the page's own probe's, else the Worker's.

### 13.2 The name of a link

The file name in `Content-Disposition` (`dispositionName`, `kino-enhanced-web/src/core/link.ts`): `filename*`
(RFC 5987: `charset'lang'percent-encoded`, UTF-8 or ISO-8859-1) first, then `filename` (quoted with `\"` escapes, or
a bare token; a plain value that is clearly percent-encoded is decoded); only the last part of a path is kept. Else
the last non-empty path segment, URL-decoded (kept as written if it isn't valid percent-encoding); else the host
name; else `Link`. Cleaned (`cleanLinkName`): control characters out, whitespace collapsed, trimmed, at most 200
UTF-16 units (never half a surrogate pair), and **never empty**. So a Google Drive link
`…/download?id=…&export=download` is named after the file, not `download`. Used by the screen's link dialog
(**Add** and **Open now**) and when a link plays alone ([§15.2](#152-web)); the title shows the fallback until the
server has answered. Windows does the same since 0.4.1 (`kino-enhanced-windows/src/Kino.Core/Media/LinkName.cs`, unit `LinkNameTests`; one probe when the link is added, §4.4; a raw UTF-8 `filename="…"` that arrives read as Latin-1 is read as UTF-8 again; any folder part is dropped). Android does the same since 0.4.2 (`kino-enhanced-android/core/.../media/LinkName.kt`, a port of Windows' rules and tests, unit `LinkNameTest`; one probe when the link is added or played alone, §4.4, §15.3).

- **Why it failed (Windows, 0.4.0, C-14.11)**: `Can't play this file` for a link becomes the sticky toast `This link didn't play here. The server may refuse it (private, expired, or blocked on your network), it may be a web page rather than a video file, or the format isn't supported.`; then `LinkProbe.ExplainAsync` (`kino-enhanced-windows/src/Kino.Core/Media/LinkProbe.cs` `ProbeAsync`, unit `LinkProbeTests`) asks the server, 5 s in all, following redirects, with libmpv's user agent (`libmpv`, so the server answers as it answers the player), in the web's two steps (0.4.1): `HEAD`; if that is not 2xx with a type that isn't a web page and a length that isn't 0 (or got no answer), a `GET` with `Range: bytes=0-1023`, of which at most 1 KB is read even when the server ignores the range (200 with the whole file). A web page only when that `GET` says `text/html` / `application/xhtml+xml` or its first bytes start with `<!doctype html`, `<html` or `<head`; a refusal is the `GET`'s status (the `HEAD`'s if the `GET` got no answer); neither answered → network error; a web-looking `HEAD` with a `GET` that failed says nothing more. Before 0.4.1 a `HEAD` saying `text/html` was enough, so a Google Drive download link (`HEAD` 200 `text/html`, length 0; ranged `GET` 206 `application/octet-stream`) was called a web page. Windows can read any answer (no CORS), so it adds one case: no answer at all (name lookup, refused connection, TLS) → `The link couldn't be reached (network error). Check the connection and try again.` The status texts and the web-page text are the web's (`{statusText}` is the reason phrase, left out when there is none, as over HTTP/2); a timeout keeps the first text. The answer replaces the first toast if the link is still the one loaded (`MainWindow.Toasts.cs:125-149`).

- Resume positions for links are keyed by the URL on both clients.
- **Android** (2026-12-08): libmpv (`loadfile`), as Windows. https is verified: FFmpeg has no system certificate store on Android, so the app ships Mozilla's CA bundle (curl's `cacert.pem` as an asset, pinned by its SHA-256 in `CaBundleTest`), copies it to `files/mpv/cacert.pem` when it differs and sets `tls-ca-file` and `tls-verify=yes` (mpv-android's way; `MpvPlayer.ensureCaBundle`). A link that ends in an error says the web's `This link didn't play here. The server may refuse it (private, expired, or blocked on your network), or it may be a web page rather than a video file.` (a file keeps `This file couldn't be played. Try another copy of it.`); then (0.4.2) its server is asked (`LinkProbe.explain`, Windows' rules and texts, 5 s, `core/.../media/LinkProbe.kt`, unit `LinkProbeTest`: Drive over a fake and over a local server, a plain server, a web page, 403, 404, 410, a network error, a server ignoring Range, HEAD refused but GET served, slow) and a clearer reason (a refusal with its status and reason phrase, the usual phrase when HTTP/2 gives none; a web page; no network) replaces the text in `Can't play here` if that link is still the one loaded (`ScreenController` watching `MpvPlayer.errorFlow`, `MpvPlayer.explainLinkError`). libmpv's own error lines for a link (`error` level, at most 6 per load, any URL replaced by `<link>`) go to the diagnostics as `link error (<module>): …`. The player is mpv 0.42 with FFmpeg 9.0.2 and Mbed TLS 3.6.7 (checked in the library); FFmpeg follows redirects (8 at most) and sends Range itself when it seeks; no extra HTTP options are set. Device test (CI emulator, `ScreenDeviceTest.online_links_play`): an https MP4 loads and plays within 30 s.

## 14. YouTube items

### 14.1 Video id parsing

Same rules in the theatre (`kino/theatre/src/protocol.ts:287-294`), Windows (`kino-enhanced-windows/src/Kino.Core/Media/YouTube.cs:10-28`) and Web (`media.ts:104-112`). The clients trim first; the theatre's string reader trims too.

1. A bare id: exactly 11 characters from `[A-Za-z0-9_-]`.
2. Or the whole text matches:

```
^https://(?:www\.|m\.|music\.)?(?:youtube\.com/(?:watch\?(?:.*&)?v=|shorts/|embed/|live/)|youtu\.be/)([A-Za-z0-9_-]{11})(?:[?&#/].*)?$
```

So: `https` only, hosts `youtube.com`, `www.`, `m.`, `music.` and `youtu.be`; paths `watch?…v=` (`v` may be any query parameter), `shorts/`, `embed/`, `live/`; after the id only `?`, `&`, `#` or `/` and anything. Case-sensitive. `http://` links, `youtube-nocookie.com` and playlists without `v=` are not YouTube links (an `http(s)` one becomes an ordinary link item).

The stored URL is always `https://www.youtube.com/watch?v=<id>`.

### 14.2 Title lookup

`GET https://www.youtube.com/oembed?format=json&url=<encoded watch URL>`, no API key.

| | Windows (`MainWindow.YouTube.cs:126-137`) | Web (`ScreenView.tsx:1703-1715`) |
|---|---|---|
| Timeout | 10 s (shared `HttpClient`) | 5 s |
| Result | `title`, cut to 200 characters | `title` trimmed, cut to 200 characters |
| Fallback | `YouTube video {id}` | `YouTube video {id}` |

### 14.3 Player and sync

Both clients drive the official IFrame Player API with YouTube's own controls hidden. Player variables: `controls` 0 (1 with native controls on), `disablekb: 1`, `rel: 0`, `playsinline: 1`, `fs: 0`, `iv_load_policy: 3`, `modestbranding: 1`; Web also passes `origin: location.origin` (`kino-enhanced-web/src/player/youtube.ts:99-108`, `kino/directory/public/yt.html:35`).

| Behaviour | Rule |
|---|---|
| Load | `cueVideoById({videoId, startSeconds: 0})`: cued, paused at 0. The engine seeks and starts it. |
| Ready | The item counts as loaded (`LoadedItemId` set) when the player reports state `CUED` (5), `PLAYING` (1) or `PAUSED` (2) for the requested id. |
| Position | Last reported `getCurrentTime()` (every 200 ms), plus the time since that report while `PLAYING`; capped at the duration. `null` before any report while `UNSTARTED` (−1) with no duration. |
| Duration | `getDuration()` if > 0, else unknown. |
| Paused | state `PAUSED`, `CUED` or `ENDED`, or `UNSTARTED` when not asked to play. |
| Buffering | state `BUFFERING` (3), or `UNSTARTED` while asked to play (an ad, or a click-to-play wall). |
| Seek | `seekTo(t, true)`; the local time is set to `t` at once. |
| Speed | Ignored: no rate correction. |
| Sync settings | Enter/exit correction 0.5 s, hard seek 1.5 s, max deviation 0, paused seek tolerance 0.25 s, initial seek latency 0.5 s (`kino-enhanced-windows/src/Kino.Core/Sync/SyncSettings.cs:12-20`, `kino-enhanced-web/src/core/sync.ts:49-57`). |
| Volume | Kino's volume, capped at 100 (Windows `min(100, slider)` with the slider at 0–200, `MainWindow.Player.cs:150`; Web `round(volume × 100)` with volume 0–1). Mute follows Kino's mute. No boost. |
| Quality | Can't be set: the IFrame API's quality calls do nothing. YouTube picks it from the player size and connection. The screen's `youtubeQuality` (feature `youtube.quality`) applies only to native playback (§14.6). |
| Not shown for YouTube | Subtitles, audio tracks, chapters, picture settings. |

**Native controls toggle.** Each viewer can show YouTube's own controls on their device; its gear sets quality and captions. Kino keeps that player on the shared timeline.

- Windows: the audio track menu shows only a toggle item `Show YouTube's controls (quality, captions)` during YouTube items (`MainWindow.Chrome.cs:210-224`). With it on, the WebView2 takes the mouse.
- Web: the audio track button is replaced by a gear button (icon `settings`, tooltip `YouTube's own controls on this device: its gear sets the quality (YouTube doesn't let other sites set it)`, `aria-label` `YouTube's controls`, `aria-pressed`) (`ScreenView.tsx:955-964`). With it on, the frame takes the mouse.
- Turning it on or off destroys and rebuilds the player. Windows and Android (page `yt.html`): `loadVideoById` (playing) or `cueVideoById` (paused) at the same time, in one call. Web (`youtube.ts` `setNativeControls`, since 2026-12-08): the video is cued paused and the sync engine resumes it on the shared timeline (its "should be playing but isn't" step seeks to the shared time plus its seek delay and plays), because a resume at the old time lands late.
- **Never seek or play while a cue is pending** (web, since 2026-12-08): between `cueVideoById` and the video's cued (or playing/paused) state, `seek` keeps only the last target and `setPaused(false)` only records the wish; both are sent once it is cued. YouTube answers a seek or play sent in that gap with error 2 and then plays anyway; before this fix the web showed "This YouTube link isn't valid" and its overlay blocked the video.
- **Error grace** (web): a player error is reported only if the same video doesn't reach cued, playing or paused within 2 s (`ERROR_GRACE_MS`); otherwise it is logged (`<id> ready after an error: ignored`) and dropped.

Otherwise the YouTube area never takes the mouse or focus, so clicks reach the video area (double-click fullscreen; a single click plays or pauses on Windows, and does nothing on the web since 2026-12-12) and keys stay Kino's shortcuts.

**IFrame error texts:**

| Code | Windows (`YouTubePlayer.cs:226-230`) | Web (`youtube.ts:48-53`) |
|---|---|---|
| 101, 150 | `The owner of this YouTube video doesn't allow it to be played in other apps.` | `The owner doesn't allow this video to be played outside YouTube.` |
| 100 | `This YouTube video is private or no longer available.` | `This video is private or was removed.` |
| 2 | `YouTube couldn't play this video (error 2).` | `This YouTube link isn't valid.` |
| other | `YouTube couldn't play this video (error {code}).` | `YouTube couldn't play this video (error {code}).` |
| API script failed to load | — | `The YouTube player couldn't be loaded (blocked on this network?).` |
| Stored URL has no valid id | toast `This YouTube link isn't valid.` | error `This YouTube link isn't valid.` |

Windows shows these as sticky toasts; Web shows them in the "Can't play here" overlay. Both report the item as ended ([§10.2](#102-youtube)).

**Autoplay (Web).** After `playVideo()`, if the player is neither `PLAYING` nor `BUFFERING` 2,500 ms later and Kino still wants it to play, the "▶ Click to start" overlay is shown. A click calls `playVideo()` from the gesture (`youtube.ts:239-252`, `ScreenView.tsx:476-480`). Windows starts WebView2 with `--autoplay-policy=no-user-gesture-required`, so it never needs a click.

### 14.4 The player page and the Windows WebView2

Windows can't embed YouTube from a local page (embeds need a real https origin), so it loads `https://kino.sriharan.me/yt` (`YouTube.cs:22`), served from `kino/directory/public/yt.html`. The page does nothing in a normal browser; it talks only through `window.chrome.webview`.

WebView2 setup (`kino-enhanced-windows/src/Kino.App/YouTubePlayer.cs:68-86`):

- Created on the first YouTube item, with user data in `%LOCALAPPDATA%\Kino\WebView2` (via `KinoPaths.For("WebView2")`).
- Browser arguments: `--autoplay-policy=no-user-gesture-required --disable-features=HardwareMediaKeyHandling,MediaSessionService` (so the system media keys stay Kino's).
- Dev tools, default context menus and the status bar are off. New windows are refused.
- **Navigation guard**: any navigation whose URI doesn't start with `https://kino.sriharan.me/` is cancelled, so a dropped file or a link aimed at the top frame can't replace the player.
- Messages are accepted only from that origin.
- The view is `IsHitTestVisible=false` and `IsTabStop=false` unless native controls are on. While a YouTube item is current, the libmpv window is hidden and paused, the engine's player is switched to YouTube, and a 500 ms timer updates the time display (`MainWindow.YouTube.cs:31-65`).

Messages, app → page (`PostWebMessageAsJson`). The page ignores every command until its player is ready; the app holds back only `load` until `ready` arrives.

| `cmd` | Fields | Page does |
|---|---|---|
| `load` | `id`, optional `at` | `cueVideoById({videoId: id, startSeconds: at or 0})` |
| `play` / `pause` | — | `playVideo()` / `pauseVideo()` |
| `seek` | `t` | `seekTo(t, true)` |
| `volume` | `v` (0–100) | `setVolume(clamped v)` |
| `mute` | `on` | `mute()` / `unMute()` |
| `stop` | — | `stopVideo()` |
| `controls` | `on`, `id`, `at`, `playing` | Rebuild the player with `controls` 0/1; then `loadVideoById` (playing) or `cueVideoById` at `at` |

Page → app (`chrome.webview.postMessage`):

| `type` | Fields | When |
|---|---|---|
| `ready` | — | Player `onReady` (again after each rebuild) |
| `time` | `t` (current time), `d` (duration), `s` (state) | Every 200 ms once ready |
| `state` | `state` | `onStateChange` |
| `error` | `code` | `onError` |

**WebView2 Runtime missing.** If the WebView2 can't start, the app tries again next time and shows a sticky toast (`YouTubePlayer.cs:64-66`):

- No runtime installed: `YouTube items need the Microsoft Edge WebView2 Runtime, which isn't on this PC. Install it from https://go.microsoft.com/fwlink/p/?LinkId=2124703 and open the item again. Your own files still play.`
- Runtime present but start failed: `YouTube couldn't start on this PC ({exception message}). Your own files still play.`

The runtime version (or `not installed`) is also written at the top of the saved diagnostics file (`MainWindow.Screen.cs:38`).

Web uses the IFrame API directly in the page (`https://www.youtube.com/iframe_api`, loaded once), mounted as a `div.yt-box` over the video box; `PlaybackSwitch.use()` pauses the other player and hides the inactive element (`kino-enhanced-web/src/player/switch.ts:22-30`).

### 14.5 Android

Android plays YouTube items with the same IFrame player, on the same page (`https://kino.sriharan.me/yt`), in an Android `WebView` (`kino-enhanced-android/app/src/main/kotlin/me/sriharan/kino/player/YouTubePlayer.kt`). The page is unchanged: it was written for WebView2's `window.chrome.webview`, and Android gives it that object.

- **Bridge.** A `WebMessageListener` named `kinoBridge` and a document-start script, both for the origin `https://kino.sriharan.me` only (androidx.webkit `addWebMessageListener`, `addDocumentStartJavaScript`). The script defines `window.chrome.webview` with `postMessage(m)` (sends `JSON.stringify(m)` through `kinoBridge`) and `addEventListener("message", f)` (calls `f({data})` with each parsed command), then posts `{type:"hello"}` so the app has a reply channel before `ready`. Commands and reports are those of [§14.4](#144-the-player-page-and-the-windows-webview2). Messages are taken only from the main frame at that origin.
- **WebView setup.** Made on the first YouTube item, with the application context, and kept for the rest of the screen. JavaScript and DOM storage on; `mediaPlaybackRequiresUserGesture = false` (the engine starts the video, as Windows' autoplay policy); file and content access off; no new windows. Navigation guard: a main-frame navigation to anything not under `https://kino.sriharan.me/` is refused (YouTube's frame is a subframe). If the renderer crashes or is killed, the WebView is dropped (Kino keeps running) and the item shows `YouTube stopped working here. Open the item again. Your own files still play.`
- **Touch.** Unless YouTube's own controls are on, a layer over the WebView takes every touch, so taps reach Kino's video area; the WebView isn't focusable and is hidden from accessibility. With the controls on, it takes touches.
- **Native controls.** As on Windows: during a YouTube item the Audio track sheet shows only the switch `Show YouTube's controls (quality, captions)`; turning it on or off rebuilds the player at the same video and time.
- **Engine.** A `PlaybackSwitch` (as Windows) routes the engine to libmpv or the YouTube player; YouTube items use `SyncSettings.YouTube`. libmpv is stopped while a YouTube item is current. `YouTubeClock` (`core/media/YouTubeClock.kt`) holds the §14.3 rules: position extrapolated from the 200 ms reports while `PLAYING`, capped at the duration, `null` before any report; paused/buffering as in the table; the item counts as loaded at `CUED`, `PLAYING` or `PAUSED` after the load. After a `load`, `time` reports are ignored until the player reports a state, so the old video's reports can't mark the new one loaded. The same wait holds back `seek`, `play` and `pause` after a load and after the controls switch rebuilds the player (the page cues the video itself then): sent earlier, they reach a player with no video and YouTube answers error 2 (the web's bug, fixed in `e60c4de`); the engine sends them again on its next step.
- **Sound.** Kino's volume capped at 100, and Kino's mute (the viewer's own, or a call taking the audio).
- **End and errors.** `item.ended` once per item ([§10.2](#102-youtube)) at `ENDED`, on an IFrame error, an invalid link, or when the player can't run here; on an error the loaded-item id is cleared, as Windows. Texts are Windows' ([§14.3](#143-player-and-sync)), shown in the video area's `Can't play here`. Android's own:

| Case | Text |
|---|---|
| The WebView lacks `WEB_MESSAGE_LISTENER` or `DOCUMENT_START_SCRIPT` (an old Android System WebView) | `YouTube items need a newer Android System WebView. Update it and open the item again. Your own files still play.` |
| No WebView, or it failed to start | `YouTube couldn't start on this phone ({message}). Your own files still play.` |
| The player page didn't load | `The YouTube player couldn't be loaded (blocked on this network?).` (the web's text) |

- **Title lookup** for links added on Android: as [§14.2](#142-title-lookup), 10 s, `YouTube video {id}` on any failure (`YouTube.title`).
- **On CI's emulator** (`ScreenDeviceTest.online_links_play`, 2026-12-08): the WebView, the page and the bridge work (the item gets cued), but YouTube answers play with error 150 (`The owner of this YouTube video doesn't allow it to be played in other apps.`) for Big Buck Bunny, which plays on the web and in Kino for Windows. A browser user agent (without `; wv`) made no difference, and neither did turning off the `X-Requested-With` header (`WebSettingsCompat.setRequestedWithHeaderOriginAllowList` with no origins: supported there, still error 150), so both are left as they were; YouTube limits players on cloud machines, so the test accepts "plays, or says why it can't", as the web's browser test. Whether YouTube plays on a phone is to be checked by hand.
- **Not yet checked on a phone:** whether YouTube keeps playing while Kino is in the background (the WebView's page may be paused by the system). Checked by unit and screenshot tests, not by hand.

### 14.6 Native YouTube playback (spec 2026-12-13; Windows 0.7.0, Android 0.5.0)

Owner decision 2026-12-13; spec [[docs]] §15.6. Windows first, then Android; the web keeps the IFrame player.

| Rule | Detail |
|---|---|
| Engine | libmpv with yt-dlp (shipped with the app; its own copy updated at most once a day, a failed update keeps the old one). The item plays like a link: Kino's controls, picture settings, chapters, boost, file sync settings with rate correction (not the YouTube settings of §14.3). |
| Stream choice | yt-dlp format `bv*[height<=H]+ba/b[height<=H]/wv*+ba/w`, H = the viewer's own quality choice, else the screen's `youtubeQuality` (default 1080; `auto` → the display's height rounded up to the next step). [[Reference-Subtitles-View-and-Storage]] §3.5. |
| Loaded / duration | As for links (libmpv). |
| End | `item.ended` once per item, as before (§10.2): the theatre still waits for every viewer on YouTube items. |
| Fallback to the IFrame player | yt-dlp missing or won't start; it can't open the video (error, sign-in, age or region wall, members-only, DRM, an unsupported live stream); the stream fails or shows no picture within 20 s of loading. A failure after playback started is first retried natively once at the shared position. Then the item stays in the IFrame player (§14.3–14.5) for the rest of the session. Notice (sticky toast): `Playing this video in YouTube's own player: Kino couldn't open it directly ({reason}).`; the reason is logged and in the diagnostics. |
| Captions | Subtitle tracks: the uploader's, then YouTube's automatic captions in the video's own language, titled `{language} (auto-generated)`; no machine translations. Fetched when chosen. Default Off. Own files and shared subtitles work. |
| Audio languages | Audio tracks described by YouTube's language code and name; automatic choice: the original, else the first. Switching keeps the position. |
| Audio panel | No `YouTube's own controls` switch while native; it comes back only in the fallback. |
| Tracks for everyone | Apply to captions and audio languages as to a file's tracks ([[Reference-Subtitles-View-and-Storage]] §3.4). |

**Windows 0.7.0** (`Kino.Core/Media/YtDlp.cs`, `YtInfo.cs`, `YtPlayback.cs`, `Kino.App/MainWindow.YouTubeNative.cs`; unit
`YouTubeNativeTests`):

| | |
|---|---|
| Files | `yt-dlp\yt-dlp.exe` (yt-dlp's official build: `yt-dlp.exe` on x64, `yt-dlp_x86.exe` on x86, `yt-dlp_arm64.exe` on ARM64; it carries the EJS scripts), `yt-dlp\qjs.exe` (QuickJS-ng: `qjs-windows-x86_64.exe` on x64, `qjs-windows-x86.exe` on x86 and ARM64, where Windows runs it through its x86 emulation: QuickJS-ng has no ARM64 Windows build), `version.txt`, `THIRD-PARTY-NOTICES.txt`; pinned with SHA-256 in `tools/Fetch-YtDlp.ps1` (yt-dlp 2026.12.12, QuickJS-ng 0.18.0), required by `Build-Release.ps1` |
| Writable copy | `<data root>\yt-dlp\yt-dlp.exe` (portable: `Data\yt-dlp`), made from the shipped one when missing or when a newer Kino ships a newer one (`version.txt` against `update.json`'s `version`); a copy that can't be made leaves the shipped one in use |
| Update | a minute after start, in the background, at most once a day (`update.json`: `lastCheck`, `version`): HEAD `https://github.com/yt-dlp/yt-dlp/releases/latest` (its redirect names the tag); if newer, `SHA2-256SUMS` of that tag and this architecture's file from `releases/download/<tag>/`, the SHA-256 compared, a test run (`--version` must print the tag), then the file is moved over the copy (never while yt-dlp runs). Kino's own check rather than `yt-dlp -U`, which installs a build without a checksum after a warning. Any failure is logged and keeps the copy |
| Run | `yt-dlp --ignore-config --no-playlist --no-progress --no-colors --no-js-runtimes --js-runtimes quickjs:<qjs.exe> --compat-options no-certifi --cache-dir <data root>\yt-dlp\cache -J -- <watch URL>` off the UI thread, no console window (`CreateNoWindow`), UTF-8, one run at a time, stopped (with its children) after 60 s. `no-certifi`: Windows' certificate store, as the rest of Kino (a company's TLS inspection works). The answer is cached for the session (3 h; older ones are asked again since the links expire) |
| Choice | the format string applied by Kino to `-J`'s list (yt-dlp lists formats worst first: "best" is the last that fits): playable = `https`/`http`/`m3u8`/`m3u8_native`, no DRM, not a storyboard; `bv*` needs a known video codec and a height; `ba` = audio-only with a known codec (an unknown codec such as `iamf` is left out). So a quality change needs no second extraction |
| To libmpv | one `edl://` address: `!new_stream;!no_clip;!no_chapters;<video>`, then one stream per audio language (original first), each with `!track_meta,lang=…,title=…`; only the playing language is opened, the others are `!delay_open,media_type=audio,codec=…` (opened when chosen; `!delay_open` must come before `!track_meta`) with `length=`; every value escaped by length (`%n%…`). Per-file options: `aid=<language>`, `sid=no`, the hosts' `User-Agent` and comma-free headers (`http-header-fields`), `start=` for a reload. A muxed format alone is its plain link. Checked offscreen with libmpv 0.42 (vo/ao null) on Big Buck Bunny: loaded in 0.8 s, AV1 1080p, seek 2 s, speed 1.05, audio language switch at the same position, captions added |
| Log | `youtube` lines: the extraction (formats, heights, languages, captions, time), yt-dlp's warnings and errors, the choice (`item i1: native, cap 1080 (Screen), YouTube 1080p av01… + mp4a.40.2 (en), edl (https://rr1---…googlevideo.com/videoplayback)`), the picture, a retry, the fallback with its reason (also in Save diagnostics); googlevideo and timedtext links never with their query (signed, and they name the viewer's IP) |
| Fallback | `YtPlayback`: after a yt-dlp error (its reason in words: age, sign-in, members, private, country, DRM, live, unavailable, no network, the challenge, else `yt-dlp: <its message>`), missing files, a live stream, no picture 20 s after the load (libmpv's picture aspect known), or a stream error before the picture; after the picture one error is retried natively at the shared position with a fresh extraction, the next falls back. The libmpv file is closed, the item plays in the WebView2 for the session (reset on leaving the screen) |
| Busy | the buffering ring shows while yt-dlp reads the video |
| End | `eof-reached` sends `item.ended` once, as the IFrame player does |
| Captions | `From YouTube: {title}` in the Subtitles list; the WebVTT (else SRT) file is fetched with the hosts' user agent into `%TEMP%\Kino\captions\<id>.<n>.<lang>.<ext>` when chosen and added with `sub-add <file> select <title> <lang>`; chosen again after a reload |
| Chapters | yt-dlp's `chapters` written as an FFmpeg metadata file (`;FFMETADATA1`, `[CHAPTER]` with `TIMEBASE=1/1000`, `START`, `END` = the next one's start or the duration, `title` with `= ; # \` escaped by a backslash) to `%TEMP%\Kino\captions\<id>.chapters.txt` and given as the per-file option `chapters-file` (libmpv's `chapter-list` can't be set as text); the chapter drop-up and marks then work as for a file, without pictures |

**Android 0.5.0** (`player/YouTubeExtractor.kt`, core `media/YouTubeStreams.kt`; `ScreenController`): no yt-dlp on a
phone: **NewPipe Extractor** (TeamNewPipe, v0.27.1, GPL-3.0-or-later, from JitPack; Java APIs desugared) finds the
streams, its requests through OkHttp, on the IO pool, 25 s at most. The picture (≤ the quality cap, §3.5 of
[[Reference-Subtitles-View-and-Storage]]: H.264, then VP9, then AV1) is loaded with its sound beside it as libmpv
`audio-files` (one per audio language, the original first) and the client's user agent (YouTube refuses another
client's); captions are added as subtitle tracks from YouTube's timedtext address as WebVTT (`fmt=vtt`; YouTube lists
TTML, which libmpv can't read), the uploader's first, then the automatic ones titled `{language} (auto-generated)`, off
until chosen. The normal sync engine and settings apply (not §14.3's). **Fallback** to §14.5's WebView player after an
extraction error or no picture within 20 s of loading (one native retry after a stream that had started drops), with the
notice "Playing this video in YouTube's own player: Kino couldn't open it directly ({reason})." and the reason in the
diagnostics; the item stays there for the session. `YouTube's own controls` only there. Its end is reported as the
WebView's (the screen waits for everyone). About credits NewPipe Extractor. The device test accepts native playback, the
fallback, or the fallback's error (YouTube refuses CI's cloud emulator).

## 15. Playing alone (outside a screen)

Both clients can play a file or a link on this device without joining a screen, with the local options (picture,
volume, subtitles from your own files) and resume ([§11](#11-resume-positions)). Nothing is sent to a theatre.

### 15.1 Windows

Ways in: the top bar's **Open a file** button (icon `OpenFile`, single-file picker, any type) (`MainWindow.xaml.cs` `OnOpenClick`), a drop ("Play {name} here", [§7.1](#71-windows)), a file or URL on the command line, and since **0.7.1** **Open with Kino** from Explorer or a default app ([[Reference-Lobby-and-Screens#114-open-with-kino-windows-071]]). A file or link from outside goes through `OpenFromOutside` (`MainWindow.OpenWith.cs`, rules `OpenRequests`, `Kino.Core/Media/OpenRequests.cs`): the start-up file is opened as soon as the window has loaded, **before** the theatre list (playing alone needs no theatre); launches handed over before that wait until it is open, so the window's own file is the first.

**Several files at once (0.7.1).** Explorer starts one Kino per selected file, a moment apart. Files arriving within **2 s** of the previous one (measured from the last arrival, so a long selection stays one) count as one selection, as a drop of the same files does: alone, the first to reach Kino plays and the others are **ignored**, with the 6 s notice `Kino plays one file at a time alone: playing {name}, {n} other file(s) left out. Make it a screen to play them as a playlist.` (each new count replaces it); in a screen, the first opens (below) and the others are offered as a drop's are (`OfferFilesAsync(addToPlaylist: playlist.add)`: added, or only matched). Explorer starts them in the selection's order, so "first" is normally the first selected.

`OpenMedia(pathOrUrl)` (`MainWindow.xaml.cs`):

- **Not in a screen**: a YouTube link (0.7.1) plays natively (below). Anything else: remember it as the loaded source, title = file name (or the link's name), load it, leave the lobby (the home page goes, a dialog over it closes), **unpause** at once. Play/pause and seeks act on the local player only. When the file is ready its picture settings, resume position ([§11](#11-resume-positions)) and a same-named subtitle file (offered, not turned on) apply. Home restarts it.
- **In a screen** (`OpenInScreenAsync`, `InScreenOpening`; 0.7.1, docs §13.9): show the video page, then
  - a local path with `playlist.add` → `OfferFilesAsync([path], addToPlaylist: true, openNow: true)`: not yet on the playlist → `load` (Open now); already on it (mapped to an item with the same name) → only matched;
  - a local path without `playlist.add`: offered for matching; if it is this viewer's copy of an item → the notice `Using {file} as your copy of {item}.`; otherwise the sticky notice `{file} can't play for everyone: you can't add files to this screen's playlist.` with **Play alone instead**;
  - a link with `playlist.add_external`: a YouTube link → `load` of a `youtube` item titled by oEmbed; any other link is checked and named as Add link does ([§13](#13-link-items)), then `load` (Open now; before 0.7.1 it was appended with `playlist.add`); without the permission → the same notice (`… you can't add links …`) with **Play alone instead**.
  - **Play alone instead** leaves the screen (the host is asked first, as Leave asks: [[Reference-Lobby-and-Screens#122-leaving]]) and plays it alone. Nothing is added anywhere.

**YouTube alone (0.7.1).** A YouTube link outside a screen plays natively as a screen's YouTube item does ([§14.6](#146-native-youtube-playback-spec-2026-12-13-windows-070-android-050)): the title reads `YouTube video` while yt-dlp reads it (the busy spinner shows), the streams for this viewer's own quality (no screen: their choice, else 1080p, or Auto) and YouTube's original audio go to libmpv as one `edl://` address with the chapters file, and it plays at once titled with the video's title. Its resume key is the watch address. If yt-dlp is missing or can't open it (or no stream fits), nothing stays loaded and the sticky notice `This YouTube video can't play alone here ({reason}). Make it a screen to watch it in YouTube's own player; it can be just you.` offers **Make it a screen**, which opens the dialog below for that video (title from oEmbed); the screen then starts it from 0, playing. There is no embed fallback alone.

**Make it a screen (0.7.1, C-13.24, docs §13.9;** `MainWindow.MakeScreen.cs`, rules `SoloHandover` in `Kino.Core/SoloHandover.cs`, unit `SoloHandoverTests`**).** While something plays alone (not in a screen, a file name known), the top bar shows **Make it a screen** ([[Reference-Player-Layout#3-top-bar]]). It opens a dialog over the video, `Make it a screen` ([[Reference-Lobby-and-Screens#71a-windows-make-it-a-screen-dialog-071]]). Creating a screen while something plays alone, from this dialog **or the home page's Create card**, hands it over:

1. What plays is described (`SoloSourceAsync`): a file → `local`, its name and its probe's length (as when added); a link → `url` with its address, name and the player's length; native YouTube → `youtube` with the watch address, title and length. A link must be `http`/`https` and at most 2048 characters, else it stays alone with the reason.
2. The screen is created and joined with its **sync engine held** (`ScreenSession.CreateAsync(holdPlayback: true)`: after the join's clock burst the engine stays disabled), so nothing pauses, seeks or reloads the player. Open before joining's offer is skipped for it, and nothing is loaded for the screen's item until step 4.
3. `load` (Open now) is sent; the theatre makes it current, paused at 0. Kino waits for that item (a new id, the same kind) and its anchor, at most 10 s.
4. The item is mapped to what plays: a file by hand (`_manual`, so no other copy of the same length is picked), a YouTube video by giving the screen's native state yt-dlp's answer and the streams playing; then `EnsureCurrentLoaded` adopts what libmpv has (the same instance; subtitles, audio track and picture settings stay).
5. The position is read from libmpv now, with the play state. With `playback.seek` and a position of 0.05 s or more, `seek` is sent: while paused to that position; while playing **ahead by the time to the theatre's scheduled start**, `rtt/2 + clamp(rtt/2 + 150 ms, 200 ms, 800 ms)` (the theatre's lead for one viewer, docs §14.5; rtt the clock's, 200 ms before one is measured), so the timeline's start lands where the player will be. Then, if playing and with `playback.toggle`, `play`. So: `load`, `seek {to}`, `play` (playing at 10:00 with a 200 ms round trip: `seek 600.35`); paused at 10:00: `load`, `seek 600`; at the start: `load` (and `play`).
6. Kino waits (at most 5 s) for the anchor with that position and state, and while playing until its start time has come (at most 1 s; before it the engine would pause and wait); then the engine is released and follows the timeline. What is left is a small drift that speed correction eases away (within 0.25 s nothing happens): never a pause, a seek or a reload. No "Resume from" offer appears for the file.

A theatre error while waiting, no answer within 10 s, or a theatre that is unavailable keeps it **playing alone**: the screen is left again (the engine never touched the player) and the reason is shown, in the dialog (`It still plays alone: the screen couldn't start with it ({reason}).`), or as a sticky notice once the dialog has closed. The name, visibility and size of the screen created are remembered (`LocalPrefs.LastScreenName`, `LastScreenPrivate`, `LastMaxViewers`; never the password). `--create` with a media argument goes the same way (the automated sync tests then also run `--autoplay`).

**Open before joining** (`MainWindow.xaml.cs`, `AttachSession`). When a screen is **joined** while a local file is loaded alone, the file is offered with `openNow: true`, and `addToPlaylist` only if the screen's playlist is empty. So in an empty screen someone who may add makes it the first item; otherwise it is only matched. Because the file is already in libmpv, `EnsureCurrentLoaded` adopts it without reloading ([§9.1](#91-load-procedure) step 7), but the screen's paused anchor at 0 applies to it. A link played alone is not carried into a joined screen. A **created** screen uses Make it a screen's hand-over instead (0.7.1).

The lobby page can be shown over it with the top bar's `Lobby` button; playback goes on behind it
(`MainWindow.Lobby.cs` `OnLobbyButtonClick` doesn't pause).

Checked by unit tests (`OpenWithTests`, `SoloHandoverTests`) and code review, not by hand.

### 15.2 Web

Sources: `kino-enhanced-web/src/core/solo.ts` (rules), `kino-enhanced-web/src/player/solo.ts` (`SoloPlayer`), `kino-enhanced-web/src/ui/SoloView.tsx` (the
player), `kino-enhanced-web/src/ui/Lobby.tsx:67-90`, `:157-187` (ways in), `kino-enhanced-web/src/ui/App.tsx:69-80`, `:132-160` (state and hand-over).

**Ways in** (all from the lobby, [[Reference-Lobby-and-Screens#5-lobby-web-layout]]):

- `Watch alone:` **Open a file**: a single-file picker, `accept="video/*,audio/*,.mkv,.mov,.avi,.ts,.m2ts,.flac,.opus"`
  (`SoloView.tsx:36-42`).
- **Play a link**: the `Play a link` dialog. The text is trimmed; it must match `^https?://\S+$` (case-insensitive)
  and parse as a URL; it is kept as `new URL(text).toString()`, as the screen's link dialog keeps links, so both use
  one resume key (`soloLink`, `core/solo.ts:31-41`). A YouTube link or bare id is refused with
  `YouTube videos play only in a screen. Create one; it can be just you.` (`YOUTUBE_ALONE`, `:25`). A link is
  asked about and loaded as in a screen ([§13](#13-link-items)); its title is the end of its path (else its host)
  until the server's file name arrives ([§13.2](#132-the-name-of-a-link)). Before 2026-12-12 the title was the whole
  link.
- A drop anywhere on the lobby (overlay `Drop to watch alone`), and in the player a drop (overlay `Drop to play here`)
  or its top bar's **Open a file**, which replace what is playing.

**What plays** (`soloPick`, `core/solo.ts:50-56`): of the files given (a dropped folder gives its top-level media,
as in a screen, [§7.2](#72-web)), the first one that is video or audio by extension ([§12.1](#121-media-extensions)) or
by a `video/` or `audio/` MIME type, in natural order ([§4.5](#45-natural-sort)). A subtitle file (`.srt`, `.vtt`,
`.ass`, `.ssa`) given with it and named after it (`matchesVideo`) is offered in the Subtitles panel as
`Next to the video: {name}`, not turned on. None: `Those aren't video or audio files.` (in the lobby's message card,
or as a toast in the player). In the player, dropping one subtitle file alone turns it on as `Your file: {name}`.

**Opening** (`SoloPlayer.show`, `player/solo.ts:49-77`), once the player's `<video>` is on the page:

1. Close what was open alone before (`dispose`: pause, remove `src`, `load()`, revoke the object URL).
2. Switch the playback to the `<video>` (a screen may have left the YouTube player in front) and set its speed to 1.
3. A file: `src` = a new object URL of the file, and check its format in the background
   ([§12.2](#122-web-format-check-formatsts)); a problem shows as a dismissable bottom banner `⚠ {problem}`. A link:
   `src` = the link.
4. `load()`, then **play at once** (as Windows unpauses at once). If the browser refuses (`NotAllowedError`), the
   overlay `▶ Click to start` / `Your browser needs a click before it plays sound.` asks for a click.
5. When it is ready: resume ([§11](#11-resume-positions)) and the per-file picture settings, under the same key.

Play, pause and seeks act on the `<video>` directly; there is no timeline, anchor, sync engine or offset. A load
error shows the overlay `Can't play here` with the same texts as in a screen
([§12.3](#123-web-playback-errors-controllerts24-69-298-325)): `fileProblem` (or the file's known format problem)
for a file, `linkProblem` for a link, then the `HEAD` check's reason when the server lets the page read it; for a
file the button **Open another file…** opens the picker (`player/solo.ts:145-160`, `SoloView.tsx:327-339`).

**Lobby while it is open.** The player's **Lobby** button shows the lobby; the `<video>` leaves the page, so it is
paused, and whether it was playing is remembered. The lobby then reads `Playing alone: {title} · Back to video · Close`.
**Back to video** shows the player again, playing on if it was playing; **Close** stops it. Unlike Windows, it does not
keep playing behind the lobby.

**Open before joining** (`App.tsx:132-141`, `carryIntoScreen`, `core/solo.ts:72-78`, `ScreenView.tsx:114-120`).
When a screen is created or joined (from the lobby, or by an invite in the address) while something is open alone:

- the solo player is closed and the `<video>` emptied right after the join succeeds, before the screen's player starts,
  so the screen's sync never drives the solo file; if the join fails, nothing changes;
- a **file** is offered to the new screen's `MediaController` once: `offerFiles([file], addToPlaylist: playlist is
  empty, openNow: true)` ([§4.1](#41-files)). So in an empty screen (a new one) someone with `playlist.add` sends
  `load` and it becomes the first item; in a screen with items, or without `playlist.add`, it is only matched as
  this viewer's copy. The file is read again (length and format) and loaded from a new object URL; the position is
  not kept, but the in-screen resume offer applies ([§11](#11-resume-positions));
- a **link** is not carried, as on Windows.

The same rule as Windows' (`MainWindow.xaml.cs:227-230`), including adding to the empty playlist of a screen that was
joined, not only created ([§18](#18-possible-bugs-and-open-questions) item 3).

**What is kept.** Nothing about playing alone is in the address, and a reload closes it (browsers forget picked
files). The subtitle choice lasts while the file is open; the resume position, picture settings, volume, subtitle look
and subtitle timing are stored as in a screen ([[Reference-Subtitles-View-and-Storage]]).

The player's layout alone is in [[Reference-Player-Layout]] (§3, §6 and §24).

### 15.3 Android

Sources: `kino-enhanced-android/core/src/main/kotlin/me/sriharan/kino/core/media/Solo.kt` and `ResumePositions.kt` (rules), `app/.../ui/screen/ScreenController.kt` (the player alone, resume, the hand-over), `app/.../ui/solo/SoloScreen.kt` (the player), `app/.../ui/lobby/AloneUi.kt` (the lobby row and the Play a link dialog).

- **Ways in:** the lobby's watch-alone row, as the web's ([[Reference-Lobby-and-Screens#5-lobby-web-layout]] item 5): `Watch alone:` **Open a file** (the system's single-file picker, video and audio) · **Play a link** (the web's dialog, texts and rules: a full `http`/`https` link with a host; a YouTube link or id shows `YouTube videos play only in a screen. Create one; it can be just you.` and **Play** stays off). In the player, **Open a file** replaces what plays.
- **Playing:** the same libmpv player as in a screen, with no engine or theatre; it plays at once (as Windows). A link (0.4.2) is titled by its path or host at once (`LinkName.forUrl`), and its server is asked meanwhile (as when one is added, §4.4; `Checking the link…` replaces `Playing alone` under the title for those up to 4 s): the file name it gives becomes the title (and the lobby row's), so a Google Drive link reads as its file. Before, the title was the whole link. The player alone: a top bar (**Lobby** with the `leave` icon, the title, `Playing alone`, **Open a file**), the video (16:9; filling the height in landscape), the seek row, ±10 s and play/pause; no side panel. **0.6.0:** the alone player is the screen's player ([[Reference-Android-Design]] §2): the same controls and sheets, and Picture, Audio and Subtitles apply to what plays alone (its picture settings under the resume key; Off, the file's tracks, Next to the video, Load a file…, timing and look); sharing and tracks for everyone stay screen-only. It has fullscreen (a double tap in the middle third toggles it, the sides seek 10 s), and **Make it a screen** (under the controls on a phone held upright with the ⋮ menu, the top bar otherwise). A load error shows `Can't play here` with **Open another file…**.
- **Resume:** when the file is ready, its key is made as the web's (`{file name}|{round(length)}`, or the link; the same key as a screen item's) and a stored position applies unless it is within 15 s of the end. Android has no Home key, so the toast reads `Resumed at {m:ss}` with **Start over** (seek to 0), for 5 s.
- **Lobby while it is open:** **Lobby**, or Back, shows the lobby and pauses it (the web, not Windows), remembering whether it was playing; the row then reads `Playing alone: {title}` · **Back to video** (plays on if it was playing) · **Close**, and for a file `A screen you create now starts with it.`
- **Open before joining:** after a create or a join succeeds, the solo player is closed before the screen's player starts; a file is offered once to the screen as Open now ([§4.1](#41-files)), added only if the playlist is empty, else only matched; a link stays behind. If the join fails nothing changes.
- **Resume positions** ([§11](#11-resume-positions)): the web's rules (`ResumePositions`): stored in the app's own preferences (`kino_resume`, `kino_resume.<profile>` for a profile other than the default; never backed up), saved every 5 s — alone while not paused, in a screen while the anchor plays and the current item is loaded here (YouTube items too), with the player's length, else the item's; under 10 s an older position is kept; within 15 s of the end it is removed; 500 entries, the oldest going first; 0.1 s. Also saved when the lobby is shown, when it is closed or handed to a screen, and when Kino's player is torn down. In a screen the web's bottom banner: `You were at {m:ss} last time.` · **Resume from {m:ss}** · ✕ (`Dismiss`), under the same conditions, re-checked every second.

- **Make it a screen (0.6.0, docs §13.9, C-13.24):** creating a screen while a loaded file or link plays alone (from the player's Make it a screen, or Create in the lobby) makes it the first item (a file as this device's candidate, so its row reads ✓ your copy; a link by its address). The player is not stopped or reloaded: the sync engine is held off it (`PlaybackSwitch.held`) from before the screen exists until the theatre's anchor matches where it is and whether it plays (`seek`, then `play`), then drives it and closes the small drift by speed (`MakeScreen`, unit `MakeScreenTest`, `MakeScreenHandoverTest` against the real engine: never paused, never rewound). The subtitle choice goes with it. A refusal keeps it playing alone with the reason in the form; if the item never becomes current within 10 s, the screen is left and it plays on alone, with the reason in the lobby. Made from the lobby, it plays if it was playing. A waiting YouTube link starts the screen with that video instead (what played alone stays behind). Joining keeps the older rule (Open now, added only to an empty playlist; a link stays behind). The Create form starts from the last screen's name and Public or Private (prefs `lastScreenName`, `lastScreenPrivate`).

Checked by unit, screenshot and emulator tests (`OpenWithDeviceTest`: no second load, not rewound), not on a phone.

## 16. Windows and Web side by side

| Topic | Windows | Web |
|---|---|---|
| Add buttons without permission | hidden | disabled |
| Open now for files | top bar **Open a file**, Open with (0.7.1) and the command line; file already on the playlist (same name) → only matched | **Open now…** in the playlist tab; file already on the playlist (same name) → that item plays (`playlist.play`) |
| Open now for links | **Open now** in the Add a link row; a link opened from outside (Open with, the command line; 0.7.1) | **Open now** in the link dialog; also used when nothing is current |
| Bare YouTube id in the link box | refused (must be an absolute http(s) URL) | accepted |
| Link length when adding | not probed | probed for up to 10 s |
| Link name length | not cut (the theatre rejects > 260) | cut to 200 |
| File filter for "Add files" | none | `accept` list; non-media dropped by extension/MIME |
| Length probe | libmpv, 10 s | `<video>` metadata, 15 s |
| Up-front format check | none | `formats.ts` |
| Match-only actions | **Match my files…** (folder) | **Match my files…** (files) and **Match a folder…** |
| Undo manual pick | **Use the automatic match** | none |
| Row actions | click → menu | inline buttons |
| Auto-advance control | Screen settings switch | Playlist tab checkbox |
| "Pick your file" prompt | a line in the sync overlay (shown with the sync details off too) | full overlay "Choose your copy" |
| Drop caption | counts files, follows `DropPlan` exactly | counts dragged items (a folder counts as one); the whole screen accepts drops |
| Resume key | lower-cased full path / URL | `name|round(duration)` / URL |
| Resume in a screen | saved, never offered | saved, offered as "Resume from m:ss" |
| Resume alone | applied with a toast | applied with a toast, same words |
| Ways to play alone | top bar **Open a file**, a drop, the command line | lobby **Open a file**, **Play a link**, a drop on the lobby; in the player **Open a file** and a drop |
| Links alone | any URL libmpv opens; YouTube natively (0.7.1), else **Make it a screen** offered | direct `http`/`https` links only; YouTube refused |
| Lobby while playing alone | playback goes on behind it | the file pauses; **Back to video** plays on |
| Position under 10 s | deletes the entry | ignored (old entry kept) |
| YouTube positions | not saved | saved |
| YouTube error texts | see [§14.3](#143-player-and-sync) | see [§14.3](#143-player-and-sync) |
| Natural sort | custom digit-run comparer | `Intl.Collator` numeric, base sensitivity |

Fixed on 2026-12-03 (no longer differences): the YouTube end report is sent once per item on both, also on errors;
de-duplication on adding uses the same same-name rule on both.

## 17. Differences from the spec

Compared with [[docs]] §13–§15 and §19.3, §22. **Spec updated 2026-12-09 (C-0.10):** items 6 (§14.12 names
`item.duration`) and 9 (§19.3 lists every message) are resolved; §13.7 now says a resume position is only ever an offer
inside a screen (item 5: Windows still never offers it, roadmap C-13.21).

1. **§13.3 default order.** Natural A–Z order applies within one added batch only. The theatre appends each batch (or inserts at `at`) and never re-sorts.
2. **§13.4 step 4.** Unmapped items show "Pick your file" on Windows (row detail, and a line in the sync overlay, with or without the sync details). Web says `no file` in the row and shows a "Choose your copy" overlay.
3. **§13.5 indicators.** The spec shows ✅ for Match and LikelyMatch. Code: Windows `✓ your copy` / `✓ same length, different name: {file}`; Web `your copy ✓` / `matched: {file}`. The spec doesn't say what happens when a length is unknown; code decides by name alone (equal → Match, else Mismatch).
4. **§13.6** links to "§14.11" for YouTube rules; the rules are §14.13.
5. **§13.7 "used … when the host restarts an item".** Not implemented as such. Web offers "Resume from" whenever the timeline is under 10 s, which includes a restart; Windows never offers it in a screen. Windows also saves positions in a screen at any time libmpv isn't paused, not only "while playing" the screen. Under 10 s, Windows forgets the entry; Web keeps the older one. The keys differ between clients.
6. **§14.12 "no client has to report the end".** True for files and links with a known length. A link added without a length needs the host's `item.duration` first. YouTube items need `item.ended` from every connected viewer (§14.13 says this).
7. **§14.13 skip ahead.** Anyone with `playback.skip` can skip, not only the host.
8. **§15.5 "a clear message that names the codec".** Windows names the codec only when libmpv logs `Failed to initialize a decoder for codec '…'`; other failures say `Can't play this file: …` or `A codec in this file couldn't be opened.`
9. **§19.3** lists `skip`, `playlist.*`, `item.ended` and the `playlist` message as "planned"; they are implemented. `item.duration` is not listed at all.
10. **§22** has no entry for the playlist limit (200 items), item name length (1–260), URL length (2,048), or the resume constants.
11. **§13.1** lists `.mkv` and `.avi` as URL examples; Web can't play AVI at all, and MKV links only in Chromium (local MKV files are rewrapped elsewhere since 2026-12-09; links aren't).

Fixed on 2026-12-03:

- §13.3 drag in, "the window says which will happen": the web caption now counts the dragged items ([§7.2](#72-web)).

## 18. Possible bugs and open questions

Things that look wrong, or that the code alone doesn't settle:

1. **YouTube `ended` survives seeks.** The theatre clears `ended` only when the current item changes. If a viewer finishes, the host seeks back, and the others later finish, the screen advances while that viewer is mid-video (`kino/theatre/src/screen.ts:430-436`). Neither client re-sends `item.ended` for the same item id (`controller.ts:134`, `MainWindow.YouTube.cs:120-121`).
2. **Windows link from the command line in a screen** is added with the whole URL as its name, without YouTube detection or the 260-character limit (`MainWindow.xaml.cs:409`). A long URL is rejected by the theatre; a YouTube URL becomes a plain link.
3. **Windows "open before joining"** adds the file whenever the joiner may add and the playlist is empty, not only for the host of a new screen as the comment says (`MainWindow.xaml.cs:227-230`).
4. **Web folder drops vs folder picks.** A picked folder also contributes its top-level subtitle files; a dropped folder contributes only media (`ScreenView.tsx:454-464` vs `:1679-1700`).
5. **Open question:** whether libmpv's `ytdl` hook is active in the main Windows player (it isn't disabled there, only in the probe). If a `youtube-dl`/`yt-dlp` binary were present, a YouTube URL added as a plain link might play in libmpv. The code doesn't settle this.
6. **Open question:** which item order Web uses when a drop mixes loose files and folders. Each folder's files are sorted, then `offerFiles` sorts all media again by name, so the final order is natural by file name across folders.

Fixed on 2026-12-03:

- Windows YouTube failures held the screen: Windows now sends `item.ended` once on an error, an invalid link or a missing WebView2 Runtime ([§10.2](#102-youtube)).
- De-duplication could swallow a new file: only a file mapped to an item with the same name is skipped now; a length-only match is added ([§4.1](#41-files)).
- Windows "Pick your file" prompt gone in production: the hint shows with the sync details off ([§9.2](#92-what-the-video-area-says)).
- Web drops outside the stage: the whole `.screen` takes drops ([§7.2](#72-web)).
- Web drop of one non-media file as a copy: only a video or audio file becomes your copy ([§7.2](#72-web)).
- Web link dialog and Enter: Enter adds; **Open now** acts only on click ([§4.4](#44-links-and-youtube)).
- Windows "Added N files." toast counted matched files: the toast now counts added and already-listed files apart ([§7.1](#71-windows)).
