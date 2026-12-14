# Reference: identity, theatres, lobby and screen lifecycle

This page records, as implemented on 2026-12-03, how a viewer gets an identity and a name, how clients find theatres
and measure them, what the lobby shows on each client, how screens are created and joined (codes, invite links,
passwords), the web routes and the Windows command line, the screen settings and invite page, and how a session
ends or survives a network drop. It is written so an Android or Linux client can be built to behave the same way. The
wire format of the messages named here is in [[Reference-Protocol]]; clock sync and drift correction are in
[[Reference-Sync]]; roles and moderation in [[Reference-People-and-Roles]]; the player's own layout in
[[Reference-Player-Layout]]. The product spec is [[docs]]. Where the two clients differ, both are given. Sources are
cited as `repo/path:line`. The repos are `kino-enhanced-windows`, `kino-enhanced-web` and `kino` (the theatre in
`kino/theatre/src`, the directory site in `kino/directory`).

**Android layout (2026-12-14 redesign, 0.6.0).** [[Reference-Android-Design]] has the lobby's compact and two-pane layouts, the Create (and Make it a screen), Join, password, name and Invite sheets. The rules on this page are unchanged.

## Contents

1. [Device identity](#1-device-identity)
2. [Display name](#2-display-name)
3. [Theatre directory, probes and latency](#3-theatre-directory-probes-and-latency)
4. [Lobby: Windows layout](#4-lobby-windows-layout)
5. [Lobby: web layout](#5-lobby-web-layout)
6. [Lobby data rules (both clients)](#6-lobby-data-rules-both-clients)
7. [Creating a screen](#7-creating-a-screen)
8. [Screen codes and invite links](#8-screen-codes-and-invite-links)
9. [Joining](#9-joining)
10. [Web routes and storage keys](#10-web-routes-and-storage-keys)
11. [Windows command line, single instance and `kino://` links](#11-windows-command-line-single-instance-and-kino-links)
12. [In a screen: top bar, leave, lobby while in a screen](#12-in-a-screen-top-bar-leave-lobby-while-in-a-screen)
13. [Invite and screen settings](#13-invite-and-screen-settings)
14. [How a session ends](#14-how-a-session-ends)
15. [Network loss and automatic reconnect](#15-network-loss-and-automatic-reconnect)
16. [Screen lifecycle on the theatre](#16-screen-lifecycle-on-the-theatre)
17. [Update checks and the in-app updater](#17-update-checks-and-the-in-app-updater)
18. [Constants](#18-constants)
19. [Differences from the spec](#19-differences-from-the-spec)
20. [Known bugs and inconsistencies](#20-known-bugs-and-inconsistencies)

---

## 1. Device identity

There are no accounts. Each device (each profile) has one secret; everything a theatre knows about a viewer is derived
from it.

| Item | Rule | Source |
|---|---|---|
| Device secret | 32 random bytes from a CSPRNG, created on first use. Never sent. | `kino-enhanced-windows/src/Kino.Core/Identity/DeviceIdentity.cs:17`, `kino-enhanced-web/src/core/identity.ts:15` |
| Per-screen token | Lower-case hex of `HMAC-SHA256(key = secret, data = UTF-8(screenId))`, 64 characters. `screenId` comes from `/resolve` or `POST /screens`; it is never shown. | `DeviceIdentity.cs:38`, `identity.ts:31` |
| Sent where | In `hello.token` on every connect, and as `Authorization: Bearer <token>` for shared-subtitle HTTP calls. | `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:195`, `kino-enhanced-web/src/core/net.ts:165` |
| Theatre key | The theatre stores only `sha256Hex(token)` (hex of SHA-256 of the token string). The token must be 16–128 characters. | `kino/theatre/src/screen.ts:312`, `kino/theatre/src/protocol.ts:336` |
| Viewer id | First 12 hex characters of the theatre key. This is the id in `viewers`, `self`, chat `from`, etc. | `screen.ts:351` |
| Device kind | `hello.device` is one of `windows`, `linux`, `android`, `web`; anything else is rejected (`bad_request`, "unknown device"). | `protocol.ts:23-24`, `protocol.ts:331` |

What the same token gets back on reconnect (same key): roles, co-host rank, host ownership, mute, overrides, ban
status, and the right to skip the password (see [§9.5](#95-passwords-and-members)).

### Storage per platform

| Platform | Where the secret lives | Profile rule | Invalid or missing value |
|---|---|---|---|
| Windows | `<DataRoot>\<profile>\device.key`, 32 raw bytes. `DataRoot` is `%LOCALAPPDATA%\Kino`, or `Data\` next to `Kino.exe` when a file named `portable` sits next to the exe. | `--profile <name>`; default `default`. | A file whose length is not 32 is overwritten with a new secret. |
| Web | `localStorage["kino.device"]`, or `localStorage["kino.device.<profile>"]` for `?profile=<profile>`. 64 lower-case hex characters. | `?profile=<name>`; default `default`. | Anything not matching `^[0-9a-f]{64}$` is replaced. If storage is blocked, a new secret is made on every page load (the viewer is a new person each visit). |
| Android | The app's files folder: `device.key` for the default profile (where it was before profiles), `profiles/<name>/device.key` for another; 32 raw bytes; never backed up. | Chosen in the lobby (below) or at launch with the string extra `profile` (`adb shell am start -n me.sriharan.kino/.MainActivity --es profile 2`); default `default`. Kept until changed. | A file whose length is not 32 is overwritten with a new secret. |

Sources: `kino-enhanced-windows/src/Kino.Core/KinoPaths.cs:12-19`, `DeviceIdentity.cs:19-31`,
`kino-enhanced-web/src/core/identity.ts:16-21`, `kino-enhanced-web/src/core/net.ts:369-384`.

Losing the secret loses host ownership and private-screen membership. There is no export or import.

**Android profiles** (C-3.9, 2026-12-09; `core/.../identity/Profiles.kt`, `app/.../data/ProfileStore.kt`,
`KinoApplication.kt`, `MainActivity.kt` `switchProfile`, `ui/lobby/LobbyDialogs.kt` `ProfileDialog`). As on Windows,
a profile has its own secret **and** its own name, member list, chat mute/hide choices, picture/sound/subtitle settings
and resume positions; the update state (`skippedVersion`, `lastVersion`) and the cached theatre list are shared.

- **Names:** trimmed and lower-cased; 1–24 of `a-z`, `0-9`, `-`, `_`, starting with a letter or digit (they name
  files); `default` is the default profile. Anything else is refused (the launch extra is then ignored).
- **Stores:** the default profile keeps the stores Kino used before profiles (`device.key`, SharedPreferences `kino`,
  `kino_chat`, `kino_resume`), so updating makes no one a new viewer; another uses `profiles/<name>/device.key`,
  `kino.<name>`, `kino_chat.<name>` and `kino_resume.<name>`. Which one is in use, and the profiles made, are in
  SharedPreferences `kino_profiles` (`current`, `known`).
- **Choosing one:** the name dialog (the top bar's name button) shows `Profile` with the profile's name (`Default` for
  the default) and **Switch…**, which opens `Profiles`: `Each profile is a separate viewer on this phone, with its own
  name, screens and settings. Switching restarts Kino.`, a radio list (the default first, then the others in the order
  they were made; the one in use marked ` (in use)`), and a `New profile` field (placeholder `e.g. 2`, help `Letters,
  digits, - and _ (up to 24).`, red while the name isn't valid); `Cancel` · `Switch` (off for the profile in use or a
  bad name). Switch starts the activity again in a new task (`FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_CLEAR_TASK`), so
  the old screen controller and player are torn down; the lobby is the only place it is offered (playing alone, the
  file closes).
- **Shown:** another profile than the default is named in a chip after `Kino` in the lobby's top bar (accessible name
  `Profile <name>`) and in Android's recent apps as `Kino — <name>` (Windows' window title).
- **Limit:** Android runs one Kino at a time, so two profiles can't be in a screen together from one phone (Windows
  runs one window per profile, the web one tab per profile). A second viewer for testing needs a second device or
  emulator.

**Web, blocked storage:** when `localStorage` can't be written, the lobby shows this message at the top
(`kino-enhanced-web/src/ui/App.tsx:24-26`, `:57`):

> This browser is blocking storage for this site, so Kino can't remember you: you'll join as a new viewer each time, and your name and settings won't be kept. Allow site data for this site to fix it.

---

## 2. Display name

| Rule | Windows | Web | Theatre |
|---|---|---|---|
| Field | Lobby right column, `Your name` text box, placeholder `Shown to others in a screen`, max length 32 (`MainWindow.xaml:370`). | Header button `👤 <name>`, or `Set your name` when empty; opens the name dialog (`Lobby.tsx:114-116`). | – |
| First value | `--name` if given; else the saved name; else the Windows user name (`MainWindow.xaml.cs:62`, `LaunchOptions.cs:17`). | Saved name, else empty (`App.tsx:54`). | – |
| Cleaning | Trim; if longer than 32, cut to 32 and trim the end; empty becomes "no name" (`LocalPrefs.cs:24-29`). | Trim, then cut to 32 (`App.tsx:290-295`). Inner whitespace kept. | Strips control characters U+0000–U+001F and U+007F, collapses runs of whitespace to one space, trims; must then be 1–32 characters, else `bad_request` "name must be 1-32 characters". Raw input may be up to 128 characters (`protocol.ts:245-253`). |
| Empty name at join/create | Joins as `Viewer` (not saved) (`MainWindow.xaml.cs:151-155`). | The name dialog opens first; the join or create continues after Save (`App.tsx:118-130`). | Rejected. |
| Saved where | `prefs.json` in the profile folder, key `displayName` (`LocalPrefs.cs:21`, `:149`). Per profile. | `localStorage["kino.name"]` (`App.tsx:20`). **Not** per profile. | Stored per member per screen; updated on every `hello` and `name.set` (`screen.ts`). |
| Saved when | When the name box loses focus, and at every join or create. Not saved when `--name` was given (`MainWindow.xaml.cs:63`, `:158-163`). | When the name dialog's Save is pressed (in the lobby or in a screen). | – |
| When it applies | The name is read at join/create time. **In a screen (C-3.2, Windows 0.4.0):** on a theatre whose `welcome.features` lists `name.set` (`ScreenSession.Supports`), your own Viewers row has `Change name…` (a small link button, tooltip `Change your name`; `MainWindow.xaml:188`, `ViewerRow.RenameVisibility`). It opens the name form (below) in a windowed flyout (a dialog would sit under the video window). Save puts the name in the lobby's name box and saves it as above (not with `--name`), then sends `name.set` (`MainWindow.Viewers.cs:171-213`, `ScreenSession.SetNameAsync` `ScreenSession.cs:368-374`); later `hello`s (reconnects) carry it. Without `name.set` there is no button and a new name applies at the next join. | **In a screen (C-3.2, 2026-12-09):** on a theatre whose `welcome.features` lists `name.set`, your own row in the Viewers tab has `Change name…` (small ghost button, tooltip `Change your name`; `Viewers.tsx:194-198`). It opens the same name dialog. Save stores the name as usual and sends `name.set { name }` (`session.ts:595-601`); later `hello`s (reconnects) carry the new name. Without `name.set` the button isn't shown and a new name applies at the next join, as before. | `name.set` ([§2.1](#21-changing-the-name-in-a-screen-nameset)). |
| Uniqueness | None. | None. | None. Identity is the token, not the name. |

### 2.1 Changing the name in a screen (`name.set`)

Theatre rules (`kino/theatre/src/screen.ts:432-451`, validation `protocol.ts` `name.set`), from 2026-12-09, feature
`name.set` in `/info` and `welcome`:

- `name.set { name }` from anyone joined. `name` is cleaned exactly like `hello`'s name (control characters dropped,
  runs of whitespace collapsed, trimmed, 1–32 characters), else `bad_request` `name must be 1-32 characters`.
- An unchanged name (after cleaning) is ignored: nothing is sent, and it doesn't count.
- At most 5 changes per viewer per 60 s (`NAME_RATE`, `ratelimit.ts:33`); more get `rate_limited` `slow down a
  little`.
- On a change: the viewer's name and their member record are updated; everyone gets `viewers`; if they are a co-host,
  everyone gets `cohosts`; if the screen is waiting for them (`hold`), `hold` is sent with the new name; the lobby's
  host name is refreshed.
- Chat gets the system message `<old name> is now called <new name>` (`disclose.ts:44-46`), except for chat-muted
  viewers (so a name can't carry text into a chat they may not use).
- Kept as they were: past chat messages (`name` is the name at the time), shared subtitles' `fromName`, a ready
  check's `by`, reactions already shown.

**Android (0.4.1):** on a theatre whose `welcome.features` lists `name.set` (`ScreenSession.supports`,
`ScreenUiState.canRename`), your own row in the Viewers tab has `Change name…` (a text button, long-press tooltip
`Change your name`; `ui/screen/PeopleUi.kt` `RenameButton`). It opens the lobby's name dialog (`Your name`,
`Shown to others in the screen. Up to 32 characters.`, `Save` / `Cancel`; `ui/lobby/LobbyDialogs.kt` `NameDialog`).
Save cleans the name as the theatre does (`ScreenSession.cleanName`: control characters dropped, runs of white space
including JavaScript's Unicode spaces made one space, trimmed, cut to 32 without splitting a surrogate pair, trimmed
again), saves it as this profile's name (`LocalPrefs.displayName`, which cleans the same way; the lobby reads it again
when it is shown) and sends `name.set` (`ScreenController.rename`, `ScreenSession.setName`; an unchanged name isn't
sent). Later `hello`s (reconnects) carry it. `rate_limited` shows as the notice `Slow down a little.`
(`core/.../ErrorText.kt`, as Windows). Without `name.set` there is no button and a new name applies at the next join.

**Windows (0.4.0):** done as above. The name sent is cleaned as the theatre does (`ScreenSession.CleanName`,
`ScreenSession.cs:355-362`: control characters dropped, runs of whitespace to one space, trimmed, cut to 32), and an
unchanged name isn't sent. `rate_limited` shows as the toast `Slow down a little.` (`ErrorText.Describe`, see
[[Reference-Chat-and-Notices]] §13.3). The form: title `Your name`, text `Shown to others in the screen. Up to 32
characters.`, a box (placeholder `Name`, max 32, filled with the current name and selected), `Cancel` and `Save` (Save
disabled while the trimmed text is empty); Enter saves. Live test `A_new_name_reaches_everyone_and_survives_a_reconnect`.

**Web name dialog** (`App.tsx:414-438`): title `Your name`; text `Shown to others in the screen. Up to 32 characters.`;
one input, placeholder `Name`, max length 32; buttons `Cancel` and `Save`. Save is disabled while the trimmed value is
empty. Enter submits. Escape or a click on the backdrop cancels (`common.tsx:9-25`).

---

## 3. Theatre directory, probes and latency

### 3.1 Where the list comes from

The list is `https://kino.sriharan.me/servers.json`; when that can't be reached, both clients try the same file at
its old address, `https://kino-directory.srie.workers.dev/servers.json` (the same Worker, kept for apps released
before 2026-12-07), then their cached copy, then the built-in list. It is served as static assets with
`Access-Control-Allow-Origin: *` and `Cache-Control: public, max-age=300` (`kino/directory/public/_headers`). Format:

```json
{ "version": 1, "theatres": [ { "id": "aurora", "name": "Aurora", "url": "https://kino-aurora.srie.workers.dev" } ] }
```

Load order, both clients (`kino-enhanced-windows/src/Kino.Core/Net/TheatreDirectory.cs:36-61`,
`kino-enhanced-web/src/core/net.ts:62-79`):

1. Override: Windows `--theatre <url>` (only that theatre, id `custom`, name = the URL's host:port, source `override`);
   web `?theatre=<url>` (only that theatre, id `local`, name `Local`, source reported as `live`). The web override is
   ignored unless the URL passes the URL rule below. Windows `--directory <url>` replaces the directory URL instead.
2. Live fetch. Windows uses an `HttpClient` with a 10 s timeout; web aborts after 4 s. On success the raw text is
   cached: Windows `<DataRoot>\servers.json` (shared by all profiles; written to `.tmp` then moved), web
   `localStorage["kino.servers"]`.
3. Cached copy, if it parses.
4. Bundled list: `aurora` / `Aurora` / `https://kino-aurora.srie.workers.dev` and `nova` / `Nova` /
   `https://kino-nova.sri-me.workers.dev` (`TheatreDirectory.cs:28-32`, `net.ts:23-26`).

Parsing rules (same on both): `version` must be exactly `1`; `theatres` must be an array; an entry needs non-empty
`id`, non-empty `name`, and a `url` that is `https:`, or `http:` to loopback (Windows `Uri.IsLoopback`; web hosts
`localhost`, `127.0.0.1`, `[::1]`); later duplicates of an `id` are dropped; a file with no valid entry counts as
unusable. Windows shows the source as the theatre picker's tooltip: `Theatre list: live|cached|bundled|override`
(`MainWindow.Lobby.cs:99`). The web does not show it.

User-added theatres (spec §4.5) are not implemented.

### 3.2 `GET /info` and the probe

`/info` returns `{ id, name, protocol, minProtocol, status, time, deployedAt, features }`. `status` is `ok`,
`degraded` or `quota_exhausted` (since 2026-12-09, C-1.4; `kino/theatre/src/health.ts`). `/info` never calls a Durable
Object, so it reports what that Worker instance saw of its own Durable Object calls: `quota_exhausted` for 5 minutes
after one failed on a free-plan limit (or a full database), `degraded` after 3 failures within a minute, both only
while no call has succeeded since; `degraded` also while the operator drains the theatre (Worker secret
`THEATRE_STATUS`, `kino/theatre/RUNBOOK.md`). Requests that fail on a free-plan limit get `503 quota_exhausted`.
Clients need no change: they already treat anything but `ok` as unusable for creating screens.

A probe sends **two** `/info` requests in a row: the first warms up DNS, TLS and the connection; only the second is
timed, and its round trip is the theatre's ping (`kino-enhanced-windows/src/Kino.Core/Net/TheatreNetwork.cs:42-63`,
`kino-enhanced-web/src/core/net.ts:238-253`). Each probe is limited to 3 s (Windows: one 3 s budget for both requests;
web: 3 s per request). All theatres are probed in parallel. A failure becomes the text `timed out` (timeout or abort)
or the exception message.

**Usable** means: the probe answered, `status == "ok"`, `minProtocol <= 1` and `protocol >= 1`
(`TheatreNetwork.cs:10`, `net.ts:203-211`).

Why-not texts:

| Case | Windows text (`TheatreProbe.Problem`, `TheatreNetwork.cs:11-24`, Windows 0.4.0) | Web text (`probeProblem`) |
|---|---|---|
| No answer | `unavailable (<failure>)`, or `unavailable` | `unavailable (<failure>)`, or `unavailable` |
| `minProtocol` above the client's | `needs a newer version of Kino (check for updates)` (C-4.3) | `needs a newer version of Kino (reload the page)` |
| `protocol` below the client's | `out of date (runs an older protocol)` | `out of date (runs an older protocol)` |
| `status` not `ok` | `unavailable (<status>)` | `unavailable (<status>)` |

Windows shows the text after the theatre's name in Create's theatre list (`<name> · <text>`, greyed out, tooltip
`<name> can't be used right now: <text>.`; `MainWindow.Lobby.cs:145-166`), in the error if a picked theatre went bad
(`<name> can't be used right now: <text>.`, `:182`), and on the lobby strip's badge (below). Before 0.4.0 Windows showed
only `unavailable` (with `ok` as the tooltip for a protocol mismatch).

**Lobby strip (C-4.4).** One badge per theatre. Windows (0.4.0, `LobbyView.Statuses`, `LobbyView.cs:39-55`;
`MainWindow.Lobby.cs:219-247`): the problem from the theatre's last probe, else `unavailable (<failure>)` when its
`/lobby` request failed; such a badge is at 50% opacity and reads `<name> · <problem>`, tooltip `<name> can't be used
right now: <problem>.`; a healthy one reads `<name> · <ping> ms`. The strip is redrawn after every probe round
(`MainWindow.Lobby.cs:115-136`). Web: the probe's `probeProblem`, else `unavailable (<lobby failure>)` (`Lobby.tsx:276-290`).

**Fastest** = the usable probe with the lowest timed RTT; none if no probe is usable (`TheatreNetwork.cs:91-92`,
`net.ts:255-257`).

### 3.3 Cadence

| Event | Windows | Web |
|---|---|---|
| App start / lobby first shown | Probe all once the list loads (`MainWindow.Lobby.cs:108-109`). | Probe all and fetch all lobbies every time the lobby mounts (also after leaving a screen) (`Lobby.tsx:56-62`). |
| Lobby shown again | Probe, then lobby, each time the lobby page opens (it wasn't shown before; C-4.10, Windows 0.4.0, `MainWindow.Lobby.cs:48`, `:71`). Showing it while it is already shown (an error message) doesn't probe again. | As above (mount). |
| Auto-refresh | Every 15 s while the lobby page is shown: lobby only, no probe (`MainWindow.Lobby.cs:18`, `:62-76`). Runs even when the window is minimised. | Every 15 s while `document.visibilityState === "visible"`: lobby only (`LOBBY_REFRESH_MS`, `kino-enhanced-web/src/core/lobbyRefresh.ts`). |
| Manual refresh | `Refresh` button: probe, then lobby. The button is disabled while a refresh runs; overlapping refreshes are skipped (`MainWindow.Lobby.cs:181-201`). | `↻` button (`Refresh`): probe and lobby in parallel. Since 2026-12-09 (C-4.10) the button is disabled while either runs, and a refresh asked for while the same request runs is skipped (`LobbyRefresher.refresh`, `core/lobbyRefresh.ts`). |
| Before creating | If the last probe is older than 60 s, probe again first (`MainWindow.Lobby.cs:17`, `:167`). | Since 2026-12-09 (C-4.10): if the last probe is older than 60 s (`PROBE_MAX_AGE_MS`), probe again when the Create dialog opens, and again on **Create** (the button reads `Checking theatres…` meanwhile); then create on the picked theatre, or the fastest usable one, from those probes. If the picked one went bad meanwhile nothing is created and its row in the list says why (`LobbyRefresher.fresh`, `Lobby.tsx` `CreateDialog`). Unit tests: `test/probe.test.ts` (parallel probes, the timed second request, per-theatre timeouts, the fastest; the cadence with fake timers). |

Which ping is shown per theatre: Windows uses the latest probe RTT of a usable theatre; for an unusable or unprobed one,
the duration of that theatre's last `/lobby` request (`LobbyView.cs:42-43`, `MainWindow.Lobby.cs:121-125`). Web uses
any probe that produced an RTT (including unusable ones), else the `/lobby` request time (`Lobby.tsx:64`,
`net.ts:323`).

### 3.4 Latency bands

| Band | Windows (top bar dot, `MainWindow.Chrome.cs:132-141`) | Web (`latencyBand`, `kino-enhanced-web/src/core/rbac.ts:99-102`) |
|---|---|---|
| Good (green) | RTT ≤ 100 ms, colour `#6CCB5F` | RTT < 100 ms, tooltip `Good connection` |
| Fair (yellow) | ≤ 250 ms, `#FCE100` | ≤ 250 ms, `Fair connection` |
| Poor (red) | > 250 ms, `#FF99A4` | > 250 ms, `Slow connection` |
| Unknown | grey dot, text `– ms` | text `–` |

These bands apply to the in-screen RTT from clock sync. The lobby shows theatre pings as plain numbers without colour
(web adds a green/red dot for usable/unusable, see [§5](#5-lobby-web-layout)).

---

## 4. Lobby: Windows layout

The lobby is a full page that covers the stage (the native video window is hidden while it shows). It is shown at
start unless the command line asked for a file, `--create`, `--join` or an invite (`MainWindow.xaml.cs:107-108`), and
it can be opened while in a screen ([§12](#12-in-a-screen-top-bar-leave-lobby-while-in-a-screen)). Opening it leaves
fullscreen. Source: `kino-enhanced-windows/src/Kino.App/MainWindow.xaml:284-413`.

Two columns: left (fills), right (320 px, scrolls).

**Left column, top to bottom**

1. Filter row:
   - `Search screens` text box (tooltip `Search by screen name, host name or exact code`);
   - visibility box: `All screens` / `Public` / `Private`;
   - theatre box: `All theatres`, then each theatre's directory name in list order;
   - sort box: `Most viewers` / `Lowest ping` / `Name`;
   - `Refresh` button.
2. Theatre strip: one badge per theatre in list order: `<Name> · <n> ms`, or `<Name> · unavailable` (half opacity,
   tooltip = the failure), or just `<Name>` when no time is known. It reflects `/lobby` results: a theatre whose
   `/lobby` succeeded is never shown as unavailable here, even if its probe was incompatible.
3. Status line. Before the first result: `Loading theatres…`. Then (`MainWindow.Lobby.cs:239-242`):
   - none open: `No open screens right now. Create one, or join with a code · updated HH:mm:ss`
   - filters hide all: `No screens match · <total> open · updated HH:mm:ss`
   - otherwise: `<shown> of <total> screens · updated HH:mm:ss`
4. Screen list. Each row, left to right (`MainWindow.xaml:334-355`, `LobbyRow.cs`):
   - lock icon (private only), 20 px column;
   - name (semibold), and under it `Host <host> · code <CODE>`, with ` · full` appended when full (`Host … · ` is left
     out when there is no host present);
   - theatre badge;
   - `<viewers>/<max>`, right aligned;
   - ping `<n> ms` or `–`, right aligned, smaller.

   Full rows are at half opacity but still clickable.

   **Windows 0.6.1** (owner request 2026-12-13; `LobbyRow`, `MainWindow.Lobby.cs` `OnLobbyJoinClick`): a row is **not a
   click target** any more (`IsItemClickEnabled=False`); each row ends with its own **Join** button (accent, at least 104
   wide; accessible name `Join <name>`). A full screen's button reads `Full` and is disabled. On a click the button shows a
   small `ProgressRing` (16 DIP) and `Joining…` and is disabled, and every other row's Join waits (disabled) until it ends
   (also while the code form or Create is joining). A failure is said in red **under that row** (`“<name>” is full.`, `“<name>”
   has closed.`, or the join's error text, [§9.6](#96-join-error-texts)) and the button is back; the state survives the
   lobby's 15-s refresh (kept by the row's `theatre|code`), and a successful join clears every row's error. A private screen
   still asks for its password in the Join card ([§9.2](#92-private-screens-the-password-prompt)).

**Right column, top to bottom**

1. Update bar (closed unless an update was found, [§17](#17-update-checks-and-the-in-app-updater)).
2. `Your name` box ([§2](#2-display-name)).
3. `Join a screen` heading; a hidden line for the private-screen prompt; a code box (placeholder
   `Screen code or invite link, e.g. 7K3QXM`, max 300 characters); a hidden `Password` box; `Join` (accent) and a
   hidden `Cancel`; the join message (red, wraps, hidden until set).
4. `Create a screen` heading and form ([§7.1](#71-windows-create-form)); the create message (red).
5. Version line, small and faint: `Kino <version>` or `Kino <version> · <newer> available`.

The page's button in the top bar reads `Lobby` on the video page and `Back to video` on any other page
(`MainWindow.Lobby.cs:59`).

---

## 5. Lobby: web layout

The web lobby is the whole page when not in a screen and not watching alone; it is not reachable while in a screen.
While a file or link plays alone, the player's **Lobby** button shows the lobby again (the file stays open, paused) and
the lobby's **Back to video** returns to it ([[Reference-Playlist-and-Media#15-playing-alone-outside-a-screen]]).
Source: `kino-enhanced-web/src/ui/Lobby.tsx:103-322`.

Material 3 Expressive with the original Kino's brand (redesigned 2026-12-04; `kino/design/`). The page is full width
with a faint wash of the brand colours (`primary-container` and `secondary-container`) behind its top; the content
keeps to 1040 px (`.lobby`, `styles.css`). Top to bottom:

1. **Top app bar** (64 high): the logo (`/favicon.svg`, the original's cookie mark, 40 px, corner 12) and the wordmark
   `Kino` (Title Large emphasized); a spacer; the **name chip** (person icon and the name, or `Set your name`; tooltip
   `Change your name`); the **theme button** (icon `themeAuto`, `lightMode` or `darkMode`; title
   `Theme: <Follow the system | Light | Dark>. Click to change.`, aria-label `Theme: …`). The theme cycles
   Follow the system → Light → Dark, is stored as `localStorage["kino.theme"]` (`light` or `dark`; absent = system)
   and is applied before the first paint as `data-theme` on `<html>` (`ui/theme.ts`, `main.tsx`). Dark is the
   default when the system doesn't say.
2. **Headline:** `Watch together, in sync.` (Display Small emphasized, in `primary`; no gradient) and
   `Everyone plays their own copy; Kino keeps you in step. Nothing is uploaded.` (Body Large).
3. **Message card** (only when there is a message): `tertiary-container`, corner 16, an info icon, the text, a
   spacer, and `Dismiss`. Join errors, end-of-session reasons and the blocked-storage text appear here.
4. **Two action cards** side by side (one column under 600 px), `surface-container`, corner 28, padding 24:
   - **Start a screen** (Title Large), `Pick a name; invite people with a code or a link.`, and **Create a screen**
     (56 high, `primary` with `on-primary` text, `add` icon; disabled until the theatre list is loaded).
   - **Join one**, `Type the 6-letter code, or paste an invite link.`, a form: the code field (filled text field,
     56 high, monospace, upper case, 0.14 em letter spacing, placeholder `CODE or link`, max 300 characters,
     accessible name `Screen code or invite link`) and **Join** (filled `primary`, 56 high; disabled until the
     list is loaded and the field is non-blank). Enter submits.
5. **Watch-alone row** (`.alone-line`, `surface-container-low`, corner 16, padding 12 16; a tertiary `movie` icon
   first) (`Lobby.tsx`):
   - nothing open alone: `Watch alone:` (muted) **Open a file** (outlined small button, `file` icon) `·` **Play a
     link** (outlined small button, `link` icon) `(or drop a file here)` (muted). **Open a file** is a single-file
     picker with the same `accept` list as a screen's **Open files…** (`SoloView.tsx`). **Play a link** opens the
     dialog `Play a link`: help `A direct link to a video or audio file (MP4, WebM…). It plays only here, streamed
     from the source.`, input (placeholder `https://…`, accessible name `Link`), **Cancel** and **Play** (primary;
     enabled only for a full `http`/`https` link, `soloLink`, `core/solo.ts`). A YouTube link or id shows, in the
     error colour, `YouTube videos play only in a screen. Create one; it can be just you.` and **Play** stays
     disabled. Enter plays.
   - something open alone: `Playing alone:` (muted), the title in bold (at most 40 characters wide, ellipsis, tooltip
     the full title), `·` **Back to video** (tonal small) `·` **Close** (text small), and for a file `A screen you
     create now starts with it.` (muted). **Close** stops it and empties the player.
   - **Android** (2026-12-08, `ui/lobby/AloneUi.kt`): the same row under **Join one**, texts and rules (no drop; the
     buttons wrap). See [[Reference-Playlist-and-Media#153-android]].
6. **Screens** heading (Title Large emphasized) with a refresh icon button (title and name `Refresh`) at the right.
7. **Filter row:** an M3 search bar (56 high, full rounding, `surface-container-high`, a search icon; placeholder
   `Search screens, hosts or codes`), then three filter-chip selects (32 high, corner 8, outlined): `All screens` /
   `Public` / `Private` (name `Which screens`), `All theatres` plus each theatre (name `Theatre`), `Most viewers`
   / `Lowest ping` / `Name` (name `Sort by`).
8. **Theatre chips:** per theatre in list order, a chip (32 high, corner 8, `surface-container-low`) with a dot and
   the name, then ` · <problem>` or ` · <n> ms`. The dot is green (`success`) when known and usable, red
   (`error`) when known and not, `outline` before any result. The problem is the probe's `probeProblem` text, else
   `unavailable (<lobby failure>)`. Tooltip: the problem.
9. **Screen list.** States, in a `surface-container-low` box with corner 28:
   - before the first lobby fetch returns: `Looking for screens…`;
   - nothing to show and any filter set: `No screens match.`;
   - nothing to show, no filter: `No public screens right now. Create one!`.

   Each row is a button (`surface-container`, corner 16, padding 16 20; on hover `surface-container-high` and corner
   28, an Expressive shape change): first line a tertiary `lock` icon (private only, tooltip `Private screen`) and
   the name (Title Medium); second line `Hosted by <host> · ` (when a host is present), the theatre name, and
   ` · <n> ms` (when known); a third line, only when the listing has `nowPlaying` (C-4.8, 2026-12-09),
   `Now playing: <title>` (Body Medium in `primary`, one line with an ellipsis, tooltip the title; `.now-playing`,
   `Lobby.tsx:321-325`); on the right a pill (`secondary-container`, a viewers icon) with `<viewers>/<max>`, or
   `Full`. Full rows are disabled (60% opacity). Codes are not shown in rows.
10. **Footer:** `Kino syncs playback only; video never leaves your device. Prefer an app?` then links
    `Get Kino for Windows or Android` (to `https://kino.sriharan.me/download`, which opens on this device's platform),
    `Source`, and an `About`
    button (the About dialog, [§17](#17-update-checks-and-the-in-app-updater)).

**Dropping files on the lobby** (`Lobby.tsx:67-90`): the whole window takes a drag that carries files; while it is
over the page a full-page overlay (`.overlay.drop.page-drop`: fixed, z-index 40, dashed accent border) says
`Drop to watch alone`. On drop, folders give their top-level media files; the first video or audio file in natural
order plays alone (`soloPick`, `core/solo.ts:50-56`), with a subtitle file named after it, if one was dropped with it,
offered as `Next to the video`. No video or audio file: the message card says `Those aren't video or audio files.`
Before this, a file dropped on the lobby was opened by the browser itself.

While a join or create runs, a modal card shows `Looking for <CODE>…`, `Joining <screen name>…` or
`Creating your screen…` (`App.tsx:170`, `:199`, `:232`, `:380-386`).

---

## 6. Lobby data rules (both clients)

**Source:** `GET /lobby` on every theatre in parallel, 3 s timeout each. A failed theatre contributes no rows and
shows as unavailable in the strip; it never blocks the others (`TheatreNetwork.cs:70-88`, `net.ts:259-271`).

**What a theatre lists** (`kino/theatre/src/lobby.ts:104-110`, `index.ts:42-48`): every screen except private screens
with "hide from lobby" set, at most 200, ordered by viewers then most recently updated. Each entry is
`{ code, name, visibility, viewers, maxViewers, host, nowPlaying }`. `viewers` counts connected sockets only (viewers in their
reconnect grace are not counted). `host` is the name of the host if connected, else of the acting host, else `null`
(`screen.ts`, `updateLobby`).

**Now playing (C-4.8, 2026-12-09, feature `lobby.nowPlaying`):** `nowPlaying` is the current item's name when the
screen's `showNowPlaying` setting is on **and** the screen is public; otherwise `null` (`disclose.ts:39-41`). The
setting is off by default; `screen.settings` holders change it ([§13.4](#134-theatre-rules-for-settings-and-codes)).
A private screen never shows it: the screen sends `null`, and `/lobby` blanks it again for any private row
(`index.ts:48`). The listing is updated when the current item changes (while the setting is on), when the setting
changes, and when visibility changes. Older theatres leave the field out; treat absent as `null`.

**Android (0.4.1):** `LobbyScreen.nowPlaying` (absent or `null` on older theatres). A row with a non-empty one shows a
third line `Now playing: <title>` in `primary`, Body Medium, one line cut with an ellipsis; TalkBack reads the whole
title (`ui/lobby/LobbyScreen.kt` `ScreenRow`, `LobbyEntry.nowPlaying`), and the search matches it
(`core/.../lobby/LobbyView.kt`).

**Windows (0.4.0):** `LobbyScreen.NowPlaying` (absent or `null` on older theatres); a row with a non-empty one shows a
third line `Now playing: <title>` in the accent text colour, one line cut with an ellipsis, the whole title as its
tooltip (`LobbyRow.NowPlaying`, `MainWindow.xaml` lobby template), and the search matches it (`LobbyView.cs:68`).

**Merge:** rows from available theatres only; key `<theatreId>/<code>`; ping per [§3.3](#33-cadence).

**Filter** (`LobbyView.cs:45-54`, `net.ts:331-343`): visibility (all/public/private), theatre, and search. Search is
trimmed, case-insensitive, and matches if the name contains it, or the host name contains it, or `nowPlaying` contains
it (web `net.ts:345` since 2026-12-09, Windows 0.4.0), or the code equals it exactly.

**Sort:**

| Sort | Primary key |
|---|---|
| `Most viewers` (default) | Not-full before full, then viewers descending |
| `Lowest ping` | Ping ascending; unknown last |
| `Name` | Name, case-insensitive |

Ties: name (case-insensitive), then key (ordinal), so the order is stable between refreshes.

**Full** means `viewers >= maxViewers` as listed.

**Clicking a row** (Windows 0.6.1: its Join button, above; errors go under the row instead of the join message)

| Step | Windows (`MainWindow.Lobby.cs:245-273`) | Web (`Lobby.tsx:92-101`) |
|---|---|---|
| It is the screen you are in | Back to the video page. | (Not possible: no lobby in a screen.) |
| Full | Join message `“<name>” is full.` | Row is disabled. |
| Resolve the code on that theatre | Puts the code in the code box first. Error: friendly text ([§9.6](#96-join-error-texts)). | Error (offline, the theatre down): the code goes through the code box's path, which tries every theatre and says what went wrong ([§9.1](#91-from-the-code-box); `Lobby.tsx:97-100`). |
| Not found | `“<name>” has closed.` and a lobby refresh. | Silent lobby refresh. |
| Found | Join ([§9](#9-joining)). | Join ([§9](#9-joining)). |

---

## 7. Creating a screen

### 7.1 Windows create form

Right column of the lobby (`MainWindow.xaml:386-409`, `MainWindow.Lobby.cs:402-448`), top to bottom:

1. `Screen name` text box, placeholder `Movie night`, max 64.
2. `Theatre` combo box. Before the list loads: placeholder `Loading theatres…`, disabled. Items:
   - item 0: `Fastest theatre` before any probe, then `Fastest (<name>)`;
   - then one per theatre in list order: `<name> · <rtt> ms`, or `<name> · unavailable` (disabled; tooltip = the
     failure, the status, or `It didn't answer.`), or just `<name>` before probes.

   `<name>` is the name the theatre's `/info` gave, else the directory name. If the picked item becomes unavailable,
   the selection falls back to item 0.
3. One row: `Visibility` toggle (`Public` off / `Private` on) and `Max viewers` number box (110 px wide; default 10;
   2–25; step 1; compact spin buttons).
4. Password box, placeholder `Password (required)`; shown only when Private.
5. Check box `Hide from lobby (join by code only)`; shown only when Private.
6. `Create screen` (accent). Windows 0.6.1: while the screen is created and joined it shows a small ring and `Creating…`
   and is disabled (so are the Join buttons), then reads as before.
7. Create message (red).

`Create screen` is enabled when: the name trimmed is non-empty, and (Public, or the password is non-empty), and the
last probe did not find every theatre unusable. When the last probe found none usable, the create message reads
`No theatre is available right now; try again in a moment.`; it goes away when a later probe finds one.

On Create: max viewers is rounded and clamped to 2–25 (empty → 10). The request is
`{ name: trimmed, visibility, password?, hidden?, maxViewers }`: password and hidden only for private. The password is
sent as typed; the theatre trims it ([§7.3](#73-theatre-rules-for-post-screens)). Theatre choice: the picked theatre, or Fastest; re-probed first if the last probe is older
than 60 s. Errors: `The theatre list is still loading.`, `<Name> is unavailable right now (<reason>).`,
`No theatre is reachable right now.`, or a friendly error ([§9.6](#96-join-error-texts)). After success the password
box is cleared (the name stays) and the video page shows. Any current screen is left before creating
(`MainWindow.Lobby.cs:430-445`, `:452-478`).

Since **0.7.1** the card starts with the last screen created on this device and profile: its name, visibility and max
viewers (`LocalPrefs.LastScreenName`, `LastScreenPrivate`, `LastMaxViewers`, saved after each create, the name cleaned
as the theatre keeps it; never the password, which is asked again). Creating a screen here while something plays alone
hands it over to the new screen (see 7.1a).

### 7.1a Windows: Make it a screen dialog (0.7.1)

`MainWindow.MakeScreen.cs`, the dialog `CreateBody` (`MainWindow.xaml`), docs §13.9, C-13.24. While something plays
alone, the top bar's **Make it a screen** opens a dialog over the playing video (the dialogs' scrim and card, 480 wide,
title `Make it a screen`; Esc, the close button or **Cancel** close it). Top to bottom:

1. A line: `A new screen starts with {name}, where it is now, and it keeps playing. Invite people with a code or a link.`
   (for a YouTube link that couldn't play alone: `A new screen starts with {title}. Invite people with a code or a link;
   it can be just you.`).
2. `Screen name` (placeholder `Movie night`, max 64): the home card's text if any, else the remembered name.
3. `Theatre`: the same list as the home card's picker (item 0 `Fastest (<name>)`, unavailable ones greyed out with the
   reason), set to item 0, the fastest usable theatre; the theatres are pinged again when the last ping is older than 60 s.
4. `Visibility` (Public / Private) and `Max viewers` (2–25), from the home card; `Password (required)` and
   `Hide from the lobby (join by code only)` when private.
5. The message line (red), then **Create screen** (accent, enabled under the home card's rules) and **Cancel**.

On **Create screen** the home card takes the same name, visibility and size, the button shows a ring and `Creating…`,
and the screen is created as in 7.1 on the picked theatre, then what plays is handed over without reloading
([[Reference-Playlist-and-Media#151-windows]], "Make it a screen"). Success closes the dialog. A create error (no
theatre, a refusal) shows in the dialog; a hand-over that fails leaves the new screen again and keeps it playing alone,
with `It still plays alone: the screen couldn't start with it ({reason}).` (as a sticky notice once the dialog has
closed).


### 7.2 Web create dialog

`Lobby.tsx:324-426`. Title `Create a screen`. Fields, top to bottom:

1. `Name`: input, placeholder `Movie night`, max 64.
2. Check box `Private (needs a password)`.
3. When private: `Password` (password input, max 128), and check box
   `Hide from the lobby (join by code or link only)`.
4. `Max viewers`: number input, min 2, max 25, default 10. Each keystroke is clamped to 2–25, and a non-number becomes
   2.
5. `Theatre` select:
   - first option `Automatic` followed by ` (<name>, <n> ms)` for the fastest usable theatre, or
     ` (checking theatres…)` while probes are missing, or nothing once all probes failed;
   - then one option per theatre: `<name>` plus ` (<problem>)` (disabled) or ` (<n> ms)`.
6. When every theatre was probed and none is usable: `No theatre is available right now; try again in a moment.`
   (red).
7. Buttons `Cancel` and `Create`.

`Create` is enabled when: the name trimmed is non-empty, and (public or the password is non-empty), and not "every
theatre probed and none usable", and the chosen theatre (if any) has no problem, and, with `Automatic`, a usable theatre
is known or every probe has returned. While `Automatic` waits for the probes the button is disabled and reads
`Checking theatres…` instead of `Create` (`Lobby.tsx:341-347`, `:419-421`). Theatre used: the chosen one, else the
fastest (`Lobby.tsx:355`). The dialog closes at once; the
create then runs behind the `Creating your screen…` card. Errors go to the lobby message card.

### 7.3 Theatre rules for `POST /screens`

`kino/theatre/src/index.ts:96-149`.

| Rule | Value / text |
|---|---|
| Rate limit | 30 creations per 10 minutes per client address per theatre (salted hash of the address). Over it: 429 `rate_limited` `too many screens created from here recently; try again in a few minutes`. |
| Name | Cleaned like a display name, 1–64 characters (`bad_request` `name must be 1-64 characters`). |
| Visibility | `"private"`, otherwise `"public"`. |
| Hidden | Kept only for private screens and only when `hidden === true`. |
| Password | Private only, required; trimmed, then 1–128 characters (as join and settings trim it; `index.ts:114-118`): else 400 `bad_request` `private screens need a password (1-128 characters)`. Public screens ignore any password. Stored as `pbkdf2$100000$<salt hex>$<hash hex>` (PBKDF2-SHA256, 16-byte salt) (`crypto.ts:36-42`). |
| Max viewers | An integer is clamped to 2–25; anything else becomes 10. |
| Code | 6 characters from `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, up to 8 tries for a free one; else 503 `could not allocate a screen code`. |
| Response | 201 `{ theatre, code, screenId, claim }`. `claim` is a one-time 64-hex owner claim. |
| Creator | Connects with `hello.claim = claim`; the first hello with the right claim becomes the owner (host). |
| Never joined | A created screen nobody joins closes after 5 min (it starts "empty"). |

Initial screen state: `showDevices` on, `autoAdvance` on, buffering policy `keep`, default roles
(`screen.ts:148-189`).

---

## 8. Screen codes and invite links

### 8.1 Codes

- Alphabet: Crockford base32 without `I L O U`: `0123456789ABCDEFGHJKMNPQRSTVWXYZ`. Length 6. Unique per theatre
  (not across theatres). Valid pattern: `^[0-9A-HJKMNP-TV-Z]{6}$`.
- Normalisation, clients (`kino-enhanced-windows/src/Kino.Core/InviteLink.cs:31-33`,
  `kino-enhanced-web/src/core/media.ts:126`): drop whitespace and `-`; upper case; `I`→`1`, `L`→`1`, `O`→`0`.
- Normalisation, theatre (`kino/theatre/src/crypto.ts:28-34`): upper case; drop every character that isn't `0-9A-Z`;
  `I`/`L`→`1`; `O`→`0`. Applied to `/resolve/<code>`, `/screens/<code>/ws` and `/screens/<code>/subs`.
- Typed-code validation: the web rejects a normalised code that doesn't match the pattern with
  `Screen codes are 6 letters and digits.` (`App.tsx:194-198`). Windows does not validate; it resolves whatever is
  left (and reports `No screen with code <X>.`).

### 8.2 Link formats

| Form | Example | Parsed by |
|---|---|---|
| App link | `kino://join/aurora/7K3QXM` | Windows, web |
| Invite page | `https://kino.sriharan.me/join#aurora/7K3QXM` (also `/join/#…`, and any host, so old `kino-directory.srie.workers.dev/join` links still work) | Windows, web |
| Web app | `https://app.kino.sriharan.me/#aurora/7K3QXM` (any `https://<host>/#…`) | Windows, web |
| Short | `aurora/7K3QXM` | Windows, web |
| Fragment only | `#aurora/7K3QXM`, `#/aurora/7K3QXM`; also `https://<host>/#/aurora/7K3QXM` | Web only |

Parser (`InviteLink.cs:35-36`, `media.ts:129-137`): after trimming, the whole text must match
`^(?:kino://join/|https://[^/#?\s]+/(?:join/?)?#|)(?<theatre>[a-zA-Z][a-zA-Z0-9-]{1,30})/(?<code>[0-9A-Za-z]{6})/?$`
(the web adds `#\/?` alternatives). The theatre id is lower-cased; the code is normalised and must then be valid, else
the text is not a link. Links built by the clients are always the invite-page form:
`https://kino.sriharan.me/join#<theatreId>/<CODE>` (`InviteLink.cs:12-15`, `media.ts:118`, `:140`).

### 8.3 The `/join` invite page

`kino/directory/public/join.html`. It reads only the fragment (which never reaches a server).

- Fragment must match `^#([a-z][a-z0-9-]{1,30})\/([0-9A-Za-z]{6})\/?$` (lower-case theatre id only). The code is
  upper-cased, `I`/`L`→`1`, `O`→`0`, and must then be valid.
- Valid: heading `You're invited to a Kino screen`; the code in large monospace; `on theatre <Theatre>` (id with its
  first letter upper-cased); button `Open in the Kino app` (`kino://join/<id>/<CODE>`); button
  `Watch in your browser` (`https://app.kino.sriharan.me/#<id>/<CODE>`); text `No app? Watch in your browser, or
  download Kino. In the app, you can also choose Join a screen and enter the code above.` and
  `Kino syncs playback only: everyone plays their own copy of the video.`
- On a desktop user agent (not matching `Android|iPhone|iPad|Mobile`) the page navigates to the app link at once; the
  browser asks before opening the app.
- Invalid: heading `This invite link isn't valid`, text `Ask for a new link, or open Kino (or Kino for the web) and
  enter the screen code.`

---

## 9. Joining

### 9.1 From the code box

| Step | Windows (`MainWindow.Lobby.cs:298-340`) | Web (`App.tsx:191-226`, `:315-320`) |
|---|---|---|
| Empty input | `Enter a screen code.` | `Join` is disabled. |
| Input is a link | Join that invite ([§9.3](#93-invite-links)). | Same. |
| Otherwise | Normalise, resolve on all theatres. | Normalise, validate ([§8.1](#81-codes)), resolve on all theatres. |
| Theatre list not loaded | `The theatre list is still loading.` | `Join` is disabled. |
| While resolving | `Join` disabled; Windows 0.6.1: the button shows a small ring and `Joining…` (also while a password or an invite joins), then `Join` again. | `Looking for <CODE>…` card. |
| Not found, all answered | `No screen with code <CODE>.` | `No screen with code <CODE>.` |
| Not found, some unreachable | `No screen with code <CODE> (1 theatre is unreachable, so it may be there).` / `(<n> theatres are unreachable, so it may be there).` | `No screen <CODE> found. <n> theatre didn't answer; try again in a moment.` (`theatres` when n > 1) |

Resolve on all theatres (`TheatreNetwork.cs:98-130`, `net.ts:274-295`): `GET /resolve/<code>` on every theatre in
parallel; the first theatre that returns a screen wins and the others are cancelled. A 404 means "not here"; a timeout
or error counts as unreachable. Windows gives the whole lookup one 3 s budget; the web gives each request 3 s.

`/resolve` returns `{ code, screenId, name, visibility, requiresPassword }`, where `requiresPassword` is simply
`visibility === "private"`; the theatre does not know who is asking (`index.ts:54-66`).

### 9.2 Private screens: the password prompt

| | Windows (inline in the lobby) | Web (dialog) |
|---|---|---|
| When | When the resolved screen is private (`requiresPassword`), from a row, a code or an invite, **and** this device has not joined or created that `screenId` before; for a remembered screen, also when the join without a password is refused with `wrong_password` (then with no error text) ([§9.5](#95-passwords-and-members); `MainWindow.Lobby.cs:341-366`). | Only when private **and** this browser has not joined that `screenId` before ([§9.5](#95-passwords-and-members)). |
| Look | The lobby is shown if hidden; the code box is set to the code; a line `“<name>” on <Theatre> is private. Enter its password.`; a `Password` box (focused); `Join` and `Cancel`. | Title `Join <name>`; text `This screen is private. Enter its password.`; password input (placeholder `Password`, max 128); error line; `Cancel` and `Join` (disabled while empty). |
| Submit | `Join` or Enter in either box. An empty or whitespace-only password is not sent: message `Enter the password.`, box refocused (`MainWindow.Lobby.cs:302-308`). Otherwise the password is sent as typed. | `Join` or Enter. |
| Wrong password | Message `Wrong password.`; box cleared and refocused; prompt stays. | Dialog stays, error `Wrong password.`. |
| Cancel | Clears the code, password and prompt. Editing the code box to a different code also drops the prompt. | Closes the dialog. |

### 9.3 Invite links

Windows `JoinInviteAsync` (`MainWindow.Screen.cs:171-201`):

1. Already in that screen on that theatre: show the video page.
2. Theatre id not in the list: resolve the code on all theatres ([§9.1](#91-from-the-code-box)).
3. Otherwise resolve on that theatre only. Not found: `That invite has expired: there's no screen <CODE> on <Theatre>.`
   Error: friendly text. Found: continue as [§9.2](#92-private-screens-the-password-prompt) or join.

Web `joinCode(code, theatreId)` (`App.tsx:191-226`): try the named theatre (errors count as not found), and if not
found there, resolve on all theatres. So an invite whose theatre is gone or unknown still finds the code elsewhere.

### 9.4 The join itself

1. Windows only: leave any current screen first (`MainWindow.Lobby.cs:460`). (The web is never in a screen here.)
2. Web only: ask other tabs of the same profile whether one is in a screen (BroadcastChannel `kino.tabs.<profile>`,
   200 ms wait). If one answers, a dialog asks first ([§10](#10-web-routes-and-storage-keys)).
3. Derive the token, open the WebSocket `wss://<theatre>/screens/<CODE>/ws`, send `hello`
   `{ protocol: 1, token, name, device, password?, claim? }`, and wait for `welcome` up to 10 s
   (`ScreenSession.cs:173-205`, `session.ts:211-254`). An `error` before `welcome`, or a close with code 4001 (reason =
   error code), fails the join with that code.
4. Clock-sync burst (8 pings 100 ms apart, then 500 ms), then the sync engine starts ([[Reference-Sync]]).
5. Windows shows `Connecting…` in the top bar meanwhile, and `Not in a screen` on failure.

### 9.5 Passwords and members

Theatre `hello` checks, in this order (`kino/theatre/src/screen.ts`, `onHello`; the spec's order since 2026-12-09,
[[docs]] §6.4; unit-tested in `kino/theatre/test/join.test.ts`):

1. `protocol < minProtocol` → `update_required` `please update Kino`, closed.
2. Key in the ban list → `banned` `you are banned from this screen`, closed.
3. If the screen has no owner yet and `claim` matches, this key becomes the owner (one time).
   Then a connection made with a retired code (one the screen had before `code.regenerate`) by someone who is neither
   the owner nor a member → `not_found` `no screen with that code on this theatre`, closed.
4. If the screen has a password and the key is neither the owner nor a **member**:
   - more than the limit of recent wrong passwords → `rate_limited`
     `too many wrong passwords; try again in a minute`, closed. The limit is 5 per key per 60 s, or 30 per screen per
     60 s;
   - a missing or wrong password → recorded as a failure, `wrong_password` `wrong password`, closed.
5. Another live connection with the same key is closed with code 4000 `replaced by a newer connection`; this counts as
   a returning viewer.
6. Not the owner, and (others connected + seats held for other reconnecting viewers) ≥ max viewers → `full`
   `screen is full`, closed. The owner is never refused for capacity.
7. The key becomes a member (or stays one). The failure record is cleared. `<name> joined` is posted to chat unless the
   viewer was returning. `welcome` is sent.

A **member** is any key that has passed these checks once in this screen. Members are never asked for the password
again, even after leaving, being kicked, or the password being changed. A member's password field is not checked at
all: any text is accepted.

How the clients use this:

- **Web** remembers joined screen ids in `localStorage["kino.member"]` (JSON array, newest first, at most 100;
  `App.tsx:28-43`). It adds the id after every successful join or create. For a remembered private screen it joins
  without a password. If that fails with `wrong_password` (e.g. another profile's list), the password dialog opens
  with no error text. That failed attempt counts toward the 5-per-minute limit.
- **Windows** remembers joined screen ids in `LocalPrefs.JoinedScreens` (newest first, at most 100,
  `LocalPrefs.MaxJoinedScreens`; `LocalPrefs.cs:85-102`). It adds the id, and saves the prefs, whenever a session is
  attached, after a join or a create (`MainWindow.xaml.cs:169-170`). For a remembered private screen it first joins
  without a password; if that fails with `wrong_password`, the refusal is not shown and the password prompt opens
  ([§9.2](#92-private-screens-the-password-prompt); `MainWindow.Lobby.cs:353-371`, `:384-400`). This is the same for a
  join from a lobby row, a code or an invite: each resolves and then goes through `BeginJoinAsync` (C-6.8, checked
  2026-12-09; live test `A_member_joins_a_private_screen_again_without_the_password`). Joining a screen you are already
  in (the same `screenId` on the same theatre: the code you have may be an older one, §13) just shows it (Windows
  0.4.0, `MainWindow.Lobby.cs:355-361`). The automatic reconnect
  also sends no password.

### 9.6 Join error texts

| Code / case | Windows (`MainWindow.Lobby.cs:497-508`, `FriendlyError`) | Web (`common.tsx:44-71`) |
|---|---|---|
| `wrong_password` | `Wrong password.` | `Wrong password.` (in the password dialog) |
| `full` | `That screen is full.` | `This screen is full.` |
| `banned` | `You are banned from that screen.` | `You can't join this screen.` |
| `closed` | `That screen has closed.` | `The screen has closed.` |
| `not_found` | (HTTP 404 on resolve is "not found", [§9.1](#91-from-the-code-box)) | `That screen doesn't exist (any more).` |
| `update_required` | `This version of Kino is too old for that theatre. Please update.` | `This theatre needs a newer version of Kino. Reload the page.` |
| `rate_limited` | HTTP 429: `Too many attempts. Wait a few minutes and try again.`; in `hello`: the theatre's text as a sentence (`ErrorText.Describe`, 0.4.0), else `Too many attempts. Try again in a minute.` | The theatre's text, else `Too many attempts. Try again in a minute.` |
| `forbidden` | the theatre's text as a sentence; `you don't have permission: <key>` becomes `You don't have permission to do that (<label>).` (`ErrorText.Describe`, 0.4.0) | the theatre's text, else `You don't have permission to do that.` |
| Network failure | `Couldn't reach the theatre. Check your connection and try again.` | `connection closed (<reason>)`, `couldn't connect` or `the theatre didn't answer` (raw) |
| Other HTTP error | The theatre's message as a sentence (trimmed, first letter upper-cased, a full stop added unless it ends in `.`, `!`, `?` or `)`), e.g. `Private screens need a password (1-128 characters).` (`MainWindow.Lobby.cs:489`, `:493-500`). A body that isn't the theatre's error JSON: `Theatre returned <status>: <response body>` (raw) | the theatre's message |
| Other | the exception message | the message |

---

## 10. Web routes and storage keys

The web app is one page at `https://app.kino.sriharan.me/` (before 2026-12-07 `https://kino-web.srie.workers.dev/`,
which still serves it; browsers keep storage per address, so the two don't share names or screens).

| Part of the address | Effect | Source |
|---|---|---|
| `?profile=<name>` | Separate device identity (`kino.device.<name>`) and a separate tab channel. Name, member list and settings are shared. | `App.tsx:22`, `identity.ts:16` |
| `?theatre=<url>` | Use only this theatre (https, or http to loopback). | `net.ts:63-64` |
| `#<theatreId>/<CODE>` (also `#/<theatreId>/<CODE>`) | Join that screen once the list and identity are ready (once per load). A later `hashchange` to an invite also joins, but only when not in a screen. | `App.tsx:258-273` |

While in a screen, the address is kept at `<path><search>#<theatreId>/<CODE>` with `history.replaceState` (updated
after a new code), so a reload rejoins the same screen (`App.tsx:82-92`). Leaving clears the fragment
(`App.tsx:253`). Closing or hiding the page (`pagehide`) leaves the screen (sends `leave`). A page restored from the
back/forward cache while it was in a screen reloads itself (`App.tsx:275-288`). Watching alone is not in the address:
a reload closes it (the browser forgets picked files), and an invite in the address while playing alone joins that
screen, taking the file along.

**Two tabs, one profile** (`kino-enhanced-web/src/core/tabs.ts`, `App.tsx:354-379`): before joining or creating, the
tab asks the others; if one is in a screen within 200 ms, a dialog shows: title `Kino is open in another tab`; text
`Another tab of this browser is in <screen name>. This browser counts as one viewer, so joining here takes that tab out
of it.`; small text `To be a second viewer from this browser, open Kino with ?profile=2 at the end of the address.`;
buttons `Cancel` and `Use this tab`. Going ahead makes the theatre replace the other tab's connection (4000).

**Web `localStorage` keys in this area:** `kino.device[.<profile>]`, `kino.name`, `kino.member`, `kino.servers`.

---

## 11. Windows command line, single instance and `kino://` links

### 11.1 Options

`Kino.exe [media | invite link] [options]`. Parsed in order; unknown `--` flags are ignored; a flag that needs a value
and has none throws (`kino-enhanced-windows/src/Kino.App/LaunchOptions.cs:49-88`). Most are for development and the
automated sync tests.

| Flag | Value | Effect |
|---|---|---|
| (positional) | invite link | Any argument that parses as an invite ([§8.2](#82-link-formats)) joins it after start. |
| (positional) | file or URL | The first other non-flag argument is opened as media: alone at once, or in-screen opening in a screen (0.7.1, 11.4). A `file:` address becomes its path; a relative path is made absolute against the launching folder before it is handed to a running Kino (`LaunchOptions.ResolveMedia`). Further ones are ignored. `LaunchOptions` is in Kino.Core since 0.7.1 (unit `OpenWithTests`). |
| `--profile` | name | Profile for identity, prefs and the single-instance channel; window title becomes `Kino — <name>`. Default `default` (title `Kino`). |
| `--theatre` | url | Use only this theatre (id `custom`). Invite links are then not offered ([§13.1](#131-windows-invite-and-settings-page)). |
| `--directory` | url | Load `servers.json` from this URL instead. |
| `--name` | text | Display name for this run; wins over the saved one and is not saved. |
| `--create` | screen name | Create a public screen with this name after start (default max viewers). |
| `--join` | code | Join by code after start (resolved on all theatres). Ignored when `--youtube` ran. |
| `--codefile` | path | After `--create`, or any create, write the new code to this file. |
| `--autoplay` | – | Test hook (host starts playback). |
| `--synclog` | path | Write a CSV sync log (`qpc_ms,position,drift,rate,zone,anchor_seq`). |
| `--perturb` | seconds | Test hook: once in sync for `--perturb-after` seconds, a viewer seeks itself off by this much. |
| `--perturb-after` | seconds | Default 20. |
| `--window` | `x,y,w,h` | Window position and size (raised to the minimum size). Default size 1280×800. |
| `--volume` | 0–200 | Start volume, overriding the saved one. |
| `--seeks` | `after=to,...` | Host test hook: seek to `to` at `after` seconds. |
| `--panel` | `viewers` \| `roles` \| `screen` \| `playlist` \| `chat` | Open that panel or page once in a screen. |
| `--sub` | file | Load this subtitle file once the item is in. |
| `--sub-share` | – | Also share it. |
| `--sub-pick` | `shared` | Pick the first shared subtitle. |
| `--youtube` | link | As host, add this YouTube link and play it. |

Since 0.7.1 the media is opened as soon as the window has loaded, before the theatre list (`FinishStartUp`). Start order after the theatre list loads (`MainWindow.xaml.cs:134-147`): `--create`; then either
`--youtube` (if in a screen), or else `--join`, or else the invite link. If any of media, `--create`, `--join` or an
invite was given, the app starts on the video page rather than the lobby. Errors from these appear in the lobby, which
is then shown.

### 11.2 Single instance

One window per user and profile (`kino-enhanced-windows/src/Kino.App/SingleInstance.cs`, `App.xaml.cs:30-57`):

- Channel: a named pipe `Kino-<WindowsUserName>-<profile>`; a portable copy appends
  `-portable-<first 12 hex of SHA-256(lower-case DataRoot)>`.
- A new launch first tries to connect for 300 ms. If a window is listening, it sends its arguments as a JSON string
  array, allows that window to take the foreground, and exits.
- **Launch claim (0.7.1):** if nothing answers, the launch claims a named mutex `Local\<pipe name>`. The one that claims
  it opens the window (and holds it for its life); any other keeps trying the pipe (500 ms at a time, up to 20 s) until
  that window listens and then hands its arguments over, or takes the claim if that Kino went away. So several files
  opened at once from Explorer (one launch each) reach one window. Launches handed over before the window's own file
  is open wait for it, so that file is the first.
- The running window restores itself if minimised, activates and comes to the front, then handles only two things from
  the forwarded arguments: the media argument (opened as in [§11.1](#111-options), through the Open with rules of 11.4) and an invite link (joined as in
  [§9.3](#93-invite-links)). Other flags are ignored.

### 11.3 `kino://` registration

At every start (first instance only), Kino writes `HKCU\Software\Classes\kino`: default value `URL:Kino invite link`,
`URL Protocol` = empty, and `shell\open\command` = `"<path to Kino.exe>" "%1"` (`SingleInstance.cs:75-102`). A
portable copy does not take over the scheme from another Kino that is registered and still exists on disk. Failures are
ignored (links then don't open the app).

**Android** (`kino-enhanced-android/app/src/main/AndroidManifest.xml`): `MainActivity` (single task since 2026-12-09, so a share or an invite from another app reaches the running Kino; before, single top) takes
`kino://join/<theatre>/<CODE>` and `https://kino.sriharan.me/join…` (`VIEW`, `BROWSABLE`, `autoVerify`). The `https`
filter is an App Link: `kino.sriharan.me/.well-known/assetlinks.json` (in `kino/directory/public`) names
`me.sriharan.kino` and the release key's SHA-256 (2026-12-08), so an app signed with the release key opens invite-page
links itself. Debug builds (another key) fall back to the browser, whose `Open in the Kino app` (`kino://`) opens the
app. An
invite is joined as on Windows ([§9.3](#93-invite-links)): on that theatre, or every theatre when it isn't listed; one
that arrives before the theatre list has loaded waits for it (`LobbyViewModel.openInvite`).

### 11.4 Open with Kino (Windows 0.7.1)

Docs §13.9, C-13.23. Kino is a video and audio player to Windows: it is listed in Explorer's **Open with** and in
Settings → **Default apps** for the types below, and **never makes itself the default** (Windows asks the user; nothing
writes `UserChoice` or an extension's own default value). Rules and key set: `Kino.Core/Shell/OpenWith.cs`
(`OpenWithRegistration`, behind `IUserRegistry`); unit `OpenWithTests` (a dictionary registry, never the real one).

**Types:** video `.mkv .mp4 .m4v .mov .avi .webm .ts .m2ts .mts .wmv .flv .mpg .mpeg .ogv .3gp` → ProgID `Kino.Video`;
audio `.mp3 .flac .m4a .aac .ogg .opus .wav .wma .mka` → `Kino.Audio`.

**Keys** (under `HKCU\Software`, or `HKLM\Software` for an all-users install):

| Key | Values |
|---|---|
| `Classes\Kino.Video`, `Classes\Kino.Audio` | default `Video file (Kino)` / `Audio file (Kino)`; `DefaultIcon` = `"…\Kino.exe",0`; `shell` = `open`; `shell\open\command` = `"…\Kino.exe" "%1"` |
| `Classes\Applications\Kino.exe` | `FriendlyAppName` = `Kino`; `DefaultIcon`; `shell\open\command`; `SupportedTypes\.ext` = `""` for each type |
| `Kino\Capabilities` | `ApplicationName` = `Kino`; `ApplicationDescription` = `Plays video and audio files, alone or watching together in sync in a screen.`; `ApplicationIcon`; `FileAssociations\.ext` = the ProgID |
| `RegisteredApplications` | `Kino` = `Software\Kino\Capabilities` |
| `Classes\.ext\OpenWithProgids` | the ProgID, an empty `REG_NONE` value |

After a change Explorer is told (`SHChangeNotify(SHCNE_ASSOCCHANGED)`).

- **Installer** (`installer/Kino.iss`): writes the same keys with `HKA` (per user by default) from two lists
  (`VideoTypes`, `AudioTypes`, emitted by ISPP; a unit test checks they equal Core's) and `ChangesAssociations=yes`;
  uninstalling removes the ProgIDs, `Applications\Kino.exe`, `Kino\Capabilities` and Kino's values (an extension's
  `OpenWithProgids` key only if that leaves it empty). An in-app update rewrites them with the same path.
- **Portable copy:** registers nothing by itself. The home page's About has **Open with Kino**: a line saying what Open
  with does now, and one button: not registered → **Register as a video player**; registered for this copy (the
  `Kino.Video` command's program is this `Kino.exe`) → **Remove registration** and the link `Choose Kino in Default
  apps…` (`ms-settings:defaultapps?registeredAppUser=Kino`); registered for another copy that exists → `Open with starts
  another Kino ({path}). Register this copy to use it instead.`; registered for a `Kino.exe` that is gone (the folder
  moved) → `Open with still points at a Kino that isn't there any more ({path}). Register this copy to fix it.`
  Registering writes every key again for the current path. After Register or Remove, **Undo** puts back what was there
  (the other copy's registration, or none). Windows refusing a change is shown in plain words. Installed copies don't
  show this part.
- **Opening:** the verb runs `Kino.exe "<path>"`; the file plays alone at once, or goes to the running window
  (11.2), with the rules of [[Reference-Playlist-and-Media#151-windows]] (in a screen: Open now, matched, or the notice
  with **Play alone instead**; several files from one selection: alone the first plays and the others are ignored, in a
  screen the others are added).
- Long paths: the app manifest is `longPathAware`, so paths past 260 characters open where Windows allows them.

**Android** registers through intent filters (`ACTION_VIEW`, `ACTION_SEND`); see the Android parts of the references.

---

## 12. In a screen: top bar, leave, lobby while in a screen

### 12.1 Top bar line about the screen

| | Windows (`MainWindow.xaml:44-95`, `MainWindow.Chrome.cs:100-128`) | Web (`ScreenView.tsx:504-545`) |
|---|---|---|
| Title | Current item name, else `Kino` | Current item name, else `Nothing playing` |
| Middle: the room pill (2026-12-04) | A rounded pill (corner 18, 36 high): band dot (amber while reconnecting, 0.4.0), screen name (SemiBold, tooltip `Screen code <CODE> · you are the host` / `acting host` / `a co-host` / `a viewer`; from 0.4.0 only with `screen.invite`, else `You are <role>`), `<n> viewer(s)` link (opens the Viewers tab), `<rtt> ms` and the theatre name (tooltip `Round trip to the theatre`), then `Reconnecting…` (caution colour) while reconnecting (0.4.0, C-19.3). The status text (`Connecting…`, `Reconnecting… (playback continues)`, `Not in a screen`) stays under the title. | A rounded pill (full rounding, 40 high, `surface-container-high`): a status dot (green, amber while reconnecting), lock icon (private) + screen name (tooltip `Screen code <CODE>`, only with `screen.invite`, since 2026-12-09; no tooltip otherwise), `<n> viewer(s)` link, ping with band, theatre name, then `Reconnecting…` (warning colour) while reconnecting. Under 840 px only the dot, name and viewers show. |
| Viewer count | All listed viewers, **including** those in their reconnect grace | Connected viewers only |
| Right side | Screen settings (icon only; shown with `screen.settings` or `screen.invite`), Open file, `Lobby` / `Back to video` (at least 150 wide, so the pill doesn't move), `Leave` (in a screen only) | Screen settings (icon only, title `Screen settings and diagnostics`, shown to everyone: read-only without permission), `Leave` (tonal) |

### 12.2 Leaving

- Windows `Leave` (top bar; tooltip `Leave the screen`): sends `leave`, closes, shows the lobby. No message
  (`MainWindow.xaml.cs:283-287`).
- **Windows 0.6.1, the host leaving** (owner request 2026-12-13: the host could only close the screen; `HostLeave`,
  `MainWindow.xaml.cs` `OnLeaveClick`, unit `HostLeaveTests`): the host has `Leave` in the top bar and also `Leave the
  screen…` above `Close screen…` in Viewers (tooltip `Leave without closing the screen`). The host is asked first, a
  confirmation dialog titled `Leave the screen?` with `Leave` and `Cancel`, saying what the theatre will do
  ([§16](#16-screen-lifecycle-on-the-theatre), `screen.ts` `actingHostKey`, `HOST_ABSENT_TTL_MS`, `EMPTY_SCREEN_TTL_MS`):
  `<co-host> will take over while you're away.` (the first co-host, in priority order, who is in the screen, connected
  or within their reconnect grace); with no co-host there but others, `It closes in 15 minutes if you don't come back.`;
  alone, `It closes in 5 minutes if no one comes back.` Leaving then sends `leave` as for anyone; `Close screen…` still
  closes it for everyone. Other viewers (co-hosts included) leave without a question.
- Web `Leave`: same, back to the lobby, no message, the address fragment is cleared (`App.tsx:246-256`).
- The theatre on `leave`: posts `<name> left`, frees the seat at once (no reconnect grace) and updates the lobby
  (`screen.ts:765-777`). Closing the window or tab also sends `leave` (Windows `Closed` handler; web `pagehide`).
- Windows joining or creating another screen leaves the current one first, before the new join is attempted (so a
  failed join leaves you in no screen).

### 12.3 The lobby while in a screen (Windows only)

`Lobby` opens the lobby page over the stage; the session continues and playback keeps running behind it (video
hidden). Its button reads `Back to video`. Clicking the row of the current screen, or opening an invite to it, returns
to the video page. Joining or creating from here replaces the current screen. The web has no equivalent: the lobby
only exists outside a screen.

**Watching alone, both clients.** Outside a screen, a file or link can play alone. Windows' `Lobby` button works the
same way then (playback goes on behind the lobby). On the web the player's **Lobby** button (icon `leave`, tooltip
`Back to the lobby; the file stays open`) shows the lobby and pauses the file, because the `<video>` leaves the page;
the lobby's **Back to video** shows the player again and it plays on if it was playing (`SoloPlayer.park`/`show`,
`kino-enhanced-web/src/player/solo.ts:49-77`, `:98-103`). Creating or joining a screen from the lobby then takes a
file with you ([[Reference-Playlist-and-Media#15-playing-alone-outside-a-screen]]).

---

## 13. Invite and screen settings

Everyone in a screen can see the settings. **Only `screen.invite` holders see the code and links** (C-6.11,
2026-12-09: the host, the acting host, co-hosts, and anyone with a role or override granting it). Changing settings
needs `screen.settings`; making a new code needs `screen.invite`; closing the screen needs to be the owner (host), not the
acting host. The theatre enforces this; the clients hide or disable the controls. Default role permissions are in
[[Reference-People-and-Roles]].

**Who gets the code (theatre, feature `invite.permission`).** The theatre sends `screen` (and `welcome.screen`) per
viewer (`disclose.ts:24-36`, `screen.ts:1314-1340`):

- With `screen.invite`: `code` is the current code.
- Without it: `code` is the code that viewer already has: the one they connected with, or the last one they got while
  they had the permission. After `code.regenerate` they are **not** sent the new code. It is never empty.
- When someone gains or loses `screen.invite` (a role is assigned, edited or deleted, an override changes, co-hosts
  change, the host is transferred, the acting host changes as people come and go), they get `screen` again at once,
  just after the `viewers` that shows the change. Gaining it brings the current code.
- The code a viewer has keeps working for **their** reconnects and subtitle requests after a regeneration (the old
  code is "retired": it still routes to the screen for its members, [§13.4](#134-theatre-rules-for-settings-and-codes)).
  So clients keep using `screen.code` to reconnect, as before.

**Every client:** show `Invite…`, the code, the links, the copy buttons, `New code` and the code in tooltips only when
your own `permissions` contain `screen.invite`; close an open invite panel when you lose it. This check is the same on
older theatres. **Android (0.4.1):** `Invite…` on the Viewers tab and the settings page's `Screen code` group (the code
and `New code…`) only with `screen.invite` (`PeopleUi.kt`, `SettingsUi.kt`); losing it closes the invite dialog and
the New code confirmation at once (`ScreenRoute.kt`, `SettingsUi.kt`). Saved diagnostics say `screen` instead of the
code without it (`DiagReport.codeFor`), the media notification names the screen, never the code. `screen.code` is still
used to reconnect and for subtitles, and an invite to the screen you're in is recognised by the screen's id, not its
code (`SessionStarter.isIn`, `LobbyViewModel.beginJoin`): you stay in it.
**Windows (0.4.0, `ScreenSession.CanInvite`):** the `Invite & settings…` page keeps its settings part for everyone
but shows the `Invite` part (heading, code, link, copy buttons, `New code`) only with `screen.invite`; the room pill's
tooltip leaves out `Screen code <CODE> · ` without it (`MainWindow.Chrome.cs:125`); the Viewers panel's button reads
`Screen settings…` without it (`MainWindow.Viewers.cs:37`); `Copy code`, `Copy invite link` and `New code` do nothing
without it; the suggested diagnostics file name and its header say `screen` instead of the code. Losing the permission
hides the part (and closes the `New code` menu) at once ([§13.1](#131-windows-invite-and-settings-page)). Live test
`Only_invite_holders_get_a_new_code_and_the_others_still_reconnect`.

### 13.1 Windows invite and settings page

Opened from `Invite & settings…` (`Screen settings…` without `screen.invite`) in the Viewers side panel (always
present), or from the top bar `Screen settings`
(shown with `screen.settings` or `screen.invite`). Full page, 560 px wide max, scrolls
(`MainWindow.xaml:530-590`, `MainWindow.Screen.cs:15-185`). Top to bottom. Items 1-5 are the `Invite` part
(`InvitePart`, `MainWindow.xaml:535`), shown only with `screen.invite` (`MainWindow.Screen.cs:54-63`):

1. `Invite` heading.
2. The code, Consolas 34, selectable.
3. The invite-page link (faint, selectable). Empty when the theatre is `custom` (`--theatre`).
4. Buttons: `Copy invite link` (accent; disabled for `custom`), `Copy code`, `New code` (only with `screen.invite`).
5. Hint:
   - `custom` theatre: `This theatre isn't in the directory, so share the code instead of a link.`;
   - private: `Anyone with the link or code also needs the password.`;
   - public: `Anyone with the link or code can join.`;
   - after copying: `Invite copied.`.

   `Copy invite link` copies `Join my screen on Kino: <link> (code <CODE>)`, or for a private screen
   `Join my screen on Kino: <link> (code <CODE>; ask me for the password)`. `New code` opens a menu with one item:
   `Make a new code (the old code and links stop working)`.
6. `Settings` heading and hint: `Changes apply to everyone at once. Viewers already here keep their place.` with
   permission, else `You can see the settings, but not change them.`
7. `Screen name` (max 64).
8. Row: `Visibility` toggle `Public`/`Private`, and `Max viewers` (2–25, 120 px).
9. `Password` box, shown when the toggle is Private. Placeholder `Leave empty to keep the current password` if the
   screen is already private, else `Required`.
10. `Hide from lobby (join by code only)`, shown when Private.
11. `Viewers' devices`: `Shown to everyone` / `Hidden`.
12. `When an item ends`: `Play the next one` / `Stop`.
12a. `Show what's playing in the lobby (public screens only)` (a check box), only where the theatre's `screen` has
    `showNowPlaying` (feature `lobby.nowPlaying`, C-4.8, Windows 0.4.0; `MainWindow.Screen.cs:78`).
13. `When someone is buffering`: `Wait for everyone` / `Keep playing`.
14. `Save settings` (accent, only with permission) and `Done` (back to the video).
15. `Diagnostics` heading; text `A text log of what this PC received, sent and did in this screen (no chat, no file
    names). It stays on this PC until you save it.`; `Save diagnostics…`.
16. Message line (red): validation errors, theatre rejections, and `Saved <n> entries to <file>.`.

Without permission all fields are disabled. When a `screen` update arrives while the page is open (someone else's
change, a new code), the invite part is always redrawn, but the settings fields are refilled only if the form still
shows the screen it was last filled from, or already shows the new values (after your own save). "Shows" means: the
password box is empty, and the trimmed name, the Private toggle, max viewers (or an empty box), `Hide from lobby`
(compared only when private), devices, auto-advance, now playing (where offered) and buffering all match. Otherwise the
unsaved edits are kept
(`MainWindow.Screen.cs:72`, `:84-102`; `MainWindow.xaml.cs:187`).

Save (`MainWindow.Screen.cs:112-134`): the name is trimmed; empty → `The screen needs a name.`. Turning a public screen
private with no password → `Set a password to make the screen private.`. Max viewers is rounded and clamped to 2–25
(empty keeps the current value). One `settings.update` carries only what changed: `name`; `visibility` (sent when the
toggle changed or a password was typed); `password` (when private and non-empty); `hidden` (always sent while the
toggle is Private); `maxViewers`; `showDevices`; `showNowPlaying` (only where offered, and only when changed).
Auto-advance and buffering policy go as separate `settings.update`
messages. The password box is cleared after Save. There is no "Saved" confirmation.

### 13.1a Android invite dialog

`Invite…` at the top of the Viewers tab (`ScreenUi.kt`, `InviteDialog.kt`). Title `Invite people`: `Screen code`
and the code (Headline Medium, monospace, wide spacing); `Invite link (opens the Kino app, or the browser)` and the
invite-page link; for a private screen `This screen is private: people also need its password.`. Buttons: `Done`,
`Copy link` (copies the message), `Share…` (Android's share sheet, title `Invite people`). The message is Windows':
`Join my screen on Kino: <link> (code <CODE>)`, or `… (code <CODE>; ask me for the password)` when private.

### 13.2 Web invite dialog

Opened from `Invite…` in the Viewers tab, shown only with `screen.invite` since 2026-12-09 (`Viewers.tsx:122-127`,
`ScreenView.tsx`, `InviteDialog`). It closes by itself if you lose `screen.invite` while it is open
(`ScreenView.tsx:91-96`). Title `Invite people`. Top to bottom:

1. `Screen code`; the code in large monospace with wide letter spacing; `Copy code`.
2. `Invite link (opens the Kino app, or the browser)`: read-only field with the invite-page link (selects all on
   focus); `Copy`.
3. `Browser-only link`: `<this site's origin>/#<theatreId>/<CODE>`; `Copy`.
4. `Message to share`: `Join my screen on Kino: <invite link> (code <CODE>)`, plus `, ask me for the password` when
   private; `Copy`.
5. Private only: `This screen is private: people also need its password.`
6. Actions: with `screen.invite`, `New code…`, which turns into `Make a new code? The old code and links stop
   working.` with `New code` (danger) and `Keep`; then `Done`.

A copy button reads `Copied` after a successful copy, until another copy or a new code. The link is built even for a
`?theatre=` override (id `local`), where it can't work.

### 13.3 Web settings dialog

Opened from the top bar's gear `Screen settings` (title `Screen settings and diagnostics`), shown to everyone since 2026-12-04; the Viewers tab's `Settings…` button is gone
(always; tooltip `Screen settings (read-only without permission) and diagnostics`) (`Settings.tsx:51-241`). Title
`Screen settings`. Top to bottom:

1. Without permission: `Only the host or someone with permission can change these.`; all fields disabled.
2. `Name` (max 64).
3. `Private (needs a password)` check box.
4. When private: password field, labelled `New password (leave empty to keep the current one)` if the screen is
   already private, else `Password` (max 128); `Hide from the lobby (join by code or link only)`.
5. `Max viewers (2 to 25; nobody already in is removed)`: number input.
6. `Show everyone's device type`.
7. `Play the next item when one ends`.
7a. `Show what's playing in the lobby (public screens only)` (C-4.8, 2026-12-09), shown only when the screen info
    has `showNowPlaying` (theatres with `lobby.nowPlaying`); off by default. Sent as `showNowPlaying` only when it
    changed (`Settings.tsx:31-52`, `:166-172`; Android 0.4.1: a switch, `SettingsUi.kt`, `People.settingsChange`).
8. `When someone is buffering`: radios `Keep playing (they catch up)` and `Wait for everyone`.
8a. (Spec 2026-12-13; Windows 0.7.0, web and Android not yet) `YouTube quality`: a drop-down `Auto`, `144p` … `1080p`, `1440p`, `2160p (4K)`,
    `4320p (8K)`, shown only when the screen info has `youtubeQuality` (feature `youtube.quality`), with the note `For
    Kino on Windows and Android. In browsers, YouTube chooses the quality.` Sent as `youtubeQuality` only when changed.
    Windows and Android: the same drop-down (without the note) after the buffering choice. Windows 0.7.0
    (`MainWindow.Screen.cs`, `YouTubeQuality.SettingOptions`): a ComboBox `YouTube quality` after `When someone is
    buffering`, tooltip `The highest picture height for YouTube videos in Kino for Windows and Android. Each viewer may
    choose otherwise for themselves.`; disabled without `screen.settings`; a value off the list shows as the closest
    step; part of the "form still shows the screen" check, so a change from elsewhere refills it.
9. Message line.
10. `Diagnostics`: text `A log of what this device received, sent and did with the video, for reporting a sync
    problem. It stays on this device until you download it, and doesn't include file names.`;
    `Download diagnostics`.
11. Actions:
    - owner only: `Close screen…`, which becomes `Close the screen for everyone?` with `Close it` and `Keep it`;
    - a spacer;
    - `Cancel` (when there are unsaved edits and permission) or `Done`;
    - `Save` (with permission; disabled until something is edited).

Validation (`Settings.tsx:31-49`), checked in this order:

1. The name, with whitespace collapsed and trimmed, must be 1–64 characters: `The screen needs a name (1 to 64
   characters).`
2. Max viewers must be an integer 2–25: `Max viewers must be 2 to 25.`
3. Going private needs a password: `Set a password to make the screen private.`
4. Password at most 128: `The password can be at most 128 characters.`

Then:

- No changes: `Nothing changed.`. Otherwise one `settings.update` with only the changed fields, and `Saved.`.
- Theatre errors that arrive within 4 s of Save show in the dialog.
- Incoming `screen` updates refresh the fields unless there are unsaved edits.

The playlist tab also has an `Auto-advance` check box for `screen.settings` holders ([[Reference-Playlist-and-Media]]).

### 13.4 Theatre rules for settings and codes

`settings.update` (needs `screen.settings`; `kino/theatre/src/screen.ts:781-808`, validation `protocol.ts:455-474`):

| Field | Rule |
|---|---|
| `name` | Cleaned, 1–64. |
| `maxViewers` | Number 2–25, rounded. Lowering it below the current count removes nobody; new joins get `full`. |
| `showDevices`, `autoAdvance` | Booleans. |
| `showNowPlaying` | Boolean, default `false` (C-4.8, 2026-12-09). Shows the current item's title in the lobby while the screen is public ([§6](#6-lobby-data-rules-both-clients)). |
| `bufferingPolicy` | `keep` or `wait`. Switching to `keep` releases any hold. |
| `youtubeQuality` | One of the numbers 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320, or `"auto"`; default 1080 (feature `youtube.quality`, 2026-12-13). The highest picture height for YouTube items on clients that play YouTube natively ([[docs]] §15.6). Else `bad_request` `youtubeQuality must be auto or one of 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320`. |
| `visibility` / `password` / `hidden` | If any is present: resulting visibility private → a non-empty `password` (trimmed, 1–128) replaces the hash; if there is still no hash → `bad_request` `private screens need a password`; `hidden` updated if given. Resulting visibility public → password removed and hidden cleared. |
| Effect | Everyone gets `screen` (per viewer: the code only with `screen.invite`); the lobby entry is updated, `nowPlaying` included. Existing members keep access after a password change. |

`code.regenerate` (needs `screen.invite`; `screen.ts:859-871`): up to 8 tries for a free code, else `bad_request`
`couldn't allocate a new code; try again`. The old code stops resolving at once (`/resolve` gives 404, so old links
fail for anyone new). Since 2026-12-09 only `screen.invite` holders get `screen` with the new code; everyone else gets
`screen` with the code they already have. The old code becomes **retired** (`lobby.ts`, table `retired`): the
WebSocket route and the subtitle routes still take it, for members only. A `hello` through a retired code from someone
who isn't a member (and isn't the host) gets `not_found` `no screen with that code on this theatre` and is closed
(`screen.ts:333-337`). Retired codes are never given to another screen, and are deleted with their screen. Clients
update the code they show, the web address, and the code used for later reconnects from `screen.code`, as before.
(While a deploy is rolling out, a Lobby still on the previous version routes current codes only: `index.ts:159-165`.)

`screen.close` (owner only, `screen.ts:761-763`): closes the screen for everyone ([§16](#16-screen-lifecycle-on-the-theatre)).

**Windows close button:** `Close screen` in the Viewers side panel, shown only to the owner. It opens a menu with one
item, `Close the screen for everyone` (`MainWindow.Viewers.cs:160-168`).

---

## 14. How a session ends

A session ends with a message in the lobby when the theatre rejects or removes the viewer, the screen closes, a newer
connection replaces it, or reconnecting gives up. The theatre sends `error { code, message }` and then closes the
socket with **4001** (reason = the code), or closes with **4000** `replaced by a newer connection`. Both clients treat
4000 and 4001 as final (no reconnect) (`ScreenConnection.cs:11-12`, `session.ts:283-286`).

For `kicked`, `banned` and `closed`, both clients keep the theatre's message and show it with the first letter upper
cased and a full stop added (`MainWindow.xaml.cs:198-213`, `App.tsx:246-252`, `session.ts:427-431`). Otherwise they
map the reason:

| Cause | Theatre message | Shown in the lobby (Windows) | Shown (web) |
|---|---|---|---|
| Kicked | `you were removed from the screen` | `You were removed from the screen.` | same |
| Banned | `you are banned from this screen` | `You are banned from this screen.` | same |
| Host closed it | `the host closed the screen` | `The host closed the screen.` | same |
| Host and co-hosts away 15 min | `the host has left, so the screen closed` | `The host has left, so the screen closed.` | same |
| Empty 5 min (seen by a reconnecting viewer) | `screen closed` | `Screen closed.` | same |
| Screen gone when reconnecting (404) | – | `The screen has closed.` | `The screen has closed.` |
| Replaced (4000) | `replaced by a newer connection` | `You opened this screen again somewhere else with the same profile, so this window left it.` | `You joined this screen from another tab or device.` |
| Reconnect window over | – | `The connection to the screen dropped and couldn't be restored within a minute.` | same (`common.tsx:46`) |
| `full` on reconnect | `screen is full` | `The screen is full.` | `This screen is full.` |
| `update_required` | `please update Kino` | `This version of Kino is too old for the theatre. Download the latest version.` | `This theatre needs a newer version of Kino. Reload the page.` |
| Anything else | – | `You left the screen (<reason>).` | the reason as is |

Sources: `kino-enhanced-windows/src/Kino.Core/SessionEnd.cs:10-22`, `kino-enhanced-web/src/ui/common.tsx:44-71`.

On Windows the lobby is shown and the text goes in the join message (red). On the web it goes in the lobby's message
card with `Dismiss`.

The theatre also posts chat lines: `<name> was removed by <name>` (only when the kicked viewer was connected or in
their reconnect grace), `<name> was banned by <name>`, `<name> left` ([[Reference-Chat-and-Notices]]). A kicked viewer stays a member and may rejoin, also a private screen without the
password. A banned key is refused for the screen's lifetime.

---

## 15. Network loss and automatic reconnect

**Detection.** There is no app-level heartbeat or "offline" event. A drop is noticed only when the WebSocket closes
or errors. Windows sets the WebSocket keep-alive interval to 30 s (`ScreenConnection.cs:31`). How long a silent drop
takes to surface depends on the OS and browser; it could not be measured from the code.

**Any close that is not 4000/4001**, after the join has completed, starts the reconnect loop
(`ScreenSession.cs`, `OnConnectionClosed` / `ReconnectLoopAsync`; `session.ts`, `onConnectionClosed` / `reconnectLoop`;
Android `ScreenSession.kt`). A close **during the join**, after the welcome while the first clock burst runs, is kept
and handled when that burst ends: 4000/4001 fail the join with that reason, any other close starts the reconnect loop
once the session is running. (Before 2026-12-08 every client ignored it, and the session looked joined but was
offline.)

1. The client marks itself reconnecting:
   - Windows (0.4.0, C-19.3): the top bar's status `Reconnecting… (playback continues)`, `Reconnecting…` (caution
     colour) in the room pill with an amber dot (`MainWindow.Chrome.cs:139-143`, `MainWindow.xaml` `ReconnectingText`),
     and the sync overlay's hint `Reconnecting… (playback continues)` shown even with the sync details off, kept on
     every tick (`MainWindow.xaml.cs:338-345`); the overlay and the pill are over the video in fullscreen too. Before
     0.4.0 the overlay title was set once and the
     next sync tick overwrote it;
   - web top bar: `Reconnecting…` (warning colour).
2. Playback continues on the last anchor; the engine keeps correcting locally. Status reports and periodic clock
   re-syncs are not sent. Commands sent meanwhile are dropped silently (sending needs an open socket).
3. Attempts wait 300 ms, 1 s, 2 s, 3 s, then 5 s each, until 60 s have passed since the drop. Each attempt opens a
   new socket to the current code and sends `hello` without password or claim (the theatre knows the key). It waits
   up to 10 s for `welcome`.
4. Success: the welcome snapshot replaces all state (viewers, roles, playlist, chat history, subtitles, hold, ready
   check, item, anchor). The status is cleared. A full 8-sample clock burst runs on both clients (`ScreenSession.cs:264`,
`session.ts:311`).
5. A rejection with a code (`banned`, `full`, `closed`…), or (Windows, Android) an HTTP 404 on the upgrade, ends the
   session at once ([§14](#14-how-a-session-ends)). The session reports its end once (Windows used to report a refused
   reconnect twice, from the socket's 4001 close and from the failed attempt; fixed 2026-12-08). Browsers hide the upgrade status, so the web asks `/resolve/<code>` after a
   failed attempt; a 404 there ends the session as `closed`.

   "The current code" is `screen.code` as the theatre last sent it. For a viewer without `screen.invite` that can be a
   **retired** code after a regeneration (C-6.11): the WebSocket route still takes it for members, so the reconnect
   works. (`/resolve` doesn't take retired codes, so the web's check in step 5 runs only after an attempt failed
   without an answer; a member's attempt through a retired code gets its `welcome`.)
6. After 60 s: both clients end with `couldn't reconnect (<last error>)`, shown as
   `The connection to the screen dropped and couldn't be restored within a minute.` ([§14](#14-how-a-session-ends)).

**On the theatre** (`screen.ts:1184-1196`, `:259-289`): a dropped viewer is kept as "away" for 60 s. It is listed with
`connected: false`, keeps its seat, roles and membership, and is not counted in the lobby's viewer number. When it
returns within 60 s there is no `joined` line. After 60 s it is removed and `<name> left` is posted. If the host drops,
the top co-host present becomes acting host ([[Reference-People-and-Roles]]).

**Sleep, lock and frozen tabs:** an engine tick more than 3 s late runs a full 8-sample clock burst if the socket
survived (`ScreenSession.cs:615-622`, `session.ts:500-505`); see [[Reference-Sync]].

---

## 16. Screen lifecycle on the theatre

`kino/theatre/src/screen.ts:32-46`, `:259-304`, `:1077-1111`. One alarm covers every deadline.

| Condition | Result |
|---|---|
| No connected socket for 5 min (also from creation if nobody joins) | Close, reason `screen closed`. Viewers in their 60 s grace do not count as connected. |
| Owner and every co-host not connected for 15 min | Close, reason `the host has left, so the screen closed`. Counting starts when the last of them disconnects; viewers may still be there. |
| Owner sends `screen.close` | Close at once, reason `the host closed the screen`. |
| Away viewer's 60 s grace ends | Removed from the list; `<name> left`. |

Closing: every connected socket gets `error { code: "closed", message: <reason> }` and close 4001; the lobby entry is
removed (the code is free again); the alarm and all storage are deleted.

---

## 17. Update checks and the in-app updater

| | Windows | Web |
|---|---|---|
| What is checked | GitHub `releases/latest` of `Sriharan-S/kino-enhanced-windows` (drafts and pre-releases ignored; semantic-version comparison; a release beats its own pre-releases) (`kino-enhanced-windows/src/Kino.Core/Updates.cs`). | `/version.json` of the deployed site, `{ commit }`, compared with this build's commit. Never in a `dev` build (`kino-enhanced-web/src/core/version.ts`). |
| When | 5 s after the window loads, then every 6 h while Kino runs, if `checkForUpdates` is true in `<DataRoot>\settings.json` (default true; shared by all profiles). Also on demand: `Check for updates` beside the version line under the create form (`MainWindow.Updates.cs`). **One check at a time (0.6.2):** every check, the automatic ones too, shows in `Check for updates` (a ring and `Checking…`, not clickable meanwhile); a click while one runs is answered by that one, as a manual check. | Every 10 min while the page is visible, and each time it becomes visible again; stops after the first hit. |
| Notice | The lobby's right column, top: an informational bar `Kino <new> is available`, message `You have <current>.`, button `Update` (opens the pop-up below), closable. The version line becomes `Kino <current> · <new> available`. | A bar fixed at the top centre, in the lobby and in a screen: `A new version of Kino is out.` with `Reload` and `Later`. Reload leaves the screen first; the address then rejoins it. It never reloads by itself. |
| Pop-up | See [below](#windows-update-pop-up). Automatically only on the lobby page and outside a screen (never over a film), once per version per launch, and never for a version the user skipped. **Windows 0.6.0** (owner 2026-12-13, `UpdatePrompt`, unit `PlayerRulesTests`): only on the home page, outside a screen, with nothing playing alone behind it, and with no other dialog open; an update found while watching waits and pops up when the home page shows (checked when it opens and on each 200 ms chrome tick there). If the automatic offer is open when the home page goes (a file opened from Explorer, a screen joined), it closes and is offered again on the home page. Check for updates and the notice's Update always show it. | None: the bar is the pop-up (a reload is the whole update). |
| Failure | Automatic checks: silent. `Check for updates`: the bar says `Couldn't check for updates` / `Check your connection and try again.` (warning), or `Kino is up to date` / `You have the latest version, <v>.` (success). While checking, the link reads `Checking…` and is disabled. | Silent. |

### Windows update pop-up

A `ContentDialog` (it can only show on a page that hides the video window, so the lobby is shown first):

| Part | Text |
|---|---|
| Title | `Kino <new> is available` |
| Body | `You have <current>.`; then `What's new` (BodyStrong) over the release notes as plain text in a scroll area (max height 260; Markdown marks removed, bullets as `•`, links as their text, at most 4000 characters, selectable). |
| Extra lines | `Updating leaves the screen you're in.` when in a screen. If this copy can't update itself: `This release has no file for this copy of Kino; download it from the release page.` or `Kino's folder can't be written to, so this copy can't update itself; download it from the release page.` |
| Buttons | `Update now` (default; `Open release page` when it can't update itself) · `Skip this version` (automatic pop-up only; saves `skippedVersion` in `settings.json`; the lobby bar still offers it) · `Later` |

**Update now** opens a second dialog, `Updating to Kino <new>`: `Downloading… <n>%` over a progress bar, and
`Cancel` (cancels the download; nothing is changed). Then, without a Cancel button: installed copies say
`Starting the installer… Kino will close and start again.`, portable copies `Restarting Kino…`. Kino leaves the
screen it's in, starts the update and closes.

Rules (`kino-enhanced-windows/src/Kino.Core/Updater.cs`):

1. **Which file:** this copy's edition and architecture: `Kino-Setup-<arch>.exe` when installed,
   `Kino-Portable-<arch>.zip` when portable (a `portable` file next to `Kino.exe`); `<arch>` is the process's
   architecture: `x64`, `x86` or `arm64`.
2. **Where from:** only `https://github.com/Sriharan-S/kino-enhanced-windows/releases/download/…` (https, default port,
   no user info); GitHub's redirect to its storage is followed.
3. **Checked:** the release must carry `SHA256SUMS.txt` listing the file (`<64 hex>  <name>`, or `*<name>`); the
   download's SHA-256 must match, otherwise it is deleted and nothing runs. Code signing will be checked too once
   releases are signed.
4. **Download:** to `%TEMP%\Kino-Update\` (`<name>.part` until checked); a download that receives nothing for 30 s
   fails. That folder is emptied at the next start.
5. **Installed copies:** the installer runs with `/SILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /UPDATE=1`.
   It installs over the same folder, in the same per-user or all-users mode (Windows asks for admin rights only for
   an all-users install), and its `[Run]` entry starts Kino again when `/UPDATE=1` is given in a silent install
   (`installer/Kino.iss`, `IsInAppUpdate`). The first release with this entry is the first that restarts itself.
6. **Portable copies:** only if Kino's folder can be written to. The zip is unpacked to `%TEMP%\Kino-Update\staging`
   and a hidden PowerShell script waits (up to 60 s) for Kino to exit, copies the new files over Kino's folder with
   `robocopy /E` (retrying locked files up to 30 times, 1 s apart; never `/MIR`, so `Data\` is kept), and starts
   Kino again. If the copy fails it writes `<DataRoot>\update-failed.txt`; at the next start the lobby bar says
   `The update couldn't be finished` / `Kino's files couldn't be replaced. Download the new version from the release
   page.` with `Open release page` (warning).
7. **Failure:** a dialog `Couldn't update Kino` with the reason and `You can also download the new version from the
   release page.`, buttons `Open release page` and `Close`. Reasons: no file or no checksums in the release, a
   link outside the release page, a connection problem (`Couldn't download the update. Check your connection and try
   again.`) or a 30 s stall, a refusal (`Couldn't download the update: the server answered <code>.`, and for 403
   ` (blocked; a firewall or proxy on this network may not allow GitHub downloads)` before the full stop), a checksum
   mismatch, the installer or script couldn't start.
8. **After an update:** `settings.json` keeps `lastVersion`; when a newer version starts, the lobby bar says
   `Kino updated to <v>` / `You had <old>.` with `What's new` (the release page of that tag), once.
9. **Diagnostics** log `update` lines: the check's result, the download and apply, a cancel or a failure.
10. **Tests:** `KINO_UPDATE_AS=<version>` makes the check compare as if Kino were that version, so a build can
    update to the current release.

A new platform: use the store's or package manager's updates where there is one (Play Store; Flatpak or a distro
package on Linux) and show only a notice; a self-updating build must keep rules 2 and 3 (its own release page only,
checksum or signature checked before anything runs).

**Web About dialog** (from the lobby footer; `kino-enhanced-web/src/ui/About.tsx`). Title `About Kino`. Top to bottom:

1. `Kino for the web, version <v>`, followed by ` (<commit link>, <yyyy-mm-dd>)` outside dev builds.
2. The licence line (`GNU GPL, version 3 or later`), links to the source (`kino-enhanced-web`) and to the theatres
   and docs (`kino-enhanced`), and `What's new` (the changelog).
3. `Stays on this device`, then `Shared with the theatre and your screen`, each with a short paragraph.
4. `Credits`.
5. `Close`.

---

### 17a. Android (2026-12-08)

`kino-enhanced-android`: `core/.../updates/Updates.kt`, `Updater.kt` (ported from Windows with its tests);
`app/.../update/UpdateController.kt`, `ApkInstaller.kt`; `ui/lobby/UpdateUi.kt`.

- **Source:** GitHub releases of `Sriharan-S/kino-enhanced-android` (`releases/latest`, `User-Agent: Kino/<version>`);
  the version is the app's `versionName` (`kinoVersion` in `gradle.properties`). Only that repository's
  `/releases/download/` links are trusted; the file must match `SHA256SUMS.txt`.
- **Links for people (0.4.1):** never github.com. Every button that sends someone to a page (`Open download page`,
  `Get Kino`, `What's new` without notes) opens Kino's download page, `https://kino.sriharan.me/download#android`
  (`Updates.DOWNLOAD_PAGE`); kino.sriharan.me has no release-notes page, so the notes are shown in Kino itself. The
  app still talks to GitHub's API and downloads the APK from the release (as before), but never opens a GitHub page.
- **Which file:** `Kino-<version>-<abi>.apk` for the first entry of `Build.SUPPORTED_ABIS` the release carries
  (arm64-v8a, armeabi-v7a, x86_64, x86). None: `This release has no file for this device; download it from Kino's
  download page.` with `Open download page` instead of `Update now`.
- **When:** 5 s after start and every 6 h while Kino runs; failed automatic checks are silent. The dialog is offered only
  while the lobby is shown (never in a screen or over a join), once per version per launch, never for a skipped
  version. The lobby card `Kino <v> is available` / `You have <current>.` / `Update`; the footer `Kino <current>` (with
  ` · <v> available`) and `Check for updates` (`Checking…` while it runs). A manual check opens the dialog without
  `Skip this version`, or says `Kino is up to date` / `You have the latest version, <v>.` or `Couldn't check for updates`
  / `Check your connection and try again.`.
- **Dialog:** notes as plain text (selectable, 260 dp scroll); `Skip this version` · `Later` · `Update now`. Without
  permission to install apps, `Allow Kino to install updates` explains it and opens
  `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` for Kino (`Open settings` / `Cancel`); back in Kino with it allowed,
  the download starts by itself. `Updating to Kino <v>` with `Downloading… n%` and Cancel (Back cancels too), into
  `cacheDir/updates/` (`.part` until checked; emptied at the next start; a 30 s stall stops it). Then a
  `PackageInstaller` session (`REQUEST_INSTALL_PACKAGES`) committed to the non-exported `.update.UpdateReceiver`,
  which starts Android's confirmation: `Confirm the update when Android asks. Kino closes while it installs; open it
  again afterwards.` (Android doesn't restart the app.) Failures say why (`There isn't enough free space…`,
  `…it may be signed differently (as test builds are).`, `The update doesn't work on this device.`, …), then
  `You can also download the new version from Kino's download page.`, with `Open download page` and `Close`
  (0.4.1; it was `Open release page`, a GitHub page). Windows' download error texts are kept word for word.
- **After an update:** `Kino updated to <v>` / `You had <old>.` / `What's new` once (not on a first run). Since 0.4.1
  `What's new` shows this version's release notes in Kino: the release of tag `v<version>` is fetched once at start
  (`api.github.com/repos/…/releases/tags/v<version>`, `Updates.release`), its notes made plain text as in the update
  dialog, and the dialog `What's new in Kino <v>` shows them (selectable, 360 dp scroll, `Close`;
  `UpdateDialog.Notes`, `UpdateController.whatsNew`). Without notes (no answer, none written) it opens the download
  page instead.
- **Stored:** SharedPreferences `kino`, keys `skippedVersion` and `lastVersion` (shared by every profile). No
  `checkForUpdates` switch.
- **`update_required`** (C-19.5, 2026-12-09; `UpdateController.updateRequired`, called by `LobbyViewModel` when a join
  or create fails with it and by `ScreenController` when a screen ends with it). The lobby's message card keeps
  Windows' text (join: `This version of Kino is too old for that theatre. Please update.`; session end: `This version
  of Kino is too old for the theatre. Download the latest version.`) and the update card above it says `Update Kino to
  join` / `That theatre needs a newer version than <current>. Kino <v> is ready to install.` with **Update** (the
  update dialog, without `Skip this version`). With no newer release known yet a check starts at once; until it finds
  one the card reads `That theatre needs a newer version than <current>.` with **Get Kino**, which opens
  `https://kino.sriharan.me/download#android`. Once a release is known the dialog opens by itself in the lobby (also
  for a skipped version, and after the screen has been left). Dismissing the card ends this.

## 18. Constants

| Constant | Value | Where |
|---|---|---|
| Device secret | 32 bytes | both clients |
| Display name | 1–32 after cleaning | `protocol.ts:12` |
| Screen name | 1–64 | `protocol.ts:13` |
| Password | 1–128 | `protocol.ts:16` |
| Max viewers | default 10, range 2–25 | `protocol.ts:18-19` |
| Code | 6 chars, Crockford base32 without I L O U | `crypto.ts:19-26` |
| Code allocation tries | 8 | `index.ts:130`, `screen.ts:813` |
| Screen creations | 30 per 10 min per address per theatre | `ratelimit.ts:8` |
| Wrong passwords | 5 per key per 60 s; 30 per screen per 60 s | `screen.ts:44-46` |
| Reconnect grace (theatre) | 60 s | `screen.ts:42` |
| Reconnect window (clients) | 60 s | `ScreenSession.cs:16`, `session.ts:31` |
| Reconnect delays | 300 ms, 1 s, 2 s, 3 s, 5 s (then 5 s) | `ScreenSession.cs:18-19`, `session.ts:32` |
| Welcome wait | 10 s | `ScreenSession.cs:204`, `session.ts:219` |
| Empty screen close | 5 min | `screen.ts:33` |
| Host and co-hosts absent close | 15 min | `screen.ts:37` |
| Per-theatre request timeout (probe, lobby, resolve) | 3 s | `TheatreNetwork.cs:31`, `net.ts:184` |
| Directory fetch timeout | Windows 10 s, web 4 s | `MainWindow.Lobby.cs:16`, `net.ts:66` |
| Lobby auto-refresh | 15 s | `MainWindow.Lobby.cs:18`, `Lobby.tsx:19` |
| Probe max age before create | 60 s (Windows only) | `MainWindow.Lobby.cs:17` |
| Lobby listing cap | 200 per theatre | `lobby.ts:107` |
| Tab presence wait (web) | 200 ms | `tabs.ts:3` |
| Remembered member screens (web) | 100 | `App.tsx:39` |
| Single-instance connect timeout (Windows) | 300 ms | `SingleInstance.cs:35` |
| Update check | Windows once, 5 s after start; web every 10 min | `MainWindow.Updates.cs:15`, `version.ts:11` |
| Code box max length | 300 | `MainWindow.xaml:374`, `Lobby.tsx:146` |

---

## 19. Differences from the spec

Items where [[docs]] says something other than the code.

1. ~~**§4.3 `/info` fields.**~~ Resolved 2026-12-09: the spec lists the real fields, and the theatre reports
   `degraded` and `quota_exhausted` (§3.2).
2. **§4.4 Quota awareness.** A theatre is "unavailable" when its `/info` probe fails, is incompatible, or its
   `status` isn't `ok` (since 2026-12-09 the theatre reports quota trouble there). The spec's "the client suggests the
   healthy theatre with the lowest latency" is implemented as `Fastest` / `Automatic`.
3. **§5 Display name.** The theatre also strips control characters and collapses inner whitespace. The web client only
   trims. Windows joins as `Viewer` when the name is empty; the web asks for a name.
4. ~~**§6.1 Max viewers**~~ Resolved 2026-12-09: the spec gives 2–25 and the password's 1–128.
5. ~~**§6.4 Join check order.**~~ Resolved 2026-12-09: the spec now has the theatre's order (password before capacity,
   so only those with the password learn that a private screen is full; the owner never refused for capacity; held
   seats count).
6. ~~**§6.5 Empty screen.**~~ Resolved 2026-12-09: the spec says "no viewer connected" and that the reconnect grace
   doesn't count.
7. **§8.1 `screen.invite`** is described as "View and regenerate the screen code/link". Resolved for the theatre and
   the web on 2026-12-09 (C-6.11): only holders get the current code and see the invite UI. A viewer without it still
   has the code they connected with (they need it to reconnect), but never a newer one. Windows does the same from 0.4.0,
   Android from 0.4.1.
8. **§10.2 Listing fields.** "Currently playing title (optional, host setting)": the theatre and the web have it since
   2026-12-09 (C-4.8, `showNowPlaying`, off by default, public screens only), Windows from 0.4.0, Android from 0.4.1.
   Windows also shows the code in each row; the web does not.
9. ~~**§10.4 Ping.**~~ Resolved in Windows 0.4.0: it pings each time the lobby page opens, as the spec and the web (and
   before creating if the last ping is older than 60 s).
10. ~~**§11 Web link**~~ Resolved 2026-12-09: the spec gives `https://kino.sriharan.me/join#<theatreId>/<code>`.
11. ~~**§11 Brute-force protection**~~ Resolved 2026-12-09: the spec has both limits and says the owner and members
    are never asked.
12. **§12 Latency bands.** Windows puts exactly 100 ms in the green band (≤ 100); the web and the spec put it in yellow
    (< 100 is green).
13. **§19b Windows update check** runs 5 s after start and can be turned off with `checkForUpdates` in
    `settings.json`; the spec says "at launch".
14. **§21.1 `?profile=`** gives a separate device identity only. On the web, the name (`kino.name`), the member list
    (`kino.member`) and the settings are shared by all profiles of the browser. Android keeps them per profile, as
    Windows, but runs one profile at a time ([§1](#1-device-identity)).

---

## 20. Known bugs and inconsistencies

Found by reading the code; none of these were reproduced by running the apps.

1. ~~**Windows incompatible-theatre text.**~~ Fixed in 0.4.0 (C-4.3, C-4.4): Create and the strip say why (`needs a
   newer version of Kino (check for updates)`, [§3.2](#32-probes)), and the strip follows `/info` health. It was: an
   incompatible theatre (protocol mismatch, status `ok`) showed tooltip `ok`.
   Creating on it gave `<Name> is unavailable right now (ok).`, and the Windows
   theatre strip showed such a theatre as available, because the strip reflected `/lobby` only.
2. **Viewer count differs.** Windows counts viewers in their reconnect grace (`MainWindow.Chrome.cs:113`); the web
   counts connected viewers only (`kino-enhanced-web/src/ui/ScreenView.tsx:215`).
3. **Web lobby row click on a screen that has gone** just refreshes the lobby silently (`kino-enhanced-web/src/ui/Lobby.tsx:97`);
   Windows says `“<name>” has closed.` and refreshes.
4. **Invite fallback differs.** An invite whose screen isn't on the named theatre: Windows reports the invite as
   expired; the web searches all theatres (`MainWindow.Screen.cs:189-193` vs `App.tsx:203-210`).
5. **Lobby "full" can be wrong.** The lobby's viewer number excludes viewers in their grace, but capacity includes
   their seats. A screen listed as `9/10` can still refuse a join with `full`. Conversely, Windows blocks a lobby
   click on a full screen even for its owner, whom the theatre would let in.
6. **Reconnect after a new code.** Reconnect uses the code the client last knew. If the code is regenerated while a
   viewer is disconnected, its reconnects hit a 404 and it is told the screen has closed. This follows from the code
   (`ScreenSession.cs:194`, `session.ts:212`); it was not tested.
7. **The web builds broken links for `?theatre=` overrides.** The theatre id is `local`, which no other client knows;
   Windows hides links for its `custom` theatre.
8. **The `/join` page rejects upper-case theatre ids**, while both clients accept and lower-case them
   (`kino/directory/public/join.html:47`).
9. ~~**Windows `Reconnecting…` overlay title**~~ Fixed in 0.4.0 (C-19.3): the overlay keeps it on every tick, and the
   room pill says it too. It was overwritten by the next sync tick, so only the top-bar text stayed
   visible (`MainWindow.xaml.cs:193`, `:328`).

Fixed on 2026-12-03:

- Create password not trimmed: `POST /screens` now trims it (`kino/theatre/src/index.ts:114-118`).
- Windows sent an empty password: it now says `Enter the password.` instead (`MainWindow.Lobby.cs:302-308`).
- Windows always asked for the password again: it now remembers joined and created screens (`LocalPrefs.JoinedScreens`, [§9.5](#95-passwords-and-members)).
- Windows raw HTTP errors: the theatre's message is shown as a sentence ([§9.6](#96-join-error-texts)).
- Windows settings edits lost on a `screen` update: kept unless the form is unchanged ([§13.1](#131-windows-invite-and-settings-page)).
- Raw reconnect reason on the web: it now shows the Windows sentence (`kino-enhanced-web/src/ui/common.tsx:46`).
- Web lobby row click with no error path: a failed resolve now goes through the code box's path (`Lobby.tsx:97-100`).
- Web create to an unusable theatre: `Automatic` now waits for the probes (`Checking theatres…`, [§7.2](#72-web-create-dialog)).

**Android 0.5.0 lobby buttons** (`LobbyScreen.kt`, `BusyLabel.kt`; Robolectric `LobbyAndLinksTest`): as Windows 0.6.1,
each screen row has its own **Join** button (the row no longer joins on a tap); while it joins it shows a small
spinner and `Joining…`, the other Join buttons wait, and a failure shows under that row. Create and Join with a code
show `Creating…` / `Joining…` with a spinner in the button; Check for updates and Match my files… show a spinner; the
automatic update check also counts as checking, so two checks never run at once (Windows 0.6.2).
