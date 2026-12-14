# Kino Enhanced Wiki

Kino Enhanced is a cross-platform synced media player. Viewers sync playback; nothing is streamed.

- **[[docs]]**: the full product and technical specification (scope, architecture and how every part works)
- **[[Roadmap]]**: what is done, in progress and next
- **[[Porting-Guide]]**: building a new client (Android, Linux): what a platform must provide, the order of work, the tests to pass
- **Reference** (every rule as built, with constants, texts, layouts and where Windows and the web differ):
  [[Reference-Protocol]] · [[Reference-Sync]] · [[Reference-Lobby-and-Screens]] · [[Reference-Player-Layout]] ·
  [[Reference-Playlist-and-Media]] · [[Reference-People-and-Roles]] · [[Reference-Chat-and-Notices]] ·
  [[Reference-Subtitles-View-and-Storage]] · [[Reference-Android-Design]]
- **[Website](https://kino.sriharan.me)** · **[Download Kino for Windows](https://kino.sriharan.me/download#windows)** · **[Download Kino for Android](https://kino.sriharan.me/download#android)** · **[use it in your browser](https://app.kino.sriharan.me)**
- **[Roadmap and checklist](https://github.com/Sriharan-S/kino-enhanced/blob/main/ROADMAP.md)**: progress tracking (with the [Windows](https://github.com/Sriharan-S/kino-enhanced-windows/blob/main/ROADMAP.md) and [Web](https://github.com/Sriharan-S/kino-enhanced-web/blob/main/ROADMAP.md) checklists; Android's column is in the master roadmap)

| Term | Meaning |
|---|---|
| Theatre | A server (Cloudflare Worker) |
| Screen | A room inside a theatre |
| Host / Co-host | The screen's owner / their stand-in |
| Viewer | Anyone in a screen |
