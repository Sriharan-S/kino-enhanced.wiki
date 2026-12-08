# Roadmap

Where Kino Enhanced is and what comes next. Behaviour is specified in [[docs]]. The detail lives in the repos:

- **[Master roadmap](https://github.com/Sriharan-S/kino-enhanced/blob/main/ROADMAP.md)**: every feature in phases,
  broken into tasks with acceptance criteria and a status per platform (Theatre, Windows, Web, Android, Linux).
- **[Windows roadmap](https://github.com/Sriharan-S/kino-enhanced-windows/blob/main/ROADMAP.md)**: the Windows
  checklist, where each task lives in the code, and what to fix first.
- **[Web roadmap](https://github.com/Sriharan-S/kino-enhanced-web/blob/main/ROADMAP.md)**: the web checklist, the gap
  audit against the Windows app, and the order of work.

## Done

### Theatres (backend)
- Cloudflare Workers and Durable Objects on the free plan, deployed to separate accounts: **Aurora** and **Nova**.
- Theatre list (`servers.json`), join page, download page and the downloads themselves (`/get/`) served from the
  directory site, kino.sriharan.me.
- Everything in the spec's protocol (§19): screens, sync anchors, roles and permissions, handover, moderation, playlists,
  chat, subtitles, buffering policy, ready checks, reconnect grace, abuse limits.
- CI: unit tests and an end-to-end smoke test on every push.

### Windows 0.1 ([release](https://github.com/Sriharan-S/kino-enhanced-windows/releases/latest))
- The spec's features, built on WinUI 3 and libmpv; the Windows roadmap lists the gaps the audit found.
- Installer (per user, no admin, uninstaller) and portable editions for x64, x86 and ARM64.
- Tagged releases built by GitHub Actions, with an in-app update notice.

## In progress

### Android 0.1 ([`kino-enhanced-android`](https://github.com/Sriharan-S/kino-enhanced-android), [download](https://kino.sriharan.me/download#android))
Kotlin, Jetpack Compose and libmpv, Android 8 and later. Released 2026-12-08 as 0.1.0: one signed APK per processor
type, from kino.sriharan.me, with in-app updates. Done: the core (protocol, clock sync, sync engine, with the Windows
tests), the lobby, the screen (player, fullscreen, in the background with a media notification), invites and App
Links, chat with GIFs, subtitles, audio and picture, people and roles. Next, one after another: YouTube, "Add a
link", folders and "Match my files", resume positions and watching alone, diagnostics and About, touch gestures and
keyboard shortcuts, device tests against a theatre in CI. Tested in CI (unit, screenshot, emulator and live theatre
tests), not yet on a phone by hand.

### Player controls (Windows and Web done)
The owner moved these ahead of the rest (2026-12-01): a new player layout with icons (title, viewers, screen, ping and
theatre on top; seek bar with chapters and hh:mm:ss times; play/pause, 10 s back and forward, previous, next, volume;
audio track, subtitles, chat, playlist, picture and sound, fullscreen), controls that fade in fullscreen and take the
pointer with them, an arrow pointer over the video in a window, and keyboard shortcuts that work whatever has focus.
Windows and the web both have all of it (the web without chapter marks, audio track or subtitle choice yet); Windows
waits for a check by hand. See [[docs]] §15.4.

### Windows code signing
Releases will be signed through **SignPath Foundation** (free for open-source projects; Kino is GPL-3.0). The release
pipeline already signs automatically once the SignPath project is approved and configured. Until then, SmartScreen asks
first-time users to confirm.

### Web client ([`kino-enhanced-web`](https://github.com/Sriharan-S/kino-enhanced-web), live at <https://app.kino.sriharan.me>)
A browser client, so people can join a screen without installing anything. Done: tooling and hosting; protocol client,
clock sync and the sync engine (the same algorithm and tests as Windows); HTML5 player with local files and links;
lobby, create, join and invites; playlist and file matching; chat and reactions; screen settings and ready checks;
viewers, co-hosts, roles and moderation; the player controls above; playlist parity; YouTube (through YouTube's
official player); subtitles (SRT, WebVTT, ASS/SSA, drawn by Kino); picture settings (zoom with pan, aspect, fit,
remembered as defaults or per file); keeping the display awake while playing; a warning, when a file is offered,
that names a container or codec this browser can't play; About, an update notice and a changelog; resume positions
(offered in a screen); watching a file or link alone, outside a screen, with resume (a file opened first becomes a new
screen's first item); lint and protocol contract tests in CI. Next: platform work (see the Web roadmap); remuxing MKV for
other browsers and decoding AC-3/DTS in the page are large and wait. Volume boost waits: once a video goes through the browser's audio
processing it can't leave it, so a later link from a site without CORS would play silent.

Tested: two browsers in one screen on Aurora stay within a few milliseconds through play, seek and pause.

## Next
- **Design direction (owner, 2026-12-03):** the web follows Material 3 Expressive, like the website; Windows keeps native
  WinUI 3 controls. The side panel (Viewers / Playlist / Chat) gets a planned relayout, collapsible on the web. At the
  final production release only the media, controls and interactions are on by default (no connection overlay).
- **Cross-platform test:** every platform in the same screen (Windows and Web first). Open: a reported jump to 0:00
  on the other platform's viewers (web host → Windows viewer, and the other way round); a diagnostics log from each
  device in such a screen is needed (see [[docs]] §18a).

## Later / to be planned
- **User-added theatres** (anyone deploys their own theatre and adds it by URL).
- **More theatres** as usage grows (Orion, Lyra, Vega, Polaris), each on its own free account.
- **Own YouTube player** (yt-dlp + libmpv on Windows): not yet planned; the official YouTube player stays the plan.

## On hold
- **Linux** (C++ / Qt 6 + libmpv)

## Last: Layout and Design Language rework
One design language for every distribution (Windows, Web, Android, Linux): a UI audit, design principles, "Sky & stars"
tokens (colour, type, spacing, radius, elevation, motion), icons, a component library, layouts for desktop, browser,
phone and tablet, a redesign of every screen, WCAG 2.2 AA accessibility, localisation readiness, visual regression and
usability testing, and a staged rollout.

**Gated:** it starts only after every feature is complete and tested on every platform, including Android and Linux.
The player icons and layout were pulled forward at the owner's request (above); the rest waits for the gate.
