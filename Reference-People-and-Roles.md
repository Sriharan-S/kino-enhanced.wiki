# Reference: People and Roles

This page covers who is in a screen and what each person may do. It describes the viewers tab and its per-viewer menu, the host, co-hosts and the acting host, handover, the role and permission model, the roles page, how each client's UI changes with permissions, moderation (chat mute, kick, ban), the "only for you" chat choices, and the limits that apply. It documents the rules as they are implemented in the theatre (`kino/theatre/src`), the Windows client (`kino-enhanced-windows`) and the Web client (`kino-enhanced-web`). The theatre is the only enforcer. Clients only hide or disable what the theatre would refuse. Where the code and [[docs]] (§6.4, §7–§9, §12, §22) disagree, the code is described and the gap is listed in [Differences from the spec](#13-differences-from-the-spec). Wire formats are in [[Reference-Protocol]]. Sync statuses are in [[Reference-Sync]]. Chat and system messages are in [[Reference-Chat-and-Notices]]. Screen settings and joining are in [[Reference-Lobby-and-Screens]].

**Android layout (2026-12-14 redesign, 0.6.0).** [[Reference-Android-Design]] has the Viewers tab, viewer actions as a sheet or side sheet, and Screen settings, Roles and Overrides as pages or side sheets. The rules on this page are unchanged.

## Contents

1. [Identity of a viewer](#1-identity-of-a-viewer)
2. [The permission model](#2-the-permission-model)
3. [Host, co-hosts and acting host](#3-host-co-hosts-and-acting-host)
4. [Who can act on whom](#4-who-can-act-on-whom)
5. [Theatre messages, checks and rejection texts](#5-theatre-messages-checks-and-rejection-texts)
6. [The viewers tab](#6-the-viewers-tab)
7. [The per-viewer menu](#7-the-per-viewer-menu)
8. [The roles page and overrides editor](#8-the-roles-page-and-overrides-editor)
9. [Permission-aware UI](#9-permission-aware-ui)
10. [Moderation: what the target sees](#10-moderation-what-the-target-sees)
11. [System messages](#11-system-messages)
12. [Limits](#12-limits)
13. [Differences from the spec](#13-differences-from-the-spec)
14. [Windows and Web differences](#14-windows-and-web-differences)
15. [Known issues and open points](#15-known-issues-and-open-points)

---

## 1. Identity of a viewer

| Item | Rule | Source |
|---|---|---|
| Key | SHA-256 (hex) of the viewer's per-screen token from `hello`. The theatre stores everything about a person under this key. | `kino/theatre/src/screen.ts:312` |
| Viewer id | The first 12 hex characters of the key (`/^[0-9a-f]{12}$/`). Stable for one device profile in one screen. All `viewer` fields in messages use it. | `kino/theatre/src/screen.ts:351`, `kino/theatre/src/protocol.ts:255` |
| Member record | `{ name, device, roles, allow, deny, muted }`. Created on first successful join and **kept for the screen's lifetime**, also after leave, kick or grace expiry. Name and device are overwritten on each `hello`. | `kino/theatre/src/rbac.ts:48-56`, `kino/theatre/src/screen.ts:353-355` |
| Display name | Trimmed, control characters removed, runs of whitespace collapsed to one space, then 1–32 characters. Not unique. | `kino/theatre/src/protocol.ts:245-253`, `:337` |
| Client name rules | Windows: trim, cut to 32, trim end; empty becomes `Viewer`. Web: trim, cut to 32. Both inputs have `MaxLength` 32. | `kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs:24-29`, `kino-enhanced-web/src/ui/App.tsx:291` |
| Device | One of `windows`, `linux`, `android`, `web`, sent in `hello`. Shown to others only when the screen's **Show devices** setting is on; otherwise the theatre sends `device: null` to everyone. | `kino/theatre/src/protocol.ts:23-24`, `kino/theatre/src/screen.ts:1216` |

Because member records persist, a returning person keeps their custom roles, overrides, chat mute and co-host place, and skips the password of a private screen (see [§10](#10-moderation-what-the-target-sees)).

## 2. The permission model

### 2.1 Permission catalogue

There are exactly 20 permissions (19 until `tracks.control` was added on 2026-12-13). The order below is the catalogue order. The theatre sorts every stored permission list into this order (`uniquePermissions`). Both clients show the same group and label.

| # | Key | Group | UI label (both clients) | What the theatre gates with it |
|---|---|---|---|---|
| 1 | `playback.toggle` | Playback | Play and pause | `play`, `pause`, `hold.release` ("Resume anyway") |
| 2 | `playback.seek` | Playback | Seek | `seek` |
| 3 | `playback.skip` | Playback | Next / previous item | `skip`, `playlist.play` (play an item now) |
| 4 | `playlist.add` | Playlist | Add local files | `load` / `playlist.add` with any `local` item |
| 5 | `playlist.add_external` | Playlist | Add YouTube / links | `load` / `playlist.add` with any `url` or `youtube` item |
| 6 | `playlist.remove` | Playlist | Remove items | `playlist.remove` |
| 7 | `playlist.reorder` | Playlist | Reorder items | `playlist.move` |
| 8 | `subtitles.share` | Screen | Share subtitles | Upload (`POST …/subs`); unsharing someone else's file (with the rank rule) |
| 9 | `tracks.control` | Screen | Choose tracks for everyone | `item.tracks` (since 2026-12-13, feature `tracks.control`): a default audio and subtitle track per item that everyone switches to at once, and a lock on which tracks viewers may pick ([[docs]] §13.8) |
| 10 | `screen.ready_check` | Screen | Start a ready check | `ready.start` |
| 11 | `screen.settings` | Screen | Edit screen settings | `settings.update` |
| 12 | `screen.invite` | Screen | See and regenerate the invite code | `code.regenerate`, and since 2026-12-09 (C-6.11, feature `invite.permission`) who is sent the current code: `screen` is per viewer, and gaining or losing the permission re-sends it ([[Reference-Lobby-and-Screens#13-invite-and-screen-settings]]). |
| 13 | `chat.send` | Chat | Send messages | `chat.send` (also needs "not muted") |
| 14 | `chat.gif` | Chat | Send GIFs | `chat.gif` (also needs "not muted") |
| 15 | `chat.react` | Chat | Send reactions | `react` (also needs "not muted") |
| 16 | `viewers.mute` | Moderation | Chat-mute viewers | `viewer.mute` |
| 17 | `viewers.kick` | Moderation | Kick viewers | `viewer.kick` |
| 18 | `viewers.ban` | Moderation | Ban viewers | `viewer.ban` |
| 19 | `roles.assign` | Roles | Assign roles | `roles.assign` |
| 20 | `roles.manage` | Roles | Create and edit roles, set overrides | `roles.create`, `roles.update`, `roles.delete`, `viewer.overrides` |

Sources: `kino/theatre/src/rbac.ts:4-24`, `kino/theatre/src/screen.ts:454-822`, `kino-enhanced-windows/src/Kino.Core/Protocol/Permissions.cs:30-51`, `kino-enhanced-web/src/core/rbac.ts:6-26`.

**A permission a client doesn't know** (every client released before 2026-12-13 for `tracks.control`): it is in
`ViewerInfo.permissions`, `allow`, `deny` and `Role.permissions` as a plain string, and clients ignore it. Their role
and override editors don't show it. Rule for every client from now on: list the catalogue in this order, and when
saving a role or overrides, keep any permission you don't know that the role or viewer already has (send it back
unchanged), because the theatre stores the list as sent and would drop it. Windows 0.7.0 shows `tracks.control` and
keeps unknown ones (`Permissions.KeepUnknown` for roles, allow and deny).

Not a permission (owner only): `cohosts.set`, `host.transfer`, `screen.close`. Owner or acting host only: `item.duration`. Anyone joined: `ready.answer`, `status`, `buffering`, `rtt`, `item.ended`, `leave`, unsharing your own subtitles.

### 2.2 Roles

A role is `{ id, name, colour, position, permissions, builtin }` (`kino/theatre/src/rbac.ts:37-45`).

| Field | Rule |
|---|---|
| `id` | Built-ins: `cohost`, `viewer`. Custom: `r1`, `r2`, … from a per-screen counter. Ids are never reused. Wire pattern `/^[a-z0-9]{1,16}$/`. (`screen.ts:609`, `protocol.ts:256`) |
| `name` | 1–32 characters after the same cleaning as display names. Not unique. (`protocol.ts:415`) |
| `colour` | `#rrggbb` (stored lower case) or `null`. (`protocol.ts:257`, `:269-273`) |
| `position` | Rank. Custom roles: 1–899 (wire check). It is rounded with `Math.round` before the rank check and stored rounded. Several roles may share a position. (`protocol.ts:418`, `screen.ts:605-606`, `:612`, `:630-631`, `:641`) |
| `permissions` | Subset of the catalogue, at most 64 entries on the wire, duplicates removed. (`protocol.ts:275-279`) |
| `builtin` | `true` for Co-host and Viewer. |

Built-in roles, created with every screen (`kino/theatre/src/rbac.ts:58-70`):

| Role | id | Position | Colour | Default permissions | Who has it | Editable |
|---|---|---|---|---|---|---|
| Co-host | `cohost` | 900 | `#e8a33d` | all 20 (a screen stored before a permission existed gets it when loaded) | Everyone on the co-host list (set by the host) | No. Nobody, not even the host, can change it. |
| Viewer | `viewer` | 0 | `null` | `chat.send`, `chat.gif`, `chat.react` | Everyone | Permissions only. Name, colour and position are fixed. |

The host is **not** a role. The host is whoever holds the owner token (`ownerKey`). There is no "Host" entry in the roles list.

A viewer's custom roles are stored in the member record. Co-host is derived from the co-host list. Viewer is implied for everyone (`rolesOf`, `kino/theatre/src/rbac.ts:85-87`). A custom role id in a member record that no longer exists grants nothing.

### 2.3 Ranks

| Who | Rank |
|---|---|
| Host (owner token) | 1000 |
| Co-host, including the acting host | 900 |
| Anyone else | The highest `position` among their custom roles, or 0 if none |

Source: `kino/theatre/src/rbac.ts:31`, `:90-94`. Both clients compute the same rank locally to decide what to offer (`kino-enhanced-windows/src/Kino.Core/Protocol/Permissions.cs:56-59`, `kino-enhanced-web/src/core/rbac.ts:35-39`). Per-viewer overrides never change rank.

"Outranks" is strict: actor rank > target rank (`kino/theatre/src/rbac.ts:109-111`). Equal ranks cannot act on each other.

### 2.4 Effective permissions

For a subject *V* and permission *P* (`can`, `kino/theatre/src/rbac.ts:97-102`):

1. *V* is the host or the acting host → **allow**. Overrides are ignored.
2. *P* is in *V*'s `deny` list → **deny**.
3. *P* is in *V*'s `allow` list → **allow**.
4. Any of *V*'s roles (Viewer, Co-host if on the list, custom roles) contains *P* → **allow**.
5. Otherwise → **deny**.

Consequences:

- A deny override works on a co-host who is not acting (only the host can set it, because only the host outranks a co-host). It stops working while that co-host is acting host, and works again when the host returns.
- A permission in both `allow` and `deny` is denied.
- The theatre sends every viewer's effective permission list in `ViewerInfo.permissions` (`kino/theatre/src/screen.ts:1226`). Clients use their own entry (`self.permissions`) for all gating and never re-run these rules (`kino-enhanced-windows/src/Kino.Core/Protocol/Messages.cs:58`, `kino-enhanced-web/src/core/session.ts:176-178`).

### 2.5 Grant rule ("you can't grant what you don't have")

`missingPermissions` (`kino/theatre/src/rbac.ts:114-117`) compares wanted permissions with the actor's effective permissions.

| Action | Permissions checked |
|---|---|
| `roles.create` | All permissions of the new role |
| `roles.update` | Only the permissions this change **adds**. Keeping or removing ones you lack is allowed. (`screen.ts:632-638`) |
| `viewer.overrides` | Only `allow` entries the target did not already have. `deny` entries are never checked. (`screen.ts:681-684`) |

### 2.6 Default position of a new role

If `roles.create` has no `position`: one above the highest custom role ranked below the actor, else 1, then capped at `actorRank − 1` and 899 (`kino/theatre/src/rbac.ts:122-126`). Both clients pre-fill the rank field with the same formula (`kino-enhanced-windows/src/Kino.App/MainWindow.Roles.cs:143-148`, `kino-enhanced-web/src/core/rbac.ts:44-48`). Windows also clamps it to 1–899.

### 2.7 Permissions per default subject

| Permission | Host | Acting host | Co-host (not acting) | Viewer role (default) |
|---|---|---|---|---|
| `playback.toggle` | yes | yes | yes¹ | no |
| `playback.seek` | yes | yes | yes¹ | no |
| `playback.skip` | yes | yes | yes¹ | no |
| `playlist.add` | yes | yes | yes¹ | no |
| `playlist.add_external` | yes | yes | yes¹ | no |
| `playlist.remove` | yes | yes | yes¹ | no |
| `playlist.reorder` | yes | yes | yes¹ | no |
| `subtitles.share` | yes | yes | yes¹ | no |
| `tracks.control` | yes | yes | yes¹ | no |
| `screen.ready_check` | yes | yes | yes¹ | no |
| `screen.settings` | yes | yes | yes¹ | no |
| `screen.invite` | yes | yes | yes¹ | no |
| `chat.send` | yes | yes | yes¹ | yes |
| `chat.gif` | yes | yes | yes¹ | yes |
| `chat.react` | yes | yes | yes¹ | yes |
| `viewers.mute` | yes | yes | yes¹ | no |
| `viewers.kick` | yes | yes | yes¹ | no |
| `viewers.ban` | yes | yes | yes¹ | no |
| `roles.assign` | yes | yes | yes¹ | no |
| `roles.manage` | yes | yes | yes¹ | no |
| Owner-only actions (co-hosts, transfer, close) | yes | **no** | no | no |
| Rank | 1000 | 900 | 900 | 0 |

¹ Unless the host set a deny override on that co-host.

Chat permissions are also blocked by a chat mute ([§10](#10-moderation-what-the-target-sees)). A chat mute applies to everyone except that nobody can mute the host or a co-host, because nobody outranks them except the host.

## 3. Host, co-hosts and acting host

### 3.1 Host

- The creator becomes host by sending the one-time owner claim from `POST /screens` in `hello.claim`. The theatre stores the creator's key as `ownerKey` and clears the claim (`kino/theatre/src/screen.ts:315-318`).
- The host skips the password and the capacity check (`screen.ts:321`, `:349`).
- The host keeps the owner key for the screen's lifetime, also while away. Rejoining with the same token restores host control at any time before the screen closes.

### 3.2 Co-hosts

- Only the host sets the co-host list, with `cohosts.set { viewers: [...] }`. The order is the priority (first takes over first). At most 25 ids. Duplicates are removed. Ids must belong to a member who has joined at some point (present or not). The host cannot be a co-host (`"the host can't be a co-host"`) (`kino/theatre/src/protocol.ts:447-450`, `kino/theatre/src/screen.ts:730-743`).
- The theatre broadcasts `cohosts` (all co-hosts in order, **present or not**, as `{ id, name }`; a missing member's name is `?`) and `viewers` (each present viewer's `coHost` is its 1-based place, or `null`) (`screen.ts:1048-1051`, `:1212-1221`).
- Both clients build the new list from the current `cohosts` list, so co-hosts who are away are kept. **Make co-host** appends at the lowest priority. **Remove co-host** drops one. **Move up** and **Move down** swap neighbours (`kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:422-437`, `kino-enhanced-web/src/core/session.ts:569-582`).
- Being banned removes a person from the co-host list. Being kicked does not (`screen.ts:719-723`).

### 3.3 Acting host

- **Rule:** while the host is not connected, the acting host is the first co-host on the list who is connected. It is recomputed on every presence change (`actingHostKey`, `kino/theatre/src/screen.ts:1062-1067`). "Connected" means an open socket. Someone in the reconnect grace period is not connected.
- **Timing:** handover happens at once when the host's socket closes or the host sends `leave`. There is no wait for the 60 s grace. It also happens when a co-host joins while the host is away, and when the acting host leaves (the next present co-host takes over).
- **What the acting host gets:** every permission, deny overrides ignored (`rbac.ts:98`); rank 900; timeline authority (it reports link durations with `item.duration`; see [[Reference-Sync]]); its name in the lobby listing as the host (`screen.ts:1295-1303`).
- **What the acting host cannot do:** `cohosts.set`, `host.transfer`, `screen.close` (owner only, `"only the host can do that"`). It also cannot mute, kick, ban, assign roles to, or set overrides on the host or any other co-host, because their rank is not below 900.
- **Host returns:** as soon as the host's `hello` succeeds, there is no acting host. The co-host goes back to plain co-host. The system message `The host is back` is posted only if someone was acting before (`screen.ts:1090-1095`).
- **No co-host present:** nobody has host-level control. Playback continues on the current anchor, and the theatre still ends items and auto-advances on its own alarm. Viewers keep whatever permissions they have.
- **Clients:** `ViewerInfo.actingHost` is `true` for that viewer. `IsTimelineAuthority` / `isTimelineAuthority` is `isHost || actingHost` (`kino-enhanced-windows/src/Kino.Core/Protocol/Messages.cs:61`).

### 3.4 Transfer ownership

- `host.transfer { viewer }`, host only. The target must be connected (`"the new host must be present"`). Transferring to yourself does nothing (`kino/theatre/src/screen.ts:745-759`).
- Effect: `ownerKey` becomes the target's key. The new co-host list is `[old host, …old list without the target and without the old host]`, so the old host is co-host #1. The system message is `<name> is now the host`.
- Windows offers **Make host** for any other viewer, including one who is reconnecting. Web offers it only when `connected !== false`.

### 3.5 Lifecycle timings that involve the host

| Event | Result | Source |
|---|---|---|
| Host's socket drops | Host stays in the list as `connected: false`, `isHost: true` for 60 s. An acting host is chosen at once. | `screen.ts:1184-1196` |
| Host and every co-host not connected for 15 min | The screen closes with error `closed`, message `the host has left, so the screen closed`. | `screen.ts:37`, `:284-286`, `:1082-1088` |
| No one connected for 5 min | Closes with `screen closed`. | `screen.ts:33`, `:281-283` |
| Host sends `screen.close` | Closes at once with `the host closed the screen`. | `screen.ts:761-763` |
| Any viewer's grace (60 s) expires | Removed from the list. `<name> left` is posted. | `screen.ts:264-273` |

The 15-minute timer counts while *all* of the host and co-hosts are absent. A co-host who is present stops it even if they are not acting.

## 4. Who can act on whom

"Rank-gated" actions need the permission **and** a target ranked strictly below the actor. They are `viewer.mute`, `viewer.kick`, `viewer.ban`, `roles.assign`, `viewer.overrides`, and unsharing someone else's subtitles (`kino/theatre/src/screen.ts:495-507`, `:656-726`). `roles.assign` also needs the role's position below the actor's rank.

Rows are actors and columns are targets. "yes" means allowed if the actor holds the permission. Co-hosts and the acting host hold all permissions by default.

| Actor ↓ / Target → | Host (1000) | Acting host (900) | Co-host (900) | Custom rank *t* | Viewer (0) | Self |
|---|---|---|---|---|---|---|
| Host (1000) | n/a | yes² | yes | yes | yes | no |
| Acting host (900) | no | n/a | no | yes | yes | no |
| Co-host (900) | no | no | no | yes | yes | no |
| Custom rank *r* | no | no | no | only if *r* > *t* | yes if *r* ≥ 1 | no |
| Viewer (0) with an allow override | no | no | no | no | no | no |

² The host and an acting host are never present at the same time, so this cell does not happen in practice.

"Self" is always no, because rank is never strictly below your own. A viewer with rank 0 can still use non-rank-gated permissions they were given by override, such as playback.

Host-only actions (`cohosts.set`, `host.transfer`, `screen.close`) ignore rank and permissions. Only the owner may send them.

Role management by rank (`kino/theatre/src/screen.ts:597-654`):

| Action | Needs | Extra rules |
|---|---|---|
| Create a role | `roles.manage` | Fewer than 20 custom roles. Position (given or default), rounded to an integer, must be ≥ 1 and < your rank. Grant rule on all permissions. |
| Edit a custom role | `roles.manage` | The role's position < your rank. A new position, rounded, must also be < your rank. Grant rule on added permissions. |
| Edit the Viewer role | `roles.manage` | Your rank > 0. Only `permissions` may be sent. Grant rule on added permissions. |
| Edit the Co-host role | n/a | Always refused. |
| Delete a role | `roles.manage` | Custom only. Position < your rank. It is removed from every member. |
| Assign or unassign | `roles.assign` | Custom only. Role position < your rank. Target rank < your rank. |
| Set overrides | `roles.manage` | Target rank < your rank. Replaces both lists. Grant rule on newly added allows. |

## 5. Theatre messages, checks and rejection texts

Rejections arrive as `error { code, message }`. They do not close the connection unless noted. Texts are verbatim. Clients show `message` as is, except for the codes they translate ([§10](#10-moderation-what-the-target-sees)).

| Situation | Code | Message | Source |
|---|---|---|---|
| Missing permission *p* | `forbidden` | `you don't have permission: <p>` | `screen.ts:838-842` |
| Owner-only action by someone else | `forbidden` | `only the host can do that` | `screen.ts:844-846` |
| Target not ranked below | `forbidden` | `you can only do that to viewers ranked below you` | `screen.ts:848-852` |
| Grant rule | `forbidden` | `you can't grant permissions you don't have: <p1>, <p2>` | `screen.ts:854-857` |
| Unknown role id | `not_found` | `no such role` | `screen.ts:859-863` |
| Unknown viewer id (never joined) | `not_found` | `no such viewer` | `screen.ts:866-870` |
| 21st custom role | `bad_request` | `at most 20 roles` | `screen.ts:601-603` |
| New role at or above own rank, or below 1 (after rounding) | `forbidden` | `a role must rank below your own` | `screen.ts:605-606` |
| Edit Co-host role | `forbidden` | `the Co-host role can't be edited` | `screen.ts:624` |
| Edit a role at or above own rank | `forbidden` | `you can only edit roles below your own` | `screen.ts:625` |
| Name, colour or position sent for a built-in role | `forbidden` | `only the Viewer role's permissions can be changed` | `screen.ts:627-629` |
| Move a role to or above own rank (after rounding) | `forbidden` | `a role must rank below your own` | `screen.ts:630-631` |
| Delete a built-in role | `forbidden` | `built-in roles can't be deleted` | `screen.ts:649` |
| Delete a role at or above own rank | `forbidden` | `you can only delete roles below your own` | `screen.ts:650` |
| Assign a built-in role | `bad_request` | `co-hosts are set by the host; everyone has the Viewer role` | `screen.ts:660` |
| Assign a role at or above own rank | `forbidden` | `you can only assign roles below your own` | `screen.ts:661` |
| Host in the co-host list | `bad_request` | `the host can't be a co-host` | `screen.ts:733` |
| Transfer to someone not connected | `bad_request` | `the new host must be present` | `screen.ts:749` |
| Chat, GIF or reaction while muted | `forbidden` | `you are muted in this screen` | `screen.ts:1015-1017` |
| `item.duration` from a non-authority | `forbidden` | `only the host can set an item's length` | `screen.ts:442` |
| `item.tracks` without the permission | `forbidden` | `you don't have permission: tracks.control` | `screen.ts` (`item.tracks`) |
| More than 10 `item.tracks` in 60 s | `rate_limited` | `slow down a little` | `ratelimit.ts` `TRACKS_RATE` |
| Malformed field | `bad_request` | e.g. `name must be 1-32 characters`, `colour must be #rrggbb or null`, `unknown permission <x>`, `position must be a number in [1, 899]`, `viewer must be a viewer id`, `role must be a role id`, `viewers must be an array` | `protocol.ts:229-279`, `:411-450` |

Join-time checks, in this order (`kino/theatre/src/screen.ts:308-349`). All of these close the socket with code 4001 and the error code as the reason:

1. `hello.protocol` below the minimum → `update_required`, `please update Kino`.
2. Key in the ban list → `banned`, `you are banned from this screen`.
3. Owner claim (if valid and not yet claimed, this key becomes the owner).
4. Password, only if the screen has one **and** the key is neither the owner nor an existing member: rate limit (5 wrong per token or 30 per screen per minute) → `rate_limited`, `too many wrong passwords; try again in a minute`; wrong or missing → `wrong_password`, `wrong password`.
5. Capacity, except for the owner: (other connected viewers + seats held for others in grace) ≥ `maxViewers` → `full`, `screen is full`.

An existing connection with the same key is closed with 4000 (`replaced by a newer connection`), and the new one counts as returning, so no `joined` message is posted.

## 6. The viewers tab

### 6.1 Data shown per viewer

Every row comes from `ViewerInfo` (`kino/theatre/src/protocol.ts:48-71`). The list holds connected viewers first, then viewers in their reconnect grace with `connected: false` (`kino/theatre/src/screen.ts:1233-1245`). A reconnecting entry has `rtt: null`, `buffering: false` and `status: "sync"`.

| Field | Used for |
|---|---|
| `name` | Row title |
| `device` | Platform icon (Web, Android, Windows 0.4.0); `null` when Show devices is off |
| `isHost`, `actingHost`, `coHost` | Badges, ordering, rank |
| `roles` | Custom role badges, rank |
| `muted` | Chat-muted marker |
| `rtt` | Latency (ms, rounded by the theatre), reported by that viewer after each clock burst |
| `status` | `sync`, `catching`, `buffering`, `mismatch`, `waiting`, `nofile` (see [[Reference-Sync]]) |
| `connected` | Reconnecting state |
| `permissions`, `allow`, `deny` | Self gating; overrides editor |

### 6.2 Layout

**Windows** (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:114-160`). The side panel is 290 px wide, right of the video, never over it. It has a `SelectorBar` with the tabs **Viewers**, **Playlist**, **Chat**. The Viewers section, top to bottom:

1. `Viewers (N)`, where N counts every entry including reconnecting ones (`MainWindow.Viewers.cs:25`), shown as the side panel's title (`SideTitle`, `UpdateSideTitle`), not again inside the panel (2026-12-04).
2. The list. **Since 0.5.0 each viewer is a card** (owner redesign 2026-12-12; `Kino.Core/Ui/ViewerCard.cs`, `ViewerRow`, unit `ChromeTests`): padding 12,8, 4 apart, corner 4, `CardBackgroundFillColorDefaultBrush` with a 1 px `CardStrokeColorDefaultBrush` border.
   - Line 1: an 8 px colour dot, the name in semibold (` (you)` for yourself, max 150, ellipsis), a badge `host` or `co-host` (co-host also for an acting host; 11 px, 1 px accent outline and accent text, no fill), then the mute glyph `E74F` (12 px, tooltip `Chat-muted`) if `muted`.
   - Line 2 (12 px, secondary): the ping as plain text, `42 ms` (rounded) or `– ms`, no dots; `reconnecting…` while their connection is down.
   - Line 3, on your own card only and on theatres with `name.set`: `Change name` (a small link button, tooltip `Change your name in this screen`; C-3.2, [[Reference-Lobby-and-Screens#21-changing-the-name-in-a-screen-nameset]]). **Gone in Windows 0.6.0** (owner 2026-12-13): your own card's menu has `Change your name…` instead (below).
   - On the right, centred across the card: the device icon (16 px, secondary colour, [§6.5](#65-device)), or the device's name in text for one without an icon.
   - The card's tooltip has the rest, joined with ` · `: acting host, `co-host #n`, custom roles (highest first), the sync status in words (`in sync`, `catching up`, `buffering`, `file differs`, `waiting`, `no file`), `chat-muted`, `pop-ups muted` / `chat hidden` (your quiet setting), the device. Its accessible name: name, badge, `ping 42 ms` (or `reconnecting…`), then those details.
   - The whole card is at 50% opacity while reconnecting. A click opens the viewer's menu as before.
3. `Away: <name> (co-host #n), …` (12 px, 70% opacity). It lists co-hosts on the co-host list who are not in the viewers list (that is, past their grace) and is hidden when there are none (`MainWindow.Viewers.cs:27-30`).
4. A vertical stack of full-width buttons: `Invite & settings…` (always shown; it reads `Screen settings…` without `screen.invite`, 0.4.0, C-6.11), `Ready check` (needs `screen.ready_check`), `Roles…` (needs `roles.manage`), `Close screen…` (host only, text in `SystemFillColorCriticalBrush`) (`MainWindow.Viewers.cs:35-39`).

The top bar's `N viewer(s)` link (tooltip `Show viewers`) opens or toggles the Viewers tab. N counts all entries (`MainWindow.Chrome.cs:113-114`, `:143`). The screen name's tooltip is `Screen code <code> · you are the host | acting host | a co-host | a viewer`; from 0.4.0 the code only with `screen.invite`, else `You are …` (`MainWindow.Chrome.cs:118-125`).

**Web** (`kino-enhanced-web/src/ui/Viewers.tsx:109-261`, `ScreenView.tsx:728-756`). The side panel has tabs `Viewers (N)`, `Playlist (n)`, `Chat`. Here N counts only connected viewers (`ScreenView.tsx:731`). The top bar's `N viewer(s)` link uses the same connected count (`ScreenView.tsx:215`, `:503-505`). The Viewers tab, top to bottom:

1. A row with `Your ping: <ping>`, a spacer, then a `Roles` button (always shown).
2. A wrapping row of buttons: `Invite…` (with an invite icon; only with `screen.invite` since 2026-12-09) and `Ready check` if `screen.ready_check` (title `Ask everyone if they're ready`, disabled while a check is running). Screen settings are on the top bar's gear only since 2026-12-04 (shown to everyone; read-only without permission).
3. The list. Each row is a two-column grid:
   - Left, line 1 (one line, ellipsis): a 14 px monochrome device icon (only if Show devices is on and `device` is set), the name, then badges.
   - Left, line 2 (small, muted): status and ping, or `reconnecting…`.
   - Right: a `⋯` button (ghost, aria-label `Actions for <name>`), on every row except your own. Your own row has
     `Change name…` instead (small ghost button, tooltip `Change your name`), on theatres with `name.set` (C-3.2,
     2026-12-09; [[Reference-Lobby-and-Screens#21-changing-the-name-in-a-screen-nameset]]).
   - Reconnecting rows are at 50% opacity.
4. One extra row per away co-host (on the co-host list, not in the viewers list): `Away: <name>` plus a `co-host #n` badge, with its own `⋯` menu, at 50% opacity.

### 6.3 Ordering

| Client | Order | Source |
|---|---|---|
| Windows | Rank descending (host 1000, co-hosts and acting host 900, then by highest custom role position, then 0), then co-host priority ascending, then name (current culture, case-insensitive). Reconnecting entries are sorted with everyone else. | `MainWindow.Viewers.cs:20-23` |
| Web | Host first, then co-host priority ascending (non-co-hosts count as 99), then `localeCompare` on name. Custom roles do **not** affect order. Reconnecting entries are sorted with everyone else. Away co-host rows come after all of them, in priority order. | `Viewers.tsx:78-82`, `:211-239` |

### 6.4 Badges and markers

| Meaning | Windows (line 2, ` · `-joined, in this order) | Web (inline after the name, in this order) |
|---|---|---|
| Yourself | ` (you)` appended to the name | badge `you` |
| Host | `Host` | badge `host` (accent-2 colour and border) |
| Acting host | `Acting host` | badge `acting host` (same style as host) |
| Co-host | `Co-host #n` | badge `co-host #n` |
| Custom roles | role names, highest position first | after the chat-muted badge, in the order of `ViewerInfo.roles`; each badge has a 9 px dot in the role colour (or `--muted`) |
| You muted their pop-ups | `pop-ups muted` (last) | badge `pop-ups muted`, title `You muted their chat pop-ups` |
| You hid their chat | `chat hidden` (last) | badge `chat hidden`, title `You hid their chat` |
| Chat-muted by a moderator | glyph after the name, tooltip `Chat-muted` | badge `🔇`, title and aria-label `Chat-muted` |

Windows row colour dot (`kino-enhanced-windows/src/Kino.App/ViewerRow.cs:46-49`): host `#9879ef` (the brand purple; red until 2026-12-04, which read as an error); co-host or acting host gets the Co-host role's colour (`#e8a33d`); otherwise the colour of the highest-positioned custom role that has one; otherwise gray. Web has no row dot. Windows also colours chat names with the same rule, but only for the host, co-hosts and viewers with custom roles (`MainWindow.Chat.cs:97-103`).

### 6.5 Device

| Value | Windows (0.4.0: icon before the name; its tooltip and accessible name) | Web (icon, its `<title>` and aria-label) |
|---|---|---|
| `windows` | Windows logo, `Windows` | Windows logo, `Windows` |
| `linux` | Tux silhouette, `Linux` | Tux silhouette, `Linux` |
| `android` | Android robot (without the antennas, which the web strokes), `Android` | Android robot, `Android` |
| `web` | Globe, `Web browser` | Globe, `Web browser` |

Windows draws the web's own 16 × 16 paths (converted to XAML path markup, `kino-enhanced-windows/src/Kino.App/DeviceIcons.cs`) at
14 px in a `Viewbox` (`MainWindow.xaml` viewer template, `ViewerRow.DeviceGeometry`). A device value Windows doesn't
know has no icon and is named in line 3 instead, capitalised (`Fridge`). Before 0.4.0 Windows showed the platform as
text in line 3 (`Windows`, `Linux`, `Android`, `Web`). Sources: `ViewerRow.cs:38-44`, `:75`, `Viewers.tsx:20-44`. A Linux
or Android client must send its own device value in `hello`.
Android: the web's icons and names ([§14a](#14a-android-2026-12-08)).

### 6.6 Sync status text

| `status` | Text (both clients) | Web colour class |
|---|---|---|
| `sync` | `🟢 in sync` | `--ok` |
| `catching` | `🟡 catching up` | `--warn` |
| `buffering` | `🔵 buffering` | `--info` |
| `mismatch` | `⚠ file differs` | `--bad` |
| `waiting` | `⏳ waiting` | `--warn` |
| `nofile` | `⛔ no file` | `--bad` |
| anything else (e.g. from a newer theatre) | `🟢 in sync` (Windows default; Web falls back to `STATUS.sync`, `Viewers.tsx:144`) | `--ok` |
| not connected | `reconnecting…` replaces status and latency | |

Sources: `ViewerRow.cs:52-64`, `Viewers.tsx:11-18`, `styles.css:731-743`.

### 6.7 Latency

The bands are: green below 100 ms, yellow from 100 to 250 ms inclusive, red above 250 ms. Unknown (`null`) shows a dash.

| | Windows row | Web row and "Your ping" |
|---|---|---|
| Format | `🟢 42 ms` / `🟡 180 ms` / `🔴 300 ms` (emoji, then `{rtt:0} ms`) | coloured 7 px dot, then `42 ms` (rounded) |
| Unknown | `– ms` | `–` (muted) |
| Tooltip | none | `Good connection` / `Fair connection` / `Slow connection` |
| Colours | emoji | `--ok`, `--warn`, `--bad` |
| Reconnecting | not shown | not shown |

Sources: `ViewerRow.cs:66-70`, `kino-enhanced-web/src/core/rbac.ts:99-102`, `Viewers.tsx:47-59`.

The Windows top-bar ping (your own) uses `<= 100` for green, so exactly 100 ms is green there and yellow in rows. Its dot colours are green `#6CCB5F`, yellow `#FCE100` and red `#FF99A4` (`MainWindow.Chrome.cs:132-140`).

## 7. The per-viewer menu

Both clients offer only what the theatre would accept. Let *me* be your entry, *target* the row, `below` = `rank(me) > rank(target)` and not yourself, and `has(p)` = *p* in `me.permissions`.

### 7.1 Items and conditions

| Item | Condition | Windows text | Web text | Effect |
|---|---|---|---|---|
| Make co-host | host, target not self, not on the list | `Make co-host` | `Make co-host` | `cohosts.set` with target appended |
| Remove co-host | host, target on the list | `Remove co-host` | `Remove co-host` | `cohosts.set` without target |
| Move up | host, target on the list, not first | `Move up (takes over sooner)` | `Move up (takes over sooner)` | swap with the one above |
| Move down | host, target on the list, not last | `Move down` | `Move down` | swap with the one below |
| Make host | host, target not self (Web: also `connected !== false`) | submenu `Make host` → `Yes, make <name> the host (you become co-host #1)` | `Make host…` → dialog | `host.transfer` |
| Roles | `below`, `has(roles.assign)`, and at least one custom role with position < my rank | submenu `Roles` with a toggle item per role, checked if assigned | heading `Roles`, then one checkbox item per role (`✓` when assigned, colour dot, name) | `roles.assign` toggles |
| Permissions | `below`, `has(roles.manage)` | `Permissions…` (opens the roles page in overrides mode) | `Permissions…` (opens the overrides dialog) | see [§8.4](#84-per-viewer-overrides) |
| Chat mute | `below`, `has(viewers.mute)` | `Mute chat` / `Unmute chat` | `Chat-mute` / `Unmute chat` | `viewer.mute` |
| Kick | `below`, `has(viewers.kick)` | `Kick (can rejoin)` (no confirmation) | `Kick` (no confirmation, danger colour) | `viewer.kick` |
| Ban | `below`, `has(viewers.ban)` | submenu `Ban` → `Yes, ban <name> from this screen` | `Ban…` (danger colour) → dialog | `viewer.ban` |
| Mute pop-ups (only for you) | target not self | toggle `Mute chat pop-ups (only for you)` | `Mute chat pop-ups` / `Unmute chat pop-ups` | local only |
| Hide chat (only for you) | target not self | toggle `Hide their chat (only for you)` | `Hide their chat` / `Show their chat` | local only |

The roles listed in the Roles item are custom roles with position below my rank, ordered from highest position down (`MainWindow.Viewers.cs:109`, `kino-enhanced-web/src/core/rbac.ts:66-68`).

The rank rule uses the client's rank formula on the latest `viewers` and `roles` lists. Reconnecting viewers get the same items as connected ones, except Make host on Web.

### 7.2 Order and grouping

**Windows** is a `MenuFlyout` opened by clicking the row, allowed to overlap the video (`MainWindow.Viewers.cs:56-158`). The order is:

1. Host block: co-host items, then `Make host`.
2. `Roles` submenu, then `Permissions…`.
3. A separator if anything came before, then mute, kick, ban.
4. A separator if anything came before, then the two "only for you" toggles.

**Windows 0.6.0** (owner 2026-12-13): on your own row, on theatres with `name.set`, the menu's first (and usually only) item is `Change your name…`, which opens the name flyout (the same as the card's former link: anchored to the list, `Your name`, `Shown to others in the screen. Up to 32 characters.`, Save sends `name.set` and keeps the name for this profile). If the menu is still empty (only possible on your own row, on a theatre without `name.set`), it shows one disabled item: `That's you`. The texts `You don't have permission to manage viewers` and `<name> ranks the same as or above you` exist (`MainWindow.Viewers.cs:154`) but can never show, because other rows always get the two local toggles.

**Web** is a card below the `⋯` button, right-aligned, at least 210 px wide. It closes on a mouse-down outside or on Escape (`Viewers.tsx:278-363`). The order is:

1. Heading `Only for you`, then the two local items.
2. Heading `Screen` (only if there are any screen actions).
3. Mute or unmute, kick, ban, permissions, co-host items, make host. This is the order `viewerActions` pushes them (`kino-enhanced-web/src/core/rbac.ts:58-81`).
4. Heading `Roles`, then the role items.

Away co-host rows on Web have no "only for you" section. Their only items are Remove co-host, Move up and Move down (for the host). Otherwise the menu shows `No actions available`.

### 7.3 Confirmations

| Action | Windows | Web dialog (title / text / confirm button) |
|---|---|---|
| Ban | submenu item `Yes, ban <name> from this screen` | `Ban` / `Ban <name> from this screen? They can't come back.` / `Ban` |
| Make host | submenu item `Yes, make <name> the host (you become co-host #1)` | `Make host` / `Make <name> the host? You become co-host #1.` / `Make host` |
| Close screen | `Close screen` button → flyout item `Close the screen for everyone` (viewers panel, host only) | In Screen settings: `Close screen…` → `Close the screen for everyone?` with `Close it` and `Keep it` (host only, not the acting host) |
| Kick, mute, roles, co-host changes | none | none |

Web dialogs have `Cancel` and a danger-filled confirm button (`kino-enhanced-web/src/ui/common.tsx:74-94`). Sources: `MainWindow.Viewers.cs:82-89`, `:160-168`; `Viewers.tsx:242-259`; `kino-enhanced-web/src/ui/Settings.tsx:100`, `:212-227`.

### 7.4 "Only for you": mute pop-ups and hide chat

These choices are never sent. The theatre and the other person do not know about them.

| Choice | Effect on this device |
|---|---|
| `mute` | Their messages and GIFs stay in the Chat tab but never pop up over the video. The row shows `pop-ups muted`. |
| `hide` | Their messages, GIFs and reactions are not shown at all, and they do not pop up. The row shows `chat hidden`. The chat shows a count of hidden messages with a way to show them again. |

- There is one value per viewer: `mute`, `hide` or none. Picking one replaces the other. Picking the active one again clears it.
- It is stored per screen id and viewer id. On Windows it lives in `prefs.json` → `ChatQuiet[screenId][viewerId]`, and only the 200 most recently changed screens are kept (`kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs:77-143`). On Web it lives in local storage under `kino.quiet.<screenId>` (`kino-enhanced-web/src/core/quiet.ts`).
- The same toggles appear when you right-click a message on Windows, and on pop-ups (`Mute` / `🔕`). Details are in [[Reference-Chat-and-Notices]].

## 8. The roles page and overrides editor

### 8.1 Opening it

| | Windows | Web |
|---|---|---|
| Entry point | `Roles…` button in the Viewers tab (only with `roles.manage`), or `Permissions…` in the viewer menu | `Roles` button in the Viewers tab (always) opens a modal dialog. `Permissions…` opens a separate overrides dialog. |
| Form | A full page over the stage. The native video window is hidden while it is shown (`MainWindow.xaml:415-474`). | Modal `Dialog` (Escape or a backdrop click closes it) |

### 8.2 Layout and texts: Windows

The page has two columns: a 260 px list on the left and the editor on the right (scrolling, max 560 px).

- **Left:** title `Roles`; a single-select list sorted by position descending; buttons `New role` (only with `roles.manage`; from 0.4.0 disabled at 20 custom roles with the tooltip `A screen can have at most 20 roles` and the note `At most 20 roles.` under the buttons, C-8.2, `Permissions.CanAddRole`, `MainWindow.Roles.cs:60-64`; a Create with 20 already shows `A screen can have at most 20 roles.`) and `Done` (back to the video).
- **List row:** a 10 px colour dot, the name in semibold, then a detail line (`ViewerRow.cs:90-95`):
  - Co-host: `Built-in · every permission · set by the host`
  - Viewer: `Built-in · everyone · N permissions`
  - Custom: `Rank P · N permission(s)`
- **Editor:** title (`Select a role` before anything loads; `New role`; the role's name; or `Permissions for <name>`), a hint, the fields row (Name text box with max length 32 · Colour combo box 150 px · Rank number box 120 px, 1–899, compact spin buttons, tooltip `Higher ranks can manage lower ones (1–899)`), the permission list grouped by catalogue group with bold group headings, the buttons `Save` / `Create role` (accent) and `Delete role`, and an error line in the critical colour.
- When the page opens it selects the first role (highest position, so Co-host) unless it opened for overrides.
- After **Create role**, the editor selects the new role once it arrives (it is matched by name).

Editor state (`kino-enhanced-windows/src/Kino.App/MainWindow.Roles.cs:103-140`):

- `editable` = `roles.manage` and the role is not Co-host and (new, or position < my rank) and my rank > 1.
- The fields row is hidden for Co-host and Viewer.
- A permission checkbox is enabled when `editable` and (I hold it, or the role had it when the editor opened). A disabled box you lack gets the tooltip `You don't have this permission, so you can't grant it.`
- `Save` or `Create role` is shown when `editable`. `Delete role` is shown when `editable`, the role is not new and not built-in.
- New role defaults: name `New role`, colour None, rank from [§2.6](#26-default-position-of-a-new-role). The rank maximum is `clamp(myRank − 1, 1, 899)`.

Hints (`MainWindow.Roles.cs:113-117`), checked in this order:

| Case | Text |
|---|---|
| Co-host | `Co-hosts have every permission and take over, in priority order, while the host is away. The host picks co-hosts from the viewers list.` |
| Viewer | `Everyone in the screen has this role.`, plus ` Only viewers who can manage roles can change it.` when not editable |
| No `roles.manage` | `You can see roles, but not change them.` |
| Not editable | `You can only edit roles ranked below your own (your rank is <rank>).` |
| Editable | `Viewers with this role get these permissions. You can't grant permissions you don't have.` |

Colour presets (`ViewerRow.cs:14-18`): None (null), Red `#d64545`, Orange `#e8a33d`, Yellow `#d9c23a`, Green `#3dae5b`, Teal `#2fa6a0`, Blue `#3d8be8`, Purple `#8f5bd6`, Pink `#d65ba6`. A role whose colour is not a preset shows as None in the box. Saving then sends `null`, which clears the colour.

Saving (`MainWindow.Roles.cs:172-205`):

- An empty name shows `Give the role a name.` and sends nothing.
- A Viewer role save sends `roles.update { id, permissions }`.
- A custom role save sends `{ id, permissions, name, colour, position }`, with colour sent explicitly even when null.
- An empty rank (NaN) counts as 1.
- Delete opens a flyout with `Delete “<name>” and remove it from everyone`.

Theatre rejections show in the red line while the roles page is shown. On the Screen settings page they show next to its form. Anywhere else they show as a toast (`ShowActionError`, `MainWindow.Viewers.cs:38-54`).

### 8.3 Layout and texts: Web

**List dialog** (`kino-enhanced-web/src/ui/Roles.tsx:44-147`). The title is `Roles`. It shows:

- A hint: with `roles.manage`, `Higher roles rank above lower ones. You can edit roles below your own rank.`; otherwise `Only people with the “Create and edit roles” permission can change roles.`
- The roles, sorted by position descending. Each row shows a colour dot (or `--muted`), the name, and `🔒` when you can manage roles but not this one (title `The Co-host role is fixed` or `Ranks at or above you`). The second line is `Rank <label> · N permission(s)`, where the label is `900 (built in)` for Co-host, `0 (everyone)` for Viewer, or the position. The right side has `Edit` or `View`, plus `✕` (aria `Delete <name>`) when deletable.
- An error line.
- Actions: `＋ New role` (only with `roles.manage`; disabled at 20 custom roles with title `A screen can have at most 20 roles`), the note `At most 20 roles.` when full, and `Done`.
- Delete confirmation: `Delete role` / `Delete the role “<name>”? It is removed from everyone who has it.` / `Delete`.

**Editor dialog** (`Roles.tsx:149-276`). The title is `New role`, `Edit <name>`, or just `<name>` when read-only.

- Access comes from `roleAccess` (`kino-enhanced-web/src/core/rbac.ts:84-96`): editable = `roles.manage` and not Co-host and position < my rank; details editable = editable and not built-in. A new role always counts as editable.
- Read-only note: `The Co-host role is fixed: co-hosts can do everything.` or `You can't change this role.`
- Fields (only when details are editable):
  - `Name` (max length 32).
  - `Colour`: swatches `#e74c3c #e67e22 #f1c40f #2ecc71 #1abc9c #3498db #9b59b6 #e91e63 #95a5a6` and a `None` button. A new role starts at `#3498db`.
  - `Rank (1 to <max>; higher ranks above lower)`, a number input with max = `min(myRank − 1, 899)`.
- `Permissions`: grouped checkboxes. A box is disabled when it is off and you lack the permission, with the title `You don't have this permission`.
- Inline validation: `A role needs a name (1 to 32 characters).` and `The rank must be 1 to <max>.` Both disable the save button.
- Buttons: `Cancel` or `Back` (read-only), and `Create` or `Save`.
- Saving returns to the list. A theatre error that arrives within 4 s of the action shows on the list or in the editor (`useActionErrors`, `Roles.tsx:20-38`). All errors also show as a toast (`ScreenView.tsx:156`).
- Messages sent: create → `roles.create { name, colour, permissions, position }`; built-in → `roles.update { id, permissions }`; custom → `roles.update { id, name, colour, position, permissions }`. Permissions are sent in catalogue order.

### 8.4 Per-viewer overrides

Each permission has three choices: Inherit, Allow, Deny. Saving sends `viewer.overrides { viewer, allow, deny }`, which replaces both lists.

| | Windows (roles page, overrides mode) | Web (dialog) |
|---|---|---|
| Title | `Permissions for <name>` | `Permissions for <name>` |
| Hint | `Overrides beat roles: Deny wins over Allow, and Allow wins over roles. You can only allow permissions you have.` | `Deny beats Allow, and Allow beats roles. Inherit uses their roles.` |
| Row | label, then a combo box 190 px wide | label, then a select |
| Inherit text | `Inherit (allowed)` / `Inherit (not allowed)`, from the Viewer role plus their custom roles, or all permissions if co-host or acting host | `Inherit (allowed)` / `Inherit (not allowed)`, from the Viewer role plus custom roles, or all if co-host |
| Allow | `Allow`, enabled if I hold it **or** they already have that allow | `Allow`, or `Allow (you don't have it)` disabled if I lack it (an existing allow stays selected) |
| Deny | `Deny`, always | `Deny`, always |
| Initial choice if in both lists | Deny | Allow |
| Buttons | `Save overrides` | `Cancel`, `Save` (closes at once) |
| Target left | title `Viewer left`, hint `They're no longer in the screen.`, no save | title `Permissions`, `That viewer has left.`, `Close` |

Sources: `MainWindow.Roles.cs:219-261`, `Roles.tsx:281-350`.

## 9. Permission-aware UI

This table shows what each client hides (H) or disables (D) without the permission. The theatre rejects the action anyway.

| Permission | Windows | Web |
|---|---|---|
| `playback.toggle` | Play/pause button D and its handler does nothing (keys that call it too); media keys report it off; `Resume anyway` on the buffering notice H (`MainWindow.xaml.cs:246`, `:427`, `MainWindow.Notices.cs:54`, `MainWindow.MediaKeys.cs:77`) | Play/pause D; key ignored; `Resume anyway` in the hold banner H (`ScreenView.tsx:209`, `:238`, `:540`, `:883`) |
| `playback.seek` | Seek slider D; back and forward buttons D (`MainWindow.xaml.cs:247`, `MainWindow.Chrome.cs:127`) | Seek bar, back and forward D; seek keys ignored; resume prompt not offered (`ScreenView.tsx:206`, `:253`, `:855-901`) |
| `playback.skip` | Previous and next D; `Play now` in the item menu H (`MainWindow.Playlist.cs:294-297`, `:340`) | Previous and next D; `Play now` H; keys ignored (`ScreenView.tsx:910-919`, `:1517`, `:410-413`) |
| `playlist.add` | `Add files…` and `Add folder…` H; a file drop is not added to the playlist (`MainWindow.Playlist.cs:292`, `MainWindow.Drop.cs:53`) | `＋ Files`, `＋ Folder`, `Open now…` D (`ScreenView.tsx:1404-1415`) |
| `playlist.add_external` | `Add link…` H; a link handed to the app while in a screen is not added (`MainWindow.Playlist.cs:293`, `MainWindow.xaml.cs:409`) | `＋ Link` D; the link dialog is told (`ScreenView.tsx:1410`, `:778`) |
| `playlist.remove` | `Remove from playlist` H (`MainWindow.Playlist.cs:351-355`) | Remove button H (`ScreenView.tsx:1522`) |
| `playlist.reorder` | Drag reorder off; `Move up` / `Move down` H (`MainWindow.Playlist.cs:285-286`, `:346-350`) | Not draggable; move buttons H (`ScreenView.tsx:1449`, `:1507-1516`) |
| `subtitles.share` | `Also share with viewers` box H; `Stop sharing this file` only for your own files (`MainWindow.Subtitles.cs:113-114`, `:146`) | Share option H; can unshare only your own (`Subtitles.tsx:116-118`, `:199`) |
| `screen.ready_check` | `Ready check` H | `Ready check` H |
| `screen.settings` | Fields D, `Save` H, hint `You can see the settings, but not change them.`; top-bar `Screen settings` H unless this or `screen.invite` (`MainWindow.Screen.cs:64-69`, `MainWindow.Chrome.cs:125`) | Settings read-only with `Only the host or someone with permission can change these.`; top-bar `Screen settings` H unless this or `screen.invite`; playlist `Auto-advance` checkbox H (`Settings.tsx:54`, `:105`, `ScreenView.tsx:524`, `:1417`) |
| `screen.invite` | `New code` H (code and link still shown) (`MainWindow.Screen.cs:59`). **To do (C-6.11):** hide the invite part (code, link, copy buttons, New code) and the code in the room pill's tooltip. | Since 2026-12-09: `Invite…` H; the invite panel closes if the permission goes; the code tooltip on the screen name H (`Viewers.tsx:122`, `ScreenView.tsx:91-96`); New-code button H. |
| `chat.send` | Input and Send D, placeholder `You can't send messages here` (`MainWindow.Chat.cs:110-111`) | Input blocked, placeholder `You can't chat in this screen.` (`Chat.tsx:24-27`, `:120`) |
| `chat.gif` | GIF button H; a pasted GIF link is sent as text (`MainWindow.Chat.cs:112`, `:132`) | GIF button H (`Chat.tsx:25`) |
| `chat.react` | Reaction bar H (`MainWindow.Chat.cs:113`) | Reactions H (`Chat.tsx:26`) |
| `viewers.mute` / `.kick` / `.ban` | Menu items H ([§7](#7-the-per-viewer-menu)) | Menu items H |
| `roles.assign` | `Roles` submenu H | `Roles` section H |
| `roles.manage` | `Roles…` button H; `Permissions…` H; editor read-only | `Permissions…` H; `＋ New role` H; editor read-only (`Roles` button stays) |
| Host only | `Close screen` button; co-host and `Make host` items (`MainWindow.Viewers.cs:33`, `:92-106`) | `Close screen…` in settings; co-host and `Make host…` items (`Settings.tsx:100`, `rbac.ts:70-79`) |

Chat mute (`self.muted`) overrides the three chat permissions in both clients. Windows: input disabled, placeholder `You are muted in this screen`, GIF and reactions hidden. Web: `You are muted in this screen.` (`MainWindow.Chat.cs:109-113`, `Chat.tsx:22-27`).

Everything above re-renders on every `viewers` and `roles` message. Windows calls `OnPermissionsChanged` (`MainWindow.xaml.cs:243-253`), which also refreshes an open roles page or settings page. Web re-renders on `session.changed`.

## 10. Moderation: what the target sees

| Action | Theatre effect | What the target sees | Rejoin |
|---|---|---|---|
| Chat mute | `members[key].muted = true`. A `viewers` broadcast follows. No system message. Blocks `chat.send`, `chat.gif` and `react` with `you are muted in this screen`. Nothing else is blocked. (`screen.ts:694-702`, `:1015-1017`) | Their own row and everyone's view show the chat-muted marker. Chat input is disabled ([§9](#9-permission-aware-ui)). | The mute persists across leave, kick and rejoin until someone unmutes. |
| Kick | Their reconnect seat is dropped. Their sockets get `error kicked "you were removed from the screen"` and close with 4001 `kicked`. `<name> was removed by <actor>` is posted, but only if they were connected or in their reconnect grace. Roles, overrides, mute and co-host place are kept. (`screen.ts:704-712`, `:1114-1127`) | Session ends with no reconnect. Lobby message: `You were removed from the screen.` on both clients. | Immediately. The password of a private screen is **not** asked again, because the member record exists (`screen.ts:321`). A `<name> joined` message is posted. |
| Ban | The key is added to the ban list for the screen's lifetime and removed from the co-host list (with a `cohosts` broadcast). Error `banned "you are banned from this screen"`, close 4001. `<name> was banned by <actor>` is posted. (`screen.ts:714-726`) | Lobby message: `You are banned from this screen.` on both clients. | Refused at `hello` (before the password check). Join errors: Windows `You are banned from that screen.` (`MainWindow.Lobby.cs:484`); Web `You can't join this screen.` (`common.tsx:52-53`). Subtitle downloads are refused too (`screen.ts:965`). |

How the lobby text is formed: Windows keeps the theatre's message from the `kicked`, `banned` or `closed` error, upper-cases the first letter and adds `.`. Otherwise it uses `SessionEnd.Describe(reason)` (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml.cs:198-213`, `kino-enhanced-windows/src/Kino.Core/SessionEnd.cs`). Web does the same with `finalMessage`, or `describeError(reason)` (`kino-enhanced-web/src/core/session.ts:436-439`, `kino-enhanced-web/src/ui/App.tsx:246-252`). The resulting close texts are `The host closed the screen.`, `The host has left, so the screen closed.` and `Screen closed.`

Targets that are not connected: mute, kick, ban, assign and overrides accept any viewer id that has ever joined the screen. Kicking someone in their grace period removes their row at once. Kicking someone who is neither connected nor in their grace changes nothing and posts no message (a `viewers` broadcast still goes out). Banning someone who is away stops them coming back. The UIs only list connected and grace-period viewers. On Web, away co-hosts also appear, but with co-host actions only.

The ban rank rule means nobody can ban the host. After a transfer, the new host can ban the old host, who is then a co-host.

## 11. System messages

The theatre posts these as `chat` messages with `kind: "system"` ([[Reference-Chat-and-Notices]] covers how they show). Texts are verbatim.

| Event | Text | Source |
|---|---|---|
| New join (not a reconnect or replacement) | `<name> joined` | `screen.ts:358` |
| Explicit leave, or grace expired | `<name> left` | `screen.ts:767`, `:270` |
| Custom role assigned or removed (only if it changed) | `<name> is now <role>` / `<name> is no longer <role>` | `screen.ts:669-670` |
| Kick (only if the target was connected or in reconnect grace) | `<name> was removed by <actor>` | `screen.ts:709-710` |
| Ban | `<name> was banned by <actor>` | `screen.ts:724` |
| Co-host added or removed | `<name> is now a co-host` / `<name> is no longer a co-host` | `screen.ts:736-737` |
| Ownership transferred | `<name> is now the host` | `screen.ts:753` |
| Display name changed with `name.set` (not for chat-muted viewers) | `<old name> is now called <new name>` | `disclose.ts:44-46` |
| Someone becomes acting host | `<name> is standing in for the host` | `screen.ts:1092` |
| Host back after someone acted | `The host is back` | `screen.ts:1093` |
| Tracks for everyone set or cleared (`item.tracks`, 2026-12-13) | `<name> changed the audio track for <item>` / `<name> changed the subtitles for <item>` / `<name> changed the audio track and subtitles for <item>` | `tracks.ts` `tracksNotice` |

A name lookup that fails uses `Someone` (`screen.ts:1044-1046`). Mute, unmute, override changes and role create, edit or delete post nothing. Reordering co-hosts posts nothing.

## 12. Limits

| Limit | Value | Enforced where |
|---|---|---|
| Display name | 1–32 characters after cleaning | theatre `protocol.ts:12`, both clients' inputs |
| Role name | 1–32 characters after cleaning | theatre `protocol.ts:17`; inputs `MaxLength` 32 |
| Custom roles per screen | 20 (built-ins not counted) | theatre `rbac.ts:35`, `screen.ts:601`; Web disables `＋ New role`; Windows disables `New role` from 0.4.0 (`Permissions.MaxCustomRoles`) |
| Custom role position | 1–899 (integer after rounding) | theatre `protocol.ts:418`, `:429` |
| Permissions per list in a message | 64 entries (duplicates dropped; only 20 exist) | theatre `protocol.ts:276` |
| Co-hosts | at most 25 ids per `cohosts.set` | theatre `protocol.ts:448` |
| Max viewers | default 10; settable 2–25 | theatre `protocol.ts:18-19`, `:465`; Windows create and settings boxes 2–25 |
| Capacity count | connected viewers (excluding the newcomer's own replaced socket) + seats held for others in grace; the host is never refused | theatre `screen.ts:348-349` |
| Reconnect grace | 60 s | theatre `screen.ts:42`; Windows `ScreenSession.ReconnectWindow`; Web `RECONNECT_WINDOW_MS` |
| Host and co-hosts absent → close | 15 min | theatre `screen.ts:37` |
| Empty screen → close | 5 min | theatre `screen.ts:33` |
| Wrong passwords | 5 per token and 30 per screen per 60 s | theatre `screen.ts:44-46` |
| Local quiet choices (Windows) | 200 screens, least recently changed dropped first | `LocalPrefs.cs:77` |

## 13. Differences from the spec

These are places where [[docs]] says one thing and the code does another.

1. **No Host role.** §8.3 lists a fixed "Host" role. In the code the host is the owner token, with rank 1000. There are only two built-in roles: Co-host and Viewer.
2. **Co-host role is fixed for everyone.** §8.3 says only Host cannot be edited. In the code the Co-host role cannot be edited by anyone, including the host. The Viewer role's name, colour and position are also fixed; only its permissions change.
3. **Co-host permissions.** §8.3 says "everything except `roles.manage` on Host/Co-host and ownership actions". The Co-host role holds all 20 permissions. The limits come from rank (900 cannot act on 900 or 1000) and from owner-only checks.
4. **Grant rule.** "You can't grant permissions you don't have" applies to role create and edit (added permissions) and to allow overrides. It is not in §8.
5. **Overrides need `roles.manage`.** §8 does not say which permission sets overrides. The code also applies the rank rule to the target.
6. **Rank-gated actions.** §8.2 names kick, ban and mute. The code also rank-gates role assignment, overrides and unsharing someone else's subtitles.
7. **Join check order.** §6.4 says protocol → ban → capacity → password. The code does protocol → ban → owner claim → password → capacity. The host also skips capacity, and existing members skip the password.
8. **Acting host trigger.** §7.2 describes the takeover on host disconnect. The code applies it whenever the host is not connected, including when a co-host joins later. It happens at the moment of disconnect, not after the grace period. While acting, deny overrides on that co-host stop applying.
9. **"Host returns" message** (§7.4) is posted only if someone was acting. With no co-host present there is no message.
10. **`screen.invite`.** §8.1 says "View and regenerate". Since 2026-12-09 the theatre sends the current code only to holders, and the web (and Windows from 0.4.0, Android from 0.4.1) shows the invite UI only to them (C-6.11).
11. **Kick keeps state.** §9 says only "can rejoin". The code keeps roles, overrides, mute and co-host place, and skips the password on rejoin. **Ban** also removes the target from the co-host list.
12. **Mute is silent.** No system message is posted for a chat mute.
13. **Limits missing from §22:** 20 custom roles, role name 1–32, max viewers cap 25 (minimum 2), 25 co-hosts, per-screen password limit of 30 per minute.
14. ~~**Device indicator.**~~ §12 says an icon per platform: the web, Android and Windows (0.4.0) show icons.
15. **Sync status.** §12 lists five states. The code has six: `nofile` (`⛔ no file`) is added, and the mismatch label is `file differs`.
16. **Co-host count.** §7.1 says "any number". The code allows at most 25.

## 14. Windows and Web differences

| Topic | Windows | Web |
|---|---|---|
| Ordering | by rank (including custom roles), then co-host priority, then name | host, then co-host priority, then name; custom roles ignored |
| Viewer count | includes reconnecting viewers (header and top bar) | connected only (tab and top bar) |
| Away co-hosts | one text line `Away: …` | a row each, with co-host menu items |
| Self marker | ` (you)` suffix | `you` badge |
| Device | icon before the name (0.4.0; text before) | icon before the name |
| Row colour | dot from host, co-host or top custom role colour | none; role badges carry dots |
| Role badge order | position descending | assignment order |
| Chat-muted marker | glyph `E74F` | `🔇` badge |
| Latency format | emoji band + `N ms`, unknown `– ms` | coloured dot + `N ms`, unknown `–` |
| Own-ping band at 100 ms | green (`<= 100`) | yellow (`< 100` is green) |
| Menu opening | click the row (your own row shows `Change your name…` since 0.6.0 where the theatre has `name.set`, else `That's you`) | `⋯` button (none on your own row) |
| Menu labels | `Mute chat`, `Kick (can rejoin)`, `Ban` submenu | `Chat-mute`, `Kick`, `Ban…` |
| Make host for a reconnecting viewer | offered (the theatre refuses) | not offered |
| Roles entry | `Roles…` only with `roles.manage` | `Roles` always |
| Role editing at rank 1 | blocked (`myRank > 1`) | allowed for the Viewer role; new roles impossible (max rank 0) |
| Colour presets | 9 named presets (`#d64545` …), default None | 9 swatches (`#e74c3c` …) + None, default `#3498db` |
| Re-checking a permission you lack that the role had | possible (enabled because the role had it) | not possible after unchecking |
| 20-role limit | theatre error only | button disabled |
| Overrides "in both lists" | shows Deny | shows Allow |
| Playlist controls without permission | hidden | disabled |
| Close screen | viewers panel button | settings dialog |
| Chat name colours by role | yes | no |
| Banned join text | `You are banned from that screen.` | `You can't join this screen.` |

## 14a. Android (2026-12-08)

`kino-enhanced-android/app/.../ui/screen/PeopleUi.kt`, `RolesUi.kt`, `SettingsUi.kt`, `Banners.kt`, `PeopleRoute.kt`;
rules in `core/.../people/People.kt` (order, which actions on whom, ranks, overrides, the ready tally).

- **Viewers tab:** Invite… (only with `screen.invite`, C-6.11, 0.4.1: `PeopleUi.kt` `PeopleList`; the invite dialog
  closes at once when the permission goes, `ScreenRoute.kt`), Ready check (with `screen.ready_check`, off while a check is open), Roles (with
  `roles.manage` or `roles.assign`). Order as Windows (rank, co-host place, name); the count includes reconnecting
  viewers (as Windows). Row: a colour dot (host: primary; co-host or acting host: the Co-host role's colour; else the
  top custom role's; else outline), the name, a chat-muted icon, badges (you, host, acting host, co-host #n, custom
  roles with dots, highest first; `pop-ups muted` / `chat hidden` from the chat), then the status, a ping band dot
  (green under 100 ms, yellow to 250, red above) with `N ms` or `– ms`. The device (C-10.3, 2026-12-09, as the web):
  with Show devices on, a 14 dp monochrome icon before the name (the web's drawings: Windows logo, Tux, Android robot,
  globe; `ui/DeviceIcons.kt`), its accessible name and long-press tooltip `Windows` / `Linux` / `Android` /
  `Web browser` (`People.deviceLabel`); a device value Kino doesn't know has no icon and is named in line 2 instead
  (`· Fridge`); none at all with Show devices off. Reconnecting viewers: `reconnecting…` at 50% opacity. Away co-hosts: `Away: <name>` (a menu for the host only).
  Your own row, on theatres whose `welcome.features` lists `name.set` (C-3.2, 0.4.1): `Change name…` (a text
  button right of the lines, long-press tooltip `Change your name`; `PeopleUi.kt` `RenameButton`), which opens the
  lobby's name dialog (`LobbyDialogs.kt` `NameDialog`; [[Reference-Lobby-and-Screens#21-changing-the-name-in-a-screen-nameset]]).
- **Per-viewer sheet** (a bottom sheet): host items, Roles, Permissions…, moderation, then `Only for you` (mute
  pop-ups, hide chat). The web's labels (`Make co-host`, `Move up (takes over sooner)`, `Make host…`, `Chat-mute`,
  `Kick`, `Ban…`) and confirmations (Ban, Make host); Kick asks nothing; Make host only for connected viewers (web).
- **Roles and overrides, settings:** full-screen pages; confirmations are dialogs with Cancel/Keep and a filled
  error-colour confirm. Settings open from the gear in the top line (`Screen settings`), for everyone (read-only
  without `screen.settings`); one `settings.update` with only what changed, auto-advance and buffering policy
  separately (as Windows); New code (with `screen.invite`) and Close screen (host) ask first. A theatre refusal within
  4 s of such an action shows in the open page and as a notice. The `Screen code` group (the code and `New code…`)
  only with `screen.invite` (C-6.11, 0.4.1; its confirmation closes when the permission goes; `SettingsUi.kt`).
  `Show what's playing in the lobby (public screens only)` after `Play the next item when one ends`, only where the
  screen info has `showNowPlaying` (C-4.8, 0.4.1; `People.SettingsDraft.showNowPlaying`, sent in `settings.update`
  only when it changed).
- **Banners** at the top centre of the video (8 dp in portrait, 72 dp in fullscreen): the ready check (`<by> asks:
  ready?`, `n of m ready · s s`, the countdown from the theatre's clock, 4 times a second; the result for 5 s, only for
  a check this view saw open) and the hold (`Waiting for A, B…` with `Resume anyway` with `playback.toggle`).
- **Playlist row menu** (a bottom sheet): Play now, Move up, Move down, Remove from playlist, each with its permission.

## 15. Known issues and open points

- **Kicked viewers skip the password** of a private screen on rejoin (`kino/theatre/src/screen.ts:321`). This follows from member records being permanent. It may or may not be intended.
- **Unreachable Windows texts:** `You don't have permission to manage viewers` and `… ranks the same as or above you` (`kino-enhanced-windows/src/Kino.App/MainWindow.Viewers.cs:154`).
- **Windows colour combo** turns a non-preset colour (for example one set from the Web palette) into None on save, which clears it (`MainWindow.Roles.cs:121-122`, `:187`).
- **Rank 0 with `roles.manage`** (given by override): Web shows `＋ New role`, but its rank field can only be invalid (`The rank must be 1 to -1.`). The theatre would refuse anyway.
- **Not determined from code:** whether a Linux or Android client should show the platform as an icon or as text. The spec says icon, Web does icon, Windows does text.

Fixed on 2026-12-03:

- Role position rounding after the rank check: the position is now rounded first, then checked (`kino/theatre/src/screen.ts:605-606`, `:630-631`).
- Kick of someone not present: no `<name> was removed by <actor>` is posted any more (`kino/theatre/src/screen.ts:708-710`).
- Web unknown status: an unknown value now shows as `🟢 in sync` (`kino-enhanced-web/src/ui/Viewers.tsx:144`).

**Android 0.5.0** (`PeopleUi.kt`, `SettingsUi.kt`, core `people/HostLeave.kt`; unit `HostLeaveTest`, Robolectric
`InviteNameNowPlayingTest`): viewer cards with the device icon (18 dp) at the right; tapping your own card opens
`Change your name…` where the theatre has `name.set` (the separate Change name… button is gone). The host's Leave (and
Back) asks first with Windows 0.6.1's texts: who takes over (the first co-host present), or that the screen closes in
15 minutes if you don't come back (5 if nobody else is there); `Leave the screen…` also sits next to `Close screen…`
in Screen settings, where Android's Close screen is. The role and override editors list `tracks.control` ("Choose
tracks for everyone", Screen group) and keep unknown permissions when saving.
