# Reference: clock sync and the sync engine

This page describes how a Kino client keeps its own player on the screen's shared timeline. It covers the clock (ping/pong against the theatre), the anchor and who may change it, the engine that runs every 250 ms, the personal sync offset, YouTube rules, the status each client reports, the theatre's "wait for everyone" hold, test hooks and the Windows sync log. Everything here is taken from the code as of 2026-12-03. Windows (`kino-enhanced-windows`, C#) and Web (`kino-enhanced-web`, TypeScript) are line-for-line ports of each other in `Kino.Core/Sync` and `src/core/sync.ts`. Where they differ, it is said. The spec is [[docs]] §14. Message shapes are on [[Reference-Protocol]]. Roles and the acting host are on [[Reference-People-and-Roles]]. Item changes and end-of-item rules are also on [[Reference-Playlist-and-Media]].

## Contents

1. [Source files](#1-source-files)
2. [Constants](#2-constants)
3. [The clock](#3-the-clock)
4. [The anchor (shared timeline)](#4-the-anchor-shared-timeline)
5. [Who changes the anchor](#5-who-changes-the-anchor)
6. [The engine loop](#6-the-engine-loop)
7. [One engine step, zone by zone](#7-one-engine-step-zone-by-zone)
8. [Rate controller](#8-rate-controller)
9. [Hard seeks and seek latency](#9-hard-seeks-and-seek-latency)
10. [What the player adapter must provide](#10-what-the-player-adapter-must-provide)
11. [Personal sync offset](#11-personal-sync-offset)
12. [YouTube](#12-youtube)
13. [Status reported to the theatre](#13-status-reported-to-the-theatre)
14. [Wait for everyone (buffering hold)](#14-wait-for-everyone-buffering-hold)
15. [Ready check](#15-ready-check)
16. [Test hooks](#16-test-hooks)
17. [Windows sync log (`--synclog`)](#17-windows-sync-log---synclog)
18. [Windows and Web differences](#18-windows-and-web-differences)
19. [Differences from the spec](#19-differences-from-the-spec)
20. [Possible bugs and stale comments](#20-possible-bugs-and-stale-comments)
21. [Shared sync test vectors (C-11.22)](#21-shared-sync-test-vectors-c-1122)

---

## 1. Source files

| Part | Windows | Web | Theatre |
|---|---|---|---|
| Settings | `kino-enhanced-windows/src/Kino.Core/Sync/SyncSettings.cs` | `kino-enhanced-web/src/core/sync.ts:8-73` | — |
| Clock | `Kino.Core/Sync/ClockSync.cs` | `src/core/sync.ts:62-139` | `theatre/src/screen.ts:405-414` |
| Rate controller | `Kino.Core/Sync/RateController.cs` | `src/core/sync.ts:143-174` | — |
| Engine | `Kino.Core/Sync/SyncEngine.cs` | `src/core/sync.ts:178-423` | — |
| Status reporter | `Kino.Core/Sync/StatusReporter.cs` | `src/core/sync.ts:425-478` | `theatre/src/screen.ts:416-428` |
| Session loop (bursts, ticks, status) | `Kino.Core/ScreenSession.cs:550-640` | `src/core/session.ts:451-514`, `src/core/ticker.ts`, `src/core/ticker.worker.ts` | — |
| Anchor maths | `Kino.Core/Protocol/Messages.cs:17-24` | `src/core/protocol.ts:6-20` | `theatre/src/anchor.ts` |
| Anchor changes, hold, ready check | — | — | `theatre/src/screen.ts` (lines below) |

## 2. Constants

All engine values live in one settings record. Windows and Web have the same values. "Hard-coded" means the value is a literal in the code, not a setting.

| Name | Default | YouTube | Windows | Web | Meaning |
|---|---|---|---|---|---|
| BurstSamples | 8 | — | `SyncSettings.cs:23` | `sync.ts:29` | Pings in a full clock burst (join, reconnect, tick gap, RTT jump) |
| BurstInterval | 100 ms | — | `SyncSettings.cs:24` | `sync.ts:30` | Gap between pings in any burst |
| ResyncSamples | 3 | — | `SyncSettings.cs:25` | `sync.ts:31` | Pings in a light re-sync (every 2 min) |
| ResyncEvery | 120 000 ms (2 min) | — | `SyncSettings.cs:26` | `sync.ts:32` | Periodic light re-sync |
| Pong wait after burst | 500 ms | — | hard-coded `ScreenSession.cs:557` | hard-coded `session.ts:466` | Wait after the last ping before commit |
| Sample RTT bounds | 0 ≤ rtt ≤ 10 000 ms | — | hard-coded `ClockSync.cs:30` | hard-coded `sync.ts:105` | Samples outside are dropped |
| Best samples kept | 3 | — | hard-coded `ClockSync.cs:39,67` | hard-coded `sync.ts:114,127` | Lowest-RTT samples used at commit (and for the pending RTT) |
| OffsetReplaceThresholdMs | 100 ms | — | `SyncSettings.cs:27` | `sync.ts:59` | New offset replaces instead of blending when it differs by more |
| OffsetBlendOld | 0.8 | — | `SyncSettings.cs:28` | `sync.ts:60` | `offset = 0.8·old + 0.2·new` |
| RttJumpFactor | 1.5 | — | `SyncSettings.cs:32` | `sync.ts:66` (`RTT_JUMP_FACTOR`) | Re-sync round RTT must exceed this × committed RTT … |
| RttJumpMinMs | 20 ms | — | `SyncSettings.cs:33` | `sync.ts:67` (`RTT_JUMP_MIN_MS`) | … and be at least this much higher, to count as a jump |
| RttJumpCooldown | 10 000 ms | — | `SyncSettings.cs:34` | `sync.ts:68` (`RTT_JUMP_COOLDOWN_MS`) | At most one RTT-jump full burst per 10 s |
| Tick | 250 ms | — | `SyncSettings.cs:37` | `sync.ts:33` | Engine tick |
| Engine step cap | 1000 ms | — | `ScreenSession.cs:582` | `ticker.ts:24` | `dt` passed to the engine is clamped to [0, 1] s; since 2026-12-09 the engine's `tick` clamps it too (a negative or non-finite `dt` counts as 0; Windows, web and Android) |
| GapMs | 3000 ms | — | `ScreenSession.cs:579` | `ticker.ts:21` | A tick this late triggers a full clock burst |
| DriftWindow | 5 samples | — | `SyncSettings.cs:38` | `sync.ts:34` | Median filter length |
| Min samples before acting | min(3, DriftWindow) = 3 | — | hard-coded `SyncEngine.cs:233` | hard-coded `sync.ts:376` | Fewer → still Settling |
| Settle | 1000 ms | — | `SyncSettings.cs:39` | `sync.ts:35` | Drift ignored after a disruption |
| EnterCorrection | 0.25 s | 0.5 s | `SyncSettings.cs:42`, YouTube `:14` | `sync.ts:36`, YouTube `:51` | Rate correction starts at `|d| ≥` this |
| ExitCorrection | 0.08 s | 0.5 s | `SyncSettings.cs:43`, `:15` | `sync.ts:37`, `:52` | Rate correction stops at `|d| <` this |
| HardSeek | 3.0 s | 1.5 s | `SyncSettings.cs:44`, `:16` | `sync.ts:38`, `:53` | Seek when `|d| >` this |
| PausedSeekTolerance | 0.05 s | 0.25 s | `SyncSettings.cs:45`, `:18` | `sync.ts:39`, `:55` | Exact seek while paused/waiting to start when off by more |
| Paused seek throttle | 500 ms | — | hard-coded `SyncEngine.cs:161,174` | hard-coded `sync.ts:313,324` | Min gap between paused seeks |
| MinHardSeekInterval | 5000 ms | — | `SyncSettings.cs:46` | `sync.ts:40` | Hard-seek throttle (reset by every new anchor) |
| InitialSeekLatency | 0.3 s | 0.5 s (never applied, see §20) | `SyncSettings.cs:47`, `:19` | `sync.ts:41`, `:56` | Starting seek-latency estimate |
| Seek latency sample clamp | [0, 2] s | — | hard-coded `SyncEngine.cs:240` | hard-coded `sync.ts:381` | Each learned sample |
| Seek latency history | 5 | — | hard-coded `SyncEngine.cs:241` | hard-coded `sync.ts:382` | Running mean over last 5 |
| MaxDeviation | 0.05 (±5 %) | 0 | `SyncSettings.cs:50`, `:17` | `sync.ts:42`, `:54` | Max rate deviation |
| SlewPerSecond | 0.005 /s | — | `SyncSettings.cs:51` | `sync.ts:43` | Max change of deviation per second |
| Gain | 0.10 /s | — | `SyncSettings.cs:52` | `sync.ts:44` | Proportional gain |
| MinRateStep | 0.0005 | — | `SyncSettings.cs:53` | `sync.ts:45` | Don't call setSpeed for smaller changes |
| Zero snap | 1e-9 | — | hard-coded `RateController.cs:34` | hard-coded `sync.ts:166` | Deviation below this becomes 0 |
| EndMargin | 0.25 s | — | `SyncEngine.cs:269` | `sync.ts:209` | "At the end of this copy" |
| Scheduled-start arm window | 1.5 × Tick = 375 ms | — | hard-coded `SyncEngine.cs:180` | hard-coded `sync.ts:329` | Arm a precise start timer when the start is this close |
| BufferingDelayMs | 2000 ms | — | `StatusReporter.cs:10` | `sync.ts:430` | Buffering reported only after this long |
| DebounceMs | 1000 ms | — | `StatusReporter.cs:10` | `sync.ts:431` | Other status changes must hold this long |
| CatchingDrift | 0.5 s | — | `StatusReporter.cs:13` | `sync.ts:433` | Correcting below this still counts as "sync" |
| Personal offset range | ±2000 ms | — | `Kino.Core/Media/ViewSettings.cs:28` | `src/ui/ScreenView.tsx:1010,1030` | Clamp |
| DEFAULT_RTT_MS | 200 ms | — | — | — | Theatre: viewer with no RTT yet (`theatre/src/screen.ts:38`) |
| Start lead | clamp(maxRTT/2 + 150, 200, 800) ms | — | — | — | Theatre: `theatre/src/anchor.ts:11-13` |
| Item end early fire | 50 ms | — | — | — | Theatre alarm treats `now ≥ end − 50` as ended (`screen.ts:279`) |
| HOLD_COOLDOWN_MS | 10 000 ms | — | — | — | Theatre: no new hold within 10 s of one ending by itself (`screen.ts:35`) |
| READY_CHECK_MS | 30 000 ms | — | — | — | Theatre: ready-check deadline (`screen.ts:40`) |
| YouTube position poll | 200 ms | — | `kino/directory/public/yt.html:63-66` | `src/player/youtube.ts:125-132` | Position reports, extrapolated between |

No value differs between Windows and Web. The only behavioural differences are in the session wrapper and the player adapters (§18).

## 3. The clock

Source: `Kino.Core/Sync/ClockSync.cs`, `Kino.Core/Sync/SyncSettings.cs:22-34`, `Kino.Core/ScreenSession.cs:157-163,264,488-490,550-640`; `src/core/sync.ts:59-139`, `src/core/session.ts:201-217,311,393-395,447-514`; theatre `screen.ts:405-414`.

### 3.1 Local clock

- Windows: `Stopwatch.GetTimestamp() * 1000 / Stopwatch.Frequency` (QPC, ms, monotonic). `ClockSync.cs:17`.
- Web: `performance.now()` (ms, monotonic). `sync.ts:79`.
- `theatreNow = localNow + offset`. The theatre clock is `Date.now()` (Unix epoch ms), so `offset` is a large number (epoch minus local monotonic).

### 3.2 One sample

1. Client sends `ping { t0: localNow }`.
2. Theatre replies `pong { t0, ts: Date.now() }`, stamped when it handles the message (`screen.ts:405-408`).
3. On receipt the client calls `addSample(t0, ts, t1 = localNow)`:
   - `rtt = t1 − t0`. If `rtt < 0` or `rtt > 10 000` the sample is dropped.
   - `offset = ts − (t0 + t1) / 2`.
   - The pair `(rtt, offset)` is appended to a sample list. Samples are not tagged by burst.

### 3.3 Commit (pseudo-code)

```
commit():
    if samples is empty: return false
    best   = the 3 samples with the lowest rtt (fewer if fewer exist)
    newOff = median(best.offset)          // median of 2 = mean of the two
    newRtt = median(best.rtt)
    samples = []
    if not isSynced or |newOff − offset| > 100:
        offset = newOff                   // first commit, or a big jump: replace
    else:
        offset = 0.8 * offset + 0.2 * newOff
    rttMs = newRtt                        // RTT is never blended
    isSynced = true
    return true
```

`ClockSync.cs:61-79`, `sync.ts:125-138`. Median sorts and takes the middle, or the mean of the two middle values for an even count (`ClockSync.cs:81-86`, `sync.ts:75-80`).

Two helpers support the RTT-jump rule (§3.5):

- `pendingRttMs` = median RTT of the best 3 samples collected so far, without committing. NaN with no samples (`ClockSync.cs:35-41`, `sync.ts:110-117`).
- `discardSamples()` empties the sample list without touching offset or RTT (`ClockSync.cs:47-50`, `sync.ts:120-122`).

### 3.4 Bursts

```
burst(N):
    repeat N times: send ping { t0: localNow }; wait 100 ms
    wait 500 ms                                   // let the last pongs arrive
    if RTT-jump rule fires (§3.5):                // only for N < 8
        discardSamples(); burst(8); return        // the full burst commits and reports
    if commit(): send rtt { value: rttMs rounded to 0.1 ms }
```

The theatre rounds `rtt` to an integer, stores it on the viewer and broadcasts `viewers` (`screen.ts:410-414`). `ScreenSession.cs:550-576`; `session.ts:461-487`.

A full burst (8) takes about 1.3 s. A light one (3) about 0.8 s, or about 2.1 s when the RTT-jump rule turns it into a full burst.

| When | Windows | Web |
|---|---|---|
| Join (before the engine is enabled) | 8, awaited | 8, awaited |
| Reconnect (after the new welcome) | 8 (`ScreenSession.cs:264`) | 8 (`session.ts:311`) |
| Periodic | 3 every 2 min of local time since the last burst start | same |
| Tick gap (> 3000 ms between ticks), not while reconnecting | 8 | 8 |
| RTT jump seen in a light round (§3.5) | 8, straight after that round | same |

Rules around the periodic timer:

- `lastResync` is set when the loop starts, and again whenever a periodic or gap burst starts (`ScreenSession.cs:604,619,634`; `session.ts:211,503,509`). An RTT-jump burst doesn't change it.
- Neither periodic nor gap bursts start while reconnecting.
- Every client runs at most one burst at a time. A burst requested while one is running is skipped (web `session.ts`, `pingBurst`; Windows `ScreenSession.cs` and Android `ScreenSession.kt`, `PingBurstAsync` / `pingBurst`, since 2026-12-08). The RTT-jump burst runs inside the same guard (it calls `runBurst` / `RunBurstAsync` directly). Test counter: `BurstsRun` (Windows), `burstsRun` (Android).

### 3.5 RTT jump (C-11.4)

A light round (fewer samples than a full burst) can show that the network path changed, for example after a switch from Wi-Fi to mobile data. Its offsets then carry the new path's delay. The jump is judged on the round's own samples, so detecting it costs no extra messages. Only the full burst that follows sends more pings.

```
rttJumped(round, committed):
    return committed > 0
       and round > 1.5 × committed
       and round − committed >= 20

// in burst(N), after the 500 ms wait:
pending = clock.pendingRttMs
if N < 8 and clock.isSynced and rttJumped(pending, clock.rttMs)
       and localNow − lastRttJumpBurst >= 10000:
    lastRttJumpBurst = localNow                   // starts at −infinity
    log "rtt jumped to {pending} ms (was {rttMs}): full burst"
    clock.discardSamples()                        // the round is not committed, no rtt sent
    burst(8)                                      // committed and reported as usual
    return
// otherwise commit as usual
```

- Only light rounds are checked: the periodic 3-sample re-sync on both clients. Full bursts (join, reconnect, tick gap, the jump burst itself) always commit.
- Inside the 10 s cooldown a jumped round commits normally: blended, or replacing if its offset differs by more than 100 ms.
- With no samples, `pending` is NaN, the rule is false, and `commit()` returns false as before.
- Windows `ClockSync.RttJumped` (`ClockSync.cs:56-58`), check in `ScreenSession.cs:559-570`, cooldown field `ScreenSession.cs:589`. Web `rttJumped` (`sync.ts:71-73`), check in `session.ts:468-482`, field `session.ts:447`.
- Test counters: `RttJumpBursts` (`ScreenSession.cs:592`) and `rttJumpBursts` (`session.ts:449`). Windows also has `ClockSync.SetCommittedRttForTest` (`ClockSync.cs:44`).

### 3.6 Engine enable

The engine is created disabled. On join the client connects, applies the welcome (which hands the anchor to the engine; it is stored but not acted on), runs the full burst, then sets `enabled = true` and starts the tick loop (`ScreenSession.cs:116,157-163`; `session.ts:166,207-212`). The engine is enabled even if that first commit failed (§20). During a reconnect the engine stays enabled and keeps playing on the last anchor. Leaving the screen switches the engine off again (every client; Windows and Android since 2026-12-08), so the player is no longer driven by a screen it left.

A connection that closes during the join's burst (after the welcome, before the loop starts) is not ignored: a close by the theatre (4000, 4001) fails the join with its reason, and a drop starts the reconnect loop as soon as the loop runs ([[Reference-Lobby-and-Screens#15-network-loss-and-automatic-reconnect]]; every client since 2026-12-08).

### 3.7 Sleep and lock detection

Each tick measures `elapsed = localNow − lastTick`. If `elapsed > 3000 ms` and the session is not reconnecting, it starts a full 8-sample burst and resets `lastResync`. The reason is that the monotonic clock may not have advanced the same way as wall time while the device slept, while the socket survived (`ScreenSession.cs:615-622`; `session.ts:500-505`). The engine step for that tick is still capped at 1 s.

Diagnostics: Windows logs `tick late by N ms` when the gap is over 1000 ms (`ScreenSession.cs:614`). Web logs `tick gap N ms` when it is over 3000 ms (`session.ts:499`).

## 4. The anchor (shared timeline)

Source: theatre `anchor.ts`, `protocol.ts:28`; Windows `Messages.cs:17-24`; Web `protocol.ts:6-20`.

```
Anchor = { itemId: string|null, state: "playing"|"paused", position: s, rate: number, at: theatre ms, seq: integer }
```

- `rate` is always 1 in practice. Only `load` sets it (to 1) and nothing changes it. Clients still apply it in the formula.
- Initial anchor of a new screen: `{ itemId: null, paused, position 0, rate 1, at: now, seq: 0 }` (`anchor.ts:15-17`).
- `seq` increases by 1 on every change.

**Expected position** (identical in all three code bases):

```
E(now) = position                                if state = paused, or now <= at
E(now) = position + rate × (now − at) / 1000     otherwise
```

Note `now <= at`: a scheduled start that hasn't begun returns `position`.

**Client handling of a new anchor** (`SyncEngine.cs:111-125`, `sync.ts:264-276`):

```
applyAnchor(a):
    if have anchor and a.seq <  current.seq: ignore                    // stale
    if have anchor and a.seq == current.seq: replace silently, no other effect
    anchor = a
    checkJump = true                // the next playing step may obey a big jump at once
    lastHardSeek = -infinity        // the hard-seek throttle is reset by deliberate changes
    disrupt(localNow)               // start settling, clear drift window
    if enabled: status = step(dt = 0)   // act now, don't wait for the next tick
```

Acting at once matters because the minimum start lead (200 ms) is shorter than a tick (250 ms).

An equal `seq` arrives, for example, in the welcome after a reconnect when nothing changed.

## 5. Who changes the anchor

Source: theatre `screen.ts:518-536` (play, pause, seek, reanchor), `1124-1157` (setAnchor, setCurrent, itemEnded), `1172-1175` (lead), `259-289` (alarm), `880-920` (hold).

The theatre is the only writer. It computes every anchor from its own clock (`Date.now()` at handling time). No client's playback position is ever written into the anchor.

`lead() = clamp(maxRtt/2 + 150, 200, 800)` ms, where `maxRtt` is the largest stored RTT among connected viewers. A viewer with no RTT yet counts as 200 ms. With nobody online it uses 200 ms.

| Trigger | Permission | New anchor |
|---|---|---|
| `play` | `playback.toggle` | If already playing: no change, nothing sent. Else `{state: playing, position unchanged, at: now + lead, seq+1}`. If a hold is active, `play` instead does "resume anyway" (§14). |
| `pause` | `playback.toggle` | If already paused: no change. Else `{state: paused, position: E(now), at: now, seq+1}`. Clears an active hold first, so nothing auto-resumes. |
| `seek {to}` | `playback.seek` | `{position: to, at: playing ? now + lead : now, seq+1}`. `to` must be in [0, 1e7] (else `bad_request`); it is not clamped to the item's length. |
| Item change (`load`, `playlist.add` of the first item, `playlist.play`, `skip`, removing the current item, auto-advance) | see [[Reference-Playlist-and-Media]] | `{itemId, paused, position 0, rate 1, at: now, seq+1}`, then if it should play: `{playing, at: now + lead, seq+2}`. Only the final anchor is broadcast (after the `item` message). Any hold is cleared. |
| Item end (alarm, non-YouTube) | — | Fires when `now ≥ endsAt − 50 ms`, where `endsAt = at + max(0, duration − position) × 1000 / rate`. Requires state playing, known duration, `anchor.itemId = item.id`, `rate > 0`, not YouTube. Auto-advance with a next item → item change (playing). Otherwise `{paused, position: item.duration ?? E(now), at: now, seq+1}`. |
| YouTube end | — | When every connected viewer has sent `item.ended` for the current YouTube item: same as item end. |
| Hold start / end (§14) | — | Pause at `E(now)` / play with lead. |
| `reanchor` | — | **Ignored** (`screen.ts:532-536`). Still parsed so old clients don't get errors. |

Messages that do not move the anchor: `ping`, `rtt`, `status`, `buffering`, `ready.*`, `item.duration` (it only re-arms the end alarm).

### 5.1 Timeline authority and acting host

- "Timeline authority" in the clients = `isHost || actingHost` (`Messages.cs:61`, `protocol.ts:51`). The theatre sets `actingHost` on the highest-priority connected co-host while the owner is not connected (`screen.ts:1062-1067`).
- What the timeline authority does differently in sync: **nothing**. Its engine follows the anchor exactly like every viewer's (drift → rate correction or hard seek).
- Its one extra duty: when it loads a `url` item whose `duration` is null and its player knows a finite length > 0, it sends `item.duration { id, duration rounded to 0.001 s }` so the theatre can schedule the end (`MainWindow.Playlist.cs:123-125`; `controller.ts:290-293`). The theatre accepts it only from the owner or acting host, and only while the duration is unknown (`screen.ts:438-452`).
- What the host does **not** do: it never sends `reanchor`, never reports the end of a non-YouTube item, never sends a time stream, and its local glitches (stall, reload at 0:00, background tab) never move anyone else.

## 6. The engine loop

Source: `ScreenSession.cs:600-640`; `session.ts:489-514`, `ticker.ts`, `ticker.worker.ts`.

- Windows: `PeriodicTimer(250 ms)` on a thread-pool task. Anchors arrive on the socket thread. All engine entry points take one lock.
- Web: a dedicated Worker posts a message every 250 ms, because main-thread timers are throttled in background tabs (to 1 s, and to 1 min for silent tabs). If a Worker can't be created it falls back to `setInterval` (`ticker.ts:5-18`).

Per tick, in this order:

```
tick():
    now = localNow
    elapsed = now − lastTick                       // Windows adds a test-only extra gap
    engine.tick(dt = min(max(elapsed, 0), 1000) / 1000)
    lastTick = now
    log zone changes (diagnostics)
    if not reconnecting:                            // Windows checks the same condition per item below
        if elapsed > 3000: lastResync = now; start full burst (8)
        s = statusReporter.update(engine.zone, fileMismatch, now, engine.drift)
        if s != null: send status { value: s }
        if now − lastResync >= 120000: lastResync = now; start light burst (3)
    notify UI (Windows: StatusChanged event every tick; Web: ticked emitter)
```

`engine.tick(dt)` does nothing while `enabled` is false.

## 7. One engine step, zone by zone

Source: `SyncEngine.cs:132-295`; `sync.ts:286-422`.

Zones (Windows enum `SyncZone`, Web string union): `Idle`, `Paused`, `Starting`, `Settling`, `InSync`, `Correcting`, `Seeking`, `Buffering`, `Host`, `Waiting`, `NoFile`. `Host` is declared but never produced (§20).

The step returns `{ zone, drift, rate, seekLatency }`. `rate` is the speed last applied to the player unless stated.

Helpers:

```
disrupt(local):   lastDisruption = local; drifts.clear()
resetRate():      rateCtl.reset()                       // deviation 0, correcting false
                  if appliedSpeed != 1: player.setSpeed(1); appliedSpeed = 1
```

Pseudo-code of one step. The branches are checked strictly in this order; the first match returns.

```
step(dt):
    a = anchor
    pos = player.position                         // null if nothing loaded; NaN (non-finite) counts as null
    if a is null:                                  return Idle(drift 0)

    // 1. NoFile — the anchor's item isn't the file loaded here
    if requireLoadedItem and a.itemId != loadedItemId:
        if pos != null and not player.paused: player.setPaused(true)   // don't play the previous file
        resetRate()
        return NoFile(drift 0, rate 1)

    if pos is null:                                return Idle(drift 0)

    now   = theatreNow; local = localNow
    off   = personalOffsetMs / 1000

    // 2. Buffering — the player says it is buffering
    if player.buffering:
        resetRate(); disrupt(local)
        return Buffering(drift 0, rate 1)

    // 3. Paused anchor — hold exactly at the anchor position (no personal offset)
    if a.state == paused:
        if not player.paused: player.setPaused(true)
        resetRate()
        if |pos − a.position| > pausedSeekTolerance and local − lastPausedSeek > 500:
            player.seek(a.position); lastPausedSeek = local
        return Paused(drift pos − a.position, rate 1)

    // 4. Scheduled start pending — wait paused at the start point
    if now < a.at:
        if not player.paused: player.setPaused(true)
        resetRate()
        if |pos − (a.position + off)| > pausedSeekTolerance and local − lastPausedSeek > 500:
            player.seek(max(0, a.position + off)); lastPausedSeek = local
        wait = a.at − now
        if scheduledStartSeq != a.seq and wait <= 1.5 × tick:
            scheduledStartSeq = a.seq
            after wait ms: if anchor.seq still == a.seq: player.setPaused(false); disrupt(localNow)
        return Starting(drift 0, rate 1)

    expected = E(a, now) + off

    // 5. Waiting — this copy ends before the timeline does (shorter file)
    len = player.mediaDuration
    if len != null and expected >= len − 0.25:
        if pos < len − 0.5 and not player.paused: player.seek(max(0, len − 0.25))
        if not player.paused: player.setPaused(true)
        resetRate()
        return Waiting(drift pos − expected, rate 1)

    // 6. Should be playing but the player is paused (late join, missed start, local pause)
    if player.paused:
        if |pos − expected| > enterCorrection:
            player.seek(max(0, expected + seekLatency)); calibrateAfterSeek = true
        player.setPaused(false)
        disrupt(local); checkJump = false
        return Starting(drift pos − expected)

    // 7. First playing step after a new anchor: obey a real jump now (raw, unfiltered drift)
    if checkJump:
        checkJump = false
        if |pos − expected| > hardSeek: return hardSeek(expected, pos − expected, local)

    // 8. Settling after a disruption
    if local − lastDisruption < settle:            return Settling(drift pos − expected)

    // 9. Median filter
    drifts.push(pos − expected); keep last 5
    if drifts.count < 3:                           return Settling(drift pos − expected)
    d = median(drifts)

    // 10. Learn seek latency from the first measurement after a seek
    if calibrateAfterSeek:
        calibrateAfterSeek = false
        latencies.push(clamp(seekLatency − d, 0, 2)); keep last 5
        seekLatency = mean(latencies)

    // 11. Far off: hard seek, or wait at 1.00× while throttled
    if |d| > hardSeek:
        if local − lastHardSeek > minHardSeekInterval: return hardSeek(expected, d, local)
        resetRate()
        return Seeking(drift d, rate 1)

    // 12. Rate correction
    r = rateCtl.update(d, dt)
    if |r − appliedSpeed| >= minRateStep or (r == 1 and appliedSpeed != 1):
        player.setSpeed(r); appliedSpeed = r
    return (rateCtl.correcting ? Correcting : InSync)(drift d)

hardSeek(expected, drift, local):
    lastHardSeek = local
    resetRate()
    player.seek(max(0, expected + seekLatency))
    calibrateAfterSeek = true
    disrupt(local)
    return Seeking(drift, rate 1)
```

Notes on the zones:

- **Drift sign.** `drift = position − expected`, with `expected` already including the personal offset. Positive = ahead.
- **Settling time.** After any disruption the engine needs 1 s plus 3 filtered samples. With 250 ms ticks the first decision comes about 1.5–1.75 s after the disruption. The rate controller keeps its state through Settling (a new anchor disrupts but doesn't reset the rate), so the applied speed is held, not reset, while settling.
- **Disruptions** are: a new anchor (higher `seq`), every Buffering tick, a hard seek, the scheduled-start timer firing, and branch 6 (starting a paused player).
- **Scheduled start.** The timer is only armed once per `seq`, and only when the start is ≤ 375 ms away; earlier ticks just hold the player paused at the start point. Windows uses `Task.Delay` (thread pool); Web uses main-thread `setTimeout`, which a background tab may delay. If the timer is late, branch 6 starts the player on the next tick and seeks if it is more than `enterCorrection` off.
- **Late anchors.** If an anchor arrives after its `at`, branch 7 seeks at once when the raw gap is over `hardSeek` (3 s; YouTube 1.5 s), without settling and without the 5 s throttle. Smaller gaps go through Settling and then rate correction.
- **End of file.** Branch 5 runs for everyone near the normal end of an item, too: `expected` reaches `length − 0.25` about 250 ms before the theatre's end alarm. This is usually too short to be reported (1 s debounce, §13). If the player is already paused in branch 5, it is not moved to the end.
- **InSync vs Correcting** follows the controller's `correcting` flag, not the applied speed. After correction ends the zone is `InSync` while the speed is still easing back to 1.00×.
- **Paused tolerance** uses `pausedSeekTolerance`; there is no rate correction while paused.

## 8. Rate controller

Source: `RateController.cs:18-42`; `sync.ts:154-173`.

```
update(d, dt):                       // d in s (+ = ahead), dt in s
    if not correcting and |d| >= enterCorrection: correcting = true
    elif correcting and |d| <  exitCorrection:    correcting = false
    want = 0
    if correcting:
        want = −sign(d) × min(gain × |d|, maxDeviation, sqrt(2 × slewPerSecond × |d|))
    maxStep = slewPerSecond × dt
    deviation += clamp(want − deviation, −maxStep, +maxStep)
    if |deviation| < 1e-9: deviation = 0
    return 1 + deviation
```

- With defaults: ±5 % max, 0.5 %/s slew (0.125 % per 250 ms tick), gain 0.10/s, so 0.5 s behind asks for +5 %.
- The `sqrt(2·S·|d|)` term brakes early so the controller lands on zero drift instead of overshooting (see [[docs]] §14.8).
  With the default constants it is never the smallest of the three: `√(0.01·|d|) < 0.05` needs `|d| < 0.25` and
  `√(0.01·|d|) < 0.1·|d|` needs `|d| > 1`. The gain term already brakes (below 0.5 s) and the cap rules above it, so
  the brake matters only when the constants are tuned (vector `engine/rate-brake-term` overrides them to show it).
- When `correcting` turns off, `want` is 0 and the speed eases back to 1.00× at the same slew.
- `setSpeed` is called only if the change is at least 0.0005, or when returning exactly to 1.0. At 0.5 %/s the per-tick change (0.00125) is above that, so during a ramp every tick sets the speed.
- `reset()` sets deviation 0 and correcting false (the speed itself is reset by the engine's `resetRate`).
- `dt` is the real elapsed time, capped at 1 s; the immediate step on a new anchor uses `dt = 0`.
- Pitch is preserved: mpv `audio-pitch-correction=yes` (`Kino.Player/MpvPlayer.cs:53`); HTML5 `video.preservesPitch = true` (`src/player/html5.ts:12`).

Approximate catch-up times with the defaults (from [[docs]] §14.8): 0.3 s → ~16 s, 1.0 s → ~33 s, 3.0 s → ~73 s.

## 9. Hard seeks and seek latency

Source: `SyncEngine.cs:206-257,271-279`; `sync.ts:354-409`.

- Target: `max(0, expected + seekLatency)`. `expected` includes the personal offset.
- Triggers: filtered `|d| > hardSeek` (branch 11), raw `|pos − expected| > hardSeek` on the first playing step after a new anchor (branch 7). Branch 6 also seeks to the same target when a paused player must start and is more than `enterCorrection` off; this seek isn't throttled and doesn't set `lastHardSeek`.
- Throttle: a branch-11 hard seek needs `local − lastHardSeek > 5000 ms`. Every new anchor resets `lastHardSeek`. While throttled the zone is `Seeking` at 1.00×.
- Calibration: the first filtered drift after a seek (from branch 6, 7 or 11) gives a sample `clamp(L − d, 0, 2)`. Landing behind (`d < 0`) means seeks take longer than assumed. `L` is the mean of the last 5 samples. The starting value (0.3 s) is not part of the mean, so the first sample replaces it.
- `seekLatency` is kept per engine (per session). Changing settings (YouTube ↔ default) does not reset it.
- Seek mode: mpv `seek <s> absolute+exact` with `hr-seek=yes` (`MpvPlayer.cs:59,98-103`). HTML5 sets `currentTime`, clamped to the media duration (`html5.ts:50-56`). YouTube `seekTo(s, true)` (`youtube.ts:254-258`).

## 10. What the player adapter must provide

Interface: `IPlayback` (`SyncEngine.cs:6-18`), `Playback` (`sync.ts:179-187`). Everything is read at each step.

| Member | Meaning |
|---|---|
| `position` | Current position in s, or null if nothing is loaded. A non-finite value (`NaN`) counts as null (since 2026-12-09) |
| `mediaDuration` | Length in s, or null if unknown or ≤ 0 |
| `isPaused` | The player is paused |
| `isBuffering` | The player can't play right now (see below) |
| `setPaused(bool)`, `seek(s)`, `setSpeed(r)` | Commands |

What counts as buffering differs per adapter:

| Adapter | `isBuffering` | Source |
|---|---|---|
| Windows libmpv | 0.4.0 (C-12.9, spec §15.3): `paused-for-cache`, or `seeking`, or `core-idle` while not paused and not at the end (`eof-reached`); a pause or the last frame held by keep-open is never buffering (core-idle is true then too). A property that becomes unavailable (no file) counts as false. Before 0.4.0: `paused-for-cache` only | `Kino.Core/Media/PlayerState.cs`, `MpvPlayer.cs:32`, `:70-73`, `:279-310`; unit `SyncEngineTests` (`Buffering_comes_from_…`, `With_libmpvs_flags_…`) |
| Web HTML5 | `hasMedia && (video.seeking || (!video.paused && readyState < HAVE_FUTURE_DATA))` | `html5.ts:33-35` |
| YouTube (both) | state BUFFERING, or UNSTARTED while asked to play (an ad, or a click-to-play wall) | Windows `YouTubePlayer.cs:162`; Web `youtube.ts:235-237` |

On Web, and on Windows from 0.4.0, every seek (including the engine's own) counts as buffering while the player seeks. That puts the engine in `Buffering` (and disrupts it) for those ticks; the seek-latency calibration still measures the landing error after the settle. `buffering` is reported to the theatre only once it has lasted 2 s (`StatusReporter`), so ordinary seeks don't show. Before 0.4.0 a Windows seek was not buffering unless mpv waited for its cache.

YouTube positions arrive every 200 ms and are extrapolated while playing: `t + (now − timeAt)`, capped at the duration (`YouTubePlayer.cs:150-153`; `youtube.ts:219-224`). `setSpeed` does nothing for YouTube.

### 10.1 Loaded-item gate

Both apps set `requireLoadedItem = true` once in a screen (`MainWindow.Playlist.cs:48`; `controller.ts:100`). The app sets `loadedItemId` to the current item's id only once that item's file has finished loading (mpv file-loaded / `loadedmetadata` / YouTube ready). It sets it to null while loading, when the item has no mapped file, or on an invalid or failed YouTube link. Until it matches the anchor's item the engine reports `NoFile` and keeps the previous file paused.

## 11. Personal sync offset

Source: engine `SyncEngine.cs:97-98,147,174-176,189`; `sync.ts:230-231,301,324-325,342`.

- Local only. Never sent.
- `off = personalOffsetMs / 1000` is added to `expected` in branches 4–12. The engine therefore keeps the local player `off` seconds **ahead** of the timeline for a positive value (picture and sound come out earlier). That compensates output delay such as Bluetooth headphones (+200 ms). The UI text in both apps says "positive plays later", which reads the other way round (§20).
- Not applied while the anchor is paused (branch 3 holds at `a.position`).
- Range ±2000 ms, rounded to whole ms.

| | Windows | Web |
|---|---|---|
| Stored in | `ViewSettings.SyncOffsetMs`: the default view, or a per-file override when "Remember for this file only" is on (`ViewSettings.cs:23-36`, `MainWindow.Player.cs:43-70,108-112`) | `localStorage["kino.offsetMs"]`, one value for everything; removed when 0 (`ScreenView.tsx:1006-1033`) |
| Applied | On join (`MainWindow.xaml.cs:216`) and whenever a file loads or the view is applied (`MainWindow.Player.cs:58-64`) | When the screen view is created (`ScreenView.tsx:108`) and on every change |
| Control | NumberBox, step 50 / 250 ms (`MainWindow.xaml:741-744`) | Slider step 10 ms, ±50 buttons, Reset (`ScreenView.tsx:1056-1081`) |

## 12. YouTube

Source: `SyncSettings.cs:12-20`; `sync.ts:49-57`; switching `MainWindow.YouTube.cs:68-123`, `MainWindow.Playlist.cs:81`; `controller.ts:194-230`.

- When the current item is YouTube the app sets `engine.settings = YouTube` (else `Default`). Changing settings (only when it is a different object) resets the rate to 1.00× and clears the drift window.
- YouTube values: enter = exit = 0.5 s, hard seek 1.5 s, max deviation 0, paused tolerance 0.25 s. Because max deviation is 0 the speed never changes.
- Effect: `|d| < 0.5` → InSync. `0.5 ≤ |d| ≤ 1.5` → zone `Correcting` with no speed change (reported as "catching", §13); if the median drift stays at or over 0.5 s for **6 s** (`StuckSeek` / `stuckSeekMs`, since 2026-12-08; Windows, web and Android), one hard seek closes it, under the usual 5 s `MinHardSeekInterval`. The timer restarts at every disruption (seek, buffering, new anchor, settings change) and whenever the drift drops under 0.5 s. `|d| > 1.5` → hard seek. Before, a drift in the band stayed until it grew past 1.5 s (after a YouTube quality change it often sat at about 1 s).
- `StuckSeek` is 0 (off) in the default settings: for files, rate correction closes such a drift.
- Ads and click-to-play count as buffering (§10).
- End of item: each client sends `item.ended { id }` when YouTube reports the end. The theatre advances only when every connected viewer has sent it (`screen.ts:430-436,873-878`); a viewer who disconnects is no longer waited for (`screen.ts:1193-1195`). Both clients also send `item.ended` when the link is invalid or the video can't play here (a player error; on Windows also a missing WebView2 Runtime), so such a viewer never holds the screen up. Each sends it at most once per item, whatever reports the end first (`MainWindow.YouTube.cs:73-78,96-123`; `controller.ts:138-150,202-206`).
- The theatre schedules no end alarm for YouTube items (`playlist.ts:50-62`).

## 13. Status reported to the theatre

Source: `StatusReporter.cs`; `sync.ts:427-478`; session `ScreenSession.cs:629-630`; `session.ts:506-507`; theatre `screen.ts:416-428`.

Values: `sync`, `catching`, `buffering`, `mismatch`, `waiting`, `nofile`. Sent as `status { value }`, only on change, never while reconnecting. A new reporter (starting at `sync`) is created on every welcome, because the theatre's new connection starts at `sync` too.

`update(zone, mismatch, now, drift)` runs once per tick:

```
buffering = (zone == Buffering)
if not buffering: bufferingSince = NaN
elif bufferingSince is NaN: bufferingSince = now
longBuffering = buffering and now − bufferingSince >= 2000

desired =
    "buffering" if longBuffering
    "waiting"   if zone == Waiting
    "nofile"    if zone == NoFile
    "mismatch"  if mismatch                       // local item whose file length differs from the host's
    "catching"  if zone == Seeking or (zone == Correcting and |drift| >= 0.5)
    sent        if zone in {Settling, Starting, Buffering (short), Idle}   // transient: keep what was sent
    "sync"      otherwise                          // InSync, Correcting < 0.5 s, Paused, Host

if desired == sent: candidate = null; return nothing
if desired == "buffering": sent = desired; return it          // already waited 2 s
if candidate == desired and now − candidateSince >= 1000: sent = desired; candidate = null; return it
if candidate != desired: candidate = desired; candidateSince = now
return nothing
```

Consequences:

- Buffering is reported 2.0–2.25 s after it starts. Everything else needs the same desired value for ≥ 1 s of consecutive ticks (in practice 1.0–1.25 s).
- One hard seek gives one `Seeking` tick and then `Settling` ticks. Settling keeps the sent value, so the candidate is dropped and a single seek is not reported. "catching" appears only if seeking persists (throttled) or correction stays at ≥ 0.5 s.
- `mismatch` outranks `catching`.
- The `mismatch` flag is set by the app for local items only (`MainWindow.Playlist.cs:60`; `controller.ts:178-181`). See [[Reference-Playlist-and-Media]].

Theatre side: it stores `status` and `buffering = (status == "buffering")` on the connection, broadcasts `viewers` if either changed, removes the viewer from `holdIgnored` if no longer buffering, and runs the hold check (§14). The old message `buffering { value: bool }` maps to `buffering` / `sync`.

UI labels (local only, not sent): both apps show `Correcting` with `|d| < 0.5` as in sync (`MainWindow.xaml.cs:327`; `ScreenView.tsx:1345-1371`). Web labels: In sync, Catching up, Jumping (Seeking), Buffering, Leading (`host`, never produced), Paused, Starting…, Settling, Waiting for others, No file. Windows names the zone in words in its sync overlay title (`ZoneText`, `MainWindow.xaml.cs:461-474`): In sync, Catching up, Jumping (Seeking), Buffering, Leading (Host), Paused, Starting, Settling, Waiting for others, No file, Idle (anything else).

## 14. Wait for everyone (buffering hold)

Source: theatre `screen.ts:416-428,454-457,518-526,781-806,883-930,1141-1145,1184-1196`.

Applies when the screen's `bufferingPolicy` is `"wait"` (default `"keep"`).

`checkHold()` runs after every `status`/`buffering` message, after a disconnect, and after `settings.update` (unless the policy became `keep`):

```
if policy != "wait": return
waitingFor = names of connected viewers with buffering == true and not in holdIgnored
if no hold active:
    if waitingFor empty or anchor not playing: return
    if Date.now() − holdEndedAt < 10000: return          // just resumed: don't re-pause at once
    anchor = pause(anchor, now)                           // position E(now)
    hold = waitingFor; broadcast hold
    system chat: "Waiting for A, B…"
elif waitingFor empty:
    hold = null; broadcast hold
    holdEndedAt = now
    anchor = play(anchor, now, lead)                      // scheduled start
elif the list of names changed:
    hold = waitingFor; broadcast hold
```

- Clients only report `buffering` after 2 s (§13), so a hold starts at least 2 s into a stall.
- The 10 s cooldown applies only after a hold ended by itself. It does not apply after "resume anyway".
- **Resume anyway**: `hold.release` (needs `playback.toggle`), or `play` while a hold is active. Everyone buffering at that moment is added to `holdIgnored` (they are not waited for again until they report a non-buffering status). The hold is cleared, a "{name} resumed without waiting" message is posted if a hold was active, and the anchor plays with a lead if it was paused.
- `pause` while held clears the hold first, so it never auto-resumes.
- Switching the policy to `keep` while held runs "resume anyway" without a chat message.
- Any item change clears the hold.
- Clients show the `hold` list (`ScreenSession.cs:512-515`; `session.ts:410-412`). Their engines just follow the paused/playing anchors.

## 15. Ready check

Source: theatre `screen.ts:461-475,933-955`, alarm `275`.

- `ready.start` (needs `screen.ready_check`) creates `{ id: ++readySeq, by, deadline: now + 30000, answers: { starter: true }, done: false }` and broadcasts `ready`.
- `ready.answer { id, ready }` records the answer. When every connected viewer has answered, or at the deadline (alarm), it is marked done, broadcast, and a chat line is posted: "Everyone is ready" or "Ready check: N of M ready".
- **A ready check never changes the anchor.** It doesn't pause or start playback. The host starts playback with a normal `play` whenever they like.

## 16. Test hooks

| Hook | Where | What it does |
|---|---|---|
| `--synclog <path>` | Windows `LaunchOptions.cs:71`, `MainWindow.xaml.cs:125-129,340-343` | Writes the CSV of §17 |
| `--perturb <s>` / `--perturb-after <s>` (default 20) | Windows `LaunchOptions.cs:26-27,72-73`, `MainWindow.xaml.cs:345-354` | Non-host only, once: `perturb-after` seconds after the first `InSync` tick, seeks the local mpv player to `position + perturb`, and logs `# perturbed by X s` |
| `--autoplay` | Windows `MainWindow.Playlist.cs:168-192` | Host that opened one new file: 1.5 s after `load`, sends `play`, then runs `--seeks` |
| `--seeks after=to,...` | Windows `LaunchOptions.cs:46-47,76-81`, `MainWindow.xaml.cs:307-318` | Host sends `seek {to}` at each `after` seconds (counted from `play`), logging `# host seek to X` |
| `SimulateTickGap(ms)` | Windows `ScreenSession.cs:584-598` (internal, unit tests) | Adds ms to the next tick's gap; counts gap bursts in `GapBursts` |
| `SimulateNetworkDrop()` | Windows `ScreenSession.cs:643`; Web `session.ts:593-602` | Drops the socket to exercise the silent reconnect |

Web has no command-line hooks. The README describes a two-window sync test with `tools/analyze-sync.mjs` (`kino-enhanced-windows/README.md:192-207`).

## 17. Windows sync log (`--synclog`)

Source: `MainWindow.xaml.cs:125-129,320-355`; analyser `tools/analyze-sync.mjs`.

- File is overwritten at start, auto-flushed, invariant culture.
- Header: `qpc_ms,position,drift,rate,zone,anchor_seq`
- One row per engine tick (from the `StatusChanged` event, written on the UI thread). Immediate steps on anchor arrival are not logged.

| Column | Format | Meaning |
|---|---|---|
| `qpc_ms` | `0.0` | QPC ms when the UI thread wrote the row (same clock for every Kino on one PC) |
| `position` | `0.0000` | Active player's position (mpv or YouTube); `NaN` if none |
| `drift` | `0.0000` | Engine status drift (s) |
| `rate` | `0.00000` | Applied speed |
| `zone` | enum name | e.g. `InSync`, `Correcting`, `Settling` |
| `anchor_seq` | integer | Current anchor `seq`; empty if none |

- Comment lines start with `# `: `# host seek to X`, `# perturbed by X s`, `# subtitles: <choice> sid=<n>` (`MainWindow.Subtitles.cs:59`).
- `node tools/analyze-sync.mjs host.csv viewer.csv [bucketSeconds=5]` interpolates the host's position at each viewer row's time and prints the mean/min/max gap, rate range and zones per bucket. It marks the bucket of the last `#` line as "perturbed" (any `#` line counts).

Web has no CSV. Its diagnostics log (`src/core/diag.ts`) records zone changes, clock commits, tick gaps and player commands.

## 18. Windows and Web differences

| Topic | Windows | Web |
|---|---|---|
| Tick source | `PeriodicTimer` on the thread pool | Dedicated Worker timer, `setInterval` fallback |
| Scheduled-start timer | `Task.Delay` | Main-thread `setTimeout` (may be throttled in background tabs) |
| Buffering signal | mpv `paused-for-cache`, `seeking`, or `core-idle` while playing (0.4.0) | HTML5 `seeking`, or playing with `readyState < HAVE_FUTURE_DATA` |
| Seek | mpv exact seek, no clamp | `currentTime`, clamped to duration |
| Personal offset storage | Per view (default or per file) | One global value |
| Sync CSV and test flags | Yes | No |
| Tick-gap diagnostics | Logs gaps > 1000 ms | Logs gaps > 3000 ms |
| `rtt` rounding | `Math.Round(x, 1)` (round half to even) | `Math.round(x × 10) / 10` | 

The engine, rate controller, clock maths, status reporter and all constants are the same.

Fixed on 2026-12-08 (no longer differences): overlapping bursts (Windows now skips a burst while one runs, as the web);
the engine switched off on leave (Windows, as the web).

Fixed on 2026-12-03 (no longer differences):

- Reconnect clock burst: Windows now runs 8 samples, as the web does (`ScreenSession.cs:264`).
- YouTube invalid link or error: Windows now sends `item.ended` once, as the web does (`MainWindow.YouTube.cs:73-78,106-123`).

## 19. Differences from the spec

Compared with [[docs]] §14, §12 and §22.

**Spec updated 2026-12-09 (C-0.10):** items 4 (paused anchors ignore the personal offset; paused seeks at most every
500 ms), 5 (minimum rate step), 8 (anyone with `playback.toggle` can resume anyway) and 10 (YouTube paused tolerance
and initial seek latency) are now in [[docs]] §14.6, §14.7, §14.10 and §22, with the status debounce and the reconnect
delays. The spec also says the 8-sample burst runs after every reconnect.


1. **§14.3 RTT jump.** Matches the spec (C-11.4): factor 1.5, at least 20 ms more, at most once per 10 s, judged on the light round's own samples, the round discarded and an 8-sample burst run instead. Details the spec leaves out: the check needs the clock to be synced already and a committed RTT > 0; it is skipped for any round of 8 or more samples; the cooldown starts at −∞; a blocked jump commits normally; the jump burst doesn't reset the 2-min re-sync timer.
2. **§14.3 commit details not in the spec.** Samples with RTT < 0 or > 10 s are dropped. The reported RTT is the median RTT of the best 3 samples. The first commit always replaces the offset. Each burst waits 500 ms after its last ping.
3. **§14.6 settling.** Besides the 1 s settle, the engine needs at least 3 drift samples, so it acts about 1.5–1.75 s after a disruption. The rate is not reset by a new anchor, so the speed is held during settling.
4. **§14.7 thresholds.** Correction starts at `|d| ≥ 0.25` (inclusive) and stops at `|d| < 0.08`. Hard seek at `|d| > 3` (filtered drift). Paused exact seeks are also throttled to one per 500 ms. A paused anchor ignores the personal offset.
5. **§14.8.** `MinRateStep = 0.0005` (not in the spec) suppresses tiny speed changes.
6. **§14.9 triggers.** There is no separate "after a reconnect" or "after a long buffering stall" trigger. After buffering, the normal drift rules apply. The seek-latency mean covers the last 5 samples, each clamped to [0, 2] s. The initial 300 ms drops out after the first sample.
7. **§14.9 starting a paused player.** When the anchor plays but the player is paused, it seeks to `E + L` only if it is more than `enterCorrection` (0.25 s) off, and then starts. This seek isn't throttled.
8. **§14.10 override.** Anyone with `playback.toggle` can "resume anyway" (`hold.release` or `play`), not only the host or acting host. People buffering at that moment aren't waited for again until they recover. The 10 s no-re-pause rule (§22) applies only after a hold ends by itself. The pause reason is a system chat line plus a `hold` message.
9. **§14.12 end of file.** "At the end" means within 0.25 s of this copy's length. The theatre's end alarm fires up to 50 ms early.
10. **§14.13 YouTube.** The YouTube paused tolerance (0.25 s) isn't in the spec. The YouTube initial seek latency (0.5 s) is defined but never used (§20). Between 0.5 and 1.5 s nothing corrects the drift, and the status says "catching".
11. **§14.14 ready check.** It has no effect on playback.
12. **§14.15 offset sign.** The spec gives "+200 ms for Bluetooth delay", which matches the code: a positive offset makes the local player run ahead.
13. **§12 RTT updates.** RTT is sent after every successful commit: join, every 2 min, tick gaps, reconnects and RTT-jump bursts. A discarded (jumped) round sends no `rtt`.
14. **Protocol README §5 "Host away"** still says the acting host "re-anchors" (`kino/protocol/README.md:194-196`). It doesn't; see §5.1.

Fixed on 2026-12-03:

- §14.3 reconnect burst: Windows now runs 8 samples on reconnect, as the spec and the web do.

## 20. Possible bugs and stale comments

1. **YouTube `InitialSeekLatency = 0.5` is never applied.** `seekLatency` is set from the settings only in the constructor, which uses the default settings. The settings setter doesn't touch it (`SyncEngine.cs:62,72-86`; `sync.ts:244,255-261`).
2. **The engine is enabled even if the join burst got no pong.** With `isSynced = false` the offset is 0, so `theatreNow` is the local monotonic time, far below any anchor's `at`. A playing anchor then looks like a far-future scheduled start: the player stays paused in `Starting` until a later burst commits (up to 2 min) (`ScreenSession.cs:161-162`; `session.ts:209-210`).
3. *(Fixed 2026-12-08.)* Windows overlapping bursts: a gap, periodic or reconnect burst could run alongside another and mix samples into one commit. Windows (and the Android port) now skip a burst while one runs, as the web.
4. **Late pongs leak into the next commit.** A pong that arrives more than 500 ms after its burst's last ping stays in the sample list until the next commit, up to 2 min later. Its high RTT usually keeps it out of the best 3 (`ClockSync.cs:27-32`; `sync.ts:103-107`).
5. **YouTube 0.5–1.5 s band.** The zone is `Correcting` and the status `catching` indefinitely, but nothing corrects it, because max deviation is 0 (`SyncSettings.cs:12-20`). This matches the spec's numbers, but the label is misleading.
6. **Offset wording.** UI and comments say "positive plays later" (`ViewSettings.cs:23`, `SyncEngine.cs:97`, `MainWindow.xaml:744`, `sync.ts:230`, `ScreenView.tsx:1013,1066`). The code makes a positive offset run ahead of the timeline (earlier picture and sound).
7. **Waiting branch while paused.** If a shorter copy is already paused before its end, it isn't moved to the end (`SyncEngine.cs:195`; `sync.ts:347`). Minor.
8. **`--perturb` always seeks mpv**, even while a YouTube item is active (`MainWindow.xaml.cs:352`).
9. **Stale comments and dead code:**
    - `SyncZone.Host` / `"host"` is never produced; Web still labels it "● Leading" (`SyncEngine.cs:24`; `sync.ts:198`; `ScreenView.tsx`).
    - `ScreenSession.cs:81` says the timeline authority "re-anchors instead of being corrected". `ScreenSession.cs:446` says becoming acting host "switches the engine between correcting and re-anchoring". `SyncSettings.cs:10` says "the host re-anchors later". `SyncSettings.cs:55` has an empty `// Host` section.
    - Theatre `anchor.ts:37-44` (`reanchor()`) and `screen.ts:1069-1075` (`controllerKey()`) are unused.
    - `kino/protocol/README.md:195` (see §19.14).
10. `tools/analyze-sync.mjs:14-16` treats every `#` line as the perturbation marker, including `# host seek to` and `# subtitles:` lines.

Fixed on 2026-12-08 (found while porting the session to Android):

- Overlapping bursts on Windows (item 3).
- A drop during the join's burst was ignored on every client: the session looked joined but was offline, with no
  reconnect and no `Closed`. It now reconnects (or, for a close by the theatre, the join fails).
- Windows raised `Closed` twice when the theatre refused a reconnect (the socket's 4001 close and the failed attempt).
- Windows left the engine enabled after leaving.

Fixed on 2026-12-03:

- Windows reconnect burst of 3 samples: it is now 8 (`ScreenSession.cs:264`).
- Windows sent no `item.ended` for an invalid or failing YouTube item: it now sends it once (`MainWindow.YouTube.cs:73-78,106-123`).

### Not determined

- Whether QPC and `performance.now()` keep counting through system sleep on every target. The code doesn't assume either way; it re-syncs after any gap over 3 s.
- How fast the default role set grants `playback.toggle` (and therefore "resume anyway"). See [[Reference-People-and-Roles]].

## 21. Shared sync test vectors (C-11.22)

Since 2026-12-09 the engine rules on this page are pinned by language-neutral JSON vectors in the main repo,
`kino/protocol/sync-vectors/` (its README has the format, the runner rules and how to add one). 47 today: 33 `engine`
(every zone, the dead zone and its 0.25 s inclusive edge, hysteresis, the rate ramp, cap, gain and brake terms, the
minimum rate step, the median window, hard seeks with latency learning and the throttle, late and back-to-back anchors,
scheduled starts, the personal offset while playing and paused, the item gate, enabling, stale anchors, settings
switches, YouTube's band and stuck seek, buffering, waiting at the end, NaN positions, out-of-range `dt`), 7 `clock`
(best 3 by RTT, blend or replace, few and rejected samples, pending and discard, ties, the RTT-jump table), 5 `status`
(catching threshold, 2 s buffering, debounce and transients, waiting / no file / mismatch) and 2 `anchor`
(`expectedAt`, and the theatre's start lead, play, pause, seek and load).

| Runs them | Where |
|---|---|
| Web | `test/syncVectors.test.ts` (Vitest; the CI check job checks out `protocol`) |
| Windows | `tests/Kino.Core.Tests/SyncVectorTests.cs` (xUnit theory) |
| Android | `core/src/test/kotlin/me/sriharan/kino/core/sync/SyncVectorTest.kt` (parameterised JUnit) |
| Theatre (anchor files) | `kino/protocol/sync-vectors/theatre.mjs`, in the kino CI's protocol job |

Each runner finds the folder as the contract tests find `protocol/examples` (`KINO_PROTOCOL_DIR`, else a sibling
checkout) and fails when it is missing in CI. Numbers match within 1e-6; zones use the web's names (`inSync`), so
Windows and Android lower-case the first letter of their enum names. Changes under `protocol/sync-vectors/` don't
deploy the theatres. A vector change is a behaviour change: update this page in the same change.

Rules the vectors settled (the engines differed before):

- **A non-finite position counts as none** (`Idle`; the item gate doesn't pause a player with no position). Before,
  C# threw in the rate controller (`Math.Sign(NaN)`) and the web and Android carried `NaN` into the deviation.
- **The engine clamps `dt` to 0–1 s**, a negative or non-finite one counting as 0. Before, C# and Kotlin threw on a
  negative `dt` and the web moved the rate the wrong way; the sessions already clamped it, so nothing changes in use.
- **Equal RTTs keep their arrival order** when the best 3 samples are picked (every engine's sort is stable).
- **A pause anchor right after a scheduled-start seek** waits out the shared 500 ms paused-seek throttle before its hold
  seek (`engine/scheduled-start-superseded`): the two branches share `lastPausedSeek`.
- **The status during a step that changes nothing** (a disabled engine, a stale or same-`seq` anchor, a `set`) is the
  previous one; before the first step it is `Idle` with seek latency 0.

Pinned as they are although §20 lists them: YouTube's initial seek latency isn't applied on a settings switch (§20.1,
`engine/settings-switch`); the YouTube 0.5–1.5 s band is zone `Correcting` at 1.00× (§20.5, `engine/youtube-stuck-seek`).
Fixing either changes those vectors.
