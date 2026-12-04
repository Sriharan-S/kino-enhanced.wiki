# Reference: Player screen layout and controls

This page records the player screen as the Windows client (WinUI 3 + libmpv) and the Web client (React + HTML5 video)
build it today. It covers every bar, button, slider, pop-up and overlay, with order, sizes, colours, icons, tooltips,
accessible names, enable and visibility rules, timings, z-order and keyboard shortcuts. It also covers windowed and
fullscreen behaviour, system media controls, the About and update notices, and the production defaults. The spec
summary is [[docs]] §15.4 and §16. What chat, notices, subtitles and the playlist *do* is on the sibling pages linked
below; this page only says where they sit. Android and Linux clients should match this layout unless a row says it is
platform-specific. Sizes are DIP on Windows and CSS px on the web. Sources are cited as `repo/path:line`.

## Contents

1. [Overall structure](#1-overall-structure)
2. [ASCII sketches](#2-ascii-sketches)
3. [Top bar](#3-top-bar)
4. [Video area](#4-video-area)
5. [Bottom bar: seek row](#5-bottom-bar-seek-row)
6. [Bottom bar: buttons](#6-bottom-bar-buttons)
7. [Volume, mute and boost](#7-volume-mute-and-boost)
8. [Picture and sound](#8-picture-and-sound)
9. [Audio track menu](#9-audio-track-menu)
10. [Side panel](#10-side-panel)
11. [Windowed and fullscreen](#11-windowed-and-fullscreen)
12. [Mouse on the video](#12-mouse-on-the-video)
13. [Keyboard shortcuts](#13-keyboard-shortcuts)
14. [Overlays over the video](#14-overlays-over-the-video)
15. [Windows airspace](#15-windows-airspace)
16. [Window size, DPI and title](#16-window-size-dpi-and-title)
17. [Other pages over the stage (Windows)](#17-other-pages-over-the-stage-windows)
18. [About and update notices](#18-about-and-update-notices)
19. [System media controls](#19-system-media-controls)
20. [Production defaults](#20-production-defaults)
21. [Icons](#21-icons)
22. [Colours](#22-colours)
23. [Constants](#23-constants)
24. [Windows and Web differences](#24-windows-and-web-differences)
25. [Known issues and open questions](#25-known-issues-and-open-questions)

Related pages: [[Reference-Chat-and-Notices]], [[Reference-Playlist-and-Media]], [[Reference-Subtitles-View-and-Storage]],
[[Reference-People-and-Roles]], [[Reference-Sync]], [[Reference-Lobby-and-Screens]], [[Reference-Protocol]].

---

## 1. Overall structure

### Windows

The window is one `Grid` (`Root`) with three rows (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:9-14`):

| Row | Height | Content |
|---|---|---|
| 0 | Auto | `TopBar` (top bar) |
| 1 | * | `StageGrid`: video column (`*`) and side-panel column (`SideColumn`, width 0 or 290). The lobby, roles and screen-settings pages also live in this row and cover it. |
| 2 | Auto | `TransportBar` (bottom bar: seek row, then button row) |

Over the video there are only windowed popups (section 15). The bars use `RequestedTheme="Dark"` and the brush
`PlayerBarBrush` = `#FF161616` (`MainWindow.xaml:16`, `:33-34`, `:577-578`). The rest of the app follows the system
theme.

### Web

`.screen` is a two-column grid: the stage (`1fr`) and the side panel (`340px`), full height
(`kino-enhanced-web/src/ui/styles.css:346-350`). `.stage` is a grid of three rows (`auto 1fr auto`): `.topbar`,
`.video-box`, `.controls`, on black (`styles.css:354-361`). The side panel (`aside.side`) is always shown. At a
viewport width of 820 px or less the side panel moves under the stage: rows `minmax(260px, 62vh) 1fr`, the side panel
at least 320 px tall, the volume slider 64 px wide (`styles.css:746-765`). The class `.screen.no-side`
(`styles.css:351-353`; at 820 px or less one full-height row, `:761-764`) is used by the player alone.

**Alone (outside a screen).** Both clients can play a file or link without a screen
([[Reference-Playlist-and-Media#15-playing-alone-outside-a-screen]]). Windows uses its normal layout (the side panel
stays closed; Chat and Playlist are disabled). The web uses `.screen.no-side.alone`
(`kino-enhanced-web/src/ui/SoloView.tsx:296-409`): the same stage, top bar, video box and bottom bar and the same
shared `<video>`, with no side panel. Before 2026-12-04 the web had no way to play outside a screen.

---

## 2. ASCII sketches

Labels in `[ ]` are buttons; `( )` are notes. Icons are named in section 21.

### Windows, windowed

```
+------------------------------------------------------------------------------------------------+
| Item title (16, SemiBold, ellipsis)            [Settings Screen settings] [OpenFile] [Lobby Lobby] [Leave Leave] |
| 3 viewers | Movie night | 42 ms (dot) Aurora                                                     |
+-----------------------------------------------------------------+------------------------------+
| (sync overlay, 16,16)   (notice / ready check, top centre, 24)  | Viewers | Playlist | Chat    |
|                                                                 |                              |
|                   native video window (libmpv)                  |  side panel, 290 DIP,        |
|                                                                 |  closed by default           |
|                                                                 |                              |
|  (reactions rise, 8-78% across)  (toasts, bottom centre)  (chat |                              |
|                                                       pop-ups)  |                              |
+-----------------------------------------------------------------+------------------------------+
| 00:12:34   ======|=========|==============o=======================   01:45:00                   |
| [Play][Back10][Fwd10][Prev][Next]  [Vol]--o-- (100)     [Audio][CC][Chat 3][List][Options][Full]|
+------------------------------------------------------------------------------------------------+
```

### Windows, fullscreen

```
+------------------------------------------------------------------------------------------------+
|#Item title                                                           [Settings Screen settings]#| top bar in a popup,
|#3 viewers | Movie night | 42 ms (dot) Aurora                                                   #| gradient: dark at edge
|  (sync overlay, below the bar)    (notice, below the bar)                                        |
|                                                                                                  |
|                     video, full window (side panel hidden, app buttons hidden)                  |
|                                                                                                  |
|                     (toasts)                                            (chat pop-ups)          |
|#00:12:34   ======|=========|==============o=======================   01:45:00                  #| bottom bar in a popup,
|#[Play][Back10][Fwd10][Prev][Next]  [Vol]--o--            [Audio][CC][Chat][List][Options][Exit]#| gradient: dark at edge
+------------------------------------------------------------------------------------------------+
  After 3 s without input while playing: both bars fade out, the pointer hides, overlays move to the edges.
```

### Web, windowed (viewport wider than 820 px)

```
+---------------------------------------------------------------------+---------------------------+
| Item title (1.05rem, 600)            [settings Screen settings] [leave Leave] | Viewers (3) | Playlist (2) | Chat 4 |
| 3 viewers | (lock) Movie night | (dot) 42 ms  Aurora  Reconnecting… |---------------------------|
+---------------------------------------------------------------------+                           |
|              (hold banner / ready check, top centre, 12 px)          |  side panel, 340 px,      |
|                                                                     |  always shown             |
|                         <video> or YouTube frame                    |                           |
|                                                                     |                           |
| (reactions, 8-78%)   (bottom banners, centre)       (toasts, then   |                           |
|                                                      chat pop-ups)  |                           |
+---------------------------------------------------------------------+                           |
| 00:12:34  ==============o====================  01:45:00             |                           |
| [Play][Back10][Fwd10][Prev][Next] [Vol]-o- In sync   [Audio][CC][Chat][List][Options][Full] |    |
+---------------------------------------------------------------------+---------------------------+
```

### Web, fullscreen (the `.stage` element is fullscreen)

```
+------------------------------------------------------------------------------------------------+
|#Item title                                        [settings Screen settings] [leave Leave]      #| gradient, 28 px extra
|#3 viewers | Movie night | (dot) 42 ms  Aurora                                                   #| padding at the bottom
|                  (banners pushed down 56 px while the bars show)                                 |
|                         video fills the stage; side panel is not shown                          |
|                                                         (toasts and chat pop-ups pushed up 96 px)|
|#00:12:34  ==============o====================  01:45:00                                         #| gradient, 28 px extra
|#[Play][Back10][Fwd10][Prev][Next] [Vol]-o-             [Audio][CC][Chat][List][Options][Exit]  #| padding at the top
+------------------------------------------------------------------------------------------------+
```

### Web, alone (outside a screen)

```
+------------------------------------------------------------------------------------------------+
| Clip.mp4 (1.05rem, 600)                                              [Open a file] [leave Lobby] |
| Not in a screen                                                                                  |
+------------------------------------------------------------------------------------------------+
|                                                                                                  |
|                  the shared <video>, full width (no side panel)                                  |
|                                                                           (toasts, bottom right) |
+------------------------------------------------------------------------------------------------+
| 00:12:34   ==============o==============================================   01:45:00              |
| [Play][Back10][Fwd10][Prev off][Next off]  [Vol]--o--            [Audio off][CC][Options][Full] |
+------------------------------------------------------------------------------------------------+
```

### Web, narrow (820 px or less)

```
+-----------------------------+
| top bar                     |
| video (min 260 px, 62vh)    |
| controls (wrap)             |
+-----------------------------+
| Viewers | Playlist | Chat   |
| side panel (min 320 px)     |
+-----------------------------+
```

---

## 3. Top bar

### Windows (`MainWindow.xaml:33-96`)

Grid with two columns (`*`, `Auto`), padding 16,6,12,6, column spacing 12, background `#FF161616` windowed.

**Left column, top to bottom** (stack, spacing 1):

1. `TitleText`: the current item's name (in a screen) or the file name (solo); `"Kino"` when there is none. 16,
   SemiBold, ellipsis. Tooltip: the full name, none when the text is `"Kino"`
   (`kino-enhanced-windows/src/Kino.App/MainWindow.Chrome.cs:91-97`).
2. A row (spacing 8):
   - `SessionText`, 12, secondary colour. `"Not in a screen"` outside a screen; `"Reconnecting… (playback
     continues)"` while reconnecting; empty (collapsed) otherwise (`MainWindow.Chrome.cs:85-89`,
     `MainWindow.xaml.cs:189-194`, `:262`).
   - `SessionInfo` (only in a screen), spacing 8, in this order:
     1. `ViewersCountButton`: hyperlink button, 12, padding 0. Text `"{n} viewer"` / `"{n} viewers"`, where n is
        every viewer in the list, connected or not (`MainWindow.Chrome.cs:113-114`). Tooltip `"Show viewers"`. Click
        opens (or closes, see section 10) the side panel on Viewers.
     2. `|` in tertiary colour.
     3. `ScreenNameText`: screen name, 12, max width 280, ellipsis. Tooltip `"Screen code {code} · you are {role}"`,
        role = `the host`, `acting host`, `a co-host` or `a viewer` (`MainWindow.Chrome.cs:115-120`).
     4. `|`.
     5. A group with tooltip `"Round trip to the theatre"` (spacing 6): `PingText` (`"{rtt} ms"`, or `"– ms"` before
        the first measurement), `PingDot` (8 × 8 ellipse), `TheatreText` (theatre name). Dot colour: `#6CCB5F` at
        rtt ≤ 100 ms, `#FCE100` at ≤ 250 ms, `#FF99A4` above, grey when unknown (`MainWindow.Chrome.cs:132-141`).

**Right column, left to right** (stack, spacing 4):

| # | Element | Content | Accessible name | Tooltip | Visible / enabled |
|---|---|---|---|---|---|
| 1 | `ScreenSettingsButton` | icon `Settings` + text `Screen settings` (spacing 8) | `Screen settings` | `Invite and screen settings` | Visible in a screen when the viewer has `screen.settings` or `screen.invite` (`MainWindow.Chrome.cs:125-126`). Opens the screen page (section 17). |
| 2 | `OpenButton` | icon `OpenFile` | `Open a file` | `Open a file` | Always (hidden in fullscreen). File picker, any type, starting in Videos. Solo: plays it. In a screen: offers it for matching and adds it if allowed (`MainWindow.xaml.cs:389-421`). |
| 3 | `LobbyButton` | icon `Lobby` + text `Lobby`, or `Back to video` while a page covers the stage | (from content) | none | Always (hidden in fullscreen). Toggles between the video and the lobby without leaving the screen (`MainWindow.Lobby.cs:59`, `:79`). |
| 4 | `LeaveButton` | icon `Leave` + text `Leave` | `Leave screen` | `Leave the screen` | In a screen only (hidden in fullscreen). Leaves and shows the lobby. |

Items 2 to 4 are in `AppButtons`, which is collapsed in fullscreen (`MainWindow.Chrome.cs:388`). All four use the
`PlayerButton` style: transparent, no border, padding 9, minimum 38 × 38, centred vertically, and
`AllowFocusOnInteraction="False"` so a click does not take keyboard focus (`MainWindow.xaml:20-28`). Disabled icon
buttons stay flat (`ButtonBackgroundDisabled` and `ButtonBorderBrushDisabled` are transparent, `MainWindow.xaml:35-39`).

### Web (`kino-enhanced-web/src/ui/ScreenView.tsx:497-534`)

Flex row, gap 8, padding 8 px 12 px, background `--panel`, 1 px bottom border `--line` (`styles.css:362-370`).

**Left block** (`.top-left`, grid, gap 2):

1. `.title`: the current item's name, or `"Nothing playing"`. 1.05rem, weight 600, ellipsis. Tooltip (`title`): the
   item name.
2. `.screen-line` (0.85rem, muted, gap 8, no wrap), in order:
   1. Link button `"{n} viewer(s)"`, n = connected viewers only. Tooltip `"Show viewers"`. Click selects the Viewers
      tab (the panel is always open).
   2. `|` at 50% opacity.
   3. Screen name, tooltip `"Screen code {code}"`. A `lock` icon (14 px, tooltip `"Private screen"`) comes before
      the name when the screen is private.
   4. `|`.
   5. `Ping` inside a span with tooltip `"Round trip to the theatre"`: 7 px dot and `"{rtt} ms"`; inner tooltip
      `"Good connection"` (rtt < 100), `"Fair connection"` (≤ 250), `"Slow connection"` (above). Unknown shows `"–"`
      (`kino-enhanced-web/src/ui/Viewers.tsx:47-59`, `kino-enhanced-web/src/core/rbac.ts:99-102`).
   6. The theatre name.
   7. `"Reconnecting…"` in `--warn` while reconnecting.

**Right**, after a flexible spacer:

| # | Element | Content | Tooltip | Visible |
|---|---|---|---|---|
| 1 | `.btn.ghost` | icon `settings` + `Screen settings` | `Invite and screen settings` | `screen.settings` or `screen.invite`. Opens the Screen settings dialog. |
| 2 | `.btn.ghost` | icon `leave` + `Leave` | `Leave the screen` | Always, also in fullscreen. |

In a screen the web has no Open-a-file or Lobby button in the top bar.

**Web, alone** (`SoloView.tsx:307-324`): `.title` = the file name, or the whole link (tooltip the same); the second
line is `Not in a screen` (no viewers, screen name, ping or theatre). Right, after the spacer: **Open a file** (ghost,
text only, tooltip `Play another file alone`; picks one file and plays it instead) and **Lobby** (ghost, icon `leave`,
tooltip `Back to the lobby; the file stays open`). Both stay visible in fullscreen, like `Leave` in a screen. There
is no `Screen settings` or `Leave`.

---

## 4. Video area

| | Windows | Web |
|---|---|---|
| Element | `VideoArea` border, black, column 0 of `StageGrid` (`MainWindow.xaml:106-107`). A native child window (`KinoVideoHost`) is kept exactly over it; libmpv renders into it (`kino-enhanced-windows/src/Kino.Player/VideoHost.cs:5-13`, `MainWindow.xaml.cs:361-369`). | `.video-box` (relative, overflow hidden). The shared `<video>` and the YouTube box are prepended into it (`ScreenView.tsx:123-143`, `:536`). |
| Picture placement | libmpv properties from Picture and sound (`video-zoom`, `video-pan-*`, `video-aspect-override`, `keepaspect`, `panscan`) (`kino-enhanced-windows/src/Kino.Player/MpvPlayer.cs:127-138`). | The `<video>` is absolutely sized and placed from the picture settings, `object-fit: fill`, re-placed on box resize and video resize (`ScreenView.tsx:1277-1303`). |
| libmpv input | `input-default-bindings=no`, `input-vo-keyboard=no`, `osc=no`, `osd-level=0`: libmpv draws no UI and takes no keys (`MpvPlayer.cs:55-58`). Any child windows libmpv creates are disabled every 200 ms so the host keeps the mouse (`VideoHost.cs:97-108`). | n/a |
| YouTube | `YouTubeView` (WebView2) in the same cell, visible only while a YouTube item is current; the native video window is hidden meanwhile. Never takes the mouse or focus unless YouTube's own controls are on (`MainWindow.xaml:111-112`, `kino-enhanced-windows/src/Kino.App/MainWindow.YouTube.cs:31-51`). | `.yt-box` absolute, inset 0, black; its iframe has `pointer-events: none` unless `.native` (YouTube's controls on) (`styles.css:1137-1157`). |

---

## 5. Bottom bar: seek row

### Windows (`MainWindow.xaml:589-607`)

Three columns (`Auto`, `*`, `Auto`), column spacing 12, padding 6,0. The bar itself has padding 12,0,12,4.

| Column | Element | Details |
|---|---|---|
| 1 | `ElapsedText` | `hh:mm:ss`, Consolas 13, primary colour, name `Elapsed`. Updated on each libmpv position event (or every 500 ms for YouTube). |
| 2 | `SeekSlider` + `ChapterTicks` | WinUI slider, 0 to max(1, duration), step 0.1, no thumb tooltip, `AllowFocusOnInteraction=False`, name `Seek`. A seek is sent only when a real press on it ends (`PointerCaptureLost` after `PointerPressed`), never from losing capture alone (`MainWindow.xaml.cs:442-448`). Disabled in a screen without `playback.seek` (`MainWindow.xaml.cs:247`). |
| 3 | `TotalText` | `hh:mm:ss` of the duration, Consolas 13, secondary colour, name `Duration`. |

**Time format:** whole seconds rounded down, `hh:mm:ss` always with hours; negative or unknown is `00:00:00`
(`kino-enhanced-windows/src/Kino.Core/Media/Shortcuts.cs:84-89`).

**Chapter marks:** a canvas over the track that ignores the mouse, 10 tall. One 2 × 10 rectangle per chapter, colour
`#C8FFFFFF`, centred at `9 + (width − 18) × t / max` (the thumb is 18 wide). Chapters at t ≤ 0.5 s or at the end are
skipped. Redrawn when the slider resizes and when the duration changes. None for YouTube (`MainWindow.Chrome.cs:271-293`).

**Hover preview** (`SeekPreviewPopup`, `MainWindow.xaml:765-769`, `MainWindow.Chrome.cs:241-267`): a windowed popup that
ignores the mouse. Border `#E6101218`, corner radius 6, padding 7,2; text white, Consolas 12. It shows, in priority
order: the drag value while dragging, else the time under the pointer, else (seek bar keyboard-focused) the current
position. Text is `hh:mm:ss`, or `hh:mm:ss · {chapter title}` when the time falls in a titled chapter. It is centred
on the thumb position for that time, left edge clamped to ≥ 0, bottom edge 2 DIP above the slider's top. Hidden when
the duration is unknown and while the fullscreen bars are hidden. Pointer-to-time mapping:
`clamp((x − 9) / (width − 18), 0, 1) × duration` (`Shortcuts.cs:93-108`).

### Web (`ScreenView.tsx:835-879`)

Flex row, gap 10 (`styles.css:595-599`). Elapsed `.time.mono` (0.85rem, muted, tabular numbers, label `Elapsed`), the
seek range in `.seek-wrap` (flex 1), duration `.time.mono.muted` (label `Duration`).

- Seek: `<input type=range>` 0 to duration, step 0.1, `accent-color: --accent`. Disabled without `playback.seek`, with no
  item, or with unknown duration. While dragging, the elapsed label shows the drag value; the seek is sent on
  pointer-up or key-up. `aria-valuetext` is `"{elapsed} of {duration}"`.
- Time format `hh:mm:ss`, same rule as Windows (`kino-enhanced-web/src/ui/common.tsx:28`).
- **No chapter marks** on the web.
- Hover preview `.seek-preview`: 6 px above the bar (`bottom: calc(100% + 6px)`), centred on the thumb
  (`translateX(-50%)`), padding 2 px 6 px, radius 6, background `rgb(10 12 24 / 0.9)`, white, 0.8rem, z-index 8,
  no pointer events. Same priority as Windows (drag, then hover, then focus). Time only, no chapter. Not clamped at
  the edges (`styles.css:612-624`). Thumb inset 16 px:
  `clamp((x − 8) / (width − 16), 0, 1) × duration` (`kino-enhanced-web/src/core/media.ts:170-186`).

---

## 6. Bottom bar: buttons

Second row of the bottom bar. Windows: two columns (`*`, `Auto`), column spacing 8, each side a stack with spacing 2
(`MainWindow.xaml:609-757`). Web: one flex row, gap 2, wraps when narrow, with a flexible spacer between the left and
right groups (`styles.css:589-594`). Icon buttons are 20 × 20 icons. Windows: `PlayerButton` style (38 × 38 minimum,
padding 9). Web: `.btn.icon.ghost` (padding 6 px 9 px, minimum width 36 px, transparent; on hover `--panel-2`
background and `--line` border; disabled at 45% opacity) (`styles.css:107-122`).

### Left group, in order

| # | Button | Icon | Windows name / tooltip | Web aria-label / title | Enabled (Windows) | Enabled (Web) |
|---|---|---|---|---|---|---|
| 1 | Play / pause | `Play` or `Pause` (shows what a click does) | `Play` / `Pause`; `Play (Space or K)` / `Pause (Space or K)` | same | Solo: always. In a screen: `playback.toggle` (`MainWindow.xaml.cs:246`). | `playback.toggle` and an item exists. |
| 2 | Back 10 s | `Back10` | `Back 10 seconds`; `Back 10 s (J)` | same | Solo: always. In a screen: `playback.seek` (`MainWindow.Chrome.cs:127`). | `playback.seek` and an item exists. |
| 3 | Forward 10 s | `Forward10` | `Forward 10 seconds`; `Forward 10 s (L)` | same | as Back | as Back |
| 4 | Previous item | `Previous` | `Previous item`; `Previous item (P)` | same | In a screen, `playback.skip` and the current item is not first (`kino-enhanced-windows/src/Kino.App/MainWindow.Playlist.cs:294-297`). Disabled solo. | `playback.skip` and index > 0. |
| 5 | Next item | `Next` | `Next item`; `Next item (N)` | same | `playback.skip`, current item found and not last. | `playback.skip`, index ≥ 0 and not last. |
| 6 | Mute | `VolumeHigh`, `VolumeLow` or `VolumeMuted` | `Mute` / `Unmute`; `Mute (M)` / `Unmute (M)` | same | Always. Left margin 8. | Always. Left margin 8 (`.gap-left`). |
| 7 | Volume slider | (none) | name `Volume` | label `Volume` | Always. | Always. |
| 8 | Sync readout (web only) | text | n/a | title `Sync status: drift from the shared timeline and current speed` with details on, else `Sync status` | n/a | See section 14.3. Left margin 8. |

The play icon and labels follow the screen's anchor in a screen (the local player may lag it) and the local player
solo (`MainWindow.Chrome.cs:182-195`). Back and forward seek from the active player's position; for 2 s after a press
the next press builds on its target, so quick presses add up (`kino-enhanced-windows/src/Kino.App/MainWindow.Player.cs:180-197`,
`ScreenView.tsx:249-264`). Previous and next send `skip`.

### Right group, in order

| # | Button | Icon | Windows name / tooltip | Web aria-label / title | Behaviour and condition |
|---|---|---|---|---|---|
| 1 | Audio track | `AudioTrack` | `Audio track` / `Audio track` | `Audio track` / `Audio track: browsers don't list a file's audio tracks yet (WEB-12.P4)` | Windows: opens the audio menu (section 9), always enabled. Web: always disabled for files and links. During a YouTube item the web replaces it with a `settings`-icon toggle, aria-label `YouTube's controls`, title `YouTube's own controls on this device: its gear sets the quality (YouTube doesn't let other sites set it)`, `aria-pressed`, class `on` (accent colour) while YouTube's controls are on (`ScreenView.tsx:955-974`). |
| 2 | Subtitles | `Subtitles` | `Subtitles` / `Subtitles: source, timing, look` | `Subtitles` / `Subtitles: source, timing, look`, or `Subtitles: not for this item` | Windows: flyout, always enabled. Web: toggles the subtitles panel; disabled with no item or a YouTube item; class `on` (accent colour, `.controls .btn.icon.on`) while subtitles show. Contents: [[Reference-Subtitles-View-and-Storage]]. |
| 3 | Chat | `Chat` + unread badge | `Chat` or `Chat, {n} unread` / `Chat` | `Open chat` or `Open chat, {n} unread` / `Open chat` | Windows: enabled in a screen only; opens or closes the side panel on Chat. Web: leaves fullscreen if needed, selects the Chat tab, clears unread. |
| 4 | Playlist | `Playlist` | `Playlist` / `Playlist` | `Open playlist` / `Open playlist` | Windows: enabled in a screen only; opens or closes the side panel on Playlist. Web: leaves fullscreen if needed, selects Playlist. |
| 5 | Picture and sound | `PictureAndSound` | `Picture and sound` / `Picture and sound: zoom, aspect, fit, sync offset` | `Picture and sound` / `Picture and sound: zoom, aspect, fit and personal sync offset`, `aria-expanded` | Section 8. Web: class `on` (accent colour) when the offset is not 0 or the picture is not default, and the offset shows after the icon as ` +120` / ` -80`. |
| 6 | Fullscreen | `FullScreen` or `ExitFullScreen` | `Fullscreen` / `Fullscreen (F)`; in fullscreen `Exit fullscreen` / `Exit fullscreen (F or Esc)` (`MainWindow.Chrome.cs:408-410`) | always `Fullscreen` / `Fullscreen (F)`; only the icon changes (`ScreenView.tsx:997-999`) | Toggles fullscreen. |

**Web, alone** (`SoloControls`, `SoloView.tsx:411-580`): the same seek row and buttons, sizes, icons, titles and
labels, with these changes. The times, the seek bar and the play icon follow the `<video>` itself. Play / pause is
always enabled; Back and Forward 10 s once the file is loaded; the seek bar once its length is known, and a drag seeks
the `<video>` on release. **Previous** and **Next** are always disabled (titles kept). There is no sync readout, and no
Chat or Playlist button. Audio track stays disabled. Subtitles is always enabled (your own files only, see
[[Reference-Subtitles-View-and-Storage]]). Picture and sound has the title `Picture and sound: zoom, aspect and fit`,
no offset number after the icon, and class `on` only when the picture is not the default; its popover is in
[section 8](#8-picture-and-sound). Fullscreen is the same.

**Unread badge.** Windows: a WinUI `InfoBadge` with the count, top right of the chat icon (margin 0,−7,−9,0),
collapsed at 0 (`MainWindow.xaml:706-707`). The Chat tab reads `Chat ({n})`. Web: `.dot-count` at the button's top
right, 16 px tall, minimum width 16, `--accent` background, white, 0.65rem; shows `99+` above 99
(`styles.css:637-648`). The Chat tab shows the same count as a pill (section 10). What counts as unread:
[[Reference-Chat-and-Notices]].

---

## 7. Volume, mute and boost

| | Windows | Web |
|---|---|---|
| Slider | 100 wide, 0 to 200, default 100, thumb tooltip on, `AllowFocusOnInteraction=False` (`MainWindow.xaml:639-641`). | 90 px (64 px at ≤ 820 px), 0 to 1, step 0.05 (`ScreenView.tsx:934-946`). Shows 0 while muted. |
| Boost | Above 100 needs a one-time yes. Dragging past 100 snaps back to 100 and opens `BoostFlyout` on the slider: title `Boost volume above 100%?` (BodyStrong), text `Going above 100% can distort the sound and, at high levels, damage your hearing or speakers. Turn your system volume down first.`, buttons `Allow up to 200%` (accent) and `Not now`, max width 300, spacing 10. Accept saves the choice and sets 120 (`MainWindow.xaml:642-654`, `MainWindow.Player.cs:136-162`). YouTube gets min(100, value). | None; maximum 100%. |
| Mute | A separate flag; the slider keeps its value. | `video.muted`. Dragging to 0 mutes; dragging above 0 unmutes. |
| Icon | `VolumeMuted` if muted or value ≤ 0; `VolumeLow` below 50; else `VolumeHigh` (`MainWindow.Chrome.cs:197-204`). | `volumeMuted` if muted or 0; `volumeLow` below 0.5; else `volumeHigh`. |
| ↑ / ↓ | ±5, top 100 (200 once boost is accepted), bottom 0. Does not change mute (`MainWindow.Chrome.cs:545-548`). | ±0.05, 0 to 1. ↑ unmutes; ↓ to 0 mutes (`ScreenView.tsx:395-402`). |
| Saved | Volume in local prefs; mute not saved. | Volume saved; mute not saved. |

---

## 8. Picture and sound

Everything here is local and never sent. Behaviour of the settings themselves: [[Reference-Subtitles-View-and-Storage]].

### Windows flyout (`MainWindow.xaml:714-751`, `MainWindow.Player.cs:75-130`)

A `Flyout` on the button, windowed (`ShouldConstrainToRootBounds=False`), default flyout placement. Stack, width 300,
spacing 8, top to bottom:

1. `Only on this PC` (12, 70% opacity).
2. Slider, header `Zoom`, 50 to 400, step 5, default 100.
3. Pan row, only while zoom > 100%: two sliders side by side (spacing 8), headers `Pan ↔` and `Pan ↕`, −100 to 100.
4. Two combo boxes side by side: `Aspect` (`Original`, `16:9`, `4:3`, `21:9`, `2.35:1`, `1:1`) and `Fit` (`Fit`,
   `Fit width`, `Fit height`, `Stretch`, `Fill (crop)`).
5. NumberBox, header `Personal sync offset (ms)`, −2000 to 2000, small step 50, large step 250, inline spin buttons,
   tooltip `Positive plays later, e.g. +200 for Bluetooth headphones`. Enabled only in a screen.
6. Check box `Show sync details over the video` (the sync overlay, section 14.3).
7. Check box `Remember for this file only`, enabled when a file is loaded.
8. Button `Reset to defaults`: clears this file's override and resets the defaults.

The personal offset is part of the per-file view settings on Windows.

### Web popover (`ScreenView.tsx:1014-1086`, `:1159-1236`)

`.offset-pop.card`, `role="dialog"`, label `Picture and sound`: absolute, right edge on the button's right, bottom edge
8 px above the button, width 320, padding 12, gap 8, shadow, z-index 20 (`styles.css:963-1008`). It opens and closes
only with its button (no outside click, no Esc). Top to bottom:

1. Picture panel, only when there is an item and it is not YouTube:
   1. Row: `Picture` (bold, small), spacer, `{zoom}%` (mono, small).
   2. Zoom range 50 to 400, step 5, label `Zoom in percent`.
   3. While zoom > 100%: `Pan left–right` and `Pan up–down` ranges, −100 to 100, side by side.
   4. Row: `Aspect` select and `Fit` select (same options as Windows).
   5. Row: check box `Remember for this file only`, spacer, button `Reset to defaults` (disabled when the view is the
      default and not per-file).
   6. `Only on this device. Unless remembered for this file, they are your defaults for every file.` (muted, small)
   7. A rule.
2. Row: `Personal sync offset` (bold, small), spacer, `{+n} ms` (mono).
3. Range −2000 to 2000, step 10, label `Offset in milliseconds`.
4. `Only for you, never sent. Plus plays later (for example to match Bluetooth headphones).` (muted, small)
5. Check box `Show sync details (drift and speed)`.
6. Row: `−50`, `+50`, spacer, `Reset` (disabled at 0).

The web offset is one global value (`kino.offsetMs`), not per file.

**Web, alone** (`SoloView.tsx:556-572`): the same `.offset-pop` with the picture panel only (under the file's key
once its length is known; before that `Available once the file is ready.`), then `The personal sync offset is only
for screens.` (muted, small). No offset and no sync details: there is no sync. Windows disables its offset box outside
a screen.

---

## 9. Audio track menu

**Windows** (`MainWindow.xaml:658-664`, `MainWindow.Chrome.cs:210-235`): a `MenuFlyout` placed `TopEdgeAlignedRight`,
rebuilt each time it opens.

- File or link: one radio item per audio track, group `audio`, checked = selected. Label is the non-empty parts of
  title, language (upper case), codec and `{n} ch`, joined with ` · `, else `Track {id}`
  (`MpvPlayer.cs:155-170`). Items are disabled when there is only one track. With no tracks: one disabled item
  `No audio track`.
- YouTube item: one toggle item `Show YouTube's controls (quality, captions)`. On, the YouTube view takes the mouse.

**Web:** no menu. See the Audio track row in section 6.

---

## 10. Side panel

| | Windows | Web |
|---|---|---|
| Position | Right column of the stage, beside the video, never over it (`MainWindow.xaml:98-103`, `:114-281`). | Right column of `.screen`, beside the whole stage (top bar to bottom bar); under it at ≤ 820 px. |
| Width | 290 DIP when open, 0 when closed (`kino-enhanced-windows/src/Kino.App/MainWindow.Viewers.cs:10`). | 340 px. |
| Look | Padding 12,4,12,8, row spacing 6, `LayerFillColorDefaultBrush`. | `--panel`, 1 px left border `--line`. |
| Tabs | `SelectorBar`: `Viewers`, `Playlist`, `Chat` (the last reads `Chat ({n})` with unread). Viewers is selected at start. | Buttons in `.tabs` (flex, equal width, padding 10, muted; active: text colour and 2 px `--accent` underline): `Viewers ({connected})`, `Playlist ({items})`, `Chat` plus an unread pill (18 px, `--accent` background, `99+` cap) (`ScreenView.tsx:729-745`, `styles.css:675-691`, `:769-779`). |
| Initially | Closed. | Open, on Viewers. |
| Open / close | The viewers count, Chat and Playlist buttons call `OpenSideTab`: if the panel is open on that tab it closes; otherwise it opens on that tab (`MainWindow.Chrome.cs:150-162`). A chat pop-up opens it on Chat without toggling. Selecting Chat clears unread and focuses the message box. | Always open; the buttons only select a tab. |
| Fullscreen | Entering fullscreen closes it and remembers the width; leaving restores it (`MainWindow.Chrome.cs:381-382`, `:403`). The Chat and Playlist buttons and the viewers link still open it while fullscreen: the video narrows and the bars follow the video's width. | Not visible (it is outside the fullscreen element). The Chat and Playlist buttons leave fullscreen first (`ScreenView.tsx:230-234`). |
| Leaving a screen | Closes (`MainWindow.xaml.cs:263`). | The whole view unmounts. |

Tab contents: [[Reference-People-and-Roles]] (Viewers), [[Reference-Playlist-and-Media]] (Playlist),
[[Reference-Chat-and-Notices]] (Chat).

---

## 11. Windowed and fullscreen

### Windowed

Both clients: the top bar sits above the video and the bottom bar below it; both always show; the pointer always shows.

### Entering and leaving

| | Windows | Web |
|---|---|---|
| What goes fullscreen | The window (`AppWindowPresenterKind.FullScreen`) (`MainWindow.Chrome.cs:372-413`). | The `.stage` element (`requestFullscreen`), so the side panel and anything outside the stage are not shown (`ScreenView.tsx:266-269`). |
| Ways in | Fullscreen button, F, F11, double-click on the video. | Fullscreen button, F, double-click on the picture. |
| Ways out | Same, plus Esc. Opening the lobby, roles or screen-settings page also leaves fullscreen (`MainWindow.Lobby.cs:45`). | Same, plus Esc (the browser handles it). Chat and Playlist buttons leave fullscreen. Opening a dialog (Screen settings, Invite, Roles, Add a link) leaves fullscreen too, because dialogs are drawn outside `.stage` (`ScreenView.tsx:86-91`). |
| On entry | Side panel closed; if a page covers the stage, back to the video; both bars removed from `Root` and put in `TopBarPopup` / `BottomBarPopup`; `AppButtons` collapsed; bars get the gradient; bars shown and the hide countdown starts. | `.stage` becomes `display: block`, the video box fills it, the bars become absolute (top 0 / bottom 0, z-index 4), no borders, text `#e8eaf6`. |
| On exit | Bars back in rows 0 and 2 with `#FF161616`, `AppButtons` visible, side width restored, minimum size re-applied, pointer shown. | CSS returns to the windowed layout. |
| Keyboard focus | After the switch, focus goes to the play button unless something in the bars or side panel has it (`MainWindow.Chrome.cs:332-337`). | Unchanged. |

### Gradient shade

| | Windows (`MainWindow.Chrome.cs:416-423`) | Web (`styles.css:536-545`) |
|---|---|---|
| Top bar | Black at alpha 200 (`#C8000000`) at the top edge, alpha 120 (`#78000000`) at 60%, transparent at the bottom of the bar. | `linear-gradient(rgb(0 0 0 / 0.78), rgb(0 0 0 / 0.45) 60%, rgb(0 0 0 / 0))`, plus 28 px extra bottom padding. |
| Bottom bar | The same, mirrored: darkest at the bottom edge. | `linear-gradient(rgb(0 0 0 / 0), rgb(0 0 0 / 0.45) 40%, rgb(0 0 0 / 0.8))`, plus 28 px extra top padding. |

### Hiding

| Rule | Windows | Web |
|---|---|---|
| Delay | 3000 ms without input (`HideControlsAfterMs`, `MainWindow.Chrome.cs:29`). | 3000 ms (`HIDE_CONTROLS_MS`, `ScreenView.tsx:64`). |
| How it is checked | A 200 ms timer reads the cursor position; any movement counts as input (`MainWindow.Chrome.cs:488-508`). A failed cursor read (locked or disconnected desktop) counts as no movement. | A timer set by each input; when it fires and the bars must stay, it checks again every 1000 ms (`ScreenView.tsx:332-347`). |
| Hide only if | Fullscreen, controls shown, 3 s since the last input, playing, no flyout open (Picture and sound, Subtitles, Audio, Boost), the video page is shown, and the pointer is not over either bar. | Fullscreen on the stage, playing, the pointer's last position was not on `.topbar` or `.controls`, and neither the Picture and sound popover (`.offset-pop`) nor the Subtitles panel (`.subs-pop`) is open (`ScreenView.tsx:342`). |
| Fade out | Opacity to 0 over 200 ms (100 ms with Windows animations off); then the popups close. | `opacity: 0; pointer-events: none`, 200 ms ease (100 ms with reduced motion). |
| Fade in | Opacity to 1 over 100 ms. | 200 ms ease (100 ms with reduced motion). |
| Pointer | Hidden over the video window while the bars are hidden (`VideoHost.CursorHidden`, takes effect immediately) (`VideoHost.cs:77-86`). | `cursor: none !important` on the stage and every descendant while idle (`styles.css:571-574`). |
| Brought back by | Any cursor movement, a click on the video, any key that is not typed into a text field, a flyout opening or closing (`MainWindow.Chrome.cs:442-457`, `:536`), and the screen pausing: the 200 ms timer shows the hidden bars whenever nothing is playing on the video page, so they come back and stay while paused (`MainWindow.Chrome.cs:492-497`). | `pointermove` or `pointerdown` on the stage, any key outside text entry, entering or leaving fullscreen, and the screen pausing (anyone pauses, or the item ends) (`ScreenView.tsx:348-368`, `:379`). |
| Alone | Same rules, with playing = the local player not paused. | Same rules, with playing = the `<video>` not paused; its `pause` event (paused or ended) brings the bars back (`SoloView.tsx:186-217`). |
| A tap while hidden | Shows the bars and is also a click (play/pause after 300 ms). | Only brings the bars back; it does not play or pause (`ScreenView.tsx:287-290`, `:358`). |
| Seek preview | Closed when the bars hide. | Part of the bar; hidden with it. |

---

## 12. Mouse on the video

| | Windows | Web |
|---|---|---|
| Single click | After 300 ms with no second click, play/pause (for everyone, with `playback.toggle`; solo, the local player). Also takes keyboard focus out of a text field to the play button (`MainWindow.Chrome.cs:302-315`). | After 250 ms with no second click, play/pause, if there is an item and `playback.toggle` (`ScreenView.tsx:273-302`). |
| Alone | The same, on the local player, always allowed. | The same, on the `<video>` itself, always allowed; only a click on the `<video>` counts (overlays and toasts don't) (`SoloView.tsx:163-184`, `:326`). |
| Double click | Cancels the pending click and toggles fullscreen; does not play or pause (`MainWindow.Chrome.cs:317-321`). | Same (`ScreenView.tsx:536`). |
| Where it counts | Left button on the native video window (`WM_LBUTTONUP`, `WM_LBUTTONDBLCLK`; the release ending a double-click is swallowed) (`VideoHost.cs:126-143`). For YouTube, `Tapped` / `DoubleTapped` on `VideoArea` under the view. | The `<video>` element, or inside `.yt-box` / `.video-box` but not on a banner, overlay, toast stack or button (`ScreenView.tsx:275-283`). |
| With YouTube's controls on | The view takes the mouse, so Kino's click and double-click do not fire over it. | The iframe takes the mouse; same effect. |

---

## 13. Keyboard shortcuts

Same rules on both clients: `kino-enhanced-windows/src/Kino.Core/Media/Shortcuts.cs:53-77` and
`kino-enhanced-web/src/core/shortcuts.ts:30-63`.

| Key | Action | Held key | Condition |
|---|---|---|---|
| Space or K | Play / pause | Does not repeat | As the play button (`playback.toggle`; web also needs an item). |
| ← / → | Back / forward 5 s | Repeats at most every 250 ms | `playback.seek`. Builds on a pending seek within 2 s. |
| J / L | Back / forward 10 s | Repeats at most every 250 ms | `playback.seek`. |
| ↑ / ↓ | Volume up / down 5% | Repeats at the keyboard's repeat rate (not throttled) | Always. See section 7 for limits and mute. |
| M | Mute / unmute | Does not repeat | Always. |
| F | Toggle fullscreen | Does not repeat | Always. |
| F11 | Toggle fullscreen | Does not repeat | **Windows only.** On the web F11 is the browser's own page fullscreen. |
| Esc | Leave fullscreen | Does not repeat | **Windows:** only while fullscreen; otherwise not a shortcut. **Web:** not a shortcut; the browser leaves fullscreen. |
| N / P | Next / previous item | Does not repeat | **Windows:** only when the Next / Previous button is enabled. **Web:** `playback.skip` only; the theatre handles the ends. |
| Home | Restart the item (seek to 0) | Does not repeat | `playback.seek`. Web also needs an anchor and makes the next arrow build on 0. |

Letters are case-insensitive. A held toggle key is swallowed (no action, default prevented) rather than passed on.

**Alone (outside a screen).** Every shortcut acts on the local player with no permission needed. N and P do nothing:
Windows' buttons are disabled; the web doesn't take the keys at all (`soloShortcut`, `kino-enhanced-web/src/core/solo.ts:80-82`,
`SoloView.tsx:219-267`). On the web, seeks go from the `<video>`'s current time, which moves at once, so quick presses
add up without the 2 s rule; Home seeks to 0 once the file is loaded. The same focus rules apply, and no shortcut
works while a `.dialog` is open.

**When shortcuts do not apply.**

- Any of Ctrl, Alt or Windows (web: Ctrl, Alt, Meta) is down. Shift is not checked.
- Focus is in text entry or a drop-down. Windows: `TextBox`, `PasswordBox`, `NumberBox`, `AutoSuggestBox`,
  `RichEditBox`, `ComboBox`, `ComboBoxItem` (`MainWindow.Chrome.cs:574-575`). Web: `textarea`, `select`,
  `contenteditable`, and any `input` except range, checkbox, radio, button, submit, reset, colour and file
  (`shortcuts.ts:66-82`).
- A focused button, switch or tab keeps Space and Enter. Windows: `ButtonBase`, `ToggleSwitch`. Web: checkbox and
  button-like inputs, `button`, `a[href]`, `summary`, roles `button`, `menuitem`, `menuitemcheckbox`, `tab`, `switch`.
- A focused list, menu, radio group or a slider other than the seek bar keeps ←, →, ↑, ↓, Home, Space and Enter.
  Windows: `ListViewBase`, `SelectorItem`, `SelectorBarItem` (the side tabs), `RadioButton`, `MenuFlyoutItemBase`,
  any `Slider` but the seek bar (`MainWindow.Chrome.cs:558-563`). Web: radio inputs, range inputs other than the seek
  bar, roles `listbox`, `option`, `menu`, `radiogroup`, `slider`.
- The seek bar counts as "nothing in particular": arrows on a focused seek bar are the 5 s shortcuts, not slider steps.
- **Web only:** no shortcut while any `.dialog` is open (`ScreenView.tsx:376`).
- **Windows only:** keys are read on the way down (`PreviewKeyDown`) on `Root`, `TopBar` and `TransportBar` (the bars
  are outside `Root` in fullscreen) (`MainWindow.Chrome.cs:74-75`). Flyout contents are outside these trees, so keys
  typed inside a flyout are not shortcuts.

Any key that is not a shortcut, outside text entry, still counts as input for the fullscreen bars. Icon buttons and
sliders on the Windows bars never take focus on click (`AllowFocusOnInteraction=False`), so Space and the arrows stay
shortcuts after clicking them. On Windows, after leaving the lobby or a page, focus goes to the play button so
shortcuts work at once (`MainWindow.Lobby.cs:60`).

---

## 14. Overlays over the video

All positions are relative to the video area (Windows `VideoArea`, web `.video-box`). "Bar inset" is the height of a
fullscreen bar while it shows, and 0 otherwise.

### 14.1 Placement summary

| Overlay | Windows placement | Web placement | Content page |
|---|---|---|---|
| Sync overlay / readout | Top left: x 16, y 16 + top inset. | No overlay; a text readout in the bottom bar after the volume slider. | [[Reference-Sync]] |
| Hold ("waiting for") and ready-check notice | Top centre: x = max(16, width/2 − 170), y 24 + top inset. | Top centre `.banner`, top 12 px; the ready check moves to top 60 px while a hold banner shows. Pushed down 56 px while fullscreen bars show. | [[Reference-Chat-and-Notices]] |
| Drop hint | Top centre: x = max(16, (width − hint width)/2), y 24 + top inset. | Full-area overlay `.overlay.drop`. | [[Reference-Playlist-and-Media]] |
| Toasts | Bottom centre, lifted above the chat pop-ups when they would overlap. | Bottom right, in `.corner-stack` above the chat pop-ups. | [[Reference-Chat-and-Notices]] |
| Chat pop-ups | Bottom right: 16 from the right and the bottom (+ bottom inset). | Bottom right, under the toasts in `.corner-stack`, 12 px from the right and bottom. Pushed up 96 px while fullscreen bars show. | [[Reference-Chat-and-Notices]] |
| Floating reactions | Along the bottom: 12 + bottom inset above the bottom edge, 8–78% across, left of any chat pop-ups. | Along the bottom: 12 px above it, 8–78% across; 108 px above it while fullscreen bars show. Not moved for pop-ups. | [[Reference-Chat-and-Notices]] |
| Bottom banners (web) | n/a | One centred column `.bottom-banners`, 12 px from the bottom, gap 6 px, so several stack instead of overlapping. Top to bottom (DOM order): controller notice, resume offer, format warning, length mismatch. Hidden when empty. The whole column is pushed up 96 px with fullscreen bars. | [[Reference-Playlist-and-Media]] |
| Centre overlays (web) | n/a ("pick your file" is a line in the sync overlay, shown even with the sync details off) | Full-area `.overlay` with a centred box. | [[Reference-Playlist-and-Media]] |
| Subtitles | Drawn by libmpv inside the video. | `.subs-layer` 5% from the sides, 7% from the bottom; 7% + 90 px while fullscreen bars show. | [[Reference-Subtitles-View-and-Storage]] |
| Seek preview | Above the seek bar (section 5). | Above the seek bar (section 5). | this page |

Windows recomputes every position in `LayoutOverlays` when the video area resizes, the bars show or hide, a pop-up
changes size, or a toast or notice opens (`MainWindow.xaml.cs:361-379`). Positions jump; they are not animated. The
web moves banners, the bottom-banner column, the corner stack and subtitles with fixed offsets and a 200 ms `translate` transition, and floating reactions with a 200 ms transition on `bottom`
(`styles.css:551-563`, `:1170-1172`).

### 14.2 Shared styling details

**Windows notice** (`MainWindow.xaml:529-541`, `kino-enhanced-windows/src/Kino.App/MainWindow.Notices.cs:41-82`):
border `#E0202020`, corner radius 10, padding 16,10, minimum width 280. Stack, spacing 8: `NoticeText` (white, 15,
wraps at 360), `NoticeDetail` (`#CCFFFFFF`, 12), then a button row (spacing 8): `✅ Ready`, `❌ Not yet`,
`Resume anyway`. The hold has priority over the ready check. Texts:

- Hold: `Waiting for {names}…`; `Resume anyway` shown with `playback.toggle`.
- Ready check open: `{by} asks: ready?` (or `Ready check by {by}` once you have answered), detail
  `{ready} of {present} ready · {s} s`. The two answer buttons hide after you answer.
- Ready check finished, for 5 s: `✅ Everyone is ready` or `Ready check: {ready} of {present} ready`.

**Web banner** (`styles.css:452-487`): centred, max width `100% − 24px`, padding 8 px 14 px, radius 10, `--panel`
background, 1 px `--line` border, shadow, flex gap 10, z-index 5. Hold: `⏸ Waiting for {names}` and a small
`Resume anyway` button with `playback.toggle` (`ScreenView.tsx:537-546`). Ready check
(`kino-enhanced-web/src/ui/Ready.tsx:17-78`): `{by} asks: ready?` (by in bold) and muted `{n} of {m} ready · {s} s`,
then buttons `Ready` and `Not yet`; the chosen one is primary and `aria-pressed`; both stay so the answer can change.
Result for 5 s: `Everyone is ready` or `Ready check: {n} of {m} ready`.

**Windows toasts** (`kino-enhanced-windows/src/Kino.App/MainWindow.Toasts.cs`): a vertical stack, spacing 6, width
min(380, max(200, video width − 32)), left = max(16, (width − stack width)/2), bottom 16 + bottom inset. Each: border
`#E6202020`, radius 8, padding 12,8,8,8, white wrapping text; sticky ones add a `Dismiss` button (dark theme, padding
8,2) on the right. Ordinary toasts last 6 s; errors that need an action stay until dismissed or the item changes. At
most 3 (the oldest goes). The same text again replaces the old one. If the chat pop-ups are shown and the toast
stack's right edge is past `popsLeft − 8`, the stack is lifted by the pop-ups' height + 8 (`MainWindow.Toasts.cs:85-94`).

**Web toasts** (`ScreenView.tsx:145-149`, `styles.css:499-515`): in `.corner-stack` (absolute, right 12, bottom 12,
z-index 7, grid aligned right, gap 6, max width min(340 px, 100% − 24 px)), above the chat pop-ups. Each: padding 8 px
12 px, radius 8, `--panel`, `--line` border, shadow, 0.9rem, max width 320. 5 s each; at most 3 at once.

**Windows chat pop-ups** (`kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:239-359`): a right-aligned stack,
spacing 6, measured at width 360; newest at the bottom; at most 3; 6 s (a GIF 8 s). Text card: border `#D8181A26`,
radius 8, padding 10,6,6,6, max width 340; name (SemiBold, 12, white), text (white, up to 3 lines, ellipsis); a
`Mute` button (padding 8,2) on the right. GIF: the picture alone, within 180 × 130 keeping its shape, radius 10, the
name on a `#8C000000` tag (radius 6, padding 6,1, margin 6) at bottom left, a `🔕` mute button top right. The body is
a button with tooltip `Open chat`: it clears the pop-ups and opens the side panel on Chat. Mute tooltip:
`Mute pop-ups from {name} (their messages stay in the chat)`.

**Web chat pop-ups** (`ScreenView.tsx:1092-1130`, `styles.css:1254-1349`): `.chat-pops` grid aligned right, gap 6;
text card padding 6 6 6 10, background `rgb(10 12 24 / 0.82)`, text `#e8eaf6`, card radius 12, 3-line clamp; GIF
alone (max 200 × 150, radius 10), name tag at bottom left (`rgb(0 0 0 / 0.55)`, radius 6); the `mute` icon button
(16 px) shows on GIFs only on hover or focus. Entry animation `pop-in` 160 ms (from opacity 0, 8 px right); none with
reduced motion. Same tooltips as Windows; a GIF from a link that is not allowed shows `sent a GIF`.

**Floating reactions.** Windows (`MainWindow.Chat.cs:147-217`): each is its own 120 × 120 windowed popup that ignores
the mouse; emoji 38, name under it (12, white on `#8C000000`, radius 6, padding 6,1, ellipsis). Opacity 0 → 1 by
0.3 s, 1 until 2.4 s, 0 at 3 s; rises 40 DIP with quadratic ease-out over 3 s when Windows animations are on. Web
(`styles.css:895-949`): `.reactions-layer` (inset 0, no pointer events, z-index 4); emoji 2.4rem, name 0.75rem white
on `rgb(0 0 0 / 0.55)`; `float-up` 3 s ease-out: opacity 0 → 1 at 10%, 1 until 80%, then 0 while rising 55% of its own
height; fade only with reduced motion. In fullscreen while the bars show, `.float-reaction` sits at `bottom: 108px` instead of 12 px, with a 200 ms `ease` transition (`styles.css:564-570`). Both: at most 6 at once; hidden senders skipped.

**Windows drop hint** (`MainWindow.xaml:556-562`, `kino-enhanced-windows/src/Kino.App/MainWindow.Drop.cs:92-127`): border
`#E8202020`, radius 12, padding 24,14, 2 px accent border; text white, 18, SemiBold, centred, wraps at 420. Captions
from `DropPlan` (`kino-enhanced-windows/src/Kino.Core/Media/DropPlan.cs:29-36`): `No video or audio files here` (hint
at 70% opacity), `Play {file} here`, `Use as your copy of {item}`, `Add to the playlist` / `Add {n} files to the
playlist`, `Match with the playlist` / `Match {n} files with the playlist`. It hides 200 ms after the drag leaves (so
moving between drop targets doesn't flicker). Outside the video, the drag's own caption shows the same text.

**Web drop overlay** (`ScreenView.tsx:485-495`, `:646-659`, `styles.css:447-451`): full area of the video, 3 px dashed
`--accent` border, `rgb(10 14 40 / 0.8)`, no pointer events; heading `Drop to use as your copy` (the current item needs
your copy and one thing is dragged), else with add permission `Drop to add {n} to the playlist` (several) or `Drop to
add to the playlist`, else `Drop to match with the playlist`. The count is `dataTransfer.items.length`, so a folder
counts as one. Shown while files are dragged anywhere over `.screen` (the stage, its bars and the side panel); drags
without files (a playlist row, text) are ignored.

### 14.3 Sync overlay (Windows) and sync readout (Web)

**Windows** (`MainWindow.xaml:565-573`, `MainWindow.xaml.cs:322-338`): border `#B0202020`, radius 8, padding 12,8.
Title (white, SemiBold) and text (`#DDFFFFFF`, Consolas). Shown on the video page while `Show sync details over the
video` is on, and also, in a screen, whenever there is a hint line for the viewer (`UpdateOverlayPopup`,
`MainWindow.xaml.cs:454-458`). With the sync details off, only the hint line shows: the title is collapsed and the
numbers line is left out (`MainWindow.xaml.cs:332-336`).

| State | Title | Text |
|---|---|---|
| Not in a screen | `Kino` | `Open a file or join a screen` |
| Item changed | `Now playing: {item}` | (unchanged until the next status) |
| Reconnecting | `Reconnecting…` | (unchanged) |
| Each sync status | `Host · {zone}` or `Viewer · {zone}`, the zone in words (`ZoneText`, `MainWindow.xaml.cs:461-474`): `In sync`, `Catching up`, `Jumping`, `Buffering`, `Leading`, `Paused`, `Starting`, `Settling`, `Waiting for others`, `No file`, else `Idle`. A correcting drift under the catching threshold reads `In sync` | Optional hint line, then `drift +0.000 s · 1.0000× · rtt 42 ms`. With the sync details off: the hint line only |

Hint lines (`MainWindow.Playlist.cs:391-400`): `Pick your file for “{item}” (Playlist tab), or drop it here` (no file
matched), `Loading “{item}”…`, `Your copy has ended. Waiting for the others…`, `⚠ Your file's length differs from the
host's`. On Windows this overlay is the only place the "pick your file" hint appears over the video; it shows whether
or not the sync details are on.

**Web** (`ScreenView.tsx:947-953`, `:1345-1371`): `.sync-readout`, 0.8rem, muted, tabular numbers, in the bottom bar.
Text by zone: `● In sync`, `◐ Catching up`, `↷ Jumping`, `… Buffering`, `● Leading` (host), `Paused`, `Starting…`,
`Settling`, `Waiting for others`, `No file`. With details on, ` · {±n} ms` is added for in sync, correcting, host and
settling, and ` · {rate}%` when the rate is not 1. With details off, the readout is hidden while in sync or leading.

### 14.4 Web centre overlays

`.overlay` (`styles.css:431-446`): absolute, inset 0, centred box (max width 460), padding 16, text `#e8eaf6`,
background `rgb(5 6 14 / 0.72)`. One at a time, first match wins (`ScreenView.tsx:549-616`):

1. No item, may add: `Pick something to watch`, `Open a video file from this device (or drop it here), or paste a link.
   Everyone plays their own copy.`, buttons `Open files…` (primary, with `playlist.add`) and `Add a link…` (with
   `playlist.addExternal`). No item, may not add: `Waiting for the host` / `Nothing is playing yet.`
2. Playback error: `Can't play here`, the error, and for local items `Choose another copy…`.
3. Local item with no copy chosen: `Choose your copy`, the item name and length, `Kino never sends video. Pick your own
   copy of this file, or drop it here.`, `Browsers forget the files you chose when the page reloads, so choose it again
   after a reload.`, button `Choose file…` (primary).
4. Autoplay blocked: `▶ Click to start` / `Your browser needs a click before it plays sound.`; a click anywhere on it
   starts playback.

### 14.5 Stacking order

**Web** (inside the stage; higher is on top): update bar 60 > dialog backdrop 50 > viewer menus 30 > Picture and sound
popover 20 > subtitles panel 9 > seek preview 8 > corner stack (toasts, chat pop-ups) 7 > banners 5 > fullscreen bars 4
= reactions layer 4 (DOM order: top bar, then reactions, then bottom bar) > subtitles 3 > centre overlays (no z-index,
after the video in DOM order) > video / YouTube box. Banners and the corner stack sit above the fullscreen bars, which
is why they are moved clear of them.

**Windows:** the native video window is below all XAML popups. Each overlay is a separate windowed popup; the code sets
no order between them. In practice the one opened last is on top. Declared order in XAML: notice, toasts, chat
pop-ups, drop hint, sync overlay, fullscreen top bar, fullscreen bottom bar, seek preview (`MainWindow.xaml:529-769`).
Reactions are created at run time. All overlays are kept clear of each other by position rather than by z-order.

---

## 15. Windows airspace

The video is a real child window (`KinoVideoHost` class: black background, double-clicks on, its own cursor), so XAML
cannot draw over it (`VideoHost.cs:5-13`). Rules that follow:

- Every overlay over the video is a `Popup` with `ShouldConstrainToRootBounds="False"`, which WinUI renders in its own
  window above the video. The same holds for the flyouts on the bar buttons and the fullscreen bars.
- Positions are computed by hand from `VideoArea`'s position in the window; the native window is sized in physical
  pixels (DIP × `RasterizationScale`, rounded) and kept on top of its siblings (`MainWindow.xaml.cs:364-369`,
  `VideoHost.cs:89-91`).
- Margins from the video's edges: 16 for the sync overlay, toasts and chat pop-ups; 24 from the top for the notice and
  the drop hint; 12 from the bottom for reactions. In fullscreen, the visible bars' heights are added
  (`BarInsets`, `MainWindow.Chrome.cs:438-439`).
- The side panel is a grid column beside the video, never over it.
- Pages that must draw in the stage (lobby, roles, screen settings) hide the native window; playback continues
  (`MainWindow.Lobby.cs:43-58`, `VideoHost.cs:64-72`). Overlays close on those pages (sync overlay, notice, toasts, chat
  pop-ups, reactions).
- The native window answers hit tests itself, reports left clicks and double-clicks, and hides the cursor while the
  fullscreen bars are hidden.
- Files dragged over the video go to the native window's own OLE drop target; elsewhere XAML takes them.

A Linux client using libmpv with a native child window has the same constraint. A client that renders libmpv into its
own surface (render API) can draw overlays as ordinary UI and only needs the same positions.

---

## 16. Window size, DPI and title

| | Windows | Web |
|---|---|---|
| Initial size | 1280 × 800 physical pixels, unless `--window x,y,w,h` (`MainWindow.xaml.cs:52-55`). | The browser tab. |
| Minimum | 720 × 480 DIP, set as physical pixels (× scale, rounded up) on the overlapped presenter; set before the first size, again when the window moves to a display with another scale, and when leaving fullscreen (`MainWindow.Chrome.cs:349-362`, `MainWindow.xaml.cs:51`, `:105`). | None; at ≤ 820 px wide the layout stacks. |
| DPI | Per-monitor v2 (`kino-enhanced-windows/src/Kino.App/app.manifest:6`). XAML in DIP; the video window and minimum size in physical pixels. | CSS px. |
| Title | `Kino`, or `Kino — {profile}` with a non-default profile. Does not change with the item (`MainWindow.xaml.cs:56`). Icon `Assets/Kino.ico`. | `Kino` (`kino-enhanced-web/index.html:10`). Does not change. |
| Theme | Bars always dark; everything else follows the system. | Dark by default; light palette when the system prefers light (`styles.css:2-41`). In fullscreen the bars use `#e8eaf6` text on the dark gradient in both palettes. |
| Font | Segoe UI (system); Consolas for times and the sync overlay. | `15px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`; `ui-monospace, Consolas, monospace` for times. |

---

## 17. Other pages over the stage (Windows)

Windows has four pages in row 1 (`MainWindow.Lobby.cs:36-77`): `Video`, `Lobby`, `Roles`, `Screen`. Opening any page but
the video leaves fullscreen, hides the native video window, closes the overlays and sets the Lobby button text to
`Back to video`. The top bar and the bottom bar stay visible on every page. `Screen settings` opens the `Screen`
page; `Roles…` in the viewers panel opens `Roles`. The web shows these as modal dialogs (`.backdrop`, black at 55%,
z-index 50; `.dialog` max width 440, padding 22) over the whole page (`styles.css:180-206`). Page contents:
[[Reference-Lobby-and-Screens]], [[Reference-People-and-Roles]].

---

## 18. About and update notices

| | Windows | Web |
|---|---|---|
| Version | `VersionText` at the bottom of the lobby's right column: `Kino {version}`, or `Kino {version} · {new} available` (12, 55% opacity, top margin 8) (`MainWindow.xaml:410`, `kino-enhanced-windows/src/Kino.App/MainWindow.Updates.cs:11-22`). | In About. |
| About | No About dialog. | Lobby footer link `About` (`kino-enhanced-web/src/ui/Lobby.tsx:288-290`) opens dialog `About Kino` (`kino-enhanced-web/src/ui/About.tsx:7-72`): version and commit link with build date; licence (GNU GPL 3 or later), source and docs links, `What's new`; sections `Stays on this device`, `Shared with the theatre and your screen`, `Credits`; button `Close`. Not reachable from the player screen. |
| Update check | Once per launch, 5 s after start, if the setting `CheckForUpdates` is on (default on). | Polls `/version.json` every 10 min (`kino-enhanced-web/src/core/version.ts:11`). |
| Notice | `UpdateBar` InfoBar at the top of the lobby's right column: title `Kino {new} is available`, message `You have {current}.`, action `Download` (opens the release page), closable (`MainWindow.xaml:364-369`). Only in the lobby, not on the player screen. | `.update-bar` fixed at the top centre of the page (top 12, z-index 60), also over the player: `A new version of Kino is out.`, `Reload` (primary; leaves the screen and reloads, and the address rejoins it), `Later` (`kino-enhanced-web/src/ui/App.tsx:334-350`, `styles.css:1233-1244`). Not inside the fullscreen stage, so not visible in fullscreen. |

---

## 19. System media controls

Both send every command through the screen with the same permission as the button, never straight to the local
player.

| | Windows SMTC (`kino-enhanced-windows/src/Kino.App/MainWindow.MediaKeys.cs`) | Web Media Session (`kino-enhanced-web/src/ui/mediaSession.ts`) |
|---|---|---|
| Owner | A `MediaPlayer` with its own command manager off, used only for its SMTC session. Disabled until something is loaded. | `navigator.mediaSession` while the player screen is open. |
| Shown when | A title exists (item or solo file). | Always set; metadata null with no item. |
| Title | Item name (solo: file name). | `title` = item name. |
| Second line | `Kino · {screen name}`, or `Kino` solo. | `artist` = screen name (or `Kino`), `album` = `Kino`. |
| Artwork | None. | `/kino.png`. |
| Type | Video. | n/a |
| State | Playing / Paused from the anchor (solo: local player). | `playing` / `paused`; `none` with no item. |
| Play, Pause | Enabled with `playback.toggle` (solo: always). Play acts only when paused, Pause only when playing. | `play`, `pause` and `stop` (= pause), with `playback.toggle` and an item. |
| Next, Previous | Enabled exactly when the bar buttons are. | `nexttrack`, `previoustrack` with `playback.skip`. |
| Seek | Not offered. | `seekforward` / `seekbackward` (offset from the browser, default 10 s) and `seekto`, with `playback.seek`. No position state is published. |

**Alone (outside a screen).** Windows: title = the file name, second line `Kino`, Play and Pause always enabled,
Next and Previous disabled. Web (`bindSoloMediaSession`, `kino-enhanced-web/src/ui/mediaSession.ts:59-102`, bound by
`SoloView.tsx:115` while the player is shown): `title` = the file name or link, `artist` = `Kino`, `album` =
`Kino`, artwork `/kino.png`; `play`, `pause` and `stop` (= pause) act on the `<video>`; `seekforward` /
`seekbackward` (default 10 s) and `seekto` seek it, within its length; no `nexttrack` / `previoustrack`; the state
follows the `<video>` (`playing` / `paused`). While the lobby is shown, nothing is bound. The display is kept awake
while it plays, as in a screen (`useWakeLock`, `SoloView.tsx:116`).

---

## 20. Production defaults

One switch per client decides what is on before the viewer chooses (`C-20.8`). Both are `false` today, so the
diagnosis aids are on for testing.

| | Windows | Web |
|---|---|---|
| Switch | `ReleaseDefaults.Production = false` (`kino-enhanced-windows/src/Kino.Core/ReleaseDefaults.cs:11`). | `PRODUCTION_DEFAULTS = false` (`kino-enhanced-web/src/core/release.ts:6`). |
| Controls | `ShowSyncDetails = !Production`: the sync overlay's title and numbers. Hints for the viewer (pick your file, loading, waiting for the others, a length mismatch) show either way. | `syncDetailsShown(stored)`: the readout's drift and speed numbers. |
| Viewer's choice | `LocalPrefs.ShowSyncDetails` (null until chosen) overrides it (`kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs:32-34`). | `localStorage["kino.syncDetails"]` = `"1"` or `"0"` overrides it (`release.ts:9-14`). |
| Where the viewer chooses | `Show sync details over the video` in Picture and sound. | `Show sync details (drift and speed)` in Picture and sound. |
| With Production on | The sync overlay shows only when there is a hint, with the hint alone, until turned on. | Readout shows only when not in sync or leading, without numbers. |

Everything else (media, controls, interactions, the diagnostics log) is on regardless.

---

## 21. Icons

One family on both clients: Fluent System Icons, `@fluentui/svg-icons` 1.1.347, 20 × 20, regular style (`C-23.4`).
Windows draws them as `PathIcon` from `kino-enhanced-windows/src/Kino.App/Icons.g.cs`; the web as inline SVG in the
text colour from `kino-enhanced-web/src/ui/icons.generated.ts` (`kino-enhanced-web/src/ui/Icon.tsx`). Mappings:
`kino-enhanced-windows/tools/make-icons.mjs`, `kino-enhanced-web/scripts/make-icons.mjs`.

| Kino name (Windows / Web) | Fluent icon | Used for |
|---|---|---|
| `Play` / `play` | `play` | Play |
| `Pause` / `pause` | `pause` | Pause |
| `Back10` / `back10` | `skip_back_10` | Back 10 s |
| `Forward10` / `forward10` | `skip_forward_10` | Forward 10 s |
| `Previous` / `previous` | `previous` | Previous item |
| `Next` / `next` | `next` | Next item |
| `VolumeLow` / `volumeLow` | `speaker_1` | Volume below 50% |
| `VolumeHigh` / `volumeHigh` | `speaker_2` | Volume 50% and above |
| `VolumeMuted` / `volumeMuted` | `speaker_mute` | Muted or 0 |
| `AudioTrack` / `audioTrack` | `headphones_sound_wave` | Audio track |
| `Subtitles` / `subtitles` | `closed_caption` | Subtitles |
| `Chat` / `chat` | `chat` | Chat |
| `Playlist` / `playlist` | `text_bullet_list_ltr` | Playlist |
| `Viewers` / `viewers` | `people` | (generated; not used on the bars) |
| `PictureAndSound` / `pictureAndSound` | `options` | Picture and sound |
| `FullScreen` / `fullScreen` | `full_screen_maximize` | Enter fullscreen |
| `ExitFullScreen` / `exitFullScreen` | `full_screen_minimize` | Leave fullscreen |
| `Settings` / `settings` | `settings` | Screen settings; web YouTube-controls toggle |
| `OpenFile` (Windows only) | `folder_open` | Open a file |
| `Lobby` (Windows only) | `home` | Lobby |
| `Leave` / `leave` | `arrow_exit` | Leave |
| `invite` (web only) | `person_add` | Viewers panel |
| `readyCheck` (web only) | `checkmark_circle` | Viewers panel |
| `lock` (web only) | `lock_closed` | Private screen, top bar |
| `mute` (web only) | `alert_off` | Mute pop-ups |

Text characters still used as icons: Windows `✅`, `❌` on the ready buttons and `🔕` on GIF pop-ups; web `⏸`, `▶`,
`⚠`, `✕`, and the readout's `●`, `◐`, `↷`, `…`.

---

## 22. Colours

| Use | Windows | Web (dark / light) |
|---|---|---|
| Bars, windowed | `#FF161616` | `--panel` `#161a33` / `#ffffff`, border `--line` `#2a3060` / `#d9dcef` |
| Video background | black | `#000` |
| Accent | system accent | `--accent` `#8ab4ff` / `#3d5fd9` |
| Ping good / fair / poor | `#6CCB5F` / `#FCE100` / `#FF99A4`; grey unknown | `--ok` `#5fd39a` / `#198754`, `--warn` `#ffcc66` / `#a86b00`, `--bad` `#ff7a85` / `#c62839` |
| Fullscreen shade | see section 11 | see section 11 |
| Chapter ticks | `#C8FFFFFF` | n/a |
| Seek preview | `#E6101218`, white text | `rgb(10 12 24 / 0.9)`, white |
| Sync overlay | `#B0202020`, white / `#DDFFFFFF` | n/a |
| Notice | `#E0202020`, white / `#CCFFFFFF` | `--panel`, `--line` |
| Toasts | `#E6202020`, white | `--panel`, `--line` |
| Chat pop-up card | `#D8181A26` | `rgb(10 12 24 / 0.82)`, text `#e8eaf6` |
| Name tags (GIF, reactions) | `#8C000000` | `rgb(0 0 0 / 0.55)` |
| Drop hint | `#E8202020`, accent border | `rgb(10 14 40 / 0.8)`, dashed `--accent` |
| Centre overlays | n/a | `rgb(5 6 14 / 0.72)` |

---

## 23. Constants

| Constant | Windows | Web | Source |
|---|---|---|---|
| Fullscreen bars hide after | 3000 ms | 3000 ms | `MainWindow.Chrome.cs:29`; `ScreenView.tsx:64` |
| Chrome check interval | 200 ms | re-check every 1000 ms while busy | `MainWindow.Chrome.cs:53`; `ScreenView.tsx:344` |
| Bars fade out / in | 200 (100 no animations) / 100 ms | 200 / 200 ms (100 reduced motion) | `MainWindow.Chrome.cs:456`, `:465`; `styles.css:534`, `:578` |
| Click-to-play delay | 300 ms | 250 ms | `MainWindow.Chrome.cs:32`; `ScreenView.tsx:61` |
| Held seek step | 250 ms | 250 ms | `MainWindow.Chrome.cs:568`; `ScreenView.tsx:67` |
| Relative seeks add up within | 2000 ms | 2000 ms | `MainWindow.Player.cs:183`; `ScreenView.tsx:257` |
| Arrow seek / J-L seek | 5 s / 10 s | 5 s / 10 s | `Shortcuts.cs:63-66`; `shortcuts.ts` |
| Volume step | 5 (of 0–200) | 0.05 (of 0–1) | `Shortcuts.cs:46`; `shortcuts.ts:22` |
| Volume max | 200 (after the boost yes), libmpv `volume-max=200` | 1 | `MpvPlayer.cs:54` |
| Boost accept sets | 120 | n/a | `MainWindow.Player.cs:159` |
| Side panel width | 290 DIP | 340 px | `MainWindow.Viewers.cs:10`; `styles.css:348` |
| Narrow layout below | n/a | 820 px | `styles.css:746` |
| Minimum window | 720 × 480 DIP | none | `MainWindow.Chrome.cs:349` |
| Initial window | 1280 × 800 px | n/a | `MainWindow.xaml.cs:55` |
| Seek thumb width (mapping) | 18 | 16 | `Shortcuts.cs:96`; `media.ts:170` |
| Toasts: life / max | 6 s / 3 (sticky until dismissed) | 5 s / 3 | `MainWindow.Toasts.cs:15`; `ScreenView.tsx:147-148` |
| Toast width | min(380, max(200, w − 32)) | max 320 | `MainWindow.Toasts.cs:16`, `:87`; `styles.css:514` |
| Chat pop-ups: max / life | 3 / 6 s (GIF 8 s) | 3 / 6 s (GIF 8 s) | `MainWindow.Chat.cs:233`, `:323`; `ScreenView.tsx:58`, `:173` |
| GIF pop-up box | 180 × 130 | 200 × 150 | `MainWindow.Chat.cs:337`; `styles.css:1299-1300` |
| Reactions: max / life / rise | 6 / 3 s / 40 DIP | 6 / 3 s / 55% of own height | `MainWindow.Chat.cs:147-148`; `kino-enhanced-web/src/core/chat.ts:7-8`, `styles.css:932` |
| Ready-check result shown | 5 s | 5 s | `MainWindow.Notices.cs:27`; `Ready.tsx:7` |
| Drop hint hide delay | 200 ms | n/a | `MainWindow.Drop.cs:121` |
| YouTube position poll | 500 ms | (player) | `MainWindow.YouTube.cs:57` |
| Ping good / fair limit | ≤ 100 / ≤ 250 ms | < 100 / ≤ 250 ms | `MainWindow.Chrome.cs:138-139`; `rbac.ts:101` |
| Fullscreen overlay shift | measured bar heights | banners +56 px, bottom −96 px, subtitles +90 px | `MainWindow.Chrome.cs:438`; `styles.css:557-563`, `:1170-1172` |
| Update check | once, 5 s after launch | every 10 min | `MainWindow.Updates.cs:15`; `version.ts:11` |

---

## 24. Windows and Web differences

| Topic | Windows | Web |
|---|---|---|
| Solo playback | Yes (top bar Open a file, a drop, the command line). The lobby can be shown over it; playback goes on. | Yes since 2026-12-04 (lobby **Open a file**, **Play a link**, a drop on the lobby; in the player **Open a file** and a drop). No side panel. **Lobby** pauses it; **Back to video** plays on. YouTube can't play alone. |
| Top bar app buttons | Open a file, Lobby / Back to video, Leave; all hidden in fullscreen. | In a screen Leave only; alone Open a file and Lobby. Visible in fullscreen. |
| Empty title | `Kino` | `Nothing playing` |
| Viewer count in top bar | All listed viewers, connected or not. | Connected only. |
| Private-screen lock in top bar | No. | Yes. |
| Side panel | Collapsible, closed by default, 290; usable in fullscreen. | Always open, 340; not in fullscreen. |
| Chapter marks and chapter names | Yes. | No. |
| Volume boost | Up to 200% after a one-time yes. | No. |
| ↑ / ↓ and mute | Volume keys leave mute alone. | ↑ unmutes, ↓ to 0 mutes. |
| Audio track menu | Yes. | Disabled button. |
| Sync display | Overlay top left, all text; off hides the title and numbers, and the overlay unless a hint shows. | Readout in the bottom bar; off hides the numbers. |
| Toasts | Bottom centre, 6 s, max 3, sticky errors with Dismiss. | Bottom right above pop-ups, 5 s, max 3, none sticky. |
| Ready check buttons | `✅ Ready` / `❌ Not yet`, hidden after answering. | `Ready` / `Not yet`, kept, answer can change. |
| "Pick your file" | A line in the sync overlay (shown with the sync details off too). | A centre overlay with `Choose file…`. |
| Fullscreen button label | Changes to `Exit fullscreen (F or Esc)`. | Stays `Fullscreen (F)`. |
| F11, Esc | Shortcuts. | Browser's own. |
| N / P | Only when the button is enabled. | Permission only. |
| Tap while bars hidden | Shows bars and plays/pauses. | Only shows bars. |
| Picture and sound popover closes | On outside click or Esc (flyout). | Only with its button. |
| Personal offset storage | Per-file view settings. | One global value. |
| System media controls | No seek actions, no artwork. | Seek actions and artwork. |
| Update notice | In the lobby only. | Over every page. |
| About | None. | Lobby footer dialog. |

Fixed on 2026-12-03 (no longer differences): toasts are at most 3 on both; in fullscreen both bring the bars back when
the screen pauses; the web bars also stay while the Subtitles panel is open.

---

## 25. Known issues and open questions

Found while reading the code for this page. All verified by reading the code only, not by running either client.

1. **Windows: the pointer doesn't hide over YouTube in fullscreen.** Hiding is done by the native video window's
   `WM_SETCURSOR`, and that window is hidden during YouTube items (`VideoHost.cs:130-132`, `MainWindow.YouTube.cs:37`).
2. Small mismatches to decide on: ping "good" is ≤ 100 ms on Windows and < 100 ms on the web; the top-bar viewer count
   includes disconnected viewers on Windows only; the side tabs (`SelectorBarItem`) keep the arrow keys on Windows,
   while a web tab only keeps Space and Enter; the Windows ready buttons and GIF mute use emoji, against `C-23.4`.

Fixed on 2026-12-03:

- Web dialogs opened in fullscreen were invisible: opening one now leaves fullscreen (§11).
- Windows "pick your file" hint gone with the sync details off: hints now show without them (§14.3, §20).
- Windows bars didn't come back on pause: they now come back and stay while paused (§11).
- Web bars could hide with the Subtitles panel open: `.subs-pop` now keeps them (§11).
- Web bottom banners overlapped: they now stack in the `.bottom-banners` column (§14.1).
- Web `on` class unstyled on the Subtitles and YouTube-controls buttons: `.controls .btn.icon.on` now uses `--accent` (`styles.css:966-970`).
- Web floating reactions under the fullscreen bottom bar: lifted to 108 px while the bars show (§14.2).
- Windows sync overlay title showed enum names: it now names the zone in words (§14.3).
- Windows chat pop-ups in fullscreen with the side panel open on Chat: none show now (`MainWindow.Chat.cs:242`).
- Comments saying "bottom left" for chat pop-ups: both now say bottom right.

Could not be determined from the code:

- The exact rendered heights of the bars on either client (they come from content and platform control templates).
- The z-order between Windows windowed popups when several overlap (not set by the code).
- The placement side of the Windows Picture and sound and Subtitles flyouts (default `Flyout` placement, not set
  explicitly).
