# Reference: Android design (2026-12-14 redesign, 0.6.0)

Owner, 2026-12-14, after testing 0.5.0 on a phone: "android app's features work well, but the UI is completely
unsatisfactory. Please redo them. Properly relayout them and make it responsive design and clever architecture." Asked
for a direction, the owner chose **native Android: Material 3 done properly for phones and tablets** (adaptive layouts by
screen size, bottom sheets, Android's navigation and gestures), with **Kino's colours and icons**, feeling like a
well-made Android app. Every area was in scope: the lobby, the player, the side panels (Chat, Playlist, Viewers), and
the sheets and dialogs. Nothing behaves differently: every rule on the other reference pages still holds; this page
only says **where things are and how they are built** on Android. Where it differs from Windows or the web, it says so.

Related: [[Reference-Player-Layout]] (what each control does), [[Reference-Lobby-and-Screens]],
[[Reference-Chat-and-Notices]], [[Reference-People-and-Roles]], [[Reference-Subtitles-View-and-Storage]],
[[Reference-Playlist-and-Media]] (Open with Kino and Make it a screen, docs §13.9), roadmap C-23.3, C-23.6, C-23.8.

**The new look** (JVM screenshots from the tests, 2026-12-14; sample data, a flat stand-in for the video):

| Phone, lobby | Phone, screen (Chat) | Phone, alone | Make it a screen |
|---|---|---|---|
| ![](images/android-0.6.0/phone-lobby-dark.png) | ![](images/android-0.6.0/phone-player-chat-dark.png) | ![](images/android-0.6.0/phone-alone-dark.png) | ![](images/android-0.6.0/phone-make-it-a-screen-dark.png) |

| Phone on its side | Audio as a side sheet (light) |
|---|---|
| ![](images/android-0.6.0/landscape-player-dark.png) | ![](images/android-0.6.0/landscape-audio-sheet-light.png) |

| Tablet, screen with the supporting pane | Tablet, lobby with the start pane |
|---|---|
| ![](images/android-0.6.0/expanded-player-dark.png) | ![](images/android-0.6.0/expanded-lobby-dark.png) |

## Contents

1. [Window size classes](#1-window-size-classes)
2. [Player layouts](#2-player-layouts)
3. [Lobby layouts](#3-lobby-layouts)
4. [Navigation and Back](#4-navigation-and-back)
5. [Sheets, side sheets, pages and dialogs](#5-sheets-side-sheets-pages-and-dialogs)
6. [Insets, edge to edge, cutouts and the keyboard](#6-insets-edge-to-edge-cutouts-and-the-keyboard)
7. [Tokens: colour, type, spacing, shape, motion](#7-tokens-colour-type-spacing-shape-motion)
8. [Components](#8-components)
9. [Architecture](#9-architecture)
10. [Accessibility](#10-accessibility)
11. [Tests and screenshots](#11-tests-and-screenshots)
12. [What was removed](#12-what-was-removed)

## 1. Window size classes

From `currentWindowAdaptiveInfo()` (Material 3 adaptive 1.3.0, `androidx.window` breakpoints), recomputed on every
size change (rotation, fold, split screen, free-form window). The app never asks "is this a tablet": it only reads the
window.

| Class | Width | Height | Typical window |
|---|---|---|---|
| Compact width | < 600 dp | | phone portrait (360–430 dp), a narrow split screen |
| Medium width | 600–839 dp | | phone landscape (640–915 dp; height compact), small tablet portrait, foldable unfolded portrait (~673 dp) |
| Expanded width | ≥ 840 dp | | tablet landscape, foldable unfolded landscape, large phone landscape (915 dp; height compact) |
| Compact height | | < 480 dp | every phone in landscape (360–430 dp tall) |

Posture: a foldable half-opened with a horizontal hinge is **tabletop** (`Posture.isTabletop`); the hinge's bounds come
from `Posture.hingeList`.

**Phone or not** only matters for the fullscreen button: a window whose smallest width is under 600 dp (a phone)
rotates to go fullscreen, as video players do; anything larger stays as it is held and goes immersive in place (§2.5).

## 2. Player layouts

One player serves both **a screen** and **playing alone**; alone simply has no side panel, no room pill and no people
banners, and has **Make it a screen** instead (docs §13.9). The layout is a pure function of the window
(`ui/adaptive/PlayerLayout.kt`, unit-tested in `PlayerLayoutTest`):

| Mode | When | Video | Controls | Panels (Viewers, Playlist, Chat) |
|---|---|---|---|---|
| **Stacked** | width < 840 and height ≥ 480, not fullscreen | top, the video's shape (16:9 until known, clamped 4:3 to 21:9), at most 45% of the window's height | under the video, on the surface | tabs under the controls, filling the rest |
| **Tabletop** | tabletop posture, not fullscreen | above the hinge, filling that half | below the hinge | tabs below the controls |
| **Immersive** | height < 480 (phone landscape), or fullscreen chosen | full-bleed, black | over the video on a flat 60% black scrim, fade after 3 s while playing (0.5.0 rules, 76 dp bottom bar) | a side sheet beside the video, `min(360 dp, 40%)` wide, opened from the bottom bar's tab buttons |
| **Supporting pane** | width ≥ 840 and height ≥ 480, not fullscreen | left, filling the column (letterboxed by libmpv) | under the video, on the surface | a supporting pane on the right, 360 dp (400 dp from 1200 dp), always open unless hidden from the top bar |

### 2.1 Compact portrait (phone, 360–430 dp wide)

```
┌──────────────────────────────┐ status bar (surface)
│ ←  The Show S01E01.mkv   👤+ ⚙│ top bar: Leave · title · Invite · Screen settings
│    (Movie night · Aurora · 42 ms)  the room pill, its own line under the title
├──────────────────────────────┤
│                              │
│            video             │ 16:9 (or the video's shape), ≤ 45% of the height
│                       ┌────┐ │ chat pop-ups and notices bottom right, glow on the edge
├──────────────────────────────┤
│ 00:12:34 ━━━━━━━●──── 00:23:45│ 24 dp seek row (48 dp touch)
│ [CC][♫][≡]  ⟲10 (▶) 10⟳  [▣][⛶]│ one button row, 56 dp play button
├──────────────────────────────┤
│ notice · resume offer         │ only when there is one
├──────────────────────────────┤
│ 👥 Viewers³  ▶ Playlist³  💬 Chat²│ tabs: icon + label + badge
├──────────────────────────────┤
│ the open tab (list / chat)    │ fills the rest
│ [message ............][➤]     │ chat input above the keyboard / navigation bar
└──────────────────────────────┘
```

While typing in Chat the top bar and the controls step aside (0.3 rule), so the video, the messages and the input stay.
Alone: the same, without the pill and the tabs; under the controls a **Make it a screen** card ("Watch this with others:
the screen starts here, at {m:ss}.") and the resume toast; the overflow menu (⋮) holds Open a file and Make it a screen.

### 2.2 Compact landscape (phone, 360–430 dp tall): immersive

```
┌──────────────────────────────────────────────┬──────────────┐
│ ← The Show S01E01.mkv  (Movie night·Aurora·42 ms) 👤+ ⚙│ Chat       ✕ │ side sheet: header, the tab
│                                              │ Asha: hi     │
│                  video, full bleed           │ Lee: 👍      │
│                                  ┌──────┐    │              │
│                                  │ pops │    │              │
│ 00:12:34 ━━━━━━━━━━━━●───────────── 00:23:45 │ [message][➤] │
│ [CC][♫][≡]  ⟲10 (▶) 10⟳  [👥³][▶³][💬²] | [▣][⛶]│              │
└──────────────────────────────────────────────┴──────────────┘
```

System bars hidden (a swipe shows them for a moment). The bars keep 0.5.0's rules: a tap shows them or hides them while
playing; they stay while paused or with a sheet open; 76 dp bottom bar (≤ 22% of a 360 dp phone,
`FullscreenControlsTest`). The side sheet sits **beside** the video (the video narrows, nothing covers it); below
560 dp of video width the buttons take 40 dp and below 460 dp the ±10 s go. Back: the side sheet, then fullscreen.

### 2.3 Medium width, tall (small tablet or foldable portrait, ~600–839 dp): stacked

As 2.1 with 24 dp margins; the video is at most 45% of the height, so the tabs keep at least half the window. A
foldable opened flat in portrait is the same.

### 2.4 Expanded width (tablet landscape, foldable landscape, ≥ 840 dp): supporting pane

```
┌──────────────────────────────────────────────┬───────────────────┐
│ ← The Show S01E01.mkv (Movie night·Aurora·42 ms)  ⇥ 👤+ ⚙ │ 👥 Viewers³ ▶ Playlist³ 💬 Chat² │
├──────────────────────────────────────────────┤───────────────────│
│                                              │ the open tab      │
│                   video                      │                   │
│                                  ┌──────┐    │                   │
│                                  │ pops │    │                   │
├──────────────────────────────────────────────┤                   │
│ 00:12:34 ━━━━━━━━━━━━●───────────── 00:23:45 │                   │
│ [CC][♫][≡]      ⟲10 (▶) 10⟳          [▣][⛶] │ [message ....][➤] │
└──────────────────────────────────────────────┴───────────────────┘
```

The pane is 360 dp (400 dp from 1200 dp wide), on `surfaceContainerLow`; the top bar's ⇥ / ⇤ (dock / undock icons)
hides and shows it (remembered for the session). Fullscreen (⛶) makes it immersive in place (2.2's layout, no
rotation). Tabletop (a half-folded foldable): video in the top half, controls and tabs in the bottom half.

### 2.5 Fullscreen

- **Phone** (smallest width < 600 dp): the button locks landscape (`SENSOR_LANDSCAPE`); its exit and Back lock portrait;
  turning the phone works too; leaving the player releases the lock (0.3 rule).
- **Larger windows**: the button toggles immersive in place (system bars hidden), no orientation lock; Back leaves it.
- The video surface is never re-created by any of this (§9.3).

### 2.6 What sits where (all modes)

| Element | Stacked / tabletop | Immersive | Supporting |
|---|---|---|---|
| Room pill `Screen · Theatre · 42 ms` | under the title in the top bar | after the title, on the scrim | after the title |
| Reconnecting line | replaces the pill line, warning colour | same | same |
| Volume indicator (C-16.9) | top left of the video | top left, under the top bar while it shows | top left of the video |
| Buffering spinner | centre of the video | centre | centre |
| Sync details (off by default) | top left of the video | under the top bar | top left |
| People banners (hold, ready check) | top centre of the video | under the top bar | top centre |
| Chat pop-ups and reactions | bottom right of the video (owner 2026-12-12) | bottom right, above the bars | bottom right |
| Screen-edge glow | — (pop-ups visible in portrait) | the video's edge (0.5.0) | the video's edge |
| Notices | a strip under the controls | bottom right over the video, above the bar and the pop-ups (`ChatPops.noticesPlace`) | under the controls |
| Resume offer, resumed toast | under the controls | over the video, bottom left | under the controls |
| Chapters | the Chapters button and sheet | same | same |
| What the video says (pick, can't play, waiting) | over the video | same | same |

Taps: as 0.5.0 (no tap to pause; a tap shows or hides the bars only in immersive; double tap left/right third seeks
10 s with `playback.seek`, the middle toggles fullscreen).

## 3. Lobby layouts

### 3.1 Compact (phone portrait)

```
┌──────────────────────────────┐
│ [K] Kino  (profile)  👤 Sam ⋮ │ top app bar; ⋮ = Check for updates, About
├──────────────────────────────┤
│ update notice / message       │ when there is one
│ ┌ Start watching ───────────┐ │
│ │ [  + Create a screen     ]│ │ filled, 56 dp, full width
│ │ [CODE or link     ][Join] │ │ code field + tonal Join
│ │ Watch alone: [Open a file][Play a link]│ (or Playing alone: title · Back to video · Close)
│ └───────────────────────────┘ │
│ Screens                    ⟳  │
│ [🔍 Search screens, hosts or codes]│
│ (All screens▾)(All theatres▾)(Most viewers▾) │ chips, scroll sideways
│ (● Aurora 48 ms)(● Nova 112 ms) │ theatre health, scroll sideways
│ ┌ Movie night            Join┐│ screen cards
│ │ Asha · Aurora · 40 ms  3/10 ││
│ └────────────────────────────┘│
│ Kino syncs playback only… v0.6.0 · About │
└──────────────────────────────┘
```

C-23.7.1: Create a screen and the code field are visible without scrolling at 360 × 640.

### 3.2 Medium and expanded (phone landscape, tablets, foldables)

`SupportingPaneScaffold` (two panes from 600 dp, `calculatePaneScaffoldDirectiveWithTwoPanesOnMediumWidth`):

```
┌────────────────────────────────────────────┬──────────────────────┐
│ [K] Kino                        👤 Sam  ⋮   │                      │
├────────────────────────────────────────────┤ Start watching       │
│ Screens                                 ⟳  │ [+ Create a screen ] │
│ [🔍 Search …]  (All▾)(Theatres▾)(Sort▾)     │ [CODE or link][Join] │
│ (● Aurora 48 ms)(● Nova 112 ms)             │ Watch alone          │
│ ┌ Movie night ………………………………… Join ┐          │ [Open a file]        │
│ └──────────────────────────────┘          │ [Play a link]        │
│ ┌ Anime club 🔒 ……………………………… Join ┐          │ messages, updates    │
│                                            │ footer               │
└────────────────────────────────────────────┴──────────────────────┘
```

The start pane is 320 dp (360 dp from 840 dp); the screen list fills the main pane (one column of cards).

## 4. Navigation and Back

Navigation Compose (2.10, type-safe routes) holds three destinations: **Lobby** (start), **Player** and **About**. The
session decides where the app is (`AppDestination.of(inScreen, alone shown)`, unit-tested): in a screen or playing
alone → Player, else Lobby; About is pushed from the lobby's menu and popped by Back (predictive back animates it;
`enableOnBackInvokedCallback` is on). NavigationSuiteScaffold isn't used: Kino has one top-level destination, so there
is no navigation bar or rail to adapt.

What Back does, first that applies:

| Where | Back |
|---|---|
| A sheet, side sheet, page or dialog is open | closes it (sheets animate with predictive back) |
| Immersive with the side sheet open | closes the side sheet |
| Fullscreen | leaves fullscreen (phone: locks portrait) |
| Playing alone | shows the lobby (it pauses; Back to video plays on, 0.4 rule) |
| In a screen | leaves; the host is asked first (who takes over, or when it closes) |
| About | back to the lobby |
| Lobby | Android's default (the app goes to the background) |

The session flips from alone to a screen in one step, but two collected flows can land in different frames; the lobby
is shown only if it is still the place 150 ms later, and the player reads the controller directly, so it never drops
out (and the video surface is never torn down) while alone becomes a screen.

The order is a pure function (`PlayerChrome.back()`, `PlayerChromeTest`). Gestures: Android's back gesture everywhere;
sheets drag down to close; the bottom sheet's drag handle; swipe on the screen edge in immersive shows the system bars.

## 5. Sheets, side sheets, pages and dialogs

One component, `KinoSheet` (`ui/design/Sheets.kt`), picks the container from the window and the sheet's kind:

| Kind | Used for | Compact portrait | Compact height (phone landscape), medium, expanded |
|---|---|---|---|
| **Panel** | Picture, Audio, Subtitles, Chapters, YouTube quality (inside Picture), viewer actions, playlist item actions | modal bottom sheet, drag handle, opens fully, scrolls, at most the window minus the status bar | modal **side sheet** from the end edge, 360 dp (or 90% of a narrower window), full height, scrolls; the video stays visible beside it |
| **Page** | Screen settings, Roles, Overrides, About (in the lobby it is a destination) | full-screen page (top bar with ✕ and the title, the action at the end) | side sheet 440 dp (or 90%), same header |
| **Form** | Create a screen (and Make it a screen), Join with a password, Change your name, Profiles, Play a link, Add a link, Use my own link, Invite | modal bottom sheet that moves above the keyboard (the focused field and the main button stay visible) | dialog, at most 560 dp wide and the window's height, scrolling inside |
| **Confirm** | Ban, Make host, Leave as host, Close the screen, New code, the boost question, Update offers | `AlertDialog` | `AlertDialog` |

Every sheet has the same structure (`SheetHeader`): title (Title Large), optional supporting text, a close button where
there is no drag handle, then `Section`s (Title Small in primary) of `SettingRow` / `SwitchRow` / `RadioRow` /
`SliderRow`, and the actions at the bottom. No sheet is taller than the window; everything scrolls; the keyboard never
covers a field (`imePadding` on the scroll container).

The **Audio** sheet (wave icon): tracks (ticking what plays, "For everyone" for `tracks.control`), volume with the boost
zone and the question, mute, personal sync offset (in a screen). **Subtitles**: Off, in the file, shared, your file,
Next to the video, Load a file…, Also share (with `subtitles.share`), timing and look. **Picture**: zoom, aspect, fit,
remember for this file, YouTube quality. Alone all three work on what plays alone (local options, docs §13.9); sharing
and tracks for everyone are screen-only.

**Invite** (Form): the code big (`Screen code`: 28/36 mono, 0.14 em), **Copy code**, the link with **Copy link**,
**Share…** (Android's share sheet), the private reminder. There is no QR code (none existed before; not added).

**Create a screen** (Form): Name (first, focused), Public / Private (segmented), password and Hide from lobby (only when
Private), Max viewers (2–25, 10), Theatre (unavailable ones can't be picked; the suggested one shows its ping);
**Create** stays disabled with the reason until valid. From the alone player it is the same sheet, titled **Make it a
screen**, with "Starts with {title} at {m:ss}" above the button.

## 6. Insets, edge to edge, cutouts and the keyboard

- Edge to edge everywhere (`enableEdgeToEdge`); light or dark system bar icons follow the theme.
- Lobby: the top app bar takes the status bar; lists pad the navigation bar at their end; the start pane too.
- Player, stacked and supporting: the top bar takes the status bar; the panels take the navigation bar and the keyboard
  (`navigationBars ∪ ime`).
- Immersive: system bars hidden (transient by swipe); the video draws under the cutout (black); the bars, the side
  sheet and overlays keep clear of it with `safeDrawing` (cutout and the transient bars).
- `windowSoftInputMode=adjustResize`; Compose applies `imePadding` where input lives: the chat input rides on the
  keyboard; stacked typing hides the top bar and controls; forms scroll the focused field into view.

## 7. Tokens: colour, type, spacing, shape, motion

`ui/theme/` (`KinoTheme`, `KinoColors.kt` generated by `kino/design/build.mjs`, `Tokens.kt`).

- **Colour:** the original Kino's palette (ultraviolet `#9879EF`, orchid `#C331D8`, coral `#D86B75`, Material TonalSpot),
  light and dark following the system. **Dynamic colour (Material You) is off**: decision 2026-12-14, Kino looks the
  same on every phone and on Windows and the web (the owner asked for Kino's colours). No in-app theme choice yet.
  Kino's extra roles (`LocalKinoColors`): success, warning, latency good/fair/poor, host. **No gradients** (owner
  2026-12-07): brand as flat primary and secondary; scrims over video are flat black 60%.
- **Type:** Lexend, Material 3's type scale. Uses: top bar title Title Large (lobby) / Title Medium (player); section
  headers Title Small in primary; rows Body Large / Body Medium; supporting text Body Medium in `onSurfaceVariant`; chips
  and buttons Label Large; times Label Medium monospace (digits don't jitter); the screen code 28/36 mono, 0.14 em.
- **Spacing** (`Space`): 4 dp grid: 4, 8, 12, 16, 24, 32. Window margins: 16 dp compact, 24 dp medium and expanded.
  Rows: 56 dp one line, 72 dp two lines. Touch targets ≥ 48 dp everywhere (`minimumInteractiveComponentSize`); the slim
  seek row keeps 48 dp by `tallTouch`; only immersive below 560 dp of video width drops to 40 dp (0.5.0).
- **Shape:** Material's scale: 4 / 8 (chips, notices) / 12 (cards, menus) / 16 (list cards) / 28 (sheets, dialogs, the
  start card); buttons fully rounded; the play button a circle while playing and a 16 dp squircle while paused.
- **Elevation:** tonal (surfaceContainerLow … Highest) rather than shadows; sheets and dialogs keep Material's.
- **Motion:** Material's standard easing; side sheet and pane slide 200 ms (in) / 150 ms (out); bars fade in 100 ms,
  out 200 ms; tab content cross-fades 150 ms. With Android's "Remove animations" (animator scale 0) all of it is
  instant and reactions appear in place (0.5.0 rule).

## 8. Components

`ui/design/`, used by every screen (previews in each file):

| Component | What |
|---|---|
| `KinoSheet` | the adaptive container of §5 (Panel, Page, Form) |
| `SheetHeader` | title, supporting text, close |
| `Section` | a titled group (Title Small, primary) |
| `SettingRow`, `SwitchRow`, `RadioRow`, `CheckRow`, `SliderRow` | 56/72 dp rows, whole row tappable, 48 dp targets |
| `ListRow` | leading icon or dot, headline, supporting line, trailing content (viewers, playlist, theatres) |
| `PlayerButton` | an icon button over video or surface, with its accessible name; `PlayButton` |
| `CountTab` | a tab with icon, label and badge (counts, unread in the error colour, 99+) |
| `KinoChip`, `StatusDot` | badges such as host, co-host #n, you, private; the coloured dot always beside text |
| `RoomPill` | `Screen · Theatre · 42 ms` |
| `EmptyState` | the empty tab or list message |

## 9. Architecture

### 9.1 Packages

| Package | Holds |
|---|---|
| `ui/app` | `KinoApp` (the NavHost and the destination rules), `AppDestination` |
| `ui/adaptive` | `WindowClass` (read once from `currentWindowAdaptiveInfo()` and provided as `LocalWindowClass`), `PlayerLayout` (the pure mode and geometry rules) |
| `ui/design` | tokens' helpers and the components of §8 |
| `ui/lobby` | `LobbyViewModel` (state holder, `StateFlow<LobbyUiState>`), `LobbyScreen` (stateless), the lobby's sheets |
| `ui/player` | `PlayerScaffold` (the one adaptive layout), `PlayerChrome` (sheet, panel, tab, fullscreen, bars: a saveable state holder with a pure `back()`), the top bar, controls and overlays |
| `ui/screen` | `ScreenController` (the ViewModel that owns the session, libmpv and YouTube players), `MediaController`, the panels' contents (Viewers, Playlist, Chat) and the sheets' contents |

### 9.2 Unidirectional data flow

State holders expose immutable UI state; composables get the state and an actions object and never reach into a
ViewModel: `LobbyViewModel` → `LobbyUiState` + `LobbyActions`; `ScreenController` (+ `MediaController`, `ChatModel`)
→ `ScreenUiState` (now with `alone`, the alone player's part) + `ScreenActions`; `PlayerChrome` → which sheet, panel
and tab is open. `PlayerRoute` collects and maps; `ScreenUi(state, actions, …)` is stateless and is what the screenshot
tests render. The same `ScreenUi` draws a screen and playing alone.

### 9.3 The video surface stays put

The libmpv `SurfaceView` is created once per player visit and never re-created by rotation, folding, the pane or the side
sheet: `PlayerScaffold` is a single multi-slot `Layout` whose first slot is always the video; modes only change where the
slots are measured and placed, never the composition around them. (The 0.5.0 layout called the video from two places,
portrait and fullscreen, so rotating re-created the surface; libmpv survived it but the picture blinked.) The activity
handles configuration changes itself (`configChanges`), and `ScreenController` is an activity-scoped ViewModel, so the
session, players and chat survive too. `SupportingPaneScaffold` is used for the lobby but not the player: its panes
animate in and out of composition, which would tear down a `SurfaceView`.

## 10. Accessibility

- Every control keeps its accessible name (the tests find them by it); tabs read as `Viewers, 3`, `Chat, 2 unread`;
  section titles are headings; notices and the spinner are polite live regions (0.5.0).
- Font scale 2.0: titles ellipsise to one line, rows grow, chips wrap or scroll, sheets scroll; nothing clips.
- Colour is never alone: status dots sit beside text, warnings have an icon.
- Contrast: Material's on-colours on Kino's roles; text over video always on the 60% scrim.
- TalkBack order follows the layout: top bar, video, controls, tabs, the open tab.

## 11. Tests and screenshots

- JVM screenshot tests (Robolectric, Roborazzi) render the lobby, the player (screen and alone), the panels and every
  sheet at **360 × 640** and **411 × 891** (compact portrait), **640 × 360** and **915 × 412** (compact landscape),
  **700 × 1000** (medium) and **1280 × 800** (expanded), dark and light (`AdaptiveScreenshotTest`), into
  `app/build/screenshots/` (CI artifact `screenshots`). A selection is in the release notes.
- `FullscreenControlsTest` keeps the ≤ 22% rule; `PlayerLayoutTest` (modes and geometry), `PlayerChromeTest` (Back
  order), `AppDestinationTest`.
- Device tests on CI's emulator drive the new UI (tabs read "Viewers, 2", Add a link, Play), **Open with**
  (`OpenWithDeviceTest`: Android offers Kino for a video and a video link; a `file:` video sent to the running Kino plays
  alone at once) and **Make it a screen** (the screen starts with the file at its position, playing, with libmpv's load
  count unchanged).
- Screenshots of the new look: `app/build/screenshots/adaptive-*.png` (CI artifact `screenshots`), e.g.
  `adaptive-phone-lobby-dark`, `adaptive-phone-player-chat-dark`, `adaptive-phone-alone-dark`,
  `adaptive-landscape-player-dark`, `adaptive-landscape-audio-sheet-light`, `adaptive-expanded-player-dark`,
  `adaptive-expanded-lobby-dark`, `adaptive-phone-make-it-a-screen-dark`.

## 12. What was removed

`SoloScreen.kt` (the alone player is the screen's player now, with its sheets), the second fullscreen composition
(`FullscreenUi`), `PeoplePage`/`PageScaffold` full-screen dialogs (now `KinoSheet` pages), the lobby's three action
cards and the display headline (one Start card), and the
per-dialog row helpers that duplicated each other (`CheckRow`, `RadioRow`, `SwitchRow`, `Label`, `Rule` in four files).
