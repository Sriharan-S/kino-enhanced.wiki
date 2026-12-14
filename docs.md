# Kino Enhanced — Product & Technical Specification

> This page is the **scope**: what Kino Enhanced has and how each part works.
> Progress tracking lives in the [roadmap](https://github.com/Sriharan-S/kino-enhanced/blob/main/ROADMAP.md) (`ROADMAP.md` in the main repo; see also [[Roadmap]]), not here.
> Values marked *(tunable)* are starting points that will be adjusted during testing.

## Contents

1. [Overview & Principles](#1-overview--principles)
2. [Glossary](#2-glossary)
3. [System Architecture](#3-system-architecture)
4. [Theatres (Servers)](#4-theatres-servers)
5. [Identity (No Accounts)](#5-identity-no-accounts)
6. [Screens (Rooms)](#6-screens-rooms)
7. [Host, Co-host & Handover](#7-host-co-host--handover)
8. [Roles & Permissions](#8-roles--permissions)
9. [Moderation](#9-moderation)
10. [Lobby](#10-lobby)
11. [Invites & Private Screens](#11-invites--private-screens)
12. [Device & Latency Visibility](#12-device--latency-visibility)
13. [Media & Playlists](#13-media--playlists)
14. [Sync Engine](#14-sync-engine)
15. [Media Player](#15-media-player)
16. [Viewer Customisation (Local Only)](#16-viewer-customisation-local-only)
17. [Subtitles](#17-subtitles)
18. [Chat, Reactions & GIFs](#18-chat-reactions--gifs)
19. [Protocol](#19-protocol)
20. [Free-Tier Budget](#20-free-tier-budget)
21. [Platforms](#21-platforms)
22. [Limits & Constants](#22-limits--constants)

---

## 1. Overview & Principles

Kino Enhanced is a cross-platform **synced media player** for two or more people.

| Principle | Meaning |
|---|---|
| **Sync, never stream** | Only playback state, time and small metadata go over the network. Every viewer plays their **own copy** of the media. |
| **Cloudflare only, free only** | The only backend is Cloudflare Workers and Durable Objects on the free plan. The web client and the config (`servers.json`, with the website) are static-assets Workers ([§4.2](#42-discovery-serversjson), [§21.1](#211-web-client)). Nothing else is hosted. |
| **Native per platform** | Each platform has its own optimised native client and its own repo. Windows comes first. |
| **No accounts** | Viewers pick a display name. Identity is a device-held secret. |
| **Personal stays personal** | Viewing preferences (zoom, volume, subtitle style, …) never leave the device. |
| **Seamless sync** | Corrections are invisible: gentle speed changes instead of jumps whenever possible. |

---

## 2. Glossary

| Term | Meaning |
|---|---|
| **Theatre** | A **server**: one Cloudflare Worker deployment, on any of several Cloudflare accounts. Each theatre has a unique name (e.g. *Aurora*). |
| **Screen** | A **room** inside a theatre, where a group watches together. |
| **Host** | The owner of a screen, who has full control. |
| **Co-host** | A trusted viewer appointed by the host. Takes control while the host is away. |
| **Viewer** | Anyone in a screen, the host included. |
| **Anchor** | The authoritative playback reference: *"item X was at position P, playing at rate R, at theatre time T"*. |
| **Drift** | How far a viewer's actual position is from where the anchor says it should be. |
| **Device token** | A random secret generated and kept on the device. It is the viewer's identity. |
| **Screen code** | A short shareable code used to join a screen. It is not the internal ID. |

---

## 3. System Architecture

```
          ┌──────────── servers.json (static-assets Worker) ────────────────┐
          │  list of theatres: id, name, url                                │
          └─────────────────────────────────────────────────────────────────┘
                     │ fetched at startup (fallback: list bundled in app)
                     ▼
 ┌─────────────┐   HTTPS (lobby, info)     ┌──────────────────────────────────┐
 │   Client    │ ────────────────────────▶ │ Theatre "Aurora" (Worker, acct A)│
 │ (Windows /  │                           │  ├─ Lobby DO (screen listings)   │
 │  Linux /    │   WebSocket (per screen)  │  └─ Screen DO × N (one/screen)   │
 │  Android /  │ ════════════════════════▶ └──────────────────────────────────┘
 │  Web)       │                           ┌──────────────────────────────────┐
 │             │ ────────────────────────▶ │ Theatre "Borealis" (acct B) ...  │
 └─────────────┘                           └──────────────────────────────────┘
```

### 3.1 Repositories

| Repo | Contents | Status |
|---|---|---|
| `kino-enhanced` | Theatre Worker code, **protocol spec**, docs, the roadmap (`ROADMAP.md`) | Active |
| `kino-enhanced-windows` | Windows client | Active |
| `kino-enhanced-linux` | Linux client | On hold |
| `kino-enhanced-android` | Android client | Active (0.1.0 released 2026-12-08) |
| `kino-enhanced-web` | Web client | Active (live at <https://app.kino.sriharan.me>) |

The **protocol spec** in `kino-enhanced` is the single contract. Every client declares the protocol version it implements (see [§19](#19-protocol)).

### 3.2 Backend components (per theatre)

| Component | Role |
|---|---|
| **Worker (entry)** | HTTP routing: `GET /info`, `GET /lobby`, `POST /screens` (create), `GET /resolve/<code>`, the WebSocket upgrade `GET /screens/<code>/ws` to a Screen DO, and shared subtitles `POST /screens/<code>/subs`, `GET /screens/<code>/subs/<id>` ([§19.1](#191-transport)). Stateless. |
| **Lobby Durable Object** | One per theatre. Holds the current listing of public, discoverable screens. Screen DOs push listing updates to it. |
| **Screen Durable Object** | One per screen. The single authority for the screen's state: viewers, roles, anchor, playlist, chat, subtitles. Holds every WebSocket of that screen through the Hibernation API. |
| **DO storage (SQLite)** | Persists screen state so a hibernated or evicted DO can resume. Cleared when the screen closes. |
| **DO alarms** | Timers for idle and absence timeouts and cleanup. |

A Screen DO processes messages one at a time, so screen state never has races.

---

## 4. Theatres (Servers)

### 4.1 Identity
- Each theatre has a unique `id` (slug, e.g. `aurora`) and a unique display `name` (e.g. *Aurora*).
- The same Worker code is deployed to multiple Cloudflare accounts. The `id` and `name` come from that deployment's config (environment variables).

### 4.2 Discovery: `servers.json`
Clients load the theatre list dynamically from a config file served as Cloudflare static assets (Pages, which now
deploys as a static-assets Worker). Requests are free and unlimited. It lives at
`https://kino.sriharan.me/servers.json` (the Worker `kino-directory`; its old address
`https://kino-directory.srie.workers.dev` serves the same files for apps released before 2026-12-07), and its source
is `directory/` in the main repo. Cloudflare deploys it from `main`. The same Worker serves the website at its root (built from `site/`, the original Kino site reworked), the download
page for Windows and Android (`/download`), the downloads themselves (`/get/`, §21), invite links (`/join`) and the
YouTube page the Windows app embeds (`/yt`).

```json
{
  "version": 1,
  "theatres": [
    { "id": "aurora",   "name": "Aurora",   "url": "https://kino-aurora.<account>.workers.dev" },
    { "id": "borealis", "name": "Borealis", "url": "https://kino-borealis.<account>.workers.dev" }
  ]
}
```

- The client fetches it at startup and caches the last good copy locally.
- If the fetch fails, the client uses the cached copy. If there is no cached copy, it uses the list bundled in the app.
- Viewers can't add theatres yet. See [§4.5](#45-user-added-theatres-future).

### 4.3 `GET /info`
Returns `{ id, name, protocol, minProtocol, status, time, deployedAt, features }`: the protocol versions the theatre
speaks (a client may use it when `minProtocol <= its version <= protocol`), theatre time in ms, the deployment's time,
and the additive features it has ([§19.2](#192-envelope)). The client uses it for health, for compatibility checks,
and as the latency probe, so it never calls a Durable Object and stays as cheap as a request can be.

`status` is `ok`, `degraded` or `quota_exhausted`. Because `/info` doesn't touch a Durable Object, it reports what that
Worker instance has itself seen of its Durable Object calls (lobby, resolve, create, joins, subtitles), best effort:

| `status` | When |
|---|---|
| `quota_exhausted` | A Durable Object call failed with Cloudflare's free-plan limit error (or a full database) in the last 5 minutes, and none has succeeded since. Such requests get `503 quota_exhausted`. |
| `degraded` | At least 3 Durable Object calls failed within a minute and none has succeeded since; or the operator is draining the theatre (the `THEATRE_STATUS` setting, see the theatre's runbook). |
| `ok` | Otherwise. A new Worker instance starts at `ok`. |

### 4.4 Quota awareness
- When a theatre's free daily quota runs out, it fails: once the Worker's own requests are used up Cloudflare answers
  instead of the theatre (no `/info` at all); when its Durable Objects are over a limit, its requests fail and `/info`
  says `quota_exhausted`. The client marks a theatre that doesn't answer, or whose `status` isn't `ok`, **unavailable**.
  It is greyed out in the lobby and can't be used to create screens; screens already on it can still be joined.
- When creating a screen, the client suggests the healthy theatre with the lowest latency, and the host can pick another.

### 4.5 User-added theatres (future)
- Anyone can deploy the Kino theatre Worker to their own free Cloudflare account, using a "Deploy to Cloudflare" button and the repo.
- They paste the theatre URL into the app, which verifies it with `/info`.
- User-added theatres are shown only to the viewer who added them, unless they are later added to `servers.json`.

---

## 5. Identity (No Accounts)

| Item | Details |
|---|---|
| **Display name** | Free text, 1–32 characters, trimmed. Not unique. Can be changed at any time. |
| **Device secret** | 256-bit random value, generated on first launch and stored locally. Never sent as-is. |
| **Per-screen token** | `HMAC-SHA256(deviceSecret, screenId)`. Sent when connecting to a screen. Different screens see different tokens, so a viewer can't be tracked across screens. |
| **Storage on theatre** | The Screen DO stores only `SHA-256(perScreenToken)`. |
| **Reconnect** | The same device produces the same token, so the viewer gets back their roles, permissions, host status and ban status. |
| **Host ownership** | The host is whoever holds the **owner token** (the creator's per-screen token), not whoever uses the host's name. |
| **Lost device** | Losing the device secret means losing ownership. Use [transfer ownership](#75-transfer-ownership) ahead of time if needed. |

---

## 6. Screens (Rooms)

### 6.1 Creating a screen
The host provides:

| Field | Required | Notes |
|---|---|---|
| Screen name | **Yes** | 1–64 characters. Not unique. Creation is blocked until it is filled in. |
| Theatre | Yes (preselected) | Lowest-latency healthy theatre is preselected. |
| Visibility | Yes | **Public** or **Private**. |
| Password | Private only | Required for private screens, 1–128 characters (trimmed). |
| Hide from lobby | Private only | This toggle **appears only when Private is selected**. Public screens are always listed. |
| Max viewers | No | 2–25, default 10 *(tunable)*. The theatre clamps anything outside 2–25. |

### 6.2 Identifiers
| ID | Shown in UI? | Details |
|---|---|---|
| **Screen ID** | **Never** | The Durable Object unique ID. Internal only. |
| **Screen code** | Yes | 6 characters, Crockford base32 (no `I L O U`). Unique within its theatre. Can be regenerated. |
| **Screen name** | Yes | Display only. Not unique. |

### 6.3 Screen settings (host / `screen.settings`)
- Name, visibility, password, hide from lobby.
- Max viewers.
- **Show devices** (on by default).
- **Buffering policy**: Keep playing (default) or Wait for everyone.
- **Auto-advance** playlist (on by default).
- **Show what's playing in the lobby** (public screens only; off by default).
- **YouTube quality** (theatre feature `youtube.quality`, 2026-12-13): the highest picture height for YouTube items on
  clients that play YouTube themselves ([§15.6](#156-youtube-on-native-clients)): 144, 240, 360, 480, 720, **1080**
  (default), 1440, 2160 or 4320 lines, or Auto. Each viewer may choose otherwise for themselves.

### 6.4 Joining and leaving
- **Join** checks, in order (the first failure is the answer, and the connection is closed):
  1. protocol version (`update_required`);
  2. ban list (`banned`);
  3. a code the screen had before it was regenerated reaches it only for the host and members (`not_found`);
  4. password, for a private screen and someone who is neither the host nor a member (anyone who has passed these
     checks before): too many wrong passwords (`rate_limited`, [§11](#11-invites--private-screens)), then the password
     itself (`wrong_password`; a missing one counts as wrong);
  5. capacity (`full`): connected viewers plus the seats held for viewers who are reconnecting reach max viewers.
     The host is never refused for capacity. A second connection of someone already connected replaces the first and
     needs no seat; a reconnecting viewer gets their own held seat back;
  6. success.

  The password comes before capacity so that a full private screen tells only those with the password that it is
  full: anyone else learns nothing beyond what `/resolve` already says (it exists and is private), and their attempts
  still count towards the wrong-password limit.
- On join, the viewer receives a **snapshot**: screen meta, viewers, roles, playlist, anchor and recent chat. The viewer then [catches up](#1411-late-join--reconnect).
- **Leave** is explicit or happens on disconnect. A disconnected viewer stays in a *reconnecting* state for 60 s *(tunable)* before being removed from the list.

### 6.5 Lifecycle
| Condition | Result |
|---|---|
| Host or acting co-host present | Screen is active. |
| Host and all co-hosts absent ≥ 15 min *(tunable)* | Screen closes, telling those still there "the host has left, so the screen closed". |
| No viewer connected for ≥ 5 min *(tunable)*, counted from creation too | Screen closes. Viewers in their reconnect grace don't count as connected. |
| Host closes the screen | Closes immediately. Everyone is returned to the lobby. |

When a screen closes, everyone connected gets `closed` with the reason, its storage and alarm are deleted, it is
removed from the lobby, and its code is freed. One Durable Object alarm serves every deadline (empty screen, host
absence, each reconnect grace, the current item's end, the ready check), always set to the earliest.

---

## 7. Host, Co-host & Handover

### 7.1 Co-hosts
- The host appoints any number of co-hosts in a **priority order** (1, 2, 3 …).
- Co-hosts get the **Co-host** role (see [§8.3](#83-default-roles)).

### 7.2 Host disconnects
1. The host's connection drops, so the host goes into the *reconnecting* state.
2. The **highest-priority co-host who is present** becomes **Acting Host**. Playback is **not interrupted**.
3. The Acting Host has host-level control **except**: transfer ownership, close screen, change the host's or co-hosts' roles, and change co-host priority.
4. If the Acting Host also leaves, the next co-host in priority takes over.

### 7.3 No co-host present
Playback continues from the current anchor. Actions that need host-level control are locked until the host or a co-host returns. Viewers who already have specific permissions can still use them.

### 7.4 Host returns
The host reconnects with their owner token and takes back control immediately. The Acting Host goes back to their own role. A system message is posted in chat.

### 7.5 Transfer ownership
The host can permanently transfer the screen to another present viewer. The owner token switches to theirs, and the old host becomes a co-host.

---

## 8. Roles & Permissions

Permissions work like Discord: **roles** are named bundles of permissions, and **per-viewer overrides** can allow or deny individual permissions.

### 8.1 Permission catalogue

| Key | Allows |
|---|---|
| `playback.toggle` | Play / pause for everyone |
| `playback.seek` | Seek for everyone |
| `playback.skip` | Next / previous playlist item |
| `playlist.add` | Add local items to the playlist |
| `playlist.add_external` | Add YouTube / URL items |
| `playlist.remove` | Remove playlist items |
| `playlist.reorder` | Change playlist order |
| `subtitles.share` | Share subtitles with the screen |
| `tracks.control` | Choose the audio and subtitle tracks for everyone, and lock which ones viewers may pick ([§13.8](#138-tracks-for-everyone)) |
| `screen.ready_check` | Start a ready check |
| `screen.settings` | Edit screen settings ([§6.3](#63-screen-settings-host--screensettings)) |
| `screen.invite` | View and regenerate the screen code/link |
| `chat.send` | Send chat messages |
| `chat.gif` | Send GIFs |
| `chat.react` | Send reactions |
| `viewers.mute` | Chat-mute a viewer |
| `viewers.kick` | Kick a viewer |
| `viewers.ban` | Ban a viewer |
| `roles.assign` | Assign or unassign roles below one's own |
| `roles.manage` | Create, edit and delete roles below one's own |

> **"Mute"** means *chat mute* of a viewer. Audio volume is always a personal, local setting ([§16](#16-viewer-customisation-local-only)), so nobody can mute someone else's audio.

### 8.2 Role model
- A role has `id`, `name`, `colour`, `position` (rank) and a `permissions` set.
- A viewer can have several roles.
- **Hierarchy:** a viewer can only manage or assign roles ranked **below** their own highest role, and can only kick, ban or mute viewers whose highest role is below theirs.

### 8.3 Default roles

| Role | Position | Permissions |
|---|---|---|
| **Host** | Top (fixed) | Everything. Cannot be edited or removed. |
| **Co-host** | High | Everything except `roles.manage` on Host/Co-host and ownership actions |
| **Viewer** (default) | Bottom | `chat.send`, `chat.gif`, `chat.react` |

A permission added later (such as `tracks.control`, 2026-12-13) belongs to the Co-host role at once, also in screens
created before it existed; the Viewer role and custom roles get it only when someone grants it.

### 8.4 Resolution order
For viewer *V* and permission *P*:
1. If *V* is the Host or Acting Host, **allow** (except the Acting Host limits in [§7.2](#72-host-disconnects)).
2. If *V* has a per-viewer **deny** on *P*, **deny**.
3. If *V* has a per-viewer **allow** on *P*, **allow**.
4. If any of *V*'s roles grants *P*, **allow**.
5. Otherwise, **deny**.

### 8.5 Enforcement
- The **Screen DO checks every action** before applying it. Unauthorised actions are rejected with an error message.
- Clients also hide or disable controls the viewer can't use, but that is only for convenience, never security.

---

## 9. Moderation

| Action | Effect |
|---|---|
| **Chat mute** | The viewer can't send chat, GIFs or reactions until unmuted. |
| **Kick** | The viewer is disconnected and can rejoin. |
| **Ban** | The viewer is disconnected and their per-screen token hash is added to the ban list for the screen's lifetime. |

---

## 10. Lobby

### 10.1 One unified screen
- The lobby shows **screens from every theatre in one list**, with no theatre dropdown.
- The client calls `GET /lobby` on **all theatres in parallel** and merges the results.

### 10.2 Listing fields
Screen name · theatre name (shown as a badge) · public/private icon · viewer count / max · host display name · currently playing title (optional, host setting) · theatre latency.

### 10.3 Visibility matrix

| Screen type | Listed in lobby | Join requires |
|---|---|---|
| Public | Always | Nothing |
| Private | Yes | Password |
| Private + hidden | **No** | Code or link + password |

### 10.4 Behaviour
- **Partial results:** a slow or down theatre doesn't block the others. Each theatre has a timeout (3 s *(tunable)*), and a failed theatre shows an *unavailable* badge.
- **Refresh:** a manual refresh button, plus auto-refresh every 15 s *(tunable)* while the lobby is visible.
- **Sort and filter:** by viewer count, latency or name; filter by public or private, or by theatre.
- **Join by code:** a text box. The code is resolved on all theatres in parallel through `GET /resolve/<code>`. If the screen is private, the password prompt appears in place.
- **Ping:** measured with `/info` when the lobby opens and on manual refresh. Auto-refresh fetches only `/lobby` (one request per theatre every 15 s), to save free-tier requests.

---

## 11. Invites & Private Screens

| Item | Format |
|---|---|
| Screen code | `7K3QXM` (6 chars, unique within its theatre) |
| App link | `kino://join/<theatreId>/<code>` |
| Web link | `https://kino.sriharan.me/join#<theatreId>/<code>` (a fragment, not a path), which opens the app if installed and the web client otherwise ([§21.1](#211-web-client)) |

- **Private join:** code or link, then a password prompt.
- **Password storage:** PBKDF2-SHA256 hash with a random salt, kept in the Screen DO. The plain password is never stored.
- **Brute-force protection:** at most 5 wrong attempts per token per minute, and 30 per screen per minute (tokens are chosen by the client) *(tunable)*; then `rate_limited` until the minute has passed. The host and members are never asked for the password.
- **Regenerate code:** `screen.invite` can do this. Old links stop working immediately.

---

## 12. Device & Latency Visibility

| Indicator | Details |
|---|---|
| **Device** | Windows / Linux / Android / Web icon next to each viewer. Controlled by the **Show devices** setting (on by default). When it is off, the theatre doesn't send device info to anyone. |
| **Own latency** | Your round-trip time to the theatre, updated live. |
| **Others' latency** | Each viewer reports their measured RTT on every clock sync, about every 1–2 min. It is shown next to their name with colour bands. |
| **Latency bands** | 🟢 < 100 ms · 🟡 100–250 ms · 🔴 > 250 ms *(tunable)* |
| **Sync status** | 🟢 in sync · 🟡 catching up · 🔵 buffering · ⚠ file mismatch · ⏳ waiting (item ended) · ⛔ no file (a local item this viewer hasn't picked their copy for). Sent as `status` (`sync`, `catching`, `buffering`, `mismatch`, `waiting`, `nofile`) only when it changes. |

---

## 13. Media & Playlists

### 13.1 Playlist item types

| Type | Source | How viewers get it |
|---|---|---|
| **Local** | A file on each viewer's own device | Each viewer **maps** the item to their own file |
| **URL** | Direct media URL (`.mp4`, `.mkv`, `.avi`, `.webm`, …) | Sent to everyone automatically |
| **YouTube** | YouTube video URL or ID | Sent to everyone automatically |

A playlist can mix all three types, for example:
```
1. EP 01.mp4      (local)
2. EP 02.mp4      (local)
3. Trailer        (YouTube)
4. credits.mp4    (URL)
```

### 13.2 What is shared about local files
Only **file name** (without the path) and **duration** are shared. **Full paths and file contents never leave the device.**

### 13.3 Adding local media
- **Single file**, **folder** (its supported media files), or **multi-select**.
- **Default order:** A–Z using **natural sort**, so `EP 2` comes before `EP 10`. The comparison ignores case.
- The host (or `playlist.reorder`) can reorder items by drag-and-drop.
- **Drag files in** from the system: one file while the current item still needs your copy becomes your copy;
  otherwise the files (or a folder's media) are added to the playlist, or only matched without permission to add.
  While dragging, the window says which will happen.

### 13.4 Local item mapping (viewers)
1. The viewer picks a folder or multi-selects files.
2. The client **auto-matches** each local playlist item to a file. It matches by **duration first**, then by **file name**.
3. The viewer can map any item to a different file by hand, or leave it unmapped.
4. Unmapped items show *"Pick your file"* when they come up.

### 13.5 Mismatch check (host's file is the reference)

| Duration within tolerance? | Name matches? | Result | Indicator |
|---|---|---|---|
| Yes | Yes | **Match** | ✅ |
| Yes | No | **Likely match** | ✅ with a small "different name" note |
| No | Yes | **Mismatch** | ⚠ warning |
| No | No | **Mismatch** | ⚠ warning |

- **Duration tolerance:** `|d_host − d_viewer| ≤ max(2 s, 0.5% of d_host)` *(tunable)*.
- **Name comparison:** ignores case and the extension, and collapses whitespace, `.`, `_` and `-`.
- A mismatch **never blocks playback**. The viewer sees the warning and can continue anyway.

### 13.6 External items
- Only the host or `playlist.add_external` can add them. They are distributed to every viewer automatically.
- **URL items:** all viewers stream directly from the URL. The theatre only passes the link along and never proxies the media.
- **YouTube items:** on the web, played through the official YouTube IFrame Player API ([§14.13](#1413-youtube-rules)).
  Native clients that can (Windows, then Android; owner decision 2026-12-13) play them in their own player through
  yt-dlp, with captions as subtitle tracks, YouTube's audio languages as audio tracks and the screen's YouTube quality;
  the IFrame player (in a WebView) stays as their fallback. See [§15.6](#156-youtube-on-native-clients).

### 13.7 Resume position
Each client remembers the last position of each local file and URL, locally. Watching alone, it resumes there; inside a
screen it is only ever an offer to someone who may seek (below), never applied by itself.

- Saved every 5 s while playing; a position under 10 s isn't kept, one within 15 s of the end means the file was
  finished and is forgotten; at most 500 are kept (the oldest go first).
- Inside a screen it is never applied by itself: the shared timeline decides. When an item starts that you watched
  before and you may seek, Kino offers **Resume from m:ss** while the item is still near its start (web; Windows uses
  it when watching alone).

### 13.8 Tracks for everyone
Theatre feature `tracks.control`, permission `tracks.control` (owner decision 2026-12-13: the host "can set default
track for others, also change if they set"). Works for every item kind: local files, links and YouTube.

**What can be set.** Per playlist item, separately for **audio** and for **subtitles**, anyone with `tracks.control`
(the host, the acting host and co-hosts by default) can set:
- a **default** track: everyone switches to it **now**, whatever they had picked themselves. Afterwards each viewer may
  switch again (within the lock, if there is one);
- optionally an **allowed** set (a lock): viewers may then only pick from it. Without one, any track is allowed.

Subtitles may also use **Off**, as the default and as an allowed choice. Each part may be set alone: a lock without a
default leaves everyone on their track if it is allowed and moves the others to the first allowed track their copy has.
Clearing a part frees everyone again (each keeps the track they have). Holders of `tracks.control` are not held by a
lock on their own device (they could change it anyway); their panels say "Locked for viewers".

**Tracks are described, not just numbered.** Viewers' copies of a local file can differ (another release, other
tracks, another order), so a chosen track is sent as the setter's player sees it: `{ index, lang?, title?, codec?,
channels?, forced? }`. `index` is 1-based within its kind (the first audio track is 1, the first subtitle track is 1)
in the setter's copy; `lang` is the track's language tag (`en`, `jpn`, `pt-BR`); `channels` only for audio, `forced`
only for subtitles. Only tracks that come with the video can be chosen: those inside the file, or delivered with the
link or by YouTube. A subtitle file someone added, and a shared subtitle file ([§17.2](#172-sharing)), can't.

**Revisions.** Each part carries `rev`, which the theatre raises with every change (one counter per screen, so it
never repeats, even after a part is cleared and set again), and `by`, the setter's name. Sending the same choice
again also raises it: that is how a host puts everyone back on the default.

**Applying it (every client).**
1. When an item loads, a part with a default selects that default's match instead of the client's automatic choice,
   and the client remembers that `rev` as applied for this item. A viewer's own pick for the item, made earlier in the
   session under the same `rev`, is kept if it is allowed.
2. When a part arrives (in `playlist` or `item`) with a `rev` higher than the one applied for the loaded item, its
   default is applied **at once**, replacing the viewer's own pick, with a notice: "{by} chose the audio track for
   everyone: {label}" or "{by} chose the subtitles for everyone: {label or Off}". With a lock and no default: the
   viewer's track stays if it is allowed, else the first allowed one their copy has is chosen ("{by} limited the audio
   tracks; switched to {label}").
3. With a lock, the track lists show only the allowed tracks (the others disabled, "Locked by {by}"); Off only if it
   is allowed. A subtitle lock also rules out the viewer's own files and shared files.
4. A change for an item that isn't loaded is applied when it loads. A part that becomes `null` frees the viewer
   (they keep their current track).
5. Everyone shows what is set: in the Audio and Subtitles panels, "For everyone: {label} (chosen by {by})" and, with a
   lock, "Viewers may choose: {labels}".

**Matching.** For a described track R and this device's tracks of that kind (only those that come with the video):
1. Off matches Off.
2. Languages are compared by their primary subtag in lower case, with three-letter ISO 639-2 codes turned into the
   two-letter ISO 639-1 code where one exists (`eng` → `en`, `jpn` → `ja`, `ger` and `deu` → `de`, `fre` and `fra` →
   `fr`, `chi` and `zho` → `zh`, …); `und`, `mul`, `zxx` and no tag mean "no language".
3. Candidates: if R has a language, the tracks with that language, or if there are none, the tracks with no language
   whose title equals R's. If R has no language but a title, the tracks with an equal title (case and runs of
   whitespace ignored). If R has neither, the track with R's index.
4. The best candidate wins: title equal +4, codec equal (case ignored) +2, channels equal +2, forced equal +1, the
   full language tag equal +1, index equal +1. On a tie, the lowest index.
5. No candidate is **no match**: the client keeps its automatic choice and says "Your copy doesn't have the audio
   track chosen for everyone ({label}), so Kino kept its own choice." (subtitles: "the subtitles chosen for
   everyone").
6. The allowed set on a device is every allowed entry's match, plus Off if allowed. If no entry matches anything and
   Off isn't allowed, the lock doesn't apply on that device: "None of the audio tracks allowed for everyone are in
   your copy, so you can pick any."

A track's **label** is `title · LANG · codec · {n} ch` (empty parts left out; "Forced" added for forced subtitles), or
`Track {index}` when it has none of them.

**Setting it.** Holders of `tracks.control` find a **For everyone** part in the Audio and Subtitles panels: `Default
for everyone` (No default, each track, and Off for subtitles), `Viewers may choose` (Any track, or Only these: a check
box per track and Off), and `Apply to everyone`, which sends both and also switches their own player; `Let everyone
choose` clears the part. Only offered where the client knows the item's tracks.

**The web.** Browsers can't switch a file's audio track (only Safari can, and Kino's web player doesn't use it), so the
web shows the audio part as information: "For everyone: {label} (chosen by {by}). This browser plays the file's default
audio." The subtitle part applies on the web wherever it lists the file's text tracks ([§17.3](#173-viewer-choice)).
A web host can set a part only where the web knows the tracks: those it reads from a file's or link's header (MP4,
MOV, MKV, WebM). For YouTube items the web knows no tracks, so it offers nothing there and shows any part as
information. The YouTube embed (web, or a native client's fallback) can't switch YouTube's audio or captions for Kino:
it shows the parts as information too.

**Theatre.** The client message `item.tracks` (protocol README; [§19.3](#193-message-types)) needs `tracks.control`.
The theatre validates and bounds every field, stores the parts with the playlist item, raises `rev`, sends the
playlist (and the current item, if it is this one) to everyone, and posts "{name} changed the audio track for
{item}" (or "the subtitles", or "the audio track and subtitles"). Joiners get the parts with the playlist in the
snapshot. At most 10 changes a minute per viewer. Removing the item removes its parts.

---

### 13.9 Open with Kino, and making a screen from what plays alone
Owner decision 2026-12-14: Kino is a video player to the operating system, and a file opened with it plays at once,
alone; from there it can become a screen.

- **Registration.** Windows and Android register Kino as a video player (and an audio player for the audio types it
  plays): Windows in `Open with` and `Default apps` for the media file types (per user, no administrator rights;
  the portable copy offers to register from Settings and can undo it); Android through `ACTION_VIEW` (and
  `ACTION_SEND` for shared files) for `video/*`, `audio/*` and the common extensions, `content://` and `file://`
  addresses and http(s) media links. Kino never makes itself the default on its own: the system asks the user.
- **Opening.** Opening a file (or a media link) with Kino plays it **alone, at once**, with its resume position
  (§13.7), local subtitles of the same name, and every local option. No question first. If Kino is already running,
  the file goes to the running copy (Windows: the single instance; Android: the existing task):
  - alone or in the lobby: it replaces what plays alone;
  - in a screen: it is offered as in-screen opening already works (Open now, or added to the playlist with permission;
    otherwise a notice says it can't be played for everyone and offers **Play alone instead**, which leaves nothing).
- **Make it a screen.** While something plays alone, the player shows **Make it a screen** (in the top bar or the
  overflow menu on narrow screens). It opens the Create dialog (the fastest usable theatre, the remembered name and
  visibility); on creating, the screen starts with this file (or link) as its first item at the **current position**,
  in the current play/pause state, and the player stays open without reloading (the same libmpv instance carries on;
  the subtitles and options stay). Theatres that are unavailable or a refusal keep it playing alone, with the reason.
  YouTube alone follows the client's native YouTube rules (§15.6); where a client can't play YouTube alone, opening a
  YouTube link offers **Make it a screen** straight away.
- Nothing about the file leaves the device until the screen is made (then only its name and duration, §13.2).

## 14. Sync Engine

### 14.1 Goal
Every viewer's playback position stays within a fraction of a second of the host's. Corrections should be **invisible**: smooth speed changes, and a jump only when unavoidable.

### 14.2 Why network delay is cancelled, not tolerated
Without timestamps, a host at 00:12 says "12 s", and the message arrives 300 ms later. The viewer sets 00:12 while the host is already at 00:12.3. Instead, every anchor carries a **theatre timestamp**, and every client knows its clock offset to the theatre. Each client can then compute where the host is **right now**, so the network delay cancels out.

### 14.3 Clock synchronisation (NTP-style)
The client sends `ping{t0}`, using its local **monotonic** clock. The theatre replies `pong{t0, ts}`, where `ts` is theatre time. The client receives it at `t1`.

```
rtt     = t1 − t0
offset  = ts − (t0 + t1) / 2          // theatre_time ≈ local_time + offset
```

- **On join or reconnect:** a burst of 8 samples, 100 ms apart. Keep the **3 with the lowest RTT** and use the **median** of their offsets. Low-RTT samples have the least asymmetric delay.
- **Reconnect:** the same 8-sample burst runs after every reconnect (both clients), before the engine trusts the clock again.
- **Re-sync:** a light round of 3 samples every 2 min *(tunable)*.
- **RTT jump:** only pings measure RTT, and extra pings would cost the free tier (§20), so the jump is judged on the
  re-sync round itself. If the round's RTT (median of its best 3) is **more than 1.5 × the committed RTT and at least
  20 ms more**, the round is **not committed** (its offsets carry the new path's delay); an **8-sample burst** runs at
  once instead, and its result is committed and reported. At most once per **10 s**; otherwise the round commits as
  usual.
- **Tick gap:** a tick more than **3 s** late (sleep, a lock, a frozen tab) runs a full 8-sample burst at once (§14.11).
- **Smoothing:** a new offset is blended in (`offset = 0.8·old + 0.2·new`) unless it differs by more than 100 ms, in which case it replaces the old value.
- `theatreNow() = localMonotonicNow() + offset`

> Note: inside a Worker, `Date.now()` only advances between I/O events. That is fine here, because the theatre stamps time at the moment it handles each message.

### 14.4 The anchor
The Screen DO holds the single authoritative anchor:

```
anchor = { itemId, state: playing | paused, position: P (s), rate: R, at: T (theatre ms), seq }
```

**Expected position** at any moment:
```
E(now) = P + R × (theatreNow() − T) / 1000     if playing
E(now) = P                                     if paused
```

- The anchor changes only on events: play, pause, seek, item change, buffering-policy pause/resume, and the pause at the end of the last item ([§14.12](#1412-playlist-transitions)). **No continuous time stream**, which keeps the free-tier budget low ([§20](#20-free-tier-budget)).
- `seq` increases with every change. Clients ignore any anchor older than the one they already have.

### 14.5 Who changes the anchor
1. A viewer with permission sends a command, e.g. `seek{to: 754.2}`, `play{}` or `pause{}`.
2. The Screen DO validates the permission and computes the new anchor using **its own time**. For pause, `P = E(theatre receive time)`, not the requester's local position.
3. The Screen DO broadcasts the anchor to everyone, the host included.

**Scheduled start:** play and resume anchors use a time slightly in the future: `T = now + lead`, where `lead = clamp(maxViewerRTT/2 + 150 ms, 200 ms, 800 ms)`. Everyone starts at the same moment instead of each one starting whenever the message arrives.

**Applied on arrival:** clients act on a new anchor the moment it arrives, not on their next 250 ms tick. A tick is longer than the minimum lead, so waiting for one could miss the scheduled start entirely.

**Late anchors:** an anchor can still arrive after its start time `T` (lag spike, slow network). On the first step after such an anchor:
- A **viewer** hard-seeks at once if `|d| > 3 s`, without settling first. Smaller gaps go to rate correction as usual.
- The host is no different: it follows the anchor like everyone else.

**One timeline, followed by everyone (since 2026-12-01).** Only deliberate actions move the timeline. Every player, the
host's too, follows it: a small drift is eased back slowly with the playback speed (±5% at most), a big one (over 3 s)
is a seek. No player's own position is ever written back into the timeline. Earlier versions let the host "re-anchor"
to its real position whenever it drifted by 0.25 s; a glitch on the host's device (a reload at 0:00, a stall, a
background tab) then jumped everyone, and back again a moment later. The theatre now ignores `reanchor`.

### 14.6 Measuring drift
```
drift d = actualPosition − E(now) − personalOffset
          d > 0 : viewer is ahead      d < 0 : viewer is behind
```
- `actualPosition` is read from the player every **250 ms**.
- **Noise filter:** use the **median of the last 5 samples**, about 1 s.
- **Settling:** ignore drift for 1 s after any seek, play, item change or rate step from buffering, while the player settles.
- **While paused** the personal offset is not applied: the player holds exactly at the anchor's position, so everyone's
  paused frame matches the anchor. It applies while playing, including the wait for a scheduled start.

### 14.7 Correction zones

| Zone | Condition | Action |
|---|---|---|
| 🟢 **Green (dead zone)** | `|d| < 0.08 s`, or `|d| < 0.25 s` when not already correcting | Rate is 1.00×. Nothing happens. |
| 🟡 **Correction** | `0.25 s ≤ |d| ≤ 3 s` | Smooth rate correction ([§14.8](#148-smooth-rate-controller)) |
| 🔴 **Hard seek** | `|d| > 3 s` | Seek straight to the expected position ([§14.9](#149-hard-seek)) |

The 0.25 s / 0.08 s pair is **hysteresis**: correction starts at 0.25 s and runs until drift falls below 0.08 s. Without it, the rate would keep flicking on and off at the edge. *(All thresholds tunable.)*

When **paused**, rate correction doesn't apply. Any `|d| > 0.05 s` (YouTube: 0.25 s) from the anchor's position, without
the personal offset ([§14.6](#146-measuring-drift)), is fixed with an exact seek, which can't be seen while paused; at
most one such seek every 500 ms.

### 14.8 Smooth rate controller
The aim is for the viewer never to notice the speed changing.

| Parameter | Value *(tunable)* | Why |
|---|---|---|
| Max deviation `D_max` | ±5% (0.95×–1.05×) | Below the threshold of noticing when pitch is corrected |
| Slew limit `S` | 0.5% per second | Speed never changes abruptly; reaching 1.05× takes 10 s |
| Gain `K` | 0.10 per second | 1 s behind → aim for +10%, capped to +5% |
| Tick | 250 ms | Same as the sampling interval |
| Pitch correction | Always on | Voices and music never sound sped up |

On every tick:
```
// 1. Desired deviation from 1.0×, with the sign that reduces drift
want = −sign(d) × min( K × |d|,  D_max,  √(2 × S × |d|) )

// 2. Slew-limit the change from the current deviation
step = clamp(want − current, −S × tick, +S × tick)
current = current + step
rate = 1 + current
```

**Why `√(2·S·|d|)` is there (no overshoot).** Coming back down from a deviation `δ` to 1.0× at slew `S` takes `δ/S` seconds. During that time the viewer still gains `δ²/(2S)` seconds. If the controller waited until drift reached zero before slowing down, it would overshoot by exactly that amount; at 5% that would be 0.25 s. Capping `δ ≤ √(2·S·|d|)` makes the controller start easing off early enough to land on zero. This is the same idea as braking distance.

**Typical catch-up times** (simulated with the defaults above):

| Starting drift | Approx. time to green |
|---|---|
| 0.3 s | ~16 s |
| 1.0 s | ~33 s |
| 3.0 s | ~73 s |

Leaving the correction zone, the rate eases back to 1.00× under the same slew limit. The extra drift picked up while it eases back is negligible (< 0.01 s).

### 14.9 Hard seek
- Triggered when `|d| > 3 s`, after a reconnect, or after a long buffering stall.
- **Seek-latency compensation:** the target is `E(now) + L`, where `L` is how long this player usually takes to resume after a seek. `L` is a running average of the last 5 seeks, starting at 300 ms. After the seek, the rate controller removes the small error left over.
- It is rate-limited to at most one hard seek every 5 s, so a broken file can't cause a seek loop. A **new anchor resets the limit**, because the limit exists to stop loops, not to block deliberate seeks by the host.
- While the limit holds back a needed hard seek, the rate stays at 1.00×. Bending the speed can't close a gap over 3 s in reasonable time, and would leave a lingering slowdown after the seek.

### 14.10 Buffering policy (screen setting)

| Policy | Behaviour |
|---|---|
| **Keep playing** *(default)* | Others keep watching. The buffering viewer falls behind, then catches up with the rate controller or a hard seek. |
| **Wait for everyone** | If a viewer has been buffering for more than 2 s *(tunable)*, the client reports `buffering:true`. The Screen DO pauses the anchor at `E(now)` with the reason *"Waiting for {name}…"*. When every viewer reports ready, the Screen DO resumes with a [scheduled start](#145-who-changes-the-anchor). Anyone with `playback.toggle` (the host, the acting host, co-hosts, or a role that grants it) can **override** and resume anyway (`hold.release`, or play); those buffering at that moment aren't waited for again until they recover. Clients show the hold banner with the names and offer "Resume anyway" to those allowed. After a hold ends by itself, no new hold starts for 10 s. |

Clients report buffering only on state changes, never periodically.

### 14.11 Late join & reconnect
1. Connect and run the clock-sync burst ([§14.3](#143-clock-synchronisation-ntp-style)).
2. Receive the snapshot, which includes the anchor.
3. Load the mapped file for `anchor.itemId`, then hard-seek to `E(now) + L`.
4. From then on, the normal rate controller takes over.

### 14.12 Playlist transitions
- The Screen DO knows the current item's duration (the host's file is the reference; for a link added without one, the host's or acting host's player reports it once loaded, `item.duration`), so **it schedules the item's end itself** with its alarm. Playback advances even if the host is away, and no client has to report the end.
- With **auto-advance** on, the anchor moves to the next item at `P = 0` with a scheduled start. Otherwise, or after the last item, playback pauses exactly at the end.
- A viewer whose copy ends **earlier** (mismatched file) sees *"Waiting for the others…"* until the next anchor arrives.
- A viewer whose copy is **longer** is moved to the next item when the anchor changes.

### 14.13 YouTube rules
These rules are for YouTube's IFrame player: the web's, and a native client's fallback. A YouTube item a native client
plays itself ([§15.6](#156-youtube-on-native-clients)) syncs like a link (the normal zones, rate correction, no ads);
only the end-of-item rule below applies to it as well, because others in the screen may be on the IFrame player.

The IFrame API supports play, pause and seek, but only coarse playback rates (0.25 steps), and ads can interrupt.
- Rate correction is **disabled** for YouTube items. The dead zone is 0.5 s, and anything beyond 1.5 s gets a hard seek *(tunable)*. Since speed can't close a smaller gap, a drift over 0.5 s (the median, as for rate correction) that lasts 6 s gets one hard seek (`stuckSeekMs`); the timer restarts after any seek or settings change.
- An ad playing is treated as buffering.
- **End of item:** the screen **waits for everyone to finish** before advancing. The host can **skip ahead** anyway.
- **Quality:** YouTube no longer lets embedded players set the quality (the IFrame API's quality calls do nothing), so the screen's YouTube quality ([§6.3](#63-screen-settings-host--screensettings)) can't apply to the IFrame player. YouTube picks it from the player's size and the connection, so fullscreen usually gets a higher one. Each viewer can bring back **YouTube's own controls** on their device (web: the gear button on the bar during YouTube items; a native client: the Audio panel, only while the item plays in the IFrame player); its gear menu then sets the quality and captions. Kino keeps that player on the shared timeline either way.

### 14.14 Ready check
- The host, or anyone with `screen.ready_check`, sends *"Ready?"*.
- Every viewer sees a prompt with ✅ Ready / ❌ Not yet. The host sees a live tally.
- It times out after 30 s *(tunable)*. The host can start at any time regardless.

### 14.15 Personal sync offset
- A per-viewer, local-only ±ms nudge, e.g. +200 ms for Bluetooth headphone delay.
- It is applied inside the drift formula ([§14.6](#146-measuring-drift)) and never sent to the theatre.

---

## 15. Media Player

### 15.1 Engine
Each native client builds its own Kino player UI on top of a proven playback engine, which Kino reshapes and controls fully. No external app (such as VLC) is involved.

| Platform | UI / language | Engine | Status |
|---|---|---|---|
| **Windows** | C# / .NET + WinUI 3 | **libmpv** | **Active** |
| Linux | C++ / Qt 6 (QML) | libmpv | On hold |
| Android | Kotlin + Jetpack Compose | libmpv (`dev.jdtech.mpv:libmpv`) | **Active** (0.1.0) |
| Web | TypeScript + React | HTML5 video (MSE and WebAssembly remuxing later) | **Active** (live) |

### 15.2 Required engine capabilities
Every engine must provide:
- Accurate position reads every 250 ms or faster.
- Fine-grained playback rate, in 0.001 steps, **with pitch correction**.
- Fast, accurate seeking.
- Buffering and end-of-file events.
- Audio and subtitle track selection.
- External subtitle loading with delay and styling control.
- Video zoom, aspect override and fit modes.
- Volume above 100%.

### 15.3 Windows client (libmpv) mapping

| Kino feature | libmpv property / command |
|---|---|
| Position | `time-pos` (observed) |
| Duration | `duration` |
| Play / pause | `pause` |
| Seek | `seek <s> absolute+exact` |
| Smooth rate | `speed` + `audio-pitch-correction=yes` (scaletempo2) |
| Buffering | `paused-for-cache`, `seeking`, and `core-idle` while not paused (Windows from 0.4.0, C-12.9) |
| End of file | `end-file` event / `eof-reached` |
| Hardware decoding | `hwdec=auto-safe` |
| Audio tracks | `aid` / `track-list` |
| Volume / boost | `volume`, `volume-max=200` |
| Zoom | `video-zoom`, `video-pan-x/y` |
| Aspect override | `video-aspect-override` |
| Fit modes | `keepaspect`, `panscan` (fill), `video-unscaled` |
| Subtitles | `sub-add`, `sid`, `sub-delay`, `sub-font`, `sub-font-size`, `sub-color`, `sub-border-*`, `sub-back-color`, `sub-pos` |

**Technical risk to prototype first:** embedding libmpv video rendering in a WinUI 3 window (a child HWND, or the render API on a swap chain) while still drawing overlays such as chat, controls and reactions on top of it.

### 15.4 Player features (all platforms)
Play/pause, seek bar with hover preview time, next/previous, audio track picker, subtitle picker, fullscreen. Keyboard shortcuts on desktop and web (below). Gestures on Android.

**Layout (desktop and web).** Icons, not emoji or text characters (one icon family, see the master roadmap's C-23.4):

| Where | What |
|---|---|
| Top left | The current item's title; below it `3 viewers \| Movie night \| 42 ms ● Aurora` (viewer count, which opens the viewers panel; screen name; round trip to the theatre with a green, amber or red dot; theatre) |
| Top right | **Screen settings**, shown to anyone who may change something on that page (screen settings or a new invite code) |
| Above the bottom row | Seek bar: elapsed time · timeline (with chapter marks, if the file has chapters) · total time, both as hh:mm:ss |
| Bottom left | Play/pause · 10 s back · 10 s forward · previous · next · volume (mute button and slider) |
| Bottom right | Audio track · subtitles · chat (with the unread count) · playlist · picture and sound · fullscreen |

In a window, the bars sit above and below the video and stay visible. In fullscreen they lie over the video and fade
out after 3 s without mouse or keyboard input while playing, and the pointer hides with them; moving the mouse or
pressing any key brings them back. They stay while the pointer is on them, while a menu from them is open, and while
paused.

**Mouse.** A double-click on the video toggles fullscreen and doesn't play or pause. On the web a single click or tap
on the video does nothing (owner, 2026-12-12): the play button, Space, K and the media keys play or pause. (Windows
and Android still play or pause on a single click or tap.)

**Keyboard shortcuts.**

| Key | Action |
|---|---|
| Space or K | Play / pause |
| ← / → | Back / forward 5 s |
| J / L | Back / forward 10 s |
| ↑ / ↓ | Volume up / down 5% |
| M | Mute |
| F (F11 on desktop) | Fullscreen |
| Esc | Leave fullscreen |
| N / P | Next / previous item |
| Home | Restart the item |

They work whatever has focus, except while typing in a text field or using a drop-down. A focused button, switch or
tab takes Space and Enter itself; a focused list, menu or other slider keeps its arrow keys, Home, Space and Enter.
Holding a key doesn't repeat play/pause, mute, fullscreen or skip; held seeks step about four times a second. Each
shortcut obeys the same permission as its button.

### 15.5 Codecs & formats
- **Windows, Linux, Android:** effectively every common container and codec, through libmpv/FFmpeg, with hardware decoding where available.
- **Web:** native browser formats, plus in-browser remuxing for unsupported containers (e.g. MKV → fragmented MP4), plus WebCodecs and WebAssembly decoding for unsupported audio (e.g. AC-3/DTS), pushed as far as browsers allow.
- Formats that can't be played show a clear message that names the codec.
- **Web, today:** when a file is added, matched or chosen, Kino reads its header (MP4, MOV, MKV and WebM track lists;
  AVI, MPEG-TS, WMV and FLV by their first bytes) and asks the browser about each codec. A file it can't fully play gets
  a warning at once that names the problem and what to do, for example "This file's audio is DTS, which this browser
  can't decode, so it may play without sound. Use a copy with AAC or Opus audio, or Kino for Windows." The warning stays
  until dismissed. Chrome and Edge open MKV themselves; remuxing for other browsers and decoding AC-3/DTS in the page
  are still to come.

### 15.6 YouTube on native clients
Owner decision 2026-12-13. The screen's quality setting is theatre feature `youtube.quality`.

**Native playback.** Clients that can (Windows first, then Android) play YouTube items in their own libmpv player
through **yt-dlp**, like a link: Kino's controls, picture settings, chapters, volume boost and the normal sync zones with
rate correction (not the IFrame rules of [§14.13](#1413-youtube-rules)); no ads. yt-dlp ships with the app, and
because YouTube changes often the client keeps its own copy current (checked at most once a day; a failed update keeps
the copy it has). The theatre's end-of-item rule for YouTube (wait for everyone) is unchanged. The web keeps the
IFrame player. Viewers don't need to agree: one may play natively, another in the IFrame player, and both follow the
same timeline.

**Fallback.** A native client plays an item in the IFrame player (in a WebView, as before) when yt-dlp is missing or
won't start, when it can't open the video (an error, a sign-in, age or region wall, members-only, DRM, a live stream it
can't play), or when the stream fails or shows no picture within 20 s of loading. One failure after playback has
started (a dropped stream) is first retried natively at the shared position. The item then stays in the IFrame player
for the rest of the session, with a notice "Playing this video in YouTube's own player: Kino couldn't open it directly
({reason})." The reason goes to the log and the diagnostics.

**Captions are subtitle tracks.** A natively played item lists the video's captions in the Subtitles panel like a
file's tracks: the uploader's captions, then YouTube's automatic captions in the video's own language, titled
`{language} (auto-generated)`; YouTube's machine translations are not listed. Each is described for
[§13.8](#138-tracks-for-everyone) by YouTube's language code and name. A caption track is fetched when it is chosen.
Without a choice (or a default for everyone) captions are off. The viewer's own subtitle files, shared subtitles,
timing and style work as for files.

**Audio languages are audio tracks.** A video with several audio languages (YouTube's dubbed tracks) lists them in the
Audio panel, described by YouTube's language code and name (for example `English (United States) original`). Without
a choice, the client plays the one YouTube marks as original, else the first. Switching keeps the position.

**Audio panel.** While an item plays natively, the Audio panel lists its audio tracks like a file's, and the switch
"YouTube's own controls (quality, captions)" is gone; it is there only while an item plays in the IFrame player.

**Quality.** The screen setting `youtubeQuality` ([§6.3](#63-screen-settings-host--screensettings)) is the highest
picture height for YouTube items: 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320 or `auto`; default 1080. Whoever may
change screen settings sets it, and it reaches everyone with the screen settings.
- A native client plays the best video stream at most that tall, with the best audio (yt-dlp format
  `bv*[height<=H]+ba/b[height<=H]/wv*+ba/w`): if the video has nothing that small, its smallest. `auto` puts no screen
  limit on it: the client uses the height of the display its window is on, rounded up to the next step.
- **Each viewer may choose otherwise**, higher or lower, for themselves: a `Quality` choice in the Picture panel
  during YouTube items with `Screen default ({n}p)`, `Auto (this device decides)` and every height the video has,
  highest first (`2160p (4K)`, `1440p`, `1080p`, …, `4320p (8K)`). The panel and the player bar's tooltip say what is
  playing: "Quality: 1080p (screen default)", "Quality: 720p (your choice)", "Quality: 720p (the highest this video
  has)". The choice is kept on the device for every screen and video until the viewer picks `Screen default` again.
- A change (the screen's or one's own) applies at once: the client reloads the stream at the shared position and the
  sync engine catches up.
- The web can't set the quality (the IFrame API's quality calls no longer work): YouTube chooses, and the viewer can
  use YouTube's own controls. The web's settings dialog still offers the screen setting, noting "For Kino on Windows and
  Android. In browsers, YouTube chooses the quality."
- With a theatre that doesn't list `youtube.quality`, native clients use 1080 and the viewer's own choice.

---

## 16. Viewer Customisation (Local Only)

All of these are stored **on the device only** and **never sent to the theatre**.

| Setting | Options |
|---|---|
| Zoom | 50%–400%, with pan |
| Aspect ratio | Original, 16:9, 4:3, 21:9, 2.35:1, 1:1 |
| Fit mode | Fit (letterbox), Fit width, Fit height, Stretch, Fill (crop) |
| Volume | 0–100% |
| Volume boost | 100–200%. A one-time disclaimer about distortion and hearing safety is shown before going above 100%. |
| Personal sync offset | ±2000 ms ([§14.15](#1415-personal-sync-offset)) |
| Subtitle offset & style | See [§17.4](#174-local-subtitle-settings) |
| YouTube quality (own choice) | Screen default, Auto, or a height the video has ([§15.6](#156-youtube-on-native-clients)) |
| Resume positions | See [§13.7](#137-resume-position) |

Defaults are saved globally on the device, with optional per-file overrides.

Where they are: the **Picture and sound** button on the player bar (Windows: also the shortcuts in §15.4). On the web,
zoom, pan, aspect and fit apply to files and links (not to YouTube items, which YouTube draws); "Remember for this file
only" keeps them for one file (a link by its address, a file by name and length), and "Reset to defaults" drops that
override, or, without one, resets the defaults. The web remembers volume but not mute, and has no volume boost yet.

**Display.** While a screen plays, the display is kept awake (Windows: libmpv; web: the Screen Wake Lock API, asked
for again when the tab comes back; Android: `keepScreenOn` on the screen's view while the player plays); it may sleep
while paused.

---

## 17. Subtitles

### 17.1 Sources
- **External files:** SRT, WebVTT, ASS/SSA at minimum.
- **Embedded tracks:** inside the media file, e.g. MKV.
- Subtitles can be used on **local and URL** items, and on **YouTube** items a native client plays itself, where
  YouTube's captions are tracks too ([§15.6](#156-youtube-on-native-clients)). YouTube's IFrame player (the web, and
  the native fallback) has no Kino subtitles.
- Subtitles belong to a **video (playlist item)**, never to the playlist as a whole.

### 17.2 Sharing
- Anyone who loads a subtitle file can turn on **"Also share with viewers"** (needs `subtitles.share`).
- The file is gzip-compressed and uploaded to the Screen DO over HTTP (`POST /screens/<code>/subs`, authenticated with the per-screen token), not over the WebSocket, because WebSocket messages on Workers are capped at 1 MiB. The limit is 1 MB compressed *(tunable)*. The DO stores it with the item and deletes it when the item is removed or the screen closes. Viewers download it the same way.
- Other viewers see *"{name} shared subtitles: {file} (for {item})"*.

### 17.3 Viewer choice
Each viewer picks, for each item: **shared subtitles** (any of the shared ones), **their own** file, an **embedded** track, or **off**. The choice is local. A default chosen for everyone, and a lock, come first ([§13.8](#138-tracks-for-everyone)).

### 17.4 Local subtitle settings
Timing offset (±10 s in 100 ms steps, per subtitle file), font, size, colour, outline colour and width, background box and opacity, vertical position. These are local only.

---

## 18. Chat, Reactions & GIFs

| Feature | Details |
|---|---|
| **Text chat** | Per screen, sent over the screen's WebSocket. Up to 500 characters per message. |
| **History** | The Screen DO keeps the last 100 messages. Late joiners receive them in the snapshot. |
| **Rate limit** | 5 messages per 5 s per viewer *(tunable)* |
| **Reactions** | Any single emoji (theatre feature `react.emoji`, 2026-12-12; before, only 👍 ❤️ 😂 😮 😢 🔥 👏 🎉), floating over the video. Never stored. 10 per 5 s. The Chat tab's quick bar shows your 8 most used (most used first, the most recent among equals, filled up with the 8 above) and a **More reactions** button opens an emoji picker (search by name, categories, skin tone). Details: [[Reference-Chat-and-Notices]] §6. |
| **GIFs** | Search uses **GIPHY** with Kino's own key: built into the Windows and Android apps from a repository secret, and for the web kept as a Cloudflare Worker secret behind the app's own `/api/gifs`. Nobody enters a key. **Only the GIF URL is sent** to the screen. The theatre accepts URLs only from allow-listed GIF media hosts (GIPHY, Tenor, KLIPY). A pasted GIF link works without a key. |
| **System messages** | Joins, leaves, role changes, host handover, item changes, subtitle shares |
| **Permissions** | `chat.send`, `chat.gif`, `chat.react`. Chat-muted viewers can't send. |
| **Pop-ups** | While the chat isn't in view (another tab, a closed panel, or fullscreen), others' messages and GIFs pop up over the bottom right of the video for a few seconds (at most 3), newest at the bottom, 16 px from the right and bottom, fullscreen included (there they move up with the bars); notices sit above them in the same corner, never overlapping. In fullscreen only, a new pop-up makes the edge of the video glow: an inset 3 px outline in the sender's colour that pulses twice over 1.6 s and fades out over 0.4 s; a new pop-up restarts it in its colour (with reduced motion it shows 1.6 s, then hides; a flat colour, no blur; it takes no clicks, under the bars and pop-ups). The bubbles look the same windowed and in fullscreen. Clicking one opens the chat. |
| **Mute or hide, only for you** | From the viewers list, a pop-up or a message, anyone can **mute** someone's pop-ups (their messages stay in the chat) or **hide** their chat (messages, GIFs and reactions not shown; the chat says how many are hidden). The viewers list marks them and undoes it. Kept on the device per screen and never sent: unlike a moderator's chat-mute, the person isn't affected. |

---

## 18a. Diagnostics

Anyone in a screen can save a **diagnostics log** (web: Screen settings → Download diagnostics; Windows: Screen settings
→ Save diagnostics…): a text file of what that device received (anchors, items, playlist, viewer statuses, errors),
sent (commands) and did (clock syncs, sync zones, seeks, play, pause, speed steps, loads), with timestamps. A position
jump the player made by itself, without Kino asking, is marked `JUMP`. It holds no chat and no file names, and it stays
on the device until the user saves it. Used to trace sync problems that can't be reproduced elsewhere: save one from
each device in the screen.

## 19. Protocol

### 19.1 Transport
- **HTTPS:** `GET /info`, `GET /lobby`, `POST /screens` (create), `GET /resolve/<code>`, and shared subtitle files
  `POST /screens/<code>/subs`, `GET /screens/<code>/subs/<id>` ([§17.2](#172-sharing)).
- **WebSocket:** one per screen per viewer, at `/screens/<code>/ws`.
- **Joining needs the screen ID:** `/resolve/<code>` returns the internal `screenId`, which the client needs to derive its per-screen token ([§5](#5-identity-no-accounts)). It is never displayed.
- **Owner claim:** `POST /screens` returns a one-time **owner claim**. The creator presents it in `hello`, and their token becomes the owner token.

### 19.2 Envelope
```json
{ "type": "anchor", "data": { } }
```
- The protocol version is negotiated once, in `hello.protocol`. The theatre rejects clients below its `minProtocol` with `update_required`.
- Clients must ignore unknown fields and message types. Additive changes don't bump the version.
- Messages are JSON. A compact binary encoding may be adopted later if budgets require it.

### 19.3 Message types

All of these are implemented (protocol v1). The protocol README is the authoritative list, with each message's data,
who may send it and its effects; each has a canonical example in `protocol/examples`.

| Direction | Types |
|---|---|
| Client → Theatre | Session: `hello`, `ping`, `rtt`, `status` (and its older form `buffering`), `name.set`, `leave`. Playback: `play`, `pause`, `seek`, `load`, `skip`, `hold.release`, `item.ended`, `item.duration`, `reanchor` (ignored since 2026-12-01). Playlist: `playlist.add`, `playlist.remove`, `playlist.move`, `playlist.play`, `item.tracks` (tracks for everyone, feature `tracks.control`, [§13.8](#138-tracks-for-everyone)). Ready check: `ready.start`, `ready.answer`. Chat: `chat.send`, `chat.gif`, `react`. Subtitles: `subs.unshare` (sharing a file is HTTP, `POST /screens/<code>/subs`). Roles and moderation: `roles.create`, `roles.update`, `roles.delete`, `roles.assign`, `viewer.overrides`, `viewer.mute`, `viewer.kick`, `viewer.ban`. Host and settings: `cohosts.set`, `host.transfer`, `screen.close`, `settings.update`, `code.regenerate`. |
| Theatre → Client | `welcome` (the snapshot), `pong`, `anchor`, `item`, `playlist` (each item with its tracks for everyone, if any), `viewers` (with roles, co-host rank, acting host, mute, overrides, effective permissions, connection and sync status), `roles`, `cohosts`, `screen` (settings, YouTube quality included, and, for `screen.invite` holders, the current code), `chat` (text, GIF and system messages: system messages are `chat` with `kind: "system"`), `react`, `subs`, `ready`, `hold`, `error` (`kicked`, `banned`, `closed` and refused joins are followed by a close) |

**Ranks:** host 1000, co-host and acting host 900, custom roles 1–899, Viewer 0. The theatre sends every viewer's **effective permissions**, so clients never re-implement the resolution rules.

**Contract tests:** the theatre's tests feed every client example to its validator, and check every server example and
every message it sends in a test session against its message types; CI runs them. Each client parses the server
examples with its own parser.

Play and pause are separate messages rather than a toggle, so two viewers pressing at the same moment can't cancel each other out.

The authoritative spec and canonical examples are in [`protocol/`](https://github.com/Sriharan-S/kino-enhanced/tree/main/protocol) in `kino-enhanced`.

---

## 19b. Versions and updates

- **Windows:** the lobby shows the version; at launch the app checks GitHub for a newer stable release and offers it.
- **Web:** it is deployed continuously: every push to `main` of the web repo is built, checked and deployed by
  Cloudflare (Workers Builds); nobody deploys by hand. **About** (lobby footer) shows the version, the deployed
  commit, the licence, credits, and what stays on the device and what is shared. When a newer build is deployed while
  Kino is open, a bar offers **Reload**; it never reloads by itself, and in a screen the reload rejoins it. Each
  deployment that changes behaviour gets an entry in the web repo's `CHANGELOG.md`.
- **Two tabs:** one browser is one viewer. Joining a screen while another tab of the same browser is in one asks first;
  `?profile=2` in the address makes a separate viewer.

## 20. Free-Tier Budget

Everything runs on Cloudflare's **free** plan. The design keeps usage low:

| Technique | Effect |
|---|---|
| **Event-based anchors** | No per-second time messages. A quiet screen exchanges almost nothing. |
| **WebSocket Hibernation** | Idle Screen DOs sleep without dropping connections, so idle time isn't billed. |
| **Infrequent clock re-sync** | Every ~2 min, not every few seconds |
| **State-change-only reports** | Buffering and latency reports only when something changes, or on re-sync |
| **Client-side GIF search** | GIF traffic never touches the theatre |
| **Multiple theatres** | Spreads load across several Cloudflare accounts' free quotas |

**Capacity:** the limit is **screen-hours per day per theatre**, not concurrent screens. Measured on 2026-12-09 (a
scripted 2-hour screen with 10 viewers at the clients' real cadence, every billed operation counted; method and
numbers in the theatre's `RUNBOOK.md`), one screen-hour with 10 viewers costs about 1,500 incoming WebSocket messages
(two thirds of them clock pings), 116 Durable Object requests, 166 SQLite rows written, 20 Worker requests and at most
2 GB-s of Durable Object time. Against the free plan's daily 100,000 Durable Object requests, 100,000 rows written,
13,000 GB-s and 100,000 Worker requests, the binding limit is **rows written: about 600 screen-hours per day per
theatre** (Durable Object requests allow about 860, time over 6,000), far above the first estimate of 30–100.
Durable Object time is not the constraint: hibernated and idle objects aren't billed, and a message keeps a screen busy
for milliseconds.

The lobby costs as much as it is open: each open lobby asks every theatre for `/lobby` every 15 s, 240 Worker and 240
Durable Object requests an hour per theatre, about two screen-hours' worth of requests per person-hour spent in the
lobby. Still to do (roadmap C-1.9): confirm the counts on a deployed theatre's dashboard.

---

## 21. Platforms

| Platform | Repo | Status |
|---|---|---|
| Windows | `kino-enhanced-windows` | **Released** (0.1: installer and portable for x64, x86, ARM64) |
| Web | `kino-enhanced-web` | **Live, in progress** at <https://app.kino.sriharan.me>: lobby, create/join, sync, player, playlist |
| Android | `kino-enhanced-android` | **Released** (0.1.0, 2026-12-08: one signed APK per processor type, Android 8 and later, in-app updates; YouTube and other parts still to come) |
| Linux | `kino-enhanced-linux` | On hold |

All platforms can join the same screen, because they all speak the same protocol.

**Releases** are published from each platform's own repo by its CI: a tag `v<version>` builds, checks and publishes a
GitHub Release with `SHA256SUMS.txt` (Windows: version-less file names such as `Kino-Setup-x64.exe`; Android:
`Kino-<version>-<abi>.apk`, signed with the release key). **Visitors download from kino.sriharan.me, not GitHub**
(owner decision 2026-12-08): the directory Worker (`directory/worker.js`) answers

- `/get/<app>/latest/<file>`: a 302 to the newest stable release's file, `/get/<app>/<tag>/<file>`. Android names
  may leave the version out (`Kino-arm64-v8a.apk`);
- `/get/<app>/<tag>/<file>`: the file, streamed from GitHub Releases (Range passes through, so downloads resume),
  as an attachment with its type (`.apk` as `application/vnd.android.package-archive`); nothing is stored;
- `/get/<app>/latest.json`: version, date, the release notes link and the files with sizes and `/get/` URLs (from
  GitHub's API, cached 10 minutes).

`<app>` is `windows`, `android` or `linux`; tags must look like `v1.2.3` (or `v1.2.3-beta.1`) and file names are plain.
The download page, the main README and the website use only these; the in-app updaters still download from GitHub
Releases and check `SHA256SUMS.txt`. See [[Roadmap]].

### 21.1 Web client
- **Stack:** TypeScript, React and Vite; static files served free by Cloudflare (a static-assets Worker, like the directory).
- **Sync:** the same clock-sync and sync-engine algorithm as Windows (§14), ported with the same tests. HTML5
  `playbackRate` gives the same smooth speed correction.
- **Local files:** the viewer picks or drops their own file; it plays from memory through an object URL. Nothing is
  uploaded. Its duration is read in the browser for the mismatch check (§13.5).
- **Formats:** whatever the browser plays natively (MP4/H.264/AAC everywhere; WebM, and MKV with common codecs in
  Chromium). Other formats get a clear message; remuxing and WebCodecs widen this later (README 18.13).
- **YouTube:** the IFrame Player API directly, with the YouTube rules of §14.13.
- **Invites:** the `/join#<theatre>/<code>` page offers both the desktop app and the browser (it tries the app first
  on desktops). The web app also takes `https://app.kino.sriharan.me/#<theatre>/<code>` directly.
- **Tabs:** `?profile=<name>` gives a tab its own identity, so two tabs of one browser can be two viewers (testing).
- **Identity:** the device secret lives in the browser's storage (per browser profile).

---

## 22. Limits & Constants

| Constant | Default *(tunable)* |
|---|---|
| Display name length | 1–32 |
| Screen name length | 1–64 |
| Max viewers per screen | 10 (2–25) |
| Password length | 1–128 |
| Screen code | 6 chars, Crockford base32 |
| Reconnect grace | 60 s |
| Host + co-hosts absent → close | 15 min |
| Empty screen → close | 5 min |
| Password attempts | 5 / min / token, 30 / min / screen |
| `/info` status | `degraded` after 3 failed Durable Object calls in 1 min; `quota_exhausted` for 5 min after a quota error (both until a call succeeds) |
| Client reconnect delays | 300 ms, 1 s, 2 s, 3 s, then 5 s, for up to 60 s |
| Lobby theatre timeout | 3 s |
| Lobby auto-refresh | 15 s |
| Clock sync burst | 8 samples, best 3, median |
| Clock re-sync | every 2 min |
| Drift sample interval | 250 ms (median of 5) |
| Dead zone (enter / exit) | 0.25 s / 0.08 s |
| Hard-seek threshold | 3 s |
| Max rate deviation | ±5% |
| Rate slew limit | 0.5% / s |
| Minimum rate step | 0.0005 |
| Controller gain | 0.10 / s |
| Scheduled start lead | 200–800 ms |
| Initial seek latency | 300 ms (YouTube 500 ms) |
| Paused seek tolerance | 0.05 s (YouTube 0.25 s), at most one seek every 500 ms |
| YouTube dead zone / seek | 0.5 s / 1.5 s |
| YouTube stuck seek | one seek after a drift over 0.5 s lasts 6 s (`stuckSeekMs`; 0 = off for files) |
| Buffering report delay | 2 s |
| Status report debounce | 1 s |
| No new buffering hold after one ends | 10 s |
| "Catching up" shown from | 0.5 s drift (smaller drifts are eased back quietly) |
| Ready-check timeout | 30 s |
| Duration match tolerance | max(2 s, 0.5%) |
| Chat message length | 500 chars |
| Chat history | 100 messages |
| Chat rate limit | 5 / 5 s |
| Shared subtitle size | 1 MB compressed |
| Volume boost max | 200% |
| Personal sync offset | ±2000 ms |
| Subtitle timing offset | ±10 s in 100 ms steps, per file |
| Tracks for everyone | per item, for audio and for subtitles: a default and up to 32 allowed tracks; 10 changes / min / viewer |
| Described track | index 1–999; language tag ≤ 16; title ≤ 100; codec ≤ 32; channels 1–64 |
| YouTube quality | 1080 (144–4320, or Auto) |
| Native YouTube fallback | no picture within 20 s of loading |

The host re-anchor limits that older clients had (every 2 s; YouTube 0.75 s) no longer matter: the theatre ignores
`reanchor` since 2026-12-01 ([§14.5](#145-who-changes-the-anchor)).
