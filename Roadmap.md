# Roadmap

Where Kino Enhanced is and what comes next. Task-level progress is tracked in the
[README checklist](https://github.com/Sriharan-S/kino-enhanced#todo); behaviour is specified in [[docs]].

## Done

### Theatres (backend)
- Cloudflare Workers and Durable Objects on the free plan, deployed to separate accounts: **Aurora** and **Nova**.
- Theatre list (`servers.json`), join page and download page served from the directory site.
- Everything in the spec's protocol (§19): screens, sync anchors, roles and permissions, handover, moderation, playlists,
  chat, subtitles, buffering policy, ready checks, reconnect grace, abuse limits.
- CI: unit tests and an end-to-end smoke test on every push.

### Windows 0.1 ([release](https://github.com/Sriharan-S/kino-enhanced-windows/releases/latest))
- Every feature in the spec, built on WinUI 3 and libmpv.
- Installer (per user, no admin, uninstaller) and portable editions for x64, x86 and ARM64.
- Tagged releases built by GitHub Actions, with an in-app update notice.

## In progress

### Windows code signing
Releases will be signed through **SignPath Foundation** (free for open-source projects; Kino is GPL-3.0). The release
pipeline already signs automatically once the SignPath project is approved and configured. Until then, SmartScreen asks
first-time users to confirm.

### Web client ([`kino-enhanced-web`](https://github.com/Sriharan-S/kino-enhanced-web), live at <https://kino-web.srie.workers.dev>)
A browser client, so people can join a screen without installing anything (README section 18):
1. ✅ Tooling and hosting (Vite + TypeScript + React; static files on Cloudflare, free)
2. ✅ Protocol client, clock sync and the sync engine (the same algorithm and tests as Windows)
3. ✅ HTML5 player with local files and links; lobby, create, join, invites (the invite page offers the browser too)
4. ✅ Playlist and file matching · ⬜ YouTube, chat and GIFs
5. ⬜ Roles, moderation and settings; subtitles; picture and sound options
6. ⬜ Formats browsers can't play natively (MKV, AC-3, …): remuxing and WebCodecs where possible

Tested: two browsers in one screen on Aurora stay within a few milliseconds through play, seek and pause.

## Next
- **Cross-platform test:** Windows and Web viewers in the same screen.
- **More theatres** as usage grows (Orion, Lyra, Vega, Polaris), each on its own free account.

## On hold
- **Android** (Kotlin / Compose + libmpv)
- **Linux** (C++ / Qt 6 + libmpv)
- **User-added theatres** (anyone deploys their own theatre and adds it by URL)
