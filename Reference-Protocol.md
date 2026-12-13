# Reference: Protocol and theatre API

This page specifies the wire contract between Kino clients and a theatre, as the code implements it on 2026-12-03. It covers the theatre directory (`servers.json`), every HTTP endpoint, the WebSocket lifecycle, every message in both directions with its validation, permissions, effects and broadcasts, error codes with the texts each client shows, rate and size limits, versioning, and how screens are stored and expire. It is written so that a new client (Android, Linux) can be built from it without reading the theatre or the existing clients. Sync maths (drift, rate control), the lobby UI, roles, chat UI, playlists and subtitles are only covered here as far as the wire needs; see [[Reference-Sync]], [[Reference-Lobby-and-Screens]], [[Reference-People-and-Roles]], [[Reference-Chat-and-Notices]], [[Reference-Playlist-and-Media]] and [[Reference-Subtitles-View-and-Storage]]. Product intent is in [[docs]].

**Reference implementation.** The theatre (`kino/theatre/src`) is the only authority: it validates and enforces everything. Of the clients, **Windows is the reference** for behaviour (it was written first, and the web client's `session.ts` is a declared port of `ScreenSession.cs`). Where they differ, both are described.

**Citations.** `kino/` = the main repo (`theatre/`, `protocol/`, `directory/`), `win/` = `kino-enhanced-windows`, `web/` = `kino-enhanced-web`. Line numbers are as of this date.

## Contents

1. [Components and transports](#1-components-and-transports)
2. [Conventions](#2-conventions)
3. [Identity and tokens](#3-identity-and-tokens)
4. [Directory: servers.json](#4-directory-serversjson)
5. [HTTP API](#5-http-api)
6. [WebSocket lifecycle](#6-websocket-lifecycle)
7. [Client to theatre messages](#7-client-to-theatre-messages)
8. [Theatre to client messages](#8-theatre-to-client-messages)
9. [Shared types](#9-shared-types)
10. [Error codes and user-facing texts](#10-error-codes-and-user-facing-texts)
11. [Rate limits and size limits](#11-rate-limits-and-size-limits)
12. [Versioning and compatibility](#12-versioning-and-compatibility)
13. [Storage, lifecycle and expiry](#13-storage-lifecycle-and-expiry)
14. [Worked example](#14-worked-example)
15. [Windows and Web differences](#15-windows-and-web-differences)
16. [Differences from the spec](#16-differences-from-the-spec)
17. [Suspected bugs found while writing this page](#17-suspected-bugs-found-while-writing-this-page)

---

## 1. Components and transports

| Piece | What it is | Source |
|---|---|---|
| Directory | Static file `servers.json` listing theatres. Served by a static-assets Worker. | `kino/directory/public/servers.json`, `kino/directory/public/_headers` |
| Theatre Worker | Stateless HTTP router. Routes WebSocket upgrades and subtitle requests to the screen's Durable Object. | `kino/theatre/src/index.ts` |
| `LobbyDO` | One per theatre (`idFromName("lobby")`). SQLite tables: code → screen mapping, lobby listing, screen-creation log. | `kino/theatre/src/lobby.ts` |
| `ScreenDO` | One per screen. The single authority for viewers, roles, playlist, anchor, chat, subtitles. Holds every WebSocket of the screen with the Hibernation API (`ctx.acceptWebSocket`). | `kino/theatre/src/screen.ts` |
| Protocol module | Wire types and validation of every client message. | `kino/theatre/src/protocol.ts` |

- HTTPS is used for discovery, lobby, create, resolve and subtitle files.
- One WebSocket per viewer per screen carries everything else.
- A theatre is configured by three plain variables: `THEATRE_ID`, `THEATRE_NAME`, `DEPLOYED_AT` (`kino/theatre/wrangler.jsonc`, set per deploy by `kino/theatre/scripts/deploy.mjs:31-42`). Local dev uses `local` / `Local` / `dev`.
- Deploying to a theatre's Cloudflare account uses that account's API token and account id. They live in a git-ignored per-theatre env file under `kino/theatre/accounts/` (variables `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`). Nothing in the protocol needs them.
- Durable Object bindings: `SCREEN` (class `ScreenDO`) and `LOBBY` (class `LobbyDO`), both SQLite-backed.

---

## 2. Conventions

| Item | Rule | Source |
|---|---|---|
| Encoding | UTF-8 JSON text frames. Binary frames are rejected (`bad_request` "binary messages are not supported"). | `kino/theatre/src/protocol.ts:316` |
| Envelope | `{ "type": "<type>", "data": { … } }`. A missing or non-object `data` is treated as `{}`. | `kino/theatre/src/protocol.ts:325-326` |
| Theatre time | Unix **milliseconds** (`at`, `ts`, `serverTime`, `deadline`, chat `at`). | `kino/protocol/README.md` §1 |
| Media positions | **Seconds**, floating point (`position`, `to`, `duration`). | same |
| Client clock | `ping.t0` is in the client's own **monotonic** ms clock (Windows `Stopwatch`, web `performance.now()`). The theatre only echoes it. | `win/src/Kino.Core/Sync/ClockSync.cs:17`, `web/src/core/sync.ts:79` |
| Optional fields | **Omit** them. Do not send `null` unless the field allows `null` (see each message). For example `hello.password: null` fails with "password must be a string". Windows serialises with `WhenWritingNull`; web uses spreads. | `kino/theatre/src/protocol.ts:239-241`, `win/src/Kino.Core/Protocol/Messages.cs:11-14` |
| Strings | Most strings are **trimmed** before length checks. Names are also cleaned (see `cleanName`). | `kino/theatre/src/protocol.ts:229-253` |
| Unknown input | Clients must ignore unknown message types and unknown fields. The theatre rejects unknown client message types with `bad_request` "unknown type X". | `kino/theatre/src/protocol.ts:476` |

### 2.1 Identifiers

| Id | Format | Shown in UI? | Source |
|---|---|---|---|
| `screenId` | Durable Object unique id string (hex). Internal. Clients use it only to derive their token and as a local storage key. | **Never** | `kino/theatre/src/index.ts:124-125` |
| Screen `code` | 6 characters, Crockford base32 alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ` (no I, L, O, U). Random, unbiased (`byte % 32`). Unique per theatre. Changes on `code.regenerate`. | Yes | `kino/theatre/src/crypto.ts:19-26` |
| Viewer `id` | First 12 hex characters of `SHA-256(token)` (regex `^[0-9a-f]{12}$`). | No (used in messages) | `kino/theatre/src/screen.ts:351`, `protocol.ts:255` |
| Item `id` | `i<n>`, `n` a per-screen counter from 1 (`^i[0-9]{1,9}$`). Never reused. | No | `kino/theatre/src/screen.ts:1170` |
| Subtitle `id` | `s<n>` (`^s[0-9]{1,9}$`). | No | `kino/theatre/src/screen.ts:988` |
| Role `id` | Built-in `cohost`, `viewer`; custom `r<n>` (`^[a-z0-9]{1,16}$`). | No | `kino/theatre/src/screen.ts:609`, `rbac.ts:33-34` |
| Ready check `id` | Integer counter per screen from 1. | No | `kino/theatre/src/screen.ts:463` |
| Chat message `id` | Integer counter per screen from 1. | No | `kino/theatre/src/screen.ts:1033` |

### 2.2 Code normalisation

The theatre normalises every code it receives in a path (`/resolve/<code>`, `/screens/<code>/…`): upper-case, drop every character outside `0-9A-Z`, then `I`→`1`, `L`→`1`, `O`→`0` (`kino/theatre/src/crypto.ts:28-34`). `U` is not mapped, so a code containing `U` never resolves.

Clients normalise before sending, slightly differently:

| Client | Rule | Then | Source |
|---|---|---|---|
| Windows | Drop whitespace and `-`, upper-case, `I`/`L`→`1`, `O`→`0`. | Resolves whatever results (no format check). | `win/src/Kino.Core/InviteLink.cs:31-33`, `win/src/Kino.App/MainWindow.Lobby.cs:318` |
| Web | Same. | Rejects anything not matching `^[0-9A-HJKMNP-TV-Z]{6}$` with "Screen codes are 6 letters and digits." | `web/src/core/media.ts:126`, `web/src/ui/App.tsx:194-197` |

Invite links (`kino://join/<theatreId>/<code>`, `https://<host>/join#<theatreId>/<code>`, `https://<host>/#<theatreId>/<code>`, bare `<theatreId>/<code>`) are parsed with the same regex in both clients; the theatre id is `[a-zA-Z][a-zA-Z0-9-]{1,30}`, lower-cased (`win/src/Kino.Core/InviteLink.cs:35`, `web/src/core/media.ts:129-137`). Details: [[Reference-Lobby-and-Screens]].

---

## 3. Identity and tokens

```
deviceSecret   = 32 random bytes, created once per device (per profile), stored locally, never sent
perScreenToken = lowercase hex( HMAC-SHA256(key = deviceSecret, message = UTF-8(screenId)) )   // 64 hex chars
theatre key    = hex( SHA-256( UTF-8(perScreenToken) ) )                                        // stored, never the token
viewer id      = first 12 hex chars of the theatre key
```

- The token must be **lowercase hex**. The theatre hashes the string as sent, so a different case is a different identity, and the subtitle endpoints only accept `[0-9a-fA-F]{16,128}`.
- `hello.token` itself is only checked to be a string of 16–128 characters after trimming (`kino/theatre/src/protocol.ts:336`).
- Same device + same screen → same token → same member record: roles, overrides, mute, ban, co-host rank, ownership and "already passed the password" all come back.
- Storage: Windows `KinoPaths.For(profile)/device.key` (raw 32 bytes; a file of another length is replaced). Web `localStorage["kino.device"]` or `kino.device.<profile>` (64 hex; anything else is replaced). (`win/src/Kino.Core/Identity/DeviceIdentity.cs:17-32`, `web/src/core/identity.ts:15-23`)
- The **owner** is whoever's key equals `ownerKey`. It is set once, from the one-time `claim` (§6.3), and changes only with `host.transfer`.

---

## 4. Directory: servers.json

**URL:** `https://kino.sriharan.me/servers.json`, then `https://kino-directory.srie.workers.dev/servers.json` (the same Worker; apps released before 2026-12-07 use only this one) (`win/src/Kino.Core/Net/TheatreDirectory.cs`, `DefaultUrl` and `FallbackUrl`; `web/src/core/net.ts`, `DIRECTORY_URLS`).
**Headers:** `Access-Control-Allow-Origin: *`, `Cache-Control: public, max-age=300`, `Content-Type: application/json; charset=utf-8` (`kino/directory/public/_headers`).

```json
{ "version": 1, "theatres": [ { "id": "aurora", "name": "Aurora", "url": "https://kino-aurora.srie.workers.dev" } ] }
```

| Field | Rule |
|---|---|
| `version` | Must be exactly `1`. Any other value: the whole file is unusable. |
| `theatres[].id` | Non-empty string. Must equal that theatre's `THEATRE_ID`. Duplicates: the first wins, later ones are dropped. |
| `theatres[].name` | Non-empty string. (Not de-duplicated by clients.) |
| `theatres[].url` | `https://` absolute URL. `http://` only for loopback (Windows: `Uri.IsLoopback`; web: `localhost`, `127.0.0.1`, `[::1]`). Invalid entries are skipped. |
| Result | If no valid entry remains, the file is unusable. |

**Loading order** (both clients, `win/src/Kino.Core/Net/TheatreDirectory.cs:36-61`, `web/src/core/net.ts:62-79`):

1. Fetch live. Windows: shared `HttpClient`, 10 s timeout; a non-2xx status throws. Web: 4 s timeout; non-2xx ignored.
2. If it parses, save the **raw text** as the cache (Windows: file `servers.json` in the app data folder, written via a `.tmp` and rename; web: `localStorage["kino.servers"]`) and use it.
3. Else, use the cached copy if it parses.
4. Else, use the bundled list. Both clients bundle `aurora` (`https://kino-aurora.srie.workers.dev`) and `nova` (`https://kino-nova.sri-me.workers.dev`).

**Overrides for testing:** Windows `--theatre <url>` gives a one-entry list with id `custom` and the URL's authority as name; `--directory <url>` replaces the directory URL. Web `?theatre=<url>` gives id `local`, name `Local` (only if the URL passes the https/loopback rule). (`win/src/Kino.App/MainWindow.Lobby.cs:84-96`, `web/src/core/net.ts:63-64`)

---

## 5. HTTP API

### 5.1 Common rules (`kino/theatre/src/index.ts:9-93`)

| Rule | Value |
|---|---|
| CORS on every Worker response | `Access-Control-Allow-Origin: *`, `Access-Control-Allow-Methods: GET, POST, OPTIONS`, `Access-Control-Allow-Headers: Content-Type, Authorization` |
| `OPTIONS` on any path | `204`, CORS headers, no body |
| Response body | JSON, `Content-Type: application/json` |
| Error body | `{ "error": { "code": "<code>", "message": "<text>" } }` |
| Caching | No `Cache-Control` on any Worker JSON response. Only the subtitle download sets one (§5.6). |
| Unknown path or method | `404 not_found` "unknown route". Paths are exact: `/info/` (trailing slash) is unknown. |
| Validation error thrown inside a route | `400` with the error's code (normally `bad_request`). |
| Unexpected exception | `500 internal` "internal error". |

Clients: Windows HTTP calls use one `HttpClient` with a 10 s timeout; operations across all theatres (probe, lobby, resolve-by-code) are cut at **3 s** per theatre (`win/src/Kino.Core/Net/TheatreNetwork.cs:31`). Web uses 3 s for `/info`, `/lobby`, `/resolve`; 10 s for `POST /screens`; 20 s for subtitle upload and download (`web/src/core/net.ts:126-184`).

Both clients parse the error body. Windows: a body of the form `{ "error": { "code", "message" } }` with a non-empty `message` becomes `TheatreException(status, message, code)` (code `http_<status>` when the body has none); any other body (a proxy or Cloudflare page) becomes `TheatreException(status, rawBody)`, whose message is "Theatre returned <status>: <raw body>" (`win/src/Kino.Core/Net/TheatreApi.cs:76-92`, `:97-102`). Web parses it into `TheatreError(status, error.message, error.code)` (`web/src/core/net.ts:104-116`).

### 5.2 `GET /info` (`kino/theatre/src/index.ts:29-39`)

Health, identity, version, latency probe.

| Field | Type | Value |
|---|---|---|
| `id` | string | `THEATRE_ID` |
| `name` | string | `THEATRE_NAME` |
| `protocol` | number | `PROTOCOL_VERSION` = `1` |
| `minProtocol` | number | `MIN_CLIENT_PROTOCOL` = `1` |
| `status` | string | `ok`, `degraded` or `quota_exhausted` (since 2026-12-09, `kino/theatre/src/health.ts`). Never from a Durable Object call: what this Worker instance saw of its own calls. `quota_exhausted`: a call failed on a free-plan limit (or `SQLITE_FULL`) within 5 min and none succeeded since. `degraded`: 3 or more failures within 1 min and none succeeded since, or the `THEATRE_STATUS` secret is `degraded` (draining, `kino/theatre/RUNBOOK.md`). Clients must treat anything but `ok` as unusable for creating screens. |
| `time` | number | Theatre time (ms). Not used by clients. |
| `deployedAt` | string \| null | `DEPLOYED_AT` (ISO time of the deploy; `"dev"` locally; `null` if unset). |
| `features` | string[] | Since 2026-12-09: `FEATURES` = `["name.set", "lobby.nowPlaying", "invite.permission", "react.emoji"]` (`protocol.ts`; `react.emoji` since 2026-12-12). Absent on older theatres (= none). Also in `welcome` ([§12](#12-versioning-and-compatibility)). |

**Probing (both clients):** two `GET /info` in a row; the first warms DNS/TLS, the second is timed and is the theatre's ping. A probe is **usable** when it answered, `status == "ok"`, `minProtocol <= 1` and `1 <= protocol` (`win/src/Kino.Core/Net/TheatreNetwork.cs:10`, `web/src/core/net.ts:203-211`). Windows gives both requests one 3 s budget; web gives each request 3 s. Web problem texts: "unavailable (<failure>)", "needs a newer version of Kino (reload the page)", "out of date (runs an older protocol)", "unavailable (<status>)". Usability gates **creating** a screen only; joining does not check `/info`.

### 5.3 `GET /lobby` (`kino/theatre/src/index.ts:42-48`, `lobby.ts:105-110`)

```json
{ "theatre": { "id": "aurora", "name": "Aurora" },
  "screens": [ { "code": "7K3QXM", "name": "Movie night", "visibility": "public", "viewers": 3, "maxViewers": 10, "host": "Alice", "nowPlaying": null } ] }
```

- Lists every screen **except** private screens with `hidden = true`.
- Order: `viewers` descending, then last listing update descending. At most **200** screens.
- `viewers` counts **connected** sockets only (not viewers in reconnect grace).
- `host` is the display name of the host if connected, else of the acting host, else `null`.
- The `hidden` column is stripped from the response.
- `nowPlaying` (since 2026-12-09, feature `lobby.nowPlaying`): the current item's name when the screen's `showNowPlaying` is on and the screen is public, else `null`. Always `null` for private rows (`index.ts:48`). Updated on item changes (while on), setting changes and visibility changes. Absent on older theatres.
- The listing is updated by the screen on join, leave, disconnect, kick, ban, settings change, co-host change and host transfer (`kino/theatre/src/screen.ts:1295-1303`, `801`).

### 5.4 `POST /screens` (`kino/theatre/src/index.ts:96-149`)

Request body (JSON):

| Field | Type | Rule |
|---|---|---|
| `name` | string | Required. `cleanName`, 1–64 characters (§7.1). |
| `visibility` | string | `"private"` makes it private; **any other value or missing** means `"public"`. |
| `password` | string | Required for private: **trimmed**, then 1–128 characters (as `hello` and `settings.update` trim it). A whitespace-only password is refused. Error: "private screens need a password (1-128 characters)". |
| `hidden` | boolean | Only `true` with `visibility: "private"` hides it. Otherwise `false`. |
| `maxViewers` | integer | Integers are clamped to 2–25. Anything else (missing, non-integer) → 10. |

Processing order: (1) creation rate limit, (2) JSON parse, (3) name, (4) visibility, (5) password, (6) max viewers, (7) code allocation, (8) screen init. The rate limit is counted **before** validation, so invalid requests also use up the allowance.

| Status | Body | When |
|---|---|---|
| `201` | `{ "theatre": "<THEATRE_ID>", "code": "7K3QXM", "screenId": "<id>", "claim": "<64 hex>" }` | Created |
| `400 bad_request` | "invalid JSON", "name must be a string", "name must be 1-64 characters", "private screens need a password (1-128 characters)" | Invalid body |
| `429 rate_limited` | "too many screens created from here recently; try again in a few minutes" | More than 30 creations from this address in 10 min |
| `503 internal` | "could not allocate a screen code" | 8 random codes in a row were taken |

- Rate-limit key: `SHA-256("<THEATRE_ID>:<CF-Connecting-IP>")`, first 32 hex chars. Without the header the address is `"local"`. Only the hash is stored.
- `claim` = 32 random bytes as hex. The theatre stores only `SHA-256(claim)`. It is a one-time owner secret: present it in `hello` (§6.3).
- New screen defaults: `showDevices: true`, `autoAdvance: true`, `bufferingPolicy: "keep"`, empty playlist, anchor `{itemId: null, state: "paused", position: 0, rate: 1, at: now, seq: 0}`, roles `cohost` and `viewer` (`kino/theatre/src/screen.ts:148-189`).
- The screen counts as **empty from creation**: if nobody connects within 5 minutes it closes (§13.2).
- Windows clamps max viewers to 2–25 and sends `password`/`hidden` only for private screens; web sends `password` and `hidden` only for private screens and always sends `maxViewers` (`win/src/Kino.App/MainWindow.Lobby.cs:416-422`, `web/src/ui/Lobby.tsx:356-362`).

### 5.5 `GET /resolve/<code>` (`kino/theatre/src/index.ts:54-66`)

Looks a code up on this theatre (join by code or link). Hidden screens resolve too.

| Status | Body |
|---|---|
| `200` | `{ "code": "7K3QXM", "screenId": "<id>", "name": "Movie night", "visibility": "public", "requiresPassword": false }` |
| `404 not_found` | "no screen with that code on this theatre" |

- `code` is the normalised code. Extra path segments after the code are ignored.
- `requiresPassword` is `visibility == "private"`.
- Clients resolve on **all theatres in parallel** and take the first `200`; a theatre that errors or times out counts as unreachable. Windows texts: "No screen with code X." / "No screen with code X (N theatre(s) is/are unreachable, so it may be there)." Web: "No screen with code X." / "No screen X found. N theatre(s) didn't answer; try again in a moment." For an invite naming a known theatre, both ask that theatre first (Windows: "That invite has expired: there's no screen X on <theatre>."; web falls back to all theatres). (`win/src/Kino.Core/Net/TheatreNetwork.cs:98-130`, `win/src/Kino.App/MainWindow.Lobby.cs:325-339`, `MainWindow.Screen.cs:171-200`, `web/src/core/net.ts:274-295`, `web/src/ui/App.tsx:191-223`)

### 5.6 Shared subtitle files (`kino/theatre/src/index.ts:69-76`, `screen.ts:960-1011`, `subs.ts`)

The Worker resolves the code (404 if unknown), forwards the request to the screen, and copies CORS headers onto the answer. The path must be exactly `/screens/<code>/subs` or `/screens/<code>/subs/<id>`. Any method reaches the screen.

**Authentication:** `Authorization: Bearer <perScreenToken>`; the token must match `^[0-9a-f]{16,128}$` (case-insensitive). The key must belong to a **member** of the screen (someone who has joined at least once) who is **not banned**.

**Upload: `POST /screens/<code>/subs?item=<itemId>&format=<fmt>&name=<file name>`**, body = the subtitle file **gzip-compressed**.

Checks in order:

| # | Check | Status, code, message |
|---|---|---|
| 1 | Code resolves | `404 not_found` "no screen with that code on this theatre" |
| 2 | Bearer present and well-formed | `403 forbidden` "missing token" |
| 3 | Member and not banned | `403 forbidden` "join the screen first" |
| 4 | Method is POST and no id in the path | `400 bad_request` "unsupported request" |
| 5 | Permission `subtitles.share` | `403 forbidden` "you don't have permission: subtitles.share" |
| 6 | `item` matches `^i[0-9]{1,9}$` | `400` "item must be an item id" |
| 7 | `format` (case-insensitive) is `srt`, `vtt`, `ass` or `ssa` | `400` "format must be one of srt, vtt, ass, ssa" |
| 8 | `name` passes `cleanName`, 1–120 | `400` "name must be a string" / "name must be 1-120 characters" |
| 9 | Item is in the playlist | `404` "no such item" |
| 10 | Fewer than 100 files in the screen | `400` "at most 100 shared subtitle files per screen" |
| 11 | Fewer than 20 files for this item | `400` "at most 20 shared subtitle files per item" |
| 12 | Declared `Content-Length` ≤ 1,048,576 | `400` "subtitle files must be at most 1 MB compressed" |
| 13 | Body not empty | `400` "empty file" |
| 14 | Body ≤ 1,048,576 bytes | `400` "subtitle files must be at most 1 MB compressed" |
| 15 | Body starts with gzip magic `1f 8b` | `400` "upload must be gzip-compressed" |

Success: `201` with the `SubMeta` JSON (§9). The theatre stores the bytes under storage key `sub:<id>`, appends the meta, broadcasts `subs` (full list) and posts the system chat "<name> shared subtitles: <file name> (for <item name>)". The theatre never returns `413`.

**Download: `GET /screens/<code>/subs/<id>`** → `200`, body = the stored gzip bytes, `Content-Type: application/gzip`, `Cache-Control: private, max-age=86400`. `404 not_found` "no such subtitles" if the id is unknown. The client decompresses (Windows `GZipStream`, web `DecompressionStream("gzip")`).

Clients gzip before upload and refuse locally when the compressed size exceeds 1 MiB (Windows throws status 413 "subtitle file is too big (over 1 MB compressed)", shown as "Couldn't share: the file is over 1 MB compressed"). (`win/src/Kino.Core/Net/TheatreApi.cs:35-67`, `win/src/Kino.App/MainWindow.Subtitles.cs:194`, `web/src/core/net.ts:159-191`)

Removing a shared file is a WebSocket message (`subs.unshare`, §7.9). Files are also deleted with their playlist item and with the screen.

---

## 6. WebSocket lifecycle

### 6.1 URL and upgrade

- URL: theatre base URL with `https`→`wss` (`http`→`ws`), path `/screens/<code>/ws` (`win/src/Kino.Core/Net/TheatreApi.cs:69-74`, `web/src/core/net.ts:152-156`).
- Method `GET`. The `Upgrade` header must equal `websocket` **exactly** (case-sensitive comparison), otherwise `426` `bad_request` "expected a WebSocket upgrade" (`kino/theatre/src/index.ts:80`).
- A **retired** code (one the screen had before `code.regenerate`, since 2026-12-09) still routes to the screen (`LobbyDO.route`, `lobby.ts:93-98`); the subtitle routes take it too. In the screen, a `hello` through a retired code is accepted only from a member or the host; anyone else gets `not_found` "no screen with that code on this theatre" and close `4001` (`screen.ts:333-337`). `/resolve` never takes a retired code.
- Unknown code: `404 not_found` before the upgrade. Browsers hide this status (the socket just closes); .NET exposes it (`CollectHttpResponseDetails = true`, `win/src/Kino.Core/Net/ScreenConnection.cs:29-42`).
- If the screen's state is gone, the screen answers `404` with plain text "screen closed" (`kino/theatre/src/screen.ts:192`).
- No `Origin` check, no subprotocol, no authentication at upgrade time. Identity is proven in `hello`.

### 6.2 Per-message pipeline (`kino/theatre/src/screen.ts:214-244`)

For every frame, in this order:

1. Screen closed (state gone) → `error closed` "screen closed", close `4001`.
2. Flood control: one token from the connection's bucket (§11.1). Over budget → `error rate_limited` "too many messages; slow down" (message dropped). Persistent flooding → `error rate_limited` "too many messages", close `4001`.
3. Parse and validate (§7). Failure → `error <code>` with the validation text. **Not fatal, even before `hello`**: the socket stays open and unjoined.
4. Not joined yet: anything but `hello` → `error bad_request` "send hello first", close `4001`.
5. Joined: `hello` again → `error bad_request` "already joined" (not fatal). Other types are handled; a rejection becomes an `error` message, not fatal unless stated.

A Screen DO processes one event at a time; all permission checks use the state at the moment it handles the message.

### 6.3 `hello` and the join checks (`kino/theatre/src/screen.ts:308-381`)

`hello` data:

| Field | Type | Rule |
|---|---|---|
| `protocol` | number | Finite, ≥ 0. |
| `token` | string | 16–128 characters after trimming. Use the 64-hex per-screen token. |
| `name` | string | `cleanName`, 1–32 characters. Updates the member's stored name on every join. |
| `device` | string | `windows`, `linux`, `android` or `web`. Else `bad_request` "unknown device". Windows sends `windows`, web `web`. |
| `password` | string, optional | Trimmed, 1–128. Omit when not needed (do not send `null` or `""`). |
| `claim` | string, optional | Trimmed, 1–128. Only the creator sends it. |

Checks and effects, in order:

| # | Step | On failure (all fatal: `error` then close `4001` with the code as reason) |
|---|---|---|
| 1 | `protocol >= minProtocol` (1) | `update_required` "please update Kino" |
| 2 | `key = SHA-256(token)`; key not in the ban list | `banned` "you are banned from this screen" |
| 3 | Owner claim: if no owner yet, a claim is stored, `claim` was sent and `SHA-256(claim)` matches, then `ownerKey = key` and the claim is consumed for good | (no failure; a wrong claim is ignored) |
| 3b | Retired code: the socket connected with a code the screen had before `code.regenerate`, and the key is neither the owner nor a member | `not_found` "no screen with that code on this theatre" |
| 4 | Password: only if the screen has a password **and** the key is not the owner **and** not already a member. First the attempt limit (5 per key, 30 per screen, within 60 s) | `rate_limited` "too many wrong passwords; try again in a minute" |
| 4b | Then the password itself. A missing password counts as a wrong attempt. | `wrong_password` "wrong password" |
| 5 | Replace: every other connected socket with the same key gets close `4000` "replaced by a newer connection" (no error message first). | — |
| 6 | Capacity (skipped for the owner): `connected others + seats held for other reconnecting viewers >= maxViewers` | `full` "screen is full" |
| 7 | Join: attach `{key, id, name, device, rtt: null, buffering: false}` to the socket; create or update the member record; clear this key's failed passwords and reconnect-grace entry. | — |

A join is **returning** (no "joined" chat line) if the key was in reconnect grace or replaced a live connection.

### 6.4 Order of messages on join

What the theatre sends after a successful `hello`, in order (`kino/theatre/src/screen.ts:358-380`):

| # | To | Message | Condition |
|---|---|---|---|
| 1 | Everyone connected, **including the joiner** | `chat` system "<name> joined" | Not returning |
| 2 | Everyone, including the joiner | `chat` system "<name> is standing in for the host" or "The host is back" | Acting host changed because of this join |
| 3 | The joiner | `welcome` (full snapshot, §8) | Always |
| 4 | Everyone | `viewers` | Always |

So a joiner can receive `chat` **before** `welcome`. Those lines are also inside `welcome.chat`. Windows processes them and then replaces its chat list with `welcome.chat`, deduplicating later `chat` messages by `id`; web ignores everything before `welcome` (`win/src/Kino.Core/ScreenSession.cs:177-181, 499-507`, `web/src/core/session.ts:226-235`). Either works; the safe rule is: **replace all state from `welcome`, then apply later messages, skipping chat ids you already have.**

Client side after `welcome` (both clients):

1. Apply the snapshot (the sync engine is still disabled).
2. Clock-sync burst: 8 × `ping`, 100 ms apart, wait 500 ms, commit (best 3 by RTT, median offset; see [[Reference-Sync]]).
3. Send `rtt { value }` (median RTT of the best 3, rounded to 0.1 ms) if the commit succeeded.
4. Enable the engine and start the 250 ms tick.

The client waits at most **10 s** for `welcome` or an `error` (Windows: `TimeoutException`; web: "the theatre didn't answer"). (`win/src/Kino.Core/ScreenSession.cs:146-205, 550-563`, `web/src/core/session.ts:192-254, 438-458`)

### 6.5 Heartbeats, ping and pong

- There is **no application heartbeat** and no idle timeout on either side. Idle sockets survive hibernation.
- `ping { t0 }` → `pong { t0, ts }`, `ts` = theatre `Date.now()` when the message is handled. Used only for clock sync.
- Client schedule: burst of 8 on join; 3 samples every 2 min; a full burst of 8 when a tick arrives more than 3 s late (sleep, frozen tab); a full burst of 8 after a reconnect; and a full burst of 8 instead of committing when a 3-sample round sees the RTT jump (over 1.5 × and at least 20 ms more, at most once per 10 s; [[Reference-Sync]] §3.5). No pings while reconnecting. Web never runs two bursts at once; Windows can. (`win/src/Kino.Core/ScreenSession.cs:264`, `:550-576`, `:600-640`; `web/src/core/session.ts:311`, `:450-514`)
- Samples with RTT < 0 or > 10,000 ms are discarded (`win/src/Kino.Core/Sync/ClockSync.cs:30`, `web/src/core/sync.ts:92`).
- After every successful commit the client sends `rtt`. The theatre rounds it to an integer and broadcasts `viewers` every time.
- Windows sets .NET `KeepAliveInterval = 30 s` (protocol-level keep-alive frames). Browsers send none.

### 6.6 Leaving

- **Explicit leave:** client sends `leave`, then closes with `1000 "bye"` (Windows waits up to 2 s for the close; web closes 50 ms after `leave`). The theatre posts "<name> left", detaches the socket, closes it with `1000 "left"`, broadcasts `viewers`, and updates presence and the lobby. **No reconnect grace**: the seat is free at once. (`kino/theatre/src/screen.ts:765-777`, `win/src/Kino.Core/ScreenSession.cs:625-633`, `win/src/Kino.Core/Net/ScreenConnection.cs:108-120`, `web/src/core/session.ts:575-586`)
- Web also leaves on `pagehide` (tab closed) (`web/src/ui/App.tsx:276-286`).
- **Close without `leave`** (any code, or network loss): the theatre echoes the close code (1000, 1001–1003, 1007–1014, 3000–4999 are echoed; anything else, such as 1005/1006, is answered with 1000) and puts the viewer in **reconnect grace** (§6.8). (`kino/theatre/src/protocol.ts:484-487`, `screen.ts:246-257, 1184-1196`)

### 6.7 Close codes

| Code | Reason text | Sent by | Meaning | Client reaction |
|---|---|---|---|---|
| `1000` | `left` | Theatre | Answer to `leave`. | Already leaving. |
| `1000` | `bye` | Client | Normal close after `leave`. | — |
| `4000` | `replaced by a newer connection` | Theatre | Same key connected again (another window, tab or device with the same identity, or a reconnect that overtook the old socket). No `error` message precedes it. | **Final**, no reconnect. Windows: "You opened this screen again somewhere else with the same profile, so this window left it." Web: "You joined this screen from another tab or device." |
| `4001` | the error code, e.g. `kicked` | Theatre | Rejected. Always preceded by an `error` message with the same code. | **Final**, no reconnect. Text: §10. |
| any other (1001, 1005, 1006, …) | — | Network or peer | Dropped. | Reconnect (§6.8). |

Clients treat only `4000` and `4001` as final (`win/src/Kino.Core/Net/ScreenConnection.cs:9-13`, `web/src/core/session.ts:283-287`).

### 6.8 Reconnect and member claim

**Theatre side** (`kino/theatre/src/screen.ts:42, 266-273, 1184-1196`):

- A joined socket that closes or errors without `leave` is marked away: `away[key] = now`.
- For **60 s** the viewer stays in `viewers` with `connected: false` and keeps their seat (it counts toward capacity for others).
- Grace over: removed from the list, system chat "<name> left", `viewers` broadcast.
- Kicked and banned viewers get no grace.
- Rejoining with the same token within or after grace needs **no password** (they are a member for the screen's lifetime) and restores roles, overrides, mute, co-host rank and ownership. A rejoin inside grace (or replacing a live socket) posts no "joined" line.

**Client side** (`win/src/Kino.Core/ScreenSession.cs:16-19, 236-285`, `web/src/core/session.ts:31-32, 280-326`):

| Rule | Windows | Web |
|---|---|---|
| Trigger | Close that isn't `4000`/`4001`, on the current connection, after the join finished | same |
| Window | 60 s from the drop | same |
| Delay before attempt *n* | 300 ms, 1 s, 2 s, 3 s, then 5 s for every later attempt | same |
| Attempt | New socket, `hello` **without** password and claim, 10 s welcome timeout | same |
| Stop: rejection | Any `error` code or close `4001` → end with that code | same |
| Stop: screen gone | Upgrade refused with HTTP 404 → end with `closed` | Browser hides the status: after each failed attempt, `GET /resolve/<code>`; `404` → end with `closed` |
| Window over | End: "couldn't reconnect (<last reason>)" | same |
| While reconnecting | Playback continues on the last anchor; no `status` reports, no periodic re-sync; commands are dropped silently (not queued) | same |
| After success | Apply the new `welcome` as a full replacement; status reporter reset to `sync`; clock: full 8-sample burst (`win/src/Kino.Core/ScreenSession.cs:264`) | same |

---

## 7. Client to theatre messages

### 7.1 Validation helpers (`kino/theatre/src/protocol.ts:229-313`)

| Helper | Rule | Error text |
|---|---|---|
| `str(v, max, min=1)` | Must be a string; **trimmed**; length (UTF-16 units) in `[min, max]`. | "<field> must be a string" / "<field> must be <min>-<max> characters" |
| `cleanName(v, max)` | `str` with limit `4 × max`, then remove `U+0000–U+001F` and `U+007F`, collapse whitespace runs to one space, trim; final length 1–max. | "<field> must be 1-<max> characters" |
| `num(v, min, max)` | Finite JSON number in `[min, max]`. | "<field> must be a number in [<min>, <max>]" |
| `bool(v)` | JSON boolean. | "<field> must be boolean" |
| viewer id | `^[0-9a-f]{12}$` | "viewer must be a viewer id" |
| role id | `^[a-z0-9]{1,16}$` | "role must be a role id" |
| item id | `^i[0-9]{1,9}$` | "id must be an item id" |
| colour | `null` or `^#[0-9a-f]{6}$` (case-insensitive), stored lower-case | "colour must be #rrggbb or null" |
| permissions | Array of at most 64 known permission names (§9.8); duplicates removed | "<field> must be an array" / "unknown permission X" |
| chat text | String; `\r\n`/`\r` → `\n`; remove control chars except `\n`; 3+ newlines → 2; trim; 1–500 | "text must be a string" / "messages must be 1-500 characters" |

All validation errors are `bad_request`. Every message that targets a viewer by id also fails with `not_found` "no such viewer" if no member's key starts with that id.

**NewItem** (used by `load` and `playlist.add`, `kino/theatre/src/protocol.ts:287-313`):

| `kind` | Rules |
|---|---|
| `local` | `name` cleanName 1–260 (file name only, never a path). `duration` omitted/null → `null`, else 0–10,000,000 s. `url` ignored. |
| `url` | As `local`, plus `url` required: trimmed, 1–2048, must start with `http://` or `https://` (case-insensitive). Error "url must be http(s)". |
| `youtube` | `url` required (1–2048): a bare 11-character id `[A-Za-z0-9_-]{11}`, or an `https://` link on `youtube.com`, `www.`, `m.`, `music.` (`/watch?…v=`, `/shorts/`, `/embed/`, `/live/`) or `youtu.be/`. Stored as `https://www.youtube.com/watch?v=<id>`. Error "not a YouTube video link". |
| other | "kind must be local, url or youtube" |

Permission for adding: any `local` item needs `playlist.add`; any `url` or `youtube` item needs `playlist.add_external` (`kino/theatre/src/screen.ts:1174-1177`). Playlist cap: 200 items in total ("playlists hold at most 200 items").

### 7.2 Permission checks (`kino/theatre/src/screen.ts:838-870`, `rbac.ts`)

| Check | Rule | Error (`forbidden` unless noted) |
|---|---|---|
| `require(p)` | Owner and acting host have every permission. Else per-viewer deny → false; per-viewer allow → true; else any of the viewer's roles has it. | "you don't have permission: <p>" |
| `requireOwner` | Key equals `ownerKey`. The acting host does **not** pass. | "only the host can do that" |
| `requireOutranks(target)` | rank(actor) > rank(target). Ranks: owner 1000; co-host or acting host 900; else highest custom role position (1–899); else 0. | "you can only do that to viewers ranked below you" |
| `requireGrantable(perms)` | Every permission handed out must be in the actor's effective set. | "you can't grant permissions you don't have: a, b" |

Full role model: [[Reference-People-and-Roles]].

### 7.3 Session and status

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `hello` | §6.3 | not joined | Join | §6.4 |
| `ping` | `t0`: finite number | joined | Replies to sender only | `pong {t0, ts}` to sender |
| `name.set` | `name`: cleaned like `hello`'s name, 1–32 | joined (feature `name.set`, 2026-12-09) | Unchanged name → nothing. Else 5 per 60 s (`rate_limited` "slow down a little"); stores the name on the connection and the member. Clients must send the new name in later `hello`s. | `viewers`; `cohosts` if a co-host; `hold` if held for them; `chat` `<old> is now called <new>` (not for chat-muted viewers); lobby host name |
| `rtt` | `value`: number 0–60,000 (ms) | joined | Stores `round(value)` on the connection | `viewers` (always) |
| `status` | `value`: `sync`, `catching`, `buffering`, `mismatch`, `waiting`, `nofile` | joined | Stores status; `buffering = (value == "buffering")`. Not buffering any more → removed from the hold-ignore list. Then re-evaluates the buffering hold. | `viewers` if status or buffering changed; possibly `anchor`/`hold`/`chat` from the hold logic |
| `buffering` | `value`: boolean | joined | Legacy form of `status`: `true` = `buffering`, `false` = `sync`. Neither client sends it. | as `status` |
| `leave` | `{}` | joined | §6.6 | `chat`, `viewers` |

Clients send `status` only on change, debounced 1 s; `buffering` only after it has lasted 2 s (no debounce then); a fresh connection starts at `sync` (`win/src/Kino.Core/Sync/StatusReporter.cs`, `web/src/core/sync.ts:401-450`).

### 7.4 Playback

The anchor maths is in `kino/theatre/src/anchor.ts`. `lead = clamp(maxRtt / 2 + 150, 200, 800)` ms, where `maxRtt` is the largest `rtt` among connected viewers, counting a viewer without one as 200 ms (`anchor.ts:11-13`, `screen.ts:1179-1182`).

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `play` | `{}` | `playback.toggle` | If a buffering hold is active: "resume anyway" (as `hold.release`). Else if paused: `state = playing`, `position` unchanged, `at = now + lead`, `seq + 1`. Already playing: nothing. | `anchor` (if changed) |
| `pause` | `{}` | `playback.toggle` | If held: clear the hold (no auto-resume). If playing: `position = E(now)`, `at = now`, `seq + 1`. Already paused: nothing. | `hold null` (if held), `anchor` (if changed) |
| `seek` | `to`: 0–10,000,000 s | `playback.seek` | `position = to`; `at = now + lead` if playing, else `now`; `seq + 1`. Always a new anchor; not clamped to the item's duration. | `anchor` |
| `reanchor` | `position` 0–10,000,000, `at` finite | anyone joined | **Validated, then ignored** (since 2026-12-01). Do not send it. | — |
| `hold.release` | `{}` | `playback.toggle` | Adds everyone buffering now to the ignore list, clears the hold, posts "<name> resumed without waiting" if a hold was active, and plays (scheduled start) if paused. | `hold null`, `chat`, `anchor` |

`E(now)` = `position` if paused or `now <= at`, else `position + rate × (now − at) / 1000`. Clients ignore an anchor whose `seq` is lower than the last applied one; an equal `seq` replaces the stored anchor silently (`web/src/core/sync.ts:264-272`). Behaviour of the buffering hold and its 10 s cool-down: [[Reference-Sync]].

### 7.5 Items and playlist

Making an item current (`setCurrent`, `kino/theatre/src/screen.ts:1141-1155`): clear any hold (broadcast `hold null`), clear the YouTube "ended" list, set the item, new anchor `{itemId, paused, position 0, rate 1, at now, seq + 1}`, and for a playing start `state = playing, at = now + lead` (same `seq`). Broadcast order: `item`, then `chat` "Now playing: <name>" (if an item), then `anchor`.

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `load` | NewItem | add permission by kind | "Open now": insert right after the current item (at index 0 if none), make it current, **paused** at 0. | `playlist`, `item`, `chat`, `anchor` |
| `playlist.add` | `items`: 1–200 NewItems; `at` optional 0–1000 | add permission by kind | Insert at `round(at)` clamped to the list (default: end). If nothing is current, the first new item becomes current, paused. | `playlist` (+ `item`, `chat`, `anchor`) |
| `playlist.remove` | `id` | `playlist.remove` | `not_found` "no such item" if absent. Remove; delete that item's shared subtitles. If it was current: the next item, else the previous, else none becomes current, keeping playing/paused. | `playlist`, `subs` (if any dropped), (+ `item`, `chat`, `anchor`) |
| `playlist.move` | `id`; `to`: 0–1000 | `playlist.reorder` | `not_found` if absent. Remove and re-insert at `round(to)` clamped. | `playlist` |
| `playlist.play` | `id` | `playback.skip` | `not_found` if absent. Make it current and **play** (scheduled start). | `item`, `chat`, `anchor` |
| `skip` | `direction`: `next` or `previous` | `playback.skip` | Neighbour of the current item; with no current item `next` = first item. None → `bad_request` "this is the last item" / "this is the first item" (no wrap). `next` always plays; `previous` keeps the playing/paused state. | `item`, `chat`, `anchor` |
| `item.ended` | `id` | joined | Only for the current **YouTube** item (else silently ignored). Records the sender. When every connected viewer has sent it, the item ends (as below). Disconnects re-check. | as item end |
| `item.duration` | `id`; `duration`: 0.1–10,000,000 s | owner or acting host only (`forbidden` "only the host can set an item's length") | `not_found` "no such item" if absent. Ignored if the item's duration is already known (first answer wins). Sets it on the playlist entry and on the current item. | `playlist`, `item` (if current) |
| `item.tracks` | `id`; `audio` and/or `subtitle`: omitted = unchanged, `null` = clear, else `{ default?, allowed? }` (below) | `tracks.control` (feature `tracks.control`, 2026-12-13) | 10 per 60 s per connection (`rate_limited` "slow down a little"); `not_found` "no such item". Each part sent as an object is stored as `{ default, allowed, rev: ++trackSeq, by: <sender's name> }` (a re-send of the same choice also gets a new `rev`); a part sent as `null` is removed; when neither part is left the item has no `tracks`. A `null` for a part that is already absent changes nothing; if nothing changed, nothing is sent. Sets it on the playlist entry and on the current item. | `playlist`, `item` (if current), `chat` "<name> changed the audio track for <item>" / "… the subtitles for …" / "… the audio track and subtitles for …" |

**`item.tracks` validation** (`kino/theatre/src/tracks.ts`), all `bad_request`:

| Field | Rule | Error text |
|---|---|---|
| `id` | item id | "id must be an item id" |
| `audio`, `subtitle` | at least one present; each `null` or an object | "send audio, subtitle or both" / "audio must be an object or null" |
| `<part>.default` | omitted or `null` → none; a track; for `subtitle` also the string `"off"` | "audio.default must be a track" / `subtitle.default must be a track or "off"` |
| `<part>.allowed` | omitted or `null` → any; else an array of 1–32 tracks (and `"off"` for `subtitle`), no index (or `"off"`) twice | "audio.allowed must be a list of 1-32 tracks, or null" / "audio.allowed lists the same track twice" |
| default and allowed | when both are set, the default's index (or `"off"`) must be in `allowed` | "audio.default must be one of the allowed tracks" |
| both `null` | a part with neither a default nor a lock is a clear (stored as `null`) | — |
| track `index` | integer 1–999 (1-based within its kind, in the setter's copy) | "audio.default.index must be a whole number from 1 to 999" |
| track `lang` | omitted, `null` or `""` → absent; trimmed; `^[A-Za-z]{1,8}(-[A-Za-z0-9]{1,8})*$`, at most 16 | "… .lang must be a language tag such as en, jpn or pt-BR (at most 16 characters)" |
| track `title` | omitted, `null` or blank → absent; else cleanName 1–100 | "… .title must be 1-100 characters" |
| track `codec` | omitted, `null` or `""` → absent; trimmed; `^[A-Za-z0-9][A-Za-z0-9_.+-]{0,31}$` | "… .codec must be a codec name (at most 32 letters, digits and . _ + -)" |
| track `channels` | omitted or `null` → absent; audio only; integer 1–64 | "… .channels is only for audio tracks" / "… .channels must be a whole number from 1 to 64" |
| track `forced` | omitted or `null` → absent; subtitles only; boolean | "… .forced is only for subtitle tracks" / "… .forced must be boolean" |
| track `external` | omitted, `null` or `false` (not stored); `true` is refused | "… : only tracks that come with the video can be chosen for everyone" / "… .external must be boolean" |
| other track fields | ignored, not stored | — |
| whole screen | the stored `tracks` of all items together at most 200,000 characters of JSON (keeps `welcome` and `playlist` under the 1 MiB WebSocket frame) | "this screen holds too many track choices; clear some on other items first" |

The `…` in the texts is the field path, e.g. `subtitle.allowed[2].lang`. How clients apply, match and show the parts:
[[Reference-Subtitles-View-and-Storage]] §3.4 and [[docs]] §13.8.

**Item end** (`kino/theatre/src/screen.ts:277-279, 1158-1164`, `playlist.ts:50-62`): for a playing non-YouTube current item with a known duration and `rate > 0`, the end is `at + (duration − position) × 1000 / rate`. The alarm fires there; at `now >= end − 50 ms` the item ends: with `autoAdvance` and a next item, that item becomes current and plays; otherwise the anchor pauses at `position = duration` (or `E(now)`), `seq + 1`.

### 7.6 Ready check

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `ready.start` | `{}` | `screen.ready_check` | New check `{id: ++seq, by: <name>, deadline: now + 30,000, answers: {<starter id>: true}, done: false}`. Replaces any running one. | `ready` |
| `ready.answer` | `id`: number ≥ 0; `ready`: boolean | joined | If no check, done, or other id → `bad_request` "that ready check is over". Else records the answer. When every connected viewer has answered: done. | `ready` |

At the deadline, or when all have answered: `done = true`, broadcast `ready`, then system chat "Everyone is ready" or "Ready check: X of Y ready" (counted over connected viewers). Disconnects re-check completion. (`kino/theatre/src/screen.ts:461-476, 933-955`)

### 7.7 Chat and reactions

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `chat.send` | `text`: chat text 1–500 | `chat.send`, not muted | Rate limit (shared with GIFs). Stores and broadcasts a chat message. | `chat` (to everyone, sender included) |
| `chat.gif` | `url`: 1–2048, `https`, no user/password/port, host matching `media[0-9]?.giphy.com`, `i.giphy.com`, `media.tenor.com`, `c.tenor.com` or `static.klipy.com`; `width`, `height`: omitted/null or 1–4096 (rounded); `title`: omitted/null/`""` → null, else cleanName 1–100 | `chat.gif`, not muted | As `chat.send`, `kind: "gif"`. Error "GIFs must come from a supported GIF service". | `chat` |
| `react` | `emoji`: one emoji (feature `react.emoji`, 2026-12-12; the rule in [[Reference-Chat-and-Notices]] §6.1: ≤ 32 UTF-16 code units, ZWJ-joined Extended_Pictographic pieces each with an optional U+FE0F, skin tone or tag sequence, or a flag, or a keycap); the legacy 👍 ❤️ 😂 😮 😢 🔥 👏 🎉 stay valid | `chat.react`, not muted | Own rate limit (10 per 5 s). Never stored. Error "a reaction must be one emoji" (before 2026-12-12 "unsupported reaction"). Forwarded to every client: all released ones draw `emoji` as text. | `react {from, name, emoji}` (sender included) |

Muted: `forbidden` "you are muted in this screen". Rate limit: `rate_limited` "slow down a little" (§11). History keeps the last 100 messages (`kino/theatre/src/chat.ts`, `screen.ts:480-493, 509-514`). See [[Reference-Chat-and-Notices]].

### 7.8 Roles and moderation

| Type | Data | Who | Theatre does / errors | Broadcasts |
|---|---|---|---|---|
| `roles.create` | `name` cleanName 1–32; `colour` omitted → null, else colour; `permissions` (default `[]`); `position` optional 1–899 | `roles.manage` | At most 20 custom roles ("at most 20 roles", `bad_request`). Default position: one above the highest custom role below the actor, capped at actor rank − 1 and 899. The position (given or default) is rounded to an integer first; it must then be ≥ 1 and below the actor's rank ("a role must rank below your own") (`kino/theatre/src/screen.ts:605-606`). Permissions must be grantable. New id `r<n>`. | `roles` |
| `roles.update` | `id`; optional `name`, `colour` (null clears), `permissions`, `position` 1–899 | `roles.manage` | `not_found` "no such role". `cohost` → "the Co-host role can't be edited". Role must rank below the actor ("you can only edit roles below your own"). Built-in (`viewer`): only `permissions` ("only the Viewer role's permissions can be changed"). A new position is rounded, then must be below the actor ("a role must rank below your own"), and is stored rounded (`screen.ts:630-631`, `:641`). Only **added** permissions must be grantable. | `roles`, `viewers` |
| `roles.delete` | `id` | `roles.manage` | Built-in → "built-in roles can't be deleted". Below the actor ("you can only delete roles below your own"). Removed from every member. | `roles`, `viewers` |
| `roles.assign` | `viewer`, `role`, `assigned`: boolean | `roles.assign` | Built-in role → `bad_request` "co-hosts are set by the host; everyone has the Viewer role". Role below actor ("you can only assign roles below your own"). Target outranked. | `viewers`; `chat` "<name> is now <role>" / "<name> is no longer <role>" if it changed |
| `viewer.overrides` | `viewer`, `allow` (default `[]`), `deny` (default `[]`) | `roles.manage` | Target outranked. Newly added allows must be grantable; denies are unrestricted. Replaces both lists. | `viewers` |
| `viewer.mute` | `viewer`, `muted`: boolean | `viewers.mute` | Target outranked. Chat mute only. | `viewers` |
| `viewer.kick` | `viewer` | `viewers.kick` | Target outranked. Their sockets get `error kicked` "you were removed from the screen" + close `4001`; no grace. They may rejoin (no password needed). | `viewers`; `chat` "<name> was removed by <actor>" only if the target was connected or in reconnect grace (`kino/theatre/src/screen.ts:704-712`, `:1114-1127`) |
| `viewer.ban` | `viewer` | `viewers.ban` | Target outranked. Key added to the ban list for the screen's lifetime; removed from co-hosts; sockets get `error banned` "you are banned from this screen" + close `4001`. Works on members who are offline. | `cohosts` (if they were one), `viewers`; `chat` "<name> was banned by <actor>" |
| `cohosts.set` | `viewers`: array of ≤ 25 viewer ids (deduplicated), priority order | owner only | Each must be a member. Owner in the list → `bad_request` "the host can't be a co-host". Replaces the list. | `chat` per added/removed ("… is now a co-host" / "… is no longer a co-host"), `viewers`, `cohosts` |
| `host.transfer` | `viewer` | owner only | Target is already owner: nothing. Target must be connected (`bad_request` "the new host must be present"). Old owner becomes co-host #1. | `chat` "<name> is now the host", `viewers`, `cohosts` |
| `screen.close` | `{}` | owner only | Closes the screen: everyone gets `error closed` "the host closed the screen" + close `4001`; lobby row and all storage deleted. | — |

Both clients send the whole co-host list for every change (add at the end, remove, swap neighbours) (`win/src/Kino.Core/ScreenSession.cs:422-437`, `web/src/core/session.ts:540-553`).

### 7.9 Screen settings, invite and subtitles

**`settings.update`** (needs `screen.settings`, `kino/theatre/src/screen.ts:781-808`). All fields optional; only those present change.

| Field | Rule |
|---|---|
| `name` | cleanName 1–64 |
| `visibility` | `public` or `private` |
| `password` | Trimmed, 1–128 |
| `hidden` | boolean |
| `maxViewers` | number 2–25, rounded. Lowering it never removes anyone. |
| `showDevices` | boolean. Off → every `ViewerInfo.device` is `null`, for everyone including yourself. |
| `autoAdvance` | boolean |
| `bufferingPolicy` | `keep` or `wait` |
| `showNowPlaying` | boolean (since 2026-12-09, default `false`): the lobby shows the current item's name while the screen is public |
| `youtubeQuality` | one of the numbers 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320 or the string `"auto"` (feature `youtube.quality`, 2026-12-13; default 1080): the highest picture height for YouTube items on clients that play YouTube themselves ([[docs]] §15.6). Error "youtubeQuality must be auto or one of 144, 240, 360, 480, 720, 1080, 1440, 2160, 4320" |

Visibility rules, applied when any of `visibility`, `password`, `hidden` is present: target = `visibility` or the current one. **Private:** a non-empty `password` replaces the hash; with no hash at all → `bad_request` "private screens need a password"; `hidden` = given or current. **Public:** password cleared, `hidden = false` (a password or `hidden` sent while staying public is discarded). Viewers already in keep their place; members never need the new password.

Broadcasts: `screen` (always, even for `{}`; per viewer, see §9.4), `viewers` if `showDevices` was sent; lobby row updated (including `nowPlaying`). Then: `bufferingPolicy: "keep"` while held → the hold is released silently; otherwise the hold is re-evaluated.

| Type | Data | Who | Theatre does | Broadcasts |
|---|---|---|---|---|
| `code.regenerate` | `{}` | `screen.invite` | Up to 8 random codes; `bad_request` "couldn't allocate a new code; try again" if all taken. The old code stops resolving at once; connected viewers are unaffected. It becomes a retired code (routes members only, §6.1). Only `screen.invite` holders get the new code (§9.4). Clients use `screen.code` for subtitle HTTP and reconnects (all update it from `screen`). | `screen` (per viewer) |
| `subs.unshare` | `id`: `^s[0-9]{1,9}$` ("id must be a subtitle id") | the sharer; or `subtitles.share` and outranking the sharer (if still a member) | `not_found` "no such subtitles". Deletes the meta and the stored file. | `subs` |

---

## 8. Theatre to client messages

| Type | `data` | Sent to | When |
|---|---|---|---|
| `welcome` | `{ self, screen, viewers, roles, coHosts, playlist, chat, subs, ready, hold, item, anchor, serverTime }` | joiner | Successful `hello` (§6.4) |
| `pong` | `{ t0, ts }` | sender | Every `ping` |
| `anchor` | `Anchor` | all | Any timeline change |
| `item` | `Item` or `null` | all | Current item changed, or its duration or tracks for everyone changed |
| `playlist` | `Item[]` | all | Added, removed, moved, or a duration or an item's tracks for everyone changed |
| `viewers` | `ViewerInfo[]` | all | Join, leave, disconnect, grace expiry, rtt, status change, roles, overrides, mute, co-hosts, transfer, kick, ban, `showDevices` |
| `roles` | `Role[]` | all | Role created, edited or deleted |
| `cohosts` | `CoHostInfo[]` | all | `cohosts.set`, `host.transfer`, a co-host banned |
| `screen` | `ScreenInfo` | all, **per viewer** (§9.4) | `settings.update`, `code.regenerate`; to one viewer when they gain or lose `screen.invite` (right after the `viewers` that shows it) |
| `chat` | `ChatMessage` | all | Text, GIF or system line |
| `react` | `{ from, name, emoji }` | all | `react` |
| `subs` | `SubMeta[]` (full list) | all | Shared or removed |
| `ready` | `ReadyCheck` or `null` | all | Started, answered, finished |
| `hold` | `string[]` (names) or `null` | all | Buffering hold started, changed, ended |
| `error` | `{ code, message }` | sender (or the target, for kick/ban/close) | A rejection; fatal ones are followed by close `4001` |

`welcome` fields:

| Field | Type | Notes |
|---|---|---|
| `self` | `ViewerInfo` | You. Later, find yourself in `viewers` by `self.id`. |
| `screen` | `ScreenInfo` | The current `code` only with `screen.invite` (§9.4). |
| `viewers` | `ViewerInfo[]` | Connected viewers (socket order), then viewers in reconnect grace (`connected: false`). |
| `roles` | `Role[]` | Built-in first, then custom, in creation order. |
| `coHosts` | `CoHostInfo[]` | Priority order, present or not. |
| `playlist` | `Item[]` | |
| `chat` | `ChatMessage[]` | Last ≤ 100, oldest first. |
| `subs` | `SubMeta[]` | |
| `ready` | `ReadyCheck` or `null` | The last check stays here after it is done. |
| `hold` | `string[]` or `null` | |
| `item` | `Item` or `null` | |
| `anchor` | `Anchor` | |
| `serverTime` | number | Theatre ms when sent. Unused by both clients. |

Client parsing: Windows maps unknown types to `Unknown` and drops them, and skips (and logs as `ignored a malformed message (<exception type>)`) any frame that fails to parse: bad JSON, no `type`, or a field of the wrong kind. An exception thrown while handling a parsed message is logged as `handling <message type> failed: …` and the connection carries on (`win/src/Kino.Core/Net/ScreenConnection.cs:85-97`); web keeps only the 15 known types and ignores everything else (`win/src/Kino.Core/Protocol/Messages.cs:146-173`, `web/src/core/protocol.ts:152-181`). Web treats most `welcome` fields as optional (defaults `[]`/`null`) for older theatres; Windows does the same with record defaults.

System chat lines (all `kind: "system"`, `from`/`name` null): "<n> joined", "<n> left", "<n> was removed by <m>", "<n> was banned by <m>", "<n> is now a co-host", "<n> is no longer a co-host", "<n> is now the host", "<n> is now <role>", "<n> is no longer <role>", "<n> is standing in for the host", "The host is back", "Now playing: <item>", "<n> shared subtitles: <file> (for <item>)", "Waiting for <a, b>…", "<n> resumed without waiting", "Everyone is ready", "Ready check: X of Y ready", "<n> changed the audio track for <item>", "<n> changed the subtitles for <item>", "<n> changed the audio track and subtitles for <item>" (`item.tracks`, 2026-12-13). An unknown member name is shown as "Someone".

---

## 9. Shared types

### 9.1 Anchor

| Field | Type | Meaning |
|---|---|---|
| `itemId` | string \| null | Current item |
| `state` | `"playing"` \| `"paused"` | |
| `position` | number (s) | Media position at theatre time `at` |
| `rate` | number | Always 1 today |
| `at` | number (ms) | Theatre time; up to 800 ms in the future for a scheduled start |
| `seq` | number | +1 on every change; persisted per screen |

### 9.2 Item

`{ id, kind: "local"|"url"|"youtube", name, duration: number|null, url?, tracks? }`. `url` is present for `url` and `youtube` (canonical watch URL), absent for `local`. `tracks` (feature `tracks.control`, 2026-12-13) is present only while a part is set:

```
tracks   = { audio: Part | null, subtitle: Part | null }
Part     = { default: Track | "off" | null, allowed: (Track | "off")[] | null, rev: number, by: string }
Track    = { index: number, lang?: string, title?: string, codec?: string, channels?: number, forced?: boolean }
```

`"off"` only in `subtitle`. `rev` comes from one counter per screen (`trackSeq`), so it only grows; a client applies a
part's default when its `rev` is higher than the one it applied for that item ([[Reference-Subtitles-View-and-Storage]]
§3.4). `by` is the setter's display name at the time. Example: `protocol/examples/server/playlist.json`.

### 9.3 ViewerInfo (`kino/theatre/src/screen.ts:1209-1245`)

| Field | Type | Notes |
|---|---|---|
| `id` | string | 12 hex |
| `name` | string | Display name from the latest `hello` |
| `device` | `windows`\|`linux`\|`android`\|`web`\|null | `null` when `showDevices` is off |
| `isHost` | boolean | Owner |
| `rtt` | number\|null | Integer ms; `null` until reported and while away |
| `buffering` | boolean | `status == "buffering"` |
| `roles` | string[] | Custom role ids only |
| `coHost` | number\|null | 1-based priority |
| `actingHost` | boolean | Highest-priority connected co-host while the owner is not connected |
| `muted` | boolean | Chat mute |
| `allow`, `deny` | Permission[] | Per-viewer overrides |
| `permissions` | Permission[] | Effective set, computed by the theatre. Clients use it to enable controls; never re-implement the rules. |
| `connected` | boolean | `false` during reconnect grace |
| `status` | `sync`\|`catching`\|`buffering`\|`mismatch`\|`waiting`\|`nofile` | Last reported; `sync` for a new connection and for away viewers |

### 9.4 ScreenInfo

`{ code, name, visibility: "public"|"private", hidden, maxViewers, showDevices, autoAdvance, bufferingPolicy: "keep"|"wait", showNowPlaying, youtubeQuality }`.

- `showNowPlaying` (boolean) since 2026-12-09; absent on older theatres (treat as `false`, and don't offer the setting).
- `youtubeQuality` (144, 240, 360, 480, 720, 1080, 1440, 2160, 4320 or `"auto"`; default 1080) since 2026-12-13,
  feature `youtube.quality`; absent on older theatres (native clients use 1080, and don't offer the setting).
- **`code` is per viewer** (C-6.11, feature `invite.permission`, `disclose.ts:24-36`): with `screen.invite`, the current code; without it, the code that viewer already has (the one they connected with, or the last one sent while they had the permission), never a newer one. It is never empty, absent or `null`, because every client reconnects (`/screens/<code>/ws`) and fetches subtitles with it: Windows 0.3.0 passes it to `Uri.EscapeDataString` (throws on `null`), Android 0.3.3 parses `code: String` with no default, and `""` routes nowhere. A retired code still routes members (§6.1), so clients keep using `screen.code` as before.
- Clients show the code, links and invite controls only when their own `permissions` contain `screen.invite` (the same check on older theatres).

### 9.5 Role

`{ id, name, colour: "#rrggbb"|null, position, permissions, builtin }`. Built-ins: `cohost` ("Co-host", `#e8a33d`, 900, every permission, fixed; a screen stored before a permission existed gets it when loaded, so `tracks.control` too) and `viewer` ("Viewer", null, 0, `chat.send`, `chat.gif`, `chat.react`) (`kino/theatre/src/rbac.ts:58-70`).

### 9.6 ChatMessage, ReadyCheck, SubMeta, CoHostInfo

| Type | Fields |
|---|---|
| `ChatMessage` | `id` number, `at` ms, `kind` `text`\|`gif`\|`system`, `from` viewer id\|null, `name` (at the time)\|null, `text` string\|null, `gif` `{url, width, height, title}`\|null |
| `ReadyCheck` | `id` number, `by` starter's name, `deadline` ms, `answers` `{ viewerId: boolean }`, `done` boolean |
| `SubMeta` | `id`, `itemId`, `name`, `format` `srt`\|`vtt`\|`ass`\|`ssa`, `size` (compressed bytes), `from` viewer id, `fromName` |
| `CoHostInfo` | `id`, `name` (`"?"` if unknown) |

### 9.7 Lobby and HTTP types

See §5. `LobbyScreen = { code, name, visibility, viewers, maxViewers, host, nowPlaying? }` (`nowPlaying`: string or `null`, since 2026-12-09).

### 9.8 Permission names

`playback.toggle`, `playback.seek`, `playback.skip`, `playlist.add`, `playlist.add_external`, `playlist.remove`, `playlist.reorder`, `subtitles.share`, `tracks.control` (2026-12-13), `screen.ready_check`, `screen.settings`, `screen.invite`, `chat.send`, `chat.gif`, `chat.react`, `viewers.mute`, `viewers.kick`, `viewers.ban`, `roles.assign`, `roles.manage`. The theatre always returns them in this order (`kino/theatre/src/rbac.ts:4-24`).

---

## 10. Error codes and user-facing texts

Theatre codes (`kino/theatre/src/protocol.ts:169-179`) plus `internal` (HTTP only).

| Code | Fatal on WS? | Theatre messages | Windows shows | Web shows |
|---|---|---|---|---|
| `bad_request` | Only "send hello first" | Validation texts (§7.1), "already joined", "send hello first", "this is the last item", "this is the first item", "that ready check is over", "the host can't be a co-host", "the new host must be present", "private screens need a password", "couldn't allocate a new code; try again", "at most 20 roles", HTTP: "invalid JSON", "expected a WebSocket upgrade" (426) | Theatre message (toast, or next to the Roles/Screen form) | Theatre message (toast) |
| `update_required` | Yes | "please update Kino" | Join: "This version of Kino is too old for that theatre. Please update." Session end: "This version of Kino is too old for the theatre. Download the latest version." | "This theatre needs a newer version of Kino. Reload the page." |
| `not_found` | No | WS: "no such item", "no such viewer", "no such role", "no such subtitles". HTTP 404: "no screen with that code on this theatre", "unknown route" | In session: theatre message. Session end: "The screen has closed." | "That screen doesn't exist (any more)." (also for in-session errors, see §17) |
| `forbidden` | No | "you don't have permission: <p>", "only the host can do that", "you can only do that to viewers ranked below you", "you can't grant permissions you don't have: …", "you are muted in this screen", role-rank texts (§7.8), "only the host can set an item's length"; HTTP 403: "missing token", "join the screen first" | Theatre message | Theatre message (fallback "You don't have permission to do that.") |
| `wrong_password` | Yes | "wrong password" | "Wrong password." (password box cleared and refocused) | Password dialog reopens with "Wrong password." |
| `full` | Yes | "screen is full" | Join: "That screen is full." Lobby row already full: "“<name>” is full." Session end: "The screen is full." | "This screen is full." |
| `banned` | Yes | "you are banned from this screen" | Join: "You are banned from that screen." While in the screen: "You are banned from this screen." Reconnect rejected: "You're banned from this screen." | Join: "You can't join this screen." While in the screen: "You are banned from this screen." |
| `rate_limited` | Password limit and flood close: yes. Others: no | "too many wrong passwords; try again in a minute", "too many messages; slow down", "too many messages", "slow down a little"; HTTP 429: "too many screens created from here recently; try again in a few minutes" | HTTP 429: "Too many attempts. Wait a few minutes and try again." WS: theatre message | Theatre message; in the chat panel within 3 s of a chat action: "Slow down a little." |
| `kicked` | Yes | "you were removed from the screen" | "You were removed from the screen." | "You were removed from the screen." |
| `closed` | Yes | "screen closed", "the host has left, so the screen closed", "the host closed the screen" | In session: the theatre message, capitalised, with a full stop. Join: "That screen has closed." | In session: the theatre message, capitalised, with a full stop. Otherwise "The screen has closed." |
| `internal` | (HTTP) | 500 "internal error", 503 "could not allocate a screen code" | The message as a sentence: "Internal error.", "Could not allocate a screen code." | The message |

How texts are chosen:

- **Windows** (`win/src/Kino.App/MainWindow.Lobby.cs:480-501`, `MainWindow.xaml.cs:198-211`, `win/src/Kino.Core/SessionEnd.cs`): join/create failures go through `FriendlyError`; network errors and timeouts give "Couldn't reach the theatre. Check your connection and try again."; any other theatre error with a code shows the theatre's message as a sentence (`Sentence`: trimmed, first letter upper-cased, a full stop added unless it ends in `.`, `!`, `?` or `)`; e.g. "Private screens need a password (1-128 characters)."); anything else shows the exception message. In a session, an `error` with `kicked`/`banned`/`closed` is kept and shown in the lobby when the socket closes (capitalised + "."); other errors are shown at once. Session-end reasons without such a message go through `SessionEnd.Describe` (also "The connection to the screen dropped and couldn't be restored within a minute.", and "You left the screen (<reason>)." for anything else).
- **Web** (`web/src/ui/common.tsx:44-71`, `App.tsx:161-186, 244-253`, `ScreenView.tsx:156`, `Chat.tsx:39-46`): `describeError(code, fallback)` everywhere; in a session the final `kicked`/`banned`/`closed` message is kept (`finalMessage`) and shown capitalised + "." on leaving; other session-end reasons go through `describeError(reason, reason)`, so unmapped reasons appear raw (e.g. "rate_limited"). A reason that starts with "couldn't reconnect" becomes "The connection to the screen dropped and couldn't be restored within a minute." (the same sentence as Windows; `web/src/ui/common.tsx:46`).

---

## 11. Rate limits and size limits

### 11.1 Rate limits

| Limit | Value | Scope | On excess | Source |
|---|---|---|---|---|
| WebSocket message bucket | Capacity 40, refill 8 per second | Per connection, in memory (reset when the screen object is evicted or wakes from hibernation) | Message dropped, `rate_limited` "too many messages; slow down" | `kino/theatre/src/ratelimit.ts:4`, `screen.ts:218-223` |
| Flood close | Each dropped message adds a strike; each accepted one removes 0.1; at 25 strikes | Per connection | `rate_limited` "too many messages", close `4001` (a joined viewer then gets the 60 s grace) | `ratelimit.ts:6, 21-31` |
| Chat text + GIF | 5 per 5 s (sliding window) | Per connection (survives hibernation; reset on reconnect) | `rate_limited` "slow down a little" | `kino/theatre/src/chat.ts:7`, `screen.ts:1019-1030` |
| Reactions | 10 per 5 s | Per connection | `rate_limited` "slow down a little" | `chat.ts:9` |
| Name changes (`name.set`) | 5 per 60 s | Per connection | `rate_limited` "slow down a little" | `ratelimit.ts:33` |
| Tracks for everyone (`item.tracks`) | 10 per 60 s | Per connection | `rate_limited` "slow down a little" | `ratelimit.ts` `TRACKS_RATE` |
| Wrong passwords | 5 per key and 30 per screen within 60 s | Per screen | `rate_limited` "too many wrong passwords; try again in a minute", close `4001` | `screen.ts:44-46, 383-393` |
| Screen creation | 30 per address per 10 min | Per theatre | HTTP `429 rate_limited` | `ratelimit.ts:8`, `lobby.ts:43-49` |

A join's 8-ping burst fits the bucket. Clients do no client-side throttling except chat UI rules.

### 11.2 Size and count limits

| Limit | Value | Source |
|---|---|---|
| WebSocket message | 16,384 (checked as string length, i.e. UTF-16 units, not bytes) | `kino/theatre/src/protocol.ts:20, 317` |
| Display name | 1–32 | `protocol.ts:12` |
| Screen name | 1–64 | `protocol.ts:13` |
| Item name | 1–260 | `protocol.ts:14` |
| URL (item, GIF) | 1–2048 | `protocol.ts:15` |
| Password | 1–128 | `protocol.ts:16` |
| Role name | 1–32 | `protocol.ts:17` |
| Token | 16–128 | `protocol.ts:336` |
| Claim | 1–128 | `protocol.ts:340` |
| Max viewers | 2–25, default 10 | `protocol.ts:18-19` |
| Playlist | 200 items; 1–200 per `playlist.add`; `at`/`to` 0–1000 | `playlist.ts:4`, `protocol.ts:354-364` |
| Seek / positions / durations | 0–10,000,000 s (`item.duration` ≥ 0.1) | `protocol.ts` |
| RTT report | 0–60,000 ms | `protocol.ts:410` |
| Chat text | 1–500; history 100 | `chat.ts:4-5` |
| GIF size / title | 1–4096 px; title 1–100 | `protocol.ts:371-378` |
| Permission arrays | ≤ 64 entries | `protocol.ts:276` |
| Co-host list | ≤ 25 | `protocol.ts:448` |
| Custom roles | ≤ 20; position 1–899 | `rbac.ts:35`, `protocol.ts:418` |
| Shared subtitle | ≤ 1,048,576 bytes gzip; ≤ 20 per item; ≤ 100 per screen; name 1–120 | `subs.ts:5-7, 31` |
| Tracks for everyone | ≤ 32 allowed per part; index 1–999; lang ≤ 16; title ≤ 100; codec ≤ 32; channels 1–64; all items' `tracks` together ≤ 200,000 characters of JSON | `tracks.ts` |
| Lobby listing | ≤ 200 screens | `lobby.ts:107` |

---

## 12. Versioning and compatibility

| Rule | Detail | Source |
|---|---|---|
| Current version | Theatre `PROTOCOL_VERSION = 1`, `MIN_CLIENT_PROTOCOL = 1`. Windows `ProtocolInfo.Version = 1`, web `PROTOCOL_VERSION = 1`. | `kino/theatre/src/protocol.ts:8-9`, `win/src/Kino.Core/Protocol/Messages.cs:9`, `web/src/core/protocol.ts:4` |
| Negotiation | Once, in `hello.protocol`. Below `minProtocol` → `update_required`, fatal. | `kino/theatre/src/screen.ts:310` |
| Newer clients | The theatre has **no upper bound**: a client claiming a higher version is accepted. A client must check `/info.protocol >= its version` itself; today both do so only when choosing a theatre to create on. | `kino/theatre/src/screen.ts:310`, `win/src/Kino.Core/Net/TheatreNetwork.cs:10` |
| Additive changes | New optional fields or new message types do not bump the version. Clients **must** ignore unknown types and fields. | `kino/protocol/README.md` |
| Features (since 2026-12-09) | Additive features are listed in `/info.features` and `welcome.features`: `name.set`, `lobby.nowPlaying`, `invite.permission`, `react.emoji` (2026-12-12), `tracks.control` (2026-12-13: `item.tracks`, `Item.tracks`, permission `tracks.control`), `youtube.quality` (2026-12-13: `ScreenInfo.youtubeQuality`). A client uses a feature only when listed (read it from `welcome` once in a screen, from `/info` in the lobby), else behaves as before. The version stays 1, so released clients (which accept `minProtocol <= 1 <= protocol`) are unaffected and new clients still work with older theatres. | `kino/theatre/src/protocol.ts`, `index.ts:38` |
| Mixed versions during a deploy | Right after a deploy the Lobby object may briefly still run the previous version; the Worker then routes current codes only (`index.ts:159-165`). | |
| Breaking changes | Bump the version (and `minProtocol` when old clients must be refused). | same |
| Old screens after a deploy | Stored screen state from an older deploy is upgraded on load: missing fields get defaults (`roles` → built-ins, `autoAdvance` → true, `bufferingPolicy` → keep, `showNowPlaying` → false, `youtubeQuality` → 1080, lists → empty, counters → 0 (`trackSeq` too), the old `known` map → `members`, and the Co-host role gets every permission there is, `tracks.control` included). The Lobby adds its `now_playing` column and `retired` table on start. | `kino/theatre/src/screen.ts:1315-1341` |
| Deprecated | `reanchor` (ignored since 2026-12-01) and `buffering` (use `status`). Still accepted. | `screen.ts:416-418, 532-536` |
| Directory | Only `version: 1` is understood. | §4 |
| Contract tests | Since 2026-12-09 (C-2.3), run by CI: every file in `kino/protocol/examples/client` must parse with the theatre's validator, with every field understood; every file in `examples/server` must match the theatre's message types exactly (no missing, no extra fields); every message the theatre sends in a scripted test session is checked the same way and every type must appear; one example per type, named after it; a missing folder fails. | `kino/theatre/test/contract.test.ts`, `test/shapes.ts` |
| Contract tests, Windows | 0.4.0 (C-2.3): every server example parses to a known message; every client example is a JSON envelope named after its type with an object of data, and its type is one `ScreenSession.cs` sends (`SendAsync("<type>"`) or is listed as not sent with the reason (`buffering`, `reanchor`), and Windows sends nothing that has no example. In CI (the `CI` variable) or with `KINO_PROTOCOL_DIR` set the tests always run, so a missing folder fails instead of being skipped; without either on a developer PC they are skipped when no sibling `kino` checkout is found. | `kino-enhanced-windows/tests/Kino.Core.Tests/ProtocolTests.cs` |
| Contract tests, Android | 0.4.1 (C-2.3): every server example parses to a known message, and every field it has (with a value) is one Android's types keep: the parsed message is written out again and each key is looked for at every level, so a field the types don't know fails; every client example is an envelope named after its type with an object of data, its type is one `ScreenSession.kt` sends (`send("<type>"`) or is listed as not sent with the reason (`buffering`, `reanchor`), Android sends nothing without an example, and each one encodes as written (nulls left out). In CI (the `CI` variable) or with `KINO_PROTOCOL_DIR` set a missing folder fails instead of being skipped; on a developer machine without a sibling `kino` checkout they are skipped. | `kino-enhanced-android/core/src/test/kotlin/me/sriharan/kino/core/ProtocolTest.kt` |
| Features, Windows | 0.4.0: `Welcome.Features` and `TheatreInfo.Features` (empty when absent), `ScreenSession.Supports`. `name.set` gates "Change name…"; `ScreenInfo.ShowNowPlaying` (null when absent) gates the setting; the invite UI follows `screen.invite` whatever the theatre lists. | `Kino.Core/Protocol/Messages.cs`, `ScreenSession.cs` |

---

## 13. Storage, lifecycle and expiry

### 13.1 What is stored

| Where | Key / table | Content |
|---|---|---|
| Screen DO storage | `state` | All screen state: settings, password hash (`pbkdf2$100000$<salt hex>$<hash hex>`, PBKDF2-SHA256, 16-byte salt), claim hash, owner key, members (by key: name, device, roles, allow, deny, muted), roles, co-hosts, bans, playlist, current item, anchor, away map, failed passwords, subtitle metas, hold, ready check, YouTube "ended" list, YouTube quality, counters (`trackSeq` for track revisions); each playlist item keeps its `tracks` |
| Screen DO storage | `chat` | `{ seq, messages }`, last 100 |
| Screen DO storage | `sub:<id>` | One gzip subtitle file |
| Socket attachment | per connection | `{ key, id, name, device, rtt, buffering, status, chatTimes, reactTimes, nameTimes, trackTimes, code, invite }`; survives hibernation |
| Lobby DO SQLite | `screens` | `code` (PK), `screen_id`, `name`, `visibility`, `hidden`, `viewers`, `max_viewers`, `host`, `updated` |
| Lobby DO SQLite | `creations` | `who` (salted hash), `at`; rows older than 10 min deleted on each create |

Tokens and passwords are never stored in plain form (`kino/theatre/src/crypto.ts:36-62`, `screen.ts:59-130`, `lobby.ts:26-37`).

### 13.2 Expiry (`kino/theatre/src/screen.ts:32-46, 259-304`)

| Constant | Value | Rule |
|---|---|---|
| `EMPTY_SCREEN_TTL_MS` | 5 min | No connected viewer for 5 min (counted from creation too) → close with "screen closed". |
| `HOST_ABSENT_TTL_MS` | 15 min | Owner and every co-host disconnected for 15 min → close with "the host has left, so the screen closed". |
| `RECONNECT_GRACE_MS` | 60 s | Away viewer removed from the list. |
| `READY_CHECK_MS` | 30 s | Ready check finishes. |
| `HOLD_COOLDOWN_MS` | 10 s | No new buffering hold after one ended by itself. |
| `PASSWORD_WINDOW_MS` | 60 s | Wrong-password window. |
| `DEFAULT_RTT_MS` | 200 ms | Assumed RTT for lead time. |

- One DO alarm is set to the earliest pending deadline: empty TTL, host-absent TTL, each grace expiry, the current item's end, the ready deadline. No deadline → alarm deleted.
- Presence (who is connected, acting host, absence timers) is recomputed on join, leave, disconnect, kick, ban, co-host change and transfer.
- **Closing** a screen (any reason): every connected socket gets `error closed <reason>` + close `4001`; the lobby row is deleted (the code is free again); the alarm and **all** storage are deleted. Afterwards the code gives `404`.
- Bans, members and roles last exactly as long as the screen.
- Unit-tested with a fake clock through the real alarm handler (`kino/theatre/test/lifecycle.test.ts`, C-5.12); capacity and held seats in `test/join.test.ts` (C-5.10).

---

## 14. Worked example

Uses the canonical files in `kino/protocol/examples`. Long arrays are shortened with `…`.

**Create and join as host.**

```http
POST https://kino-aurora.srie.workers.dev/screens
{"name":"Movie night","visibility":"public"}

201 {"theatre":"aurora","code":"7K3QXM","screenId":"<id>","claim":"9b2f…"}
```

The client derives `token = hex(HMAC-SHA256(deviceSecret, "<id>"))`, opens `wss://kino-aurora.srie.workers.dev/screens/7K3QXM/ws` and sends (`client/hello.json`):

```json
{ "type": "hello", "data": { "protocol": 1, "token": "4f1c2b7a…", "name": "Alice", "device": "windows", "claim": "9b2f0c4e…" } }
```

The claim matches, so Alice's key becomes the owner key. She receives:

```json
{"type":"chat","data":{"id":1,"at":1764000000000,"kind":"system","from":null,"name":null,"text":"Alice joined","gif":null}}
{"type":"welcome","data":{"self":{"id":"a1b2c3d4e5f6","name":"Alice","isHost":true,…},"screen":{"code":"7K3QXM",…},"viewers":[…],"roles":[…],"coHosts":[],"playlist":[],"chat":[{"id":1,…,"text":"Alice joined"}],"subs":[],"ready":null,"hold":null,"item":null,"anchor":{"itemId":null,"state":"paused","position":0,"rate":1,"at":1764000000000,"seq":0},"serverTime":1764000000050}}
{"type":"viewers","data":[{"id":"a1b2c3d4e5f6","name":"Alice","isHost":true,"rtt":null,…}]}
```

Then the clock burst (`client/ping.json`, `server/pong.json`), eight times:

```json
→ { "type": "ping", "data": { "t0": 123456.789 } }
← { "type": "pong", "data": { "t0": 123456.789, "ts": 1764000000321 } }
```

and `→ {"type":"rtt","data":{"value":38}}`, answered by a `viewers` broadcast with `"rtt":38`.

A viewer joining by code does `GET /resolve/7k3qxm` (normalised to `7K3QXM`), derives the token from the returned `screenId`, and sends `hello` without `claim` (with `password` if `requiresPassword`).

**Play, pause, seek.** Alice has loaded `EP 01.mkv` (`i1`) and sought to 12.5 s while paused (anchor `seq 2`). She is the only viewer, RTT 38 ms, so `lead = clamp(38/2 + 150, 200, 800) = 200` ms.

| Theatre time | Alice sends | Everyone receives |
|---|---|---|
| …0300 | `{"type":"play","data":{}}` | `{"type":"anchor","data":{"itemId":"i1","state":"playing","position":12.5,"rate":1,"at":1764000000500,"seq":3}}` (`server/anchor.json`): everyone starts at 12.5 s at …0500 |
| …10500 | `{"type":"pause","data":{}}` | `{"type":"anchor","data":{"itemId":"i1","state":"paused","position":22.5,"rate":1,"at":1764000010500,"seq":4}}`: `E = 12.5 + 1 × (10500 − 500) / 1000` |
| …12000 | `{"type":"seek","data":{"to":754.2}}` (`client/seek.json`) | `{"type":"anchor","data":{"itemId":"i1","state":"paused","position":754.2,"rate":1,"at":1764000012000,"seq":5}}` |

A viewer without `playback.toggle` who sends `play` receives only `{"type":"error","data":{"code":"forbidden","message":"you don't have permission: playback.toggle"}}`; the socket stays open.

---

## 15. Windows and Web differences

| Area | Windows | Web | Which to follow |
|---|---|---|---|
| Overlapping ping bursts | Guarded (since 2026-12-08) | Guarded (`session.ts`, `pingBurst`) | Guard. |
| Detecting a closed screen while reconnecting | HTTP 404 on the upgrade | `GET /resolve` after each failed attempt | Android/Linux can usually see the upgrade status; otherwise resolve. |
| Messages before `welcome` | Processed, then replaced by the snapshot | Ignored | Either. |
| Code input | No format check | Rejects non-codes locally | Check locally. |
| Probe time budget | One 3 s budget for both `/info` calls | 3 s per call | Either. |
| Directory fetch timeout | 10 s | 4 s | Short (≤ 4 s). |
| Override theatre id | `custom` | `local` | Testing only. |
| Session-end texts | Friendly texts for every reason (`SessionEnd.cs`) | Raw for unmapped reasons (e.g. `rate_limited`); "couldn't reconnect (…)" gets the Windows sentence (`common.tsx:46`) | Windows. |
| `not_found` in a session | Theatre message | "That screen doesn't exist (any more)." | Windows. |
| Keep-alive | 30 s protocol keep-alive | None | Optional. |
| `seek.to` | Sent as is | Clamped to ≥ 0 | Clamp (the theatre rejects negatives). |

Fixed on 2026-12-03 (no longer differences):

- Clock sync after reconnect: Windows now runs the full 8-sample burst too (`win/src/Kino.Core/ScreenSession.cs:264`, `web/src/core/session.ts:311`).
- Private screen you are already a member of: Windows now remembers up to 100 joined or created screen ids, newest first (`LocalPrefs.JoinedScreens`, `win/src/Kino.Core/Media/LocalPrefs.cs:85-102`, saved in `win/src/Kino.App/MainWindow.xaml.cs:169-170`), joins them without the password and asks for it only if that is refused with `wrong_password` (`MainWindow.Lobby.cs:350-353`), as the web does with `localStorage["kino.member"]`.
- HTTP error bodies: Windows now parses them into code and message (§5.1).

---

## 16. Differences from the spec

Code is the truth in every case below.

9. `kino/protocol/README.md` §5 "Host away" says the acting host "re-anchors". Re-anchoring is ignored since 2026-12-01; the acting host only gains permissions.

Fixed on 2026-12-09 (C-0.10): the spec now has the real `/info` fields and the theatre reports `degraded` and
`quota_exhausted` (§5.2); `GET /resolve/<code>` in §3.2; the theatre's join order in §6.4; both wrong-password limits
in §11 and §22; `play`/`pause` instead of `toggle{}` in §14.5; every implemented message in §19.3; the
`/join#<theatreId>/<code>` link in §11; `Item.kind` `"youtube"` and `deployedAt` in the protocol README; the real
message in `examples/server/error.json` (now checked against the theatre by the contract tests); "(for <item>)" in
§17.2; the pause at the end of the last item in §14.4.

Fixed on 2026-12-03:

- §14.3 RTT jump: both clients now follow the rule as the spec gives it (C-11.4; [[Reference-Sync]] §3.5).
- §14.3 burst on reconnect: Windows now runs 8 samples, as the spec and the web do.

---

## 17. Suspected bugs found while writing this page

Found by reading the code; none were run.

1. **A public screen created with a `password` field still requires it.** `init` hashes any provided password regardless of visibility (`kino/theatre/src/screen.ts:156`), `onHello` checks `passwordHash` regardless of visibility (`:321`), while `/resolve` reports `requiresPassword: false` (`index.ts:64`). Latent: both clients omit the password for public screens.
2. **`settings.update` applies fields before it can fail.** `name`, `maxViewers`, `showDevices`, `autoAdvance` and `bufferingPolicy` are written to memory before the "private screens need a password" check throws (`kino/theatre/src/screen.ts:784-793`). They are not broadcast, but the next save persists them.
3. **Regenerating the code strands viewers who are reconnecting.** They retry with the old code, get `404` (or `resolve` → 404) and are told the screen has closed (`kino/theatre/src/screen.ts:810-821`; `win/src/Kino.Core/ScreenSession.cs:271-276`; `web/src/core/session.ts:311-317`).
4. **Web shows "That screen doesn't exist (any more)." for every `not_found`**, including in-session "no such item", "no such viewer", "no such role", "no such subtitles" (`web/src/ui/common.tsx:54-55`, `ScreenView.tsx:156`).
5. **Web session-end texts for unmapped reasons are raw**, e.g. "rate_limited" after a flood close (`web/src/ui/App.tsx:252`, `common.tsx:44-71`). Windows shows "You left the screen (rate_limited)." (`win/src/Kino.Core/SessionEnd.cs:12-21`). Since 2026-12-03 the web maps "couldn't reconnect (…)" to the Windows sentence.
6. **The 16 KiB message limit counts UTF-16 units, not bytes** (`kino/theatre/src/protocol.ts:317`): a message of 16,384 non-ASCII characters can be up to about 48 KiB of UTF-8.
7. **The flood bucket resets when the screen object hibernates or is evicted** (it lives in a `WeakMap`, `kino/theatre/src/screen.ts:135`), so a slow flood spread across hibernation gaps is never closed. Minor.

Fixed on 2026-12-03:

- Create-time password: `POST /screens` now trims it, as `hello` and `settings.update` do (`kino/theatre/src/index.ts:114-118`).
- Kicking someone who isn't there: the "<name> was removed by <actor>" line is posted only when the target was connected or in reconnect grace (`kino/theatre/src/screen.ts:708-710`).
- Windows raw JSON for HTTP errors: the body is parsed and the theatre's message shown as a sentence; the 429 text is now "Too many attempts. Wait a few minutes and try again." (`win/src/Kino.Core/Net/TheatreApi.cs:76-92`, `MainWindow.Lobby.cs:487`, `:489`).
- Windows receive loop: malformed frames are skipped and handler exceptions are logged, so the loop no longer dies (`win/src/Kino.Core/Net/ScreenConnection.cs:85-97`).

**Could not determine from code:** whether calls from the Screen DO to the Lobby DO let another WebSocket message be processed in between (a Cloudflare input-gate detail). Quota (since 2026-12-09): when a Durable Object call fails on a free-plan limit the theatre answers `503 quota_exhausted` and `/info` says `quota_exhausted`; when the Worker's own daily requests run out, Cloudflare answers instead of the theatre (its error page, not JSON), which clients count as unreachable.
