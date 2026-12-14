# Reference: Chat, reactions, GIFs, ready checks and notices

This page records how chat and the things shown over the video actually work in the theatre, the Windows client and the web client. It covers chat messages (text, GIF, system), GIF search, emoji reactions, chat pop-ups over the video, muting or hiding someone only for yourself, ready checks, "wait for everyone" holds, toasts, error texts and the reconnecting indicator. It is written so that a new client (Android, Linux) can match the existing two from this page alone. Every rule cites its source. Where the two clients differ, both behaviours are given. The product-level spec is [[docs]] §14.10, §14.14, §18 and §22. The wire format is in [[Reference-Protocol]]. Where the bars, panels and fullscreen live is in [[Reference-Player-Layout]]. Permissions and ranks are in [[Reference-People-and-Roles]].

Source roots used below:

- Theatre: `kino/theatre/src/…` (Cloudflare Worker and Durable Object, TypeScript)
- Windows: `kino-enhanced-windows/src/…` (Kino.Core and Kino.App, C# / WinUI 3)
- Web: `kino-enhanced-web/src/…` (TypeScript / React)

Status: on Windows, pop-ups, mute and hide (C-18.8 to C-18.10) are built and unit-tested (prefs) but have not been checked by hand (`kino/ROADMAP.md:1688-1690`).

**Android layout (2026-12-14 redesign, 0.6.0).** [[Reference-Android-Design]] has where the Chat tab, the side sheet, pop-ups and notices sit per window, and the keyboard. The rules on this page are unchanged.

## Contents

1. [Constants at a glance](#1-constants-at-a-glance)
2. [Chat messages](#2-chat-messages)
3. [The Chat tab](#3-the-chat-tab)
4. [Unread count](#4-unread-count)
5. [GIFs: search and pasted links](#5-gifs-search-and-pasted-links)
6. [Reactions](#6-reactions)
7. [Chat pop-ups over the video](#7-chat-pop-ups-over-the-video)
8. [Mute or hide someone, only for you](#8-mute-or-hide-someone-only-for-you)
9. [Ready checks](#9-ready-checks)
10. [Wait for everyone (buffering holds)](#10-wait-for-everyone-buffering-holds)
11. [System messages](#11-system-messages)
12. [Toasts and other notices](#12-toasts-and-other-notices)
13. [Error texts per error code](#13-error-texts-per-error-code)
14. [Reconnecting indicator](#14-reconnecting-indicator)
15. [Differences from the spec](#15-differences-from-the-spec)
16. [Known inconsistencies and likely bugs](#16-known-inconsistencies-and-likely-bugs)

---

## 1. Constants at a glance

| Constant | Value | Where |
|---|---|---|
| Chat message length | 1–500 characters (UTF-16 code units, after cleaning) | `kino/theatre/src/chat.ts:5`, `:43` |
| Chat history kept and sent on join | last 100 messages (text, GIF and system) | `kino/theatre/src/chat.ts:4`, `:70-73` |
| Chat rate limit | 5 per 5 s per viewer, sliding window, text and GIF share it | `kino/theatre/src/chat.ts:7`, `:62-67` |
| Reaction rate limit | 10 per 5 s per viewer, sliding window | `kino/theatre/src/chat.ts:9` |
| Per-connection message budget (all message types) | bucket of 40, refills 8/s; 25 strikes closes the socket | `kino/theatre/src/ratelimit.ts:4-6` |
| Largest WebSocket message | 16 KiB | `kino/theatre/src/protocol.ts:20`, `:317` |
| GIF URL length | 1–2048 | `kino/theatre/src/protocol.ts:15`, `:369` |
| GIF width / height | null or 1–4096 (rounded) | `kino/theatre/src/protocol.ts:371` |
| GIF title | null or 1–100 after cleaning | `kino/theatre/src/protocol.ts:378` |
| GIPHY results per query | 24, rating `pg-13` | `kino-enhanced-web/src/core/chat.ts:85`, `kino-enhanced-windows/src/Kino.Core/Chat/GifSearch.cs:20-24` |
| Reactions on screen at once | 6 | `kino-enhanced-web/src/core/chat.ts:7`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:147` |
| Reaction lifetime | 3 s | `kino-enhanced-web/src/core/chat.ts:8`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:199-203` |
| Chat pop-ups at once | 3 | `kino-enhanced-web/src/ui/ScreenView.tsx:58`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:233` |
| Pop-up lifetime | 6 s text, 8 s GIF | `kino-enhanced-web/src/ui/ScreenView.tsx:173`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:323` |
| Screens remembered for mute/hide | Windows: 200, least recently changed evicted. Web: no limit | `kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs:77`, `:130-135` |
| Ready check timeout | 30 s | `kino/theatre/src/screen.ts:40` |
| Ready result shown after it ends | 5 s | `kino-enhanced-web/src/ui/Ready.tsx:7`, `kino-enhanced-windows/src/Kino.App/MainWindow.Notices.cs:27` |
| Buffering reported after | 2 s of continuous buffering | `kino-enhanced-web/src/core/sync.ts:432`, `kino-enhanced-windows/src/Kino.Core/Sync/StatusReporter.cs:10` |
| No new hold after a hold ends by itself | 10 s | `kino/theatre/src/screen.ts:35` |
| Toasts | Web: 5 s, up to 3. Windows: 6 s, up to 3 | `kino-enhanced-web/src/ui/ScreenView.tsx:145-149`, `kino-enhanced-windows/src/Kino.App/MainWindow.Toasts.cs:15` |
| In-chat error notice (web only) | shown 4 s, only for errors within 3 s of a chat action | `kino-enhanced-web/src/ui/Chat.tsx:39-47` |
| Reconnect attempts | after 300 ms, 1 s, 2 s, 3 s, then every 5 s; give up after 60 s | `kino-enhanced-web/src/core/session.ts:31-32`, `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:16-19` |

---

## 2. Chat messages

### 2.1 Shape

The theatre broadcasts each message as `chat` and keeps it in history (`kino/theatre/src/chat.ts:24-33`):

```
ChatMessage = { id: number, at: number, kind: "text" | "gif" | "system",
                from: string | null, name: string | null,
                text: string | null, gif: { url, width, height, title } | null }
```

- `id` is a per-screen sequence starting at 1 (`kino/theatre/src/screen.ts:1033`). Clients use it to remove duplicates.
- `at` is the theatre's `Date.now()` in ms when it posted the message (`kino/theatre/src/screen.ts:1033`).
- `from` is the sender's 12-hex viewer id. `name` is their display name at the time. Both are `null` for system messages (`kino/theatre/src/screen.ts:1040-1041`).
  Since a viewer can change their name in a screen (`name.set`, C-3.2, 2026-12-09), past messages **keep the name they
  were sent with**; nothing is rewritten. Group and colour messages by `from` (as every client does), never by `name`.
- `text` is set for `text` and `system`. `gif` is set for `gif`.

Chat is stored under its own storage key `chat` as `{ seq, messages }`, apart from the screen state (`kino/theatre/src/screen.ts:126-134`, `:1032-1037`).

### 2.2 Sending

| Client → theatre | Data | Needs |
|---|---|---|
| `chat.send` | `{ text }` | `chat.send`, not chat-muted, rate limit |
| `chat.gif` | `{ url, width?, height?, title? }` | `chat.gif`, not chat-muted, the same rate limit |

The theatre checks in this order: permission (`forbidden`, "you don't have permission: chat.send"), chat-mute (`forbidden`, "you are muted in this screen"), then the rate limit (`rate_limited`, "slow down a little") (`kino/theatre/src/screen.ts:480-494`, `:1015-1030`, `:838-842`). Parse errors come first, before any of these (`kino/theatre/src/protocol.ts:366-381`).

Neither client shows a message before the theatre echoes it back. The sender sees their own message when the broadcast arrives (`kino/theatre/src/screen.ts:1265-1274` sends to every joined socket, the sender included). Both clients clear the input as soon as they send, so a rejected message is lost (`kino-enhanced-web/src/ui/Chat.tsx:55`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:130`).

### 2.3 Cleaning text

The theatre's rule (`kino/theatre/src/chat.ts:36-45`), applied in this order:

1. `\r\n` and lone `\r` become `\n`.
2. Remove U+0000–U+0009, U+000B–U+001F and U+007F (newline U+000A is kept; tab is removed).
3. Three or more newlines in a row become two (at most one blank line).
4. Trim.
5. Reject unless 1–500 characters: `bad_request`, "messages must be 1-500 characters".

- **Web** runs the same cleaning before sending and sends nothing if the result is empty (`kino-enhanced-web/src/core/chat.ts:11-20`, `kino-enhanced-web/src/ui/Chat.tsx:49-57`).
- **Windows** only trims (`kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:128`). The theatre does the rest. Its input is a single-line `TextBox`, so Windows can't type newlines (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:233`).

### 2.4 Links

Neither client turns links into hyperlinks, fetches them or embeds them. Text is shown as plain text. Web uses `white-space: pre-wrap; overflow-wrap: anywhere` (`kino-enhanced-web/src/ui/styles.css:807-810`). On Windows the text can be selected (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:183-185`). The only link that is treated specially is a GIF link (§5.3): when the whole cleaned message is one allowed GIF URL, it is sent as `chat.gif`.

### 2.5 History on join and reconnect

- The theatre sends its last 100 messages in `welcome.chat` (`kino/theatre/src/screen.ts:370`).
- Both clients **replace** their list with `welcome.chat` on every welcome, including after a reconnect. Then they add live `chat` messages, skip any whose `id` they already have, and keep the newest 100 (`kino-enhanced-web/src/core/session.ts:271`, `:393-397`; `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:218`, `:499-507`).
- Messages that arrive while you are disconnected come back with the next welcome. They do not raise the unread count and do not pop up, because only live `chat` messages trigger those (`chatReceived` / `ChatReceived`).
- Windows rebuilds the chat list on `ChatReset`, which it raises on every reconnect welcome (`kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:226`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:34`).

### 2.6 Timestamps

`at` is shown in local time, with no clock-offset correction.

| Client | Format | Where |
|---|---|---|
| Web | `toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })`, so 12 h or 24 h follows the browser's locale | `kino-enhanced-web/src/ui/Chat.tsx:11` |
| Windows | `"HH:mm"` (always 24 h), with two leading spaces | `kino-enhanced-windows/src/Kino.App/ChatRow.cs:18` |

Web shows a time on every message, system messages included. Windows shows the time only in a message's header line, and system messages and continuation messages have no header (§3.3).

---

## 3. The Chat tab

### 3.1 Layout

**Web** (`kino-enhanced-web/src/ui/Chat.tsx:64-160`, `kino-enhanced-web/src/ui/styles.css:780-892`). The Chat tab is one of three side-panel tabs: "Viewers (n)", "Playlist (n)", "Chat" (`kino-enhanced-web/src/ui/ScreenView.tsx:728-745`). Its grid has four rows, top to bottom:

1. The message list. It scrolls, has 10 px padding and an 8 px gap, and is `aria-live="polite"`. When the list is empty it says **"No messages yet. Say hello!"**. When some messages are hidden (§8), a line at the end of the list says how many.
2. The reaction bar: 8 ghost buttons spread across the panel (`justify-content: space-between`), font 1.1rem, with a border on top.
3. The chat notice: a red line, only for errors (§12.3).
4. The input form: a 2-row `textarea` that can't be resized. Under it is a row with **GIF**, then the counter, then a spacer, then **Send** (primary).

The GIF picker opens as a card over the bottom of the panel: 8 px from the left, right and bottom, at most 70 % of the panel's height, z-index 10 (`kino-enhanced-web/src/ui/styles.css:851-864`).

**Windows** (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:162-238`). The side panel is 290 px wide (`kino-enhanced-windows/src/Kino.App/MainWindow.Viewers.cs:10`). Its tabs are a `SelectorBar` with "Viewers", "Playlist" and "Chat". The chat tab's text becomes "Chat (n)" while there are unread messages. The Chat section has four rows with 6 px spacing:

1. `ChatList`, a ListView with no selection, item padding 4,2 and min height 0. Right-click opens the mute/hide menu (§8.3).
2. The hidden-messages row ("n messages from people you hid." plus a **Show them** hyperlink), then the reaction bar (buttons with padding 6,2, font 16, 2 px apart).
3. The GIF picker, collapsed until GIF is toggled on.
4. A single-line `TextBox` (MaxLength 500), the **GIF** `ToggleButton`, and **Send** (accent style).

**Windows 0.6.0 redesign** (owner 2026-12-13; `MainWindow.xaml` `ChatSection`, `ChatRow.cs`, `ChatGroups`, unit
`PlayerRulesTests`), three rows: the list (item padding 4,0); the hidden-messages row and the reactions (flat 28 × 32
buttons, font 16, transparent with Fluent's hover fill, no gaps, then More…); the input row: the `TextBox`, a **GIF**
button (SemiBold, opens the picker, §5.2) and **Send** (accent). **Groups:** a message continues the previous one's group
(no header) when both are from the same viewer, neither is a system notice, it came at most **5 minutes** later
(`GroupGapMs`, was 2 min) and on the same local day. A group's first message has a 24 × 24 circle in the sender's colour
(`ChatColors`, the pop-ups' and every client's palette, so names read the same everywhere; the initial in `#141218`,
11 SemiBold), then the name (12 SemiBold, the role colour as before, else the primary text colour, so it reads in both
themes) and `  HH:mm` (tertiary); text and GIFs sit in the column right of the circle, 8 top padding for a group's first
row and 1 for the rest. A **system notice** is one small centred line: the text and `  · HH:mm` (12, tertiary), padding
6. GIFs are drawn in a box of their own shape, at most 220 × 160, corner 8. Screen readers hear `Ana at 21:04: hello`
(the time only on a group's first message) or the notice.

### 3.2 Input and send rules

| Rule | Web | Windows |
|---|---|---|
| Max length typed | `maxLength=500` (`Chat.tsx:117`) | `MaxLength="500"` (`MainWindow.xaml:233`) |
| Enter | sends, unless Shift is held or an IME is composing (`Chat.tsx:122-127`) | sends, on `KeyUp` of Enter; no IME check (`MainWindow.Chat.cs:120-123`) |
| New line | Shift+Enter | not possible (single-line box) |
| Send button enabled | only when allowed **and** the cleaned text isn't empty (`Chat.tsx:142`) | whenever allowed (`MainWindow.Chat.cs:110`) |
| Character counter | "*n* left" once more than 400 characters are typed (`Chat.tsx:140`) | none |
| GIF link typed | sent as `chat.gif` if allowed to send GIFs, otherwise as text (`Chat.tsx:53-54`) | the same (`MainWindow.Chat.cs:132-133`) |
| After sending | input cleared; list snaps to the bottom (`Chat.tsx:55-56`) | input cleared (`MainWindow.Chat.cs:130`) |

### 3.3 Permission and mute states

`muted` here means a moderator's chat-mute (`self.muted`), which the theatre enforces. It is not the local mute in §8.

| State | Web | Windows |
|---|---|---|
| Can't send (`chat.send` missing) | textarea disabled, placeholder **"You can't chat in this screen."** (`Chat.tsx:27`, `:119-120`) | input and Send disabled, placeholder **"You can't send messages here"** (`MainWindow.Chat.cs:110-111`) |
| Chat-muted | placeholder **"You are muted in this screen."**; send, GIF and reactions disabled (`Chat.tsx:22-27`) | placeholder **"You are muted in this screen"** (no full stop); GIF toggle and reaction bar collapsed (`MainWindow.Chat.cs:109-113`) |
| Allowed | placeholder **"Message"**, tooltip **"Enter sends; Shift+Enter starts a new line"** (`Chat.tsx`, 2026-12-04) | placeholder **"Message"** (`MainWindow.Chat.cs:111`) |
| No `chat.gif` | GIF button disabled, title "You can't send GIFs here" (`Chat.tsx:131-139`) | GIF toggle hidden (`MainWindow.Chat.cs:112`) |
| No `chat.react` | reaction buttons disabled, title "You can't react here"; when allowed, the title is "React 👍" and so on (`Chat.tsx:91-103`) | reaction bar hidden (`MainWindow.Chat.cs:113`) |

By default only the Viewer role's `chat.send`, `chat.gif` and `chat.react` are granted. Co-host has every permission (`kino/theatre/src/rbac.ts:58-70`).

### 3.4 Rendering each kind

**Text message**

- Web (`kino-enhanced-web/src/ui/Chat.tsx:163-213`, `styles.css:799-813`): a meta line with the **name** in bold and the time (muted, 0.75rem), then the text (pre-wrap). The meta line is 0.8rem. Your own name is in the accent colour (`.msg.mine`). Others' messages get **Mute pop-ups** and **Hide** links in the meta line, shown on hover or keyboard focus (§8.3).
- Windows (`kino-enhanced-windows/src/Kino.App/ChatRow.cs:13-31`, `MainWindow.xaml:177-189`): a header line (font 12) with the name in SemiBold and the "  HH:mm" time in the tertiary text colour. Then the text, size 14, selectable. The name takes the colour of the sender's top role, the same as the viewers list, but only if they are host, a co-host or have a custom role. Otherwise it is the primary text colour (`MainWindow.Chat.cs:97-103`). **Continuation:** when the previous row is a non-system message from the same sender less than 120 s earlier, the header is hidden (`MainWindow.Chat.cs:86`). Windows doesn't style your own messages differently.

**GIF message**

- Web: the meta line, then an `<img>` with `loading="lazy"` and `referrerPolicy="no-referrer"`, alt and title from the GIF title, alt "GIF" when there is none. It is scaled to fit within 220 × 180 and never enlarged: `scale = min(1, 220/w, 180/h)`. CSS caps it at 220 × 180 too, with 8 px rounded corners and a 4 px top margin (`Chat.tsx:171-208`, `styles.css:820-827`). The web checks the URL again with `isGifLink`. If it fails, the message shows the text **"(a GIF from a host Kino doesn't show)"** (`Chat.tsx:171`, `:210`).
- Windows: the header, then an `Image` (Uniform, left-aligned), at most 250 wide and 150 high (`MainWindow.xaml:186-187`). Any absolute URI is loaded. There is no allow-list check on display (`ChatRow.cs:26-30`), and a URL that can't be parsed shows nothing.

**System message**

- Web: centred, italic, muted, 0.85rem, the text followed by the time (`Chat.tsx:164-169`, `styles.css:814-819`).
- Windows: no header, text in italic, size 12, opacity 0.65 (`ChatRow.cs:20-25`).

### 3.5 Scrolling

- Web keeps the newest message in view only while the reader is within 40 px of the bottom. Scrolling up to read stops the auto-scroll (`Chat.tsx:29-36`, `:69-72`). Opening the tab scrolls to the bottom. Sending scrolls to the bottom too.
- Windows scrolls to the newest row on every new message, even when the reader has scrolled up (`MainWindow.Chat.cs:88`). Opening the Chat tab scrolls to the last row and focuses the input (`kino-enhanced-windows/src/Kino.App/MainWindow.Chrome.cs:163-169`).
- Neither client has a "new messages" pill. Roadmap C-23.7.9 asks for one.

---

## 4. Unread count

The count includes only live messages that are **not** system messages, **not** your own and **not** from someone you hid (§8).

| | Web | Windows |
|---|---|---|
| Counts while | the Chat tab isn't the selected tab. In fullscreen with the Chat tab selected, it does **not** count (`ScreenView.tsx:165-168`) | the chat isn't visible: the side panel is closed (width 0) or another tab is selected. Fullscreen always closes the panel, so it counts there (`MainWindow.Chat.cs:50`, `:89-93`; `MainWindow.Chrome.cs:381-382`) |
| Shown on | the Chat tab, as a pill with the number ("99+" above 99), and on the bottom bar's chat button as a dot with the number ("99+"). The button's aria-label is "Open chat, *n* unread" (`ScreenView.tsx:743`, `:984-992`; `styles.css:637-648`, `:769-779`) | the tab text "Chat (*n*)", and an `InfoBadge` on the bottom bar's chat button (no cap). The automation name is "Chat, *n* unread" (`MainWindow.Chrome.cs:172-178`) |
| Resets when | the Chat tab is clicked; the bottom bar's chat button is pressed; a pop-up is clicked (`ScreenView.tsx:230-234`, `:737-741`, `:681-684`) | the Chat tab becomes selected; the chat button is pressed while the Chat tab is already selected; a pop-up is clicked; you leave the screen (`MainWindow.Playlist.cs:41`, `MainWindow.Chrome.cs:150-170`, `MainWindow.Chat.cs:38-42`) |

On web, the bottom bar's chat button leaves fullscreen first, because the side panel isn't shown in fullscreen (`ScreenView.tsx:229-234`). On Windows the chat button toggles the side panel: pressing it again on the open Chat tab closes the panel (`MainWindow.Chrome.cs:150-161`).

---

## 5. GIFs: search and pasted links

### 5.1 How it works

GIF search uses **Kino's own GIPHY key** (owner decision 2026-12-08). Nobody enters a key: there is no key setting on
any platform, and a key someone saved before is deleted on first start. The theatre has no GIF search proxy and never
sees a search; it only receives the chosen GIF's URL, size and title in `chat.gif` (theatre routes in
`kino/theatre/src/index.ts`, which have no GIF route). Pasted GIF links ([§5.3](#53-allowed-gif-hosts-and-pasted-links))
and GIFs from others work with or without search.

| | Web | Windows | Android |
|---|---|---|---|
| Where the key lives | The Worker secret `GIPHY_API_KEY` of `kino-web` (Cloudflare dashboard). The browser calls the app's own `GET /api/gifs?q=<query>` (same origin); the Worker adds the key, asks GIPHY and returns only the parsed results (`worker/gifs.ts`). The key never reaches the browser | Built into the release from the repository secret `GIPHY_API_KEY` (`release.yml` sets `KINO_GIPHY_API_KEY`; `Kino.App.csproj` turns it into assembly metadata, read by `BuildKeys.Giphy`). The app calls GIPHY directly | Built into the APK from the repository secret `GIPHY_API_KEY` (`KINO_GIPHY_API_KEY` → `BuildConfig.GIPHY_API_KEY`). The app calls GIPHY directly |
| Without the key | The picker opens and says "GIF search isn't available here. Pasting a GIPHY or Tenor GIF link still works." (the Worker answers 503; the Vite dev server has no Worker, so it says the same) | No GIF button (local and fork builds) | No GIF button (local and fork builds) |
| Old key | `localStorage["kino.giphyKey"]` is removed when the chat loads (`Chat.tsx`) | `giphyApiKey` is removed from `settings.json` on load (`KinoSettings.FromJson`) | the saved `giphyApiKey` preference is deleted on start |
| When it searches | as you type, 350 ms after the last change; trending at once when the box is empty. The previous request is cancelled (`Chat.tsx`) | on Enter in the search box; trending when the picker first opens (`MainWindow.Chat.cs`) | 350 ms after typing stops; trending when empty |
| HTTP timeout | browser default | the app's shared `HttpClient`; a `GiphyClient` built without one uses 8 s (`GifSearch.cs`) | the app's OkHttp client (10 s) |

**The web's `/api/gifs`** (`kino-enhanced-web/worker/gifs.ts`, tests `test/gifs.test.ts`): `GET` only (else 405);
no key → 503 `{"error":"unavailable"}`; a request from another site (an `Origin` that isn't the app's, or
`Sec-Fetch-Site` other than `same-origin` or `none`) → 403; the query is trimmed and cut to 50 characters; GIPHY's
answer is never passed through (an error becomes 502 `{"error":"upstream","status":<GIPHY's status>}`); results are
cached per data centre for 10 minutes per lower-cased query. The app keeps only results whose preview and GIF pass the
allow-list ([§5.3](#53-allowed-gif-hosts-and-pasted-links)). Only `/api/*` runs the Worker script
(`run_worker_first`); every other request is a free static-asset request.

**Request to GIPHY** (all three): `GET https://api.giphy.com/v1/gifs/trending?api_key=…&limit=24&rating=pg-13`, or `GET https://api.giphy.com/v1/gifs/search?api_key=…&q=<query>&limit=24&rating=pg-13&lang=en`. The query is trimmed.

**Parsing a result** (`chat.ts:64-81`, `GifSearch.cs:32-48`):

- Preview shown in the picker: `images.fixed_width_small`, else `images.fixed_width`.
- GIF that is sent: `images.fixed_height`, else `images.original`.
- `width` and `height` are parsed as positive integers, else `null`.
- Title: both trim it, use `null` when it is then empty, and cut it to 100 characters, the theatre's limit (Windows `GiphyClient.MaxTitleLength`). Windows also trims the end again after cutting (`chat.ts:76`, `GifSearch.cs:40-48`).
- Results without both URLs are skipped, and so is a GIF URL that fails the allow-list ([§5.3](#53-allowed-gif-hosts-and-pasted-links)) (`chat.ts:69`, `GifSearch.cs:36`).

### 5.2 Picker texts

**Web** (`kino-enhanced-web/src/ui/Chat.tsx:250-327`). It is a dialog card with the aria-label "Send a GIF". Escape closes it.

| Element | Text |
|---|---|
| Header | **GIFs** and **✕** (aria-label "Close") |
| Search placeholder | "Search GIPHY (trending when empty)" |
| Loading | "Loading…" |
| No results | "No GIFs found." |
| No key on the server, or not JSON | "GIF search isn't available here. Pasting a GIPHY or Tenor GIF link still works." |
| Other HTTP error | "GIF search failed (*status*)." |
| Footer | "Powered by GIPHY" |

Grid: 3 columns, 88 px rows, 4 px gap, scrolls, at least 120 px high. Each cell is a button with `object-fit: cover` and an accent border on hover (`styles.css:865-892`). Clicking one sends it and closes the picker.

**Windows** (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:202-226`, `MainWindow.Chat.cs:402-457`). The GIF toggle opens and closes the picker inside the chat panel.

| Element | Text |
|---|---|
| Search placeholder | "Search GIFs" |
| Search box header | "Trending"; "Searching “*query*”…" while searching; cleared after a search; "No GIFs found" when there are none |
| Under the box | "Powered by GIPHY" (12, 70 % opacity) |
| Key refused (401/403) | "GIF search isn't working right now. You can paste a GIF link into the message box instead." |
| Network, timeout or JSON error | "Couldn't reach GIPHY. You can paste a GIF link into the message box instead." |

Tiles are 80 × 60 `UniformToFill`, in a `GridView` at most 220 high. Clicking one closes the picker and sends it.

**Windows 0.6.0** (owner 2026-12-13: "GIFs large enough to see"; `GifFlyout`, `MainWindow.Chat.cs`): the GIF button opens a
windowed flyout over the chat and the video (`TopEdgeAlignedRight`): the search box (`Search GIFs`, focused), a status
line (`Trending`, `Searching “q”…`, `GIFs for “q”`, `No GIFs found.`, and the two error texts above), the results, and
`Powered by GIPHY` at the bottom. Tiles are **160 wide** (180 when the window is at least 1900 wide) and 0.75 × as high,
corner 6, the GIF `Uniform` (its shape kept) on `ControlFillColorSecondary`, 6 apart; **two columns**, three when the
window is at least 1500 wide; the picker is as tall as the room above the button less 72 (260–560). The previews are
GIPHY's `fixed_width` (200 px wide; was `fixed_width_small`, 100 px). Each tile's name and tooltip is the GIF's title (else
`GIF`). Clicking one sends it and closes the picker. Trending loads on the first opening (again when the width changes).

### 5.3 Allowed GIF hosts and pasted links

A URL is a GIF link only if all of these hold (`kino/theatre/src/chat.ts:15`, `:47-55`; web `kino-enhanced-web/src/core/chat.ts:23-38`; Windows `kino-enhanced-windows/src/Kino.Core/Chat/GifSearch.cs:64-67`):

- It parses as an absolute URL after trimming.
- The scheme is `https`.
- It has no user name or password.
- It uses the default port (no explicit port).
- The host matches `^media[0-9]?\.giphy\.com$`, or is exactly `i.giphy.com`, `media.tenor.com`, `c.tenor.com` or `static.klipy.com`.

The theatre rejects any other host with `bad_request`, "GIFs must come from a supported GIF service" (`kino/theatre/src/protocol.ts:370`). A pasted link is sent as `{ url: <trimmed>, width: null, height: null, title: null }` and needs no key (`kino-enhanced-web/src/core/chat.ts:98-100`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:132`). The whole cleaned message must be the URL. A URL with other text around it is sent as text.

---

## 6. Reactions

### 6.1 What can be sent, and the rules

Any **single emoji** since 2026-12-12 (feature `react.emoji` in `/info` and `welcome`, [[Reference-Protocol]]). Before
it, exactly the legacy 8, in this order: 👍 ❤️ 😂 😮 😢 🔥 👏 🎉 (`kino/theatre/src/chat.ts` `REACTIONS`;
`kino-enhanced-web/src/core/chat.ts:5`; `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:69`). They stay valid,
and they are the quick bar's fallback (§6.2). A client offers other emoji **only when the theatre lists
`react.emoji`**; an older theatre refuses them.

- Client → theatre: `react { emoji }`. The theatre's rule (`kino/theatre/src/chat.ts` `isReaction`, unit
  `test/chat.test.ts`): a string of 1–32 UTF-16 code units that is one of the legacy 8, or matches exactly one of:
  - one or more **pieces joined by U+200D** (ZWJ), where a piece is an `Extended_Pictographic` code point followed by
    at most one of: U+FE0F, a skin tone (U+1F3FB–1F3FF), or a tag sequence (U+E0020–E007E, then U+E007F);
  - a **flag**: two regional indicators;
  - a **keycap**: `#`, `*` or 0–9, an optional U+FE0F, then U+20E3.

  So 👍 ❤️ ❤ 🦄 👍🏽 👨‍👩‍👧 🏳️‍🌈 🇮🇳 🏴󠁧󠁢󠁥󠁮󠁧󠁿 1️⃣ pass; "a", "1", " ", "👍👍", "hi 👍", a dangling ZWJ, a lone skin tone, control
  characters and anything over 32 code units are refused with `bad_request`, "a reaction must be one emoji" (before
  2026-12-12: "unsupported reaction"). Every fully-qualified emoji of Unicode 16.0 passes (checked against
  `emoji-test.txt`); emoji added later mostly use reserved pictographic code points, so they pass too.
- It needs `chat.react` and not being chat-muted. The limit is 10 per 5 s, else `rate_limited`, "slow down a little" (`kino/theatre/src/screen.ts`).
- The theatre broadcasts `react { from, name, emoji }` to everyone, the sender included, **whatever their client**. It is **never stored** and late joiners never see it.
- **Old clients**: Windows 0.4.1, Android 0.4.1/0.4.2 and the web parse `emoji` as a plain string and draw it as text
  (Windows `TextBlock`, Android `Text`, web `<span>`); none looks it up in the fixed set. So any emoji is forwarded to
  everyone: the worst case is an emoji the device's font doesn't have, drawn as an empty box.
- A client draws a received `emoji` as text and never checks it against a list.
- A reaction from someone you **hid** (§8) isn't shown. A reaction from someone whose pop-ups you **muted** is still shown (`kino-enhanced-web/src/ui/ScreenView.tsx`, `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:159`).

### 6.2 The quick bar and the picker

The reaction bar sits in the Chat tab only, between the message list and the input (§3.1). There is no reaction button on the player bar in any client.

**Quick bar** (shared rules, web `core/reactions.ts` `quickBar`/`recordUse`, unit `test/reactions.test.ts`):

- **8 slots**: the emoji this profile sent most, **most used first**; equal counts: the **most recently used** first;
  then (only so the order is always the same) by the emoji string. Empty slots are filled with the legacy 8 in their
  order, skipping ones already there. A new profile sees exactly the legacy 8.
- Every reaction sent counts (quick bar or picker): count + 1, last use = now. At most **64** emoji are remembered;
  beyond that the lowest-ranked (fewest uses, then oldest) go.
- Against a theatre **without** `react.emoji`, only legacy emoji count for the bar (so it holds only the 8).
- Kept on this device **per profile** (web: `localStorage` `kino.reactions`, or `kino.reactions.<profile>` with
  `?profile=`; JSON `{ "<emoji>": { "count": n, "last": unixMs } }`, malformed entries dropped).
- The bar is worked out **on entering the screen and after each pick from the picker**, not after each quick-bar
  click, so a button never moves under the pointer.
- **Windows 0.5.0** (`MainWindow.Reactions.cs`, `Kino.Core/Chat/Reactions.cs` `Quick`/`Record`, unit `ChromeTests`):
  the same rules; kept in the profile's `prefs.json` (`reactionUses`: `{ "<emoji>": { "count", "lastUsed" } }`).
  Buttons 27 × 32 (Segoe UI Emoji 15), name `React with {emoji name}`, tooltip the name; More… is a `+` (`E710`)
  button, name `More reactions`, tooltip `More reactions: any emoji`. Its flyout (windowed, 324 wide): `Search emoji`
  box (every word must start a word of the name; an emoji pasted finds itself), one button per group (its first emoji,
  named after the group), a 36 × 36 grid of the group or the results, and a box `Or type one (Win + .)` with `Send`
  for Windows' emoji panel (one emoji only, `Reactions.IsOneEmoji`). The list is built in (`Chat/emoji.txt`, made by
  `tools/make-emoji.mjs` from Unicode's emoji-test.txt: fully-qualified emoji up to Emoji 14.0, no skin-tone variants,
  no Component group; no skin-tone row yet). Received reactions are drawn as sent, never looked up.
- Each button: title "React *emoji*". The web disables them without `chat.react` or when muted ("You can't react here").

**More reactions** (only when the theatre lists `react.emoji` and you may react): a 9th button at the end of the bar,
the "add reaction" icon (Material Symbols `add_reaction`), title and accessible name "More reactions". It opens the
**emoji picker** over the chat (web: like the GIF picker, `ui/EmojiPicker.tsx`, lazy-loaded with its list):

- Header "Reactions", six **skin-tone** buttons (✋ without a tone, then light → dark; accessible names "Default skin
  tone" … "Dark skin tone"; the chosen one is outlined), Close (✕, also Escape).
- A search box ("Search emoji by name", focused). A query matches an emoji when **every word of the query starts a
  word of its CLDR name** (lower case, words split on anything but letters and digits: "thumb up" finds "thumbs up",
  "flag ind" finds "flag: India"), or when the query is the emoji itself. Enter sends the first match. No match: "No
  emoji called “*query*”."
- Without a query: a row of the 9 **categories** (Unicode groups, each shown by its first emoji, name as title):
  Smileys & Emotion, People & Body, Animals & Nature, Food & Drink, Travel & Places, Activities, Objects, Symbols,
  Flags. A click scrolls to that group's heading; below, every group as a heading and a grid of emoji (title and
  accessible name: the CLDR name).
- **The list**: Unicode `emoji-test.txt` (generated by `scripts/make-emoji.mjs` into `ui/emoji.generated.ts`, 1,849
  emoji, about 16 KB gzipped, self-hosted): the fully-qualified emoji up to **Emoji 14.0** (so every current system
  font draws them), in CLDR order, without the Component group and without skin-tone variants. An emoji is
  **toneable** when Unicode has its medium-tone form made by the rule below.
- **Skin tone**: applied to toneable emoji by putting the tone right after the first code point and dropping a U+FE0F
  that was there (👍 → 👍🏽, 🕵️ → 🕵🏽, 👩‍💻 → 👩🏽‍💻). Multi-person emoji (people holding hands) aren't toneable. The choice is
  kept per profile (`kino.emojiTone` / `kino.emojiTone.<profile>`, 0 = none, 1–5 = U+1F3FB–1F3FF).
- A pick sends the reaction, counts it, closes the picker and works out the quick bar again.
- **Android 0.5.0** (core `chat/Reactions.kt` and its `EmojiList`, `ChatUi.kt` `EmojiPicker`, unit `ReactionsTest`): the same
  rules. Kept in the profile's chat preferences (`reactionUses`, the web's JSON shape; the tone as `emojiTone` 0–5). The
  list is a core resource `emoji.txt` made by `tools/make-emoji.mjs` from the web's list (1,849 emoji, Emoji 14.0),
  read once off the main thread. More reactions is the `emoji` icon at the end of the bar (name `More reactions`); the
  picker replaces the bar and the input inside the Chat tab (as the GIF picker): `Reactions`, the six tones, ✕, `Search
  emoji by name` (the keyboard's Send sends the first match), the nine category buttons scrolling to their heading, the
  grid. The GIF and emoji pickers close when the chat goes out of view (another tab, the panel closed; Windows 0.6.2).
  Reactions over the video were already one Compose layer (no window each); at most 6, the oldest going.

### 6.3 Floating animation

Each reaction shows as a large emoji with the sender's name in a small dark label under it. It appears along the bottom of the video, rises a little and fades out over 3 s. At most 6 are shown: a 7th removes the oldest. Reactions never take mouse input.

| Property | Web (`ScreenView.tsx:158-163`, `:661-668`; `styles.css:894-948`) | Windows (`MainWindow.Chat.cs:147-229`) |
|---|---|---|
| Emoji size | 2.4rem (about 38 px), line-height 1 | 38 |
| Name label | 0.75rem, white on `rgb(0 0 0 / 0.55)`, padding 1 × 6 px, radius 6 px | 12, white on `#8C000000` (about 55 % black), padding 6,1, radius 6, at most 108 px wide with ellipsis |
| Horizontal start | the element's **left edge** at a random 8 %–78 % of the video width (`left: 8 + random·70 %`) | the element's **centre** at a random 8 %–78 % of the video width. While chat pop-ups are showing, the range stops left of them: `min(78 % · W, W − 16 − popsWidth − 8 − 60)`. The 120-wide box is clamped inside the video |
| Vertical start | 12 px above the video's bottom (`bottom: 12px`), inside a full-size layer, `z-index: 4`, overflow hidden. In fullscreen while the bars show: `bottom: 108px`, moving with a 200 ms `ease` transition on `bottom` (`styles.css:564-570`) | the bottom of a 120 × 120 box sits 12 px plus the fullscreen bottom bar's height (while the bar shows) above the video's bottom |
| Rise | `translateY(0 → −55%)`, which is 55 % of the reaction's **own** height (about 30 px) | 40 px |
| Rise timing | 3 s, `ease-out` | 3 s, `QuadraticEase` EaseOut |
| Opacity | keyframes 0 % → 0, 10 % (0.3 s) → 1, 80 % (2.4 s) → 1, 100 % (3 s) → 0, with `ease-out` between keyframes. `forwards` | linear keyframes 0 s → 0, 0.3 s → 1, 2.4 s → 1, 3 s → 0 |
| Removed | a timer after 3000 ms (`REACTION_MS`) | when the storyboard completes |
| Reduced motion | `prefers-reduced-motion: reduce`: no rise. Opacity is 1 from 0 % to 80 %, then fades to 0 at 100 % (`fade 3s forwards`, default `ease`). No fade-in | Windows "Animation effects" off (`UISettings.AnimationsEnabled == false`): no rise, but the same fade in and out |
| Not shown when | sender hidden | sender hidden; not on the video page; the video area has no size (`MainWindow.Chat.cs:160`) |
| Cleared when | they time out | leaving the video page or the screen (`MainWindow.Chat.cs:225-229`) |

On Windows (since 0.6.2, `Kino.Core.Chat.ReactionLayer`) all reactions share **one** windowed `Popup` (so they draw over
the libmpv video), `ReactionPopup`, a `Canvas` with `IsHitTestVisible = false`: opened with the first reaction and left
open while overlays can show (closed with a dialog, the home page or leaving the screen); a band along the bottom of the
video only as wide as the reactions in flight reach (0 × 0 when none is). Each reaction is an element in it; a 7th
removes the oldest element (its storyboard stopped first), and each is removed when its storyboard completes. Windows'
animation setting is read once for the app. Before 0.6.2 each reaction was its own small windowed popup, and a 7th
closed the oldest popup in the middle of its animation; the owner's two XAML crashes (fail-fast `0xc000027b`) came
during reaction bursts and with the GIF picker open. Received reactions go to the log as a count each second, never who
sent which.

---

## 7. Chat pop-ups over the video

### 7.1 When a message pops up

Someone else's text or GIF message pops up over the video when all of these hold (`kino-enhanced-web/src/ui/ScreenView.tsx:165-174`; `kino-enhanced-windows/src/Kino.App/MainWindow.Chat.cs:239-242`):

- It is a live `chat` message (not from a welcome snapshot).
- It is not a system message and not your own.
- Its sender is neither muted nor hidden by you (§8).
- The chat isn't in view:
  - Web: the Chat tab isn't selected, **or** the page is in fullscreen.
  - Windows: the side panel is closed, **or** another tab is selected. In fullscreen the side panel can stay open: with it open on the Chat tab there are no pop-ups (`MainWindow.Chat.cs:242`).

Pop-ups show in fullscreen too, on both clients (on Windows unless the side panel is open on Chat). On Windows the pop-up stack only opens on the video page (`_page == Page.Video`). On another page (Roles, Screen settings) pop-ups are still added and time out, unseen (`MainWindow.Chat.cs:319`).

### 7.2 Count, lifetime, order

- At most 3. A 4th removes the oldest (`ScreenView.tsx:172`, `MainWindow.Chat.cs:318`).
- Each one is removed **6 s** after it arrives, or **8 s** for a GIF message (`ScreenView.tsx:173`, `MainWindow.Chat.cs:322-331`).
  - Web uses `kind === "gif"`.
  - Windows uses `Gif` not being null.
- The newest is at the bottom of the stack.
- Clicking a pop-up's body opens the chat and clears **all** pop-ups. On web this also leaves fullscreen (`ScreenView.tsx:679-684`, `:230-234`). On Windows it opens the side panel on the Chat tab (`MainWindow.Chat.cs:249-255`). Both reset the unread count. Tooltip / title: "Open the chat"; its accessible name "*name*: *text*. Open the chat" (or "*name* sent a GIF. Open the chat").

### 7.3 Placement (bottom right)

The shared spec for every client (owner request 2026-12-12; it reverses the 2026-12-08 bottom-left placement; Windows
and Android implement the same):

- Position: **bottom right** of the video, newest at the bottom, right-aligned, 16 px from right and bottom; in
  fullscreen it moves up with the bars as now.
- Web toasts (`.corner-stack`) sit **above** the pop-ups in the same corner, never overlapping.
- The near-pointer mute icon keeps its behaviour (top right of the stack).
- **Fullscreen attention glow** (owner correction 2026-12-12: the **screen**, not the bubble): in fullscreen only, when
  a chat pop-up appears (muted or hidden senders never pop up, so never glow), the **edge of the video area** gets an
  **inset outline 3 px wide in the sender's colour** (CHAT_PALETTE, §7.4) that **pulses**: opacity, linear, 0 (0 s) →
  1 (0.4 s) → 0.35 (0.8 s) → 1 (1.2 s) → 0.35 (1.6 s), then fades to 0 (2.0 s), and is removed. A new pop-up during the
  glow **restarts** it from 0 s in the new sender's colour. A solid colour: no blur, no glow shadow, no gradient. It
  takes no clicks or touches, and sits above the video (and subtitles' band) but **below the bars and the pop-ups**.
  Reduced motion (web `prefers-reduced-motion`, Windows animations off, Android animator scale 0): no pulse; opacity 1
  for 1.6 s, then hidden. Windowed: never. Leaving fullscreen hides it. The bubbles look the same windowed and in
  fullscreen (no outline, no ring).
- Click still opens the chat.

- **Web**: `.chat-pops` is inside `.corner-stack` (absolute, `right: 16px; bottom: 16px`, z-index 7, a grid aligned
  right, 8 px gap), after `.toast-stack`: the toasts above, the pop-ups under them, one grid, so they never overlap.
  The pop-ups: a grid aligned right, 6 px apart, at most 320 px wide (the corner stack at most `min(360px, 100% − 32px)`)
  (`ScreenView.tsx` `ChatPops`, `styles.css`). In fullscreen, while the bars show, the corner stack moves up 120 px
  (200 ms `translate`), and back down when they fade. Since 2026-12-12; before, `.chat-pops` was its own stack at the
  bottom left. **Glow** (`ScreenView.tsx` `glow` state, `styles.css` `.attention-glow`): when a pop-up is added while
  `document.fullscreenElement` is set, a `div.attention-glow` keyed by the message id (a new id remounts it, which
  restarts the animation) with `--who` = the sender's colour is put in the video box before the subtitles: `position:
  absolute; inset: 0; z-index: 3; border: 3px solid var(--who); pointer-events: none`, animation `attention-glow` 2 s
  linear forwards (keyframes 0 % 0, 20 % 1, 40 % 0.35, 60 % 1, 80 % 0.35, 100 % 0); removed by a 2000 ms timer
  (`GLOW_MS`), restarted with each new pop-up. Shown only under `.stage:fullscreen` (`display: none` otherwise).
  In fullscreen the video box is the whole screen, the bars are z-index 4 and the corner stack 7. Reduced motion:
  `attention-glow-still` 1.6 s `steps(1, end)`: 1, then 0. E2E: the glow is 3 px solid in the avatar's colour, covers
  the video box, takes no pointer, sits below the bars and the corner stack, has no shadow, the bubble has no outline,
  a second message remounts it, and it is gone 2.4 s later; windowed there is none. The 2 px bubble outline and the
  45 % ring (web 2026-12-12 morning, `withAlpha`) are gone.
- **Windows** (0.4.1): the windowed `ChatPopPopup` (a `StackPanel`, 6 px spacing; each bubble's box aligned right),
  placed so the bubbles end 16 px from the video's right edge (each box keeps 8 px on its right and top for the mute
  icon, `ChatPops.MuteRoom`, so the stack's own right edge is 8 px from the video's) and the stack's bottom is 16 px
  plus the fullscreen bottom bar's height (while it shows) above the video's bottom (`MainWindow.Chat.cs`
  `LayoutChatPops`, `Kino.Core/Chat/ChatPops.cs` `StackLeft`, unit `ChatPopsTests`). It is placed again when a GIF
  loads and the stack's size changes. **To do: the screen glow above replaces the following** (released 0.4.1, the
  superseded bubble spec): fullscreen attention (`PopRing`, `ChatPops.RingFrames`): a bubble made while
  fullscreen has a 2 px border in the person's colour, 3 px more margin on every side, and behind it a `Border` 3 px
  wide (radius 19) in that colour at alpha 115 (45 %) that fills that margin, ignores the mouse and animates its
  opacity linearly 0 (0 s) → 1 (0.4 s) → 0.35 (0.8 s) → 1 (1.2 s) → 0.35 (1.6 s) → 0 (2.0 s, the fade), starting when
  the bubble is first shown. With Windows' animations off (`UISettings.AnimationsEnabled`, read at start): opacity 1 at
  once and 0 at 1.6 s, no steps between. So in fullscreen the ring, not the bubble, is 16 px from the right and bottom.
  A bubble keeps its look for its life: one shown before fullscreen began gets no ring, one made in fullscreen keeps
  its outline after leaving it. Before 0.4.1 the stack was at the bottom left.
- **Android** (0.4.2; `ChatOverlay.kt`, rules `core/.../chat/ChatPops.kt`, unit `ChatPopsTest`, screenshot and bounds
  tests in `ChatScreenshotTest`): a column aligned to the video's bottom right, bubbles right-aligned, 6 dp apart,
  16 dp from the right and from the bottom (plus the fullscreen bottom bar's height while it shows, animated with the
  bar), at most min(320 dp, 80 % of the video's width). **Android 0.5.0:** the screen glow above (`AttentionGlow.kt`): a
  3 dp inset `Stroke` rectangle on the fullscreen video's edge in the newest new sender's colour, opacity from
  `ChatPops.ringOpacity` (frame time, so "Remove animations" gives 1 for 1.6 s), restarted only by a pop-up not seen
  before (one going away never restarts it), drawn above the video and under the bars and pop-ups, never windowed
  (`ChatScreenshotTest.popupsFullscreenGlow`, `noGlowOutsideFullscreen`); the bubbles have no outline or ring. Up to
  0.4.2 (superseded): fullscreen attention (`Pop` + `popRing`): every bubble shown in
  the fullscreen video has a 2 dp `border` in the person's colour (inside the bubble's rounded shape) and a 3 dp margin
  round it in which a flat rounded stroke 3 dp wide (corner radius 17.5 dp at its centre) is drawn in that colour at
  alpha 0x73 (45 %); its opacity follows `ChatPops.ringOpacity` from the bubble's first frame there: linear 0 (0 s) → 1
  (0.4 s) → 0.35 (0.8 s) → 1 (1.2 s) → 0.35 (1.6 s) → 0 (2.0 s). Frame time (`withFrameNanos`), not an animation
  spec, so Android's "Remove animations" (animator duration scale 0) gives opacity 1 at once and 0 at 1.6 s, no steps
  between. So in fullscreen the ring, not the bubble, is 16 dp from the right and bottom. Portrait and fullscreen are
  separate overlays, so a bubble showing when fullscreen begins gets the ring then (as the web), and loses outline and
  ring when fullscreen ends. Reactions keep to the left of the pop-ups. Before 0.4.2 the stack was at the bottom left,
  12 dp in. More in §14a.

### 7.4 The bubble

| | Every client |
|---|---|
| Surface | flat `#141218` at 85 % opacity (Windows `#D9141218`), radius 16, padding 8 × 12, at most 320 wide. No gradient, no border, windowed or fullscreen |
| Avatar | a 28 circle filled with the person's colour, their initial in `#141218`, SemiBold, 13 |
| Colour | `CHAT_PALETTE[fnv1a(viewerId) % 8]`; palette `#CFBDFF #FFB1C8 #FFB4A1 #FFC774 #C5E17A #7FDBB6 #83CFFF #B9C8FF`; FNV-1a 32-bit over the id's UTF-16 code units (start `0x811C9DC5`, multiply `0x01000193`, mod 2³²). No id: index 0. Checks: `"abc"` → `0x1A47E90B` → 3; `"0f9e8d7c6b5a"` → `0xEF22A651` → 1 (web `core/chatColors.ts`, Windows `Kino.Core/Chat/ChatColors.cs`, Android core) |
| Initial | the first letter or digit of the name, upper-cased (`"  _9lives"` → "9", `"élan"` → "É"), else "?" |
| Name | beside the avatar, on top: 12, SemiBold, in the person's colour, one line with ellipsis |
| Message | below the name: 14, `#E6E1E9`, at most 3 lines with ellipsis; a GIF that can't be shown reads "sent a GIF" |
| GIF | below the name, 4 above it: the GIF at most 160 × 120, radius 12 (Windows: a fixed box of the GIF's shape scaled into 160 × 120, set before it loads) |
| Mute | a 28 round icon button (crossed bell; web the "mute" icon 16, Windows Segoe Fluent `RingerSilent` U+E7ED) on `#2B292F`, over the bubble's top right corner. Title "Mute pop-ups from *name* (their messages stay in the chat)", accessible name "Mute pop-ups from *name*" |
| Mute shows | **only while the pointer is near the bubbles**: within 48 of the stack's box. It fades in and out in 120 ms and takes no clicks while hidden, so the area around the bubbles still takes the video's clicks. Web: the video box's `pointermove` sets `.near` on the stack; on touch screens (`hover: none`) the icon always shows. Windows: the video is its own window, so the cursor is read every 100 ms while pop-ups show (`UpdatePopsNear`). With keyboard focus it shows either way |
| Enter animation | web `pop-in` 160 ms; Windows none |
| Fullscreen attention | not on the bubble: the edge of the video glows in the person's colour (§7.3). The bubble looks the same windowed and in fullscreen (Windows 0.4.1 and Android 0.4.2 still outline it, to be replaced) |

### 7.5 Text and GIF bubbles

Both are the same bubble (§7.4): a GIF bubble has the GIF where the text would be, and both start the fullscreen glow
(§7.3). Before 2026-12-08 a GIF showed on its own with the name over it, and Windows had a "Mute" text button.

### 7.6 Interaction with toasts

- Web: toasts and pop-ups share the bottom-right corner stack: the toasts above, the pop-ups under them (§7.3).
- Windows (0.4.1): toasts are centred at the bottom of the video (§12.2). When the centred column would come within 8 px of the pop-ups' left edge, it moves left of the pop-ups instead (its right edge 8 px from them); only when that would put it less than 16 px from the video's left edge does it stay centred and lift by the pop-up stack's height plus 8 px (`ChatPops.ToastPlacement`, unit `ChatPopsTests`; `MainWindow.Toasts.cs` `LayoutToasts`, called from `LayoutOverlays`). It moves back when the pop-ups go.
- Android (0.4.2): outside fullscreen the notices are under the controls, not over the video, so they never meet. In
  fullscreen they sit at the bottom right too (16 dp in, at most 320 dp wide): 16 dp above the bottom (plus the bar),
  or, while pop-ups show, 8 dp above the pop-ups' column. When that would reach past the room between the top and
  bottom bars (a GIF in the low landscape video), they go left of the pop-ups instead (their right edge 8 dp from the
  column, bottom 16 dp), if at least 200 dp is left there; otherwise above anyway (`ChatPops.noticesPlace`, unit
  `ChatPopsTest`; `ScreenUi.kt` `FullscreenVideo`).

---

## 8. Mute or hide someone, only for you

### 8.1 Meaning

Nothing is sent. The theatre and the person don't know (`kino-enhanced-web/src/core/quiet.ts:1-5`). Each viewer has one value per screen: `"mute"`, `"hide"` or none. Choosing one replaces the other.

| Value | Chat tab | Pop-ups | Reactions | Unread count | Viewers list badge |
|---|---|---|---|---|---|
| `mute` ("pop-ups muted") | messages and GIFs still shown | none | still shown | still counted | **pop-ups muted** |
| `hide` ("chat hidden") | messages and GIFs not shown, history included | none | not shown | not counted | **chat hidden** |

A moderator's chat-mute is a different thing: the theatre enforces it, and it is shown as 🔇 (web badge, title "Chat-muted") or a muted-speaker glyph `E74F` with tooltip "Chat-muted" (Windows) (`kino-enhanced-web/src/ui/Viewers.tsx:165-169`, `kino-enhanced-windows/src/Kino.App/MainWindow.xaml:142-143`).

### 8.2 Storage

| | Web (`kino-enhanced-web/src/core/quiet.ts`) | Windows (`kino-enhanced-windows/src/Kino.Core/Media/LocalPrefs.cs:75-143`) |
|---|---|---|
| Where | `localStorage["kino.quiet.<screenId>"]` = JSON `{ "<viewerId>": "mute" \| "hide" }`. The key is removed when the map is empty (`quiet.ts:17`, `:39-44`) | `%LOCALAPPDATA%\Kino\<profile>\prefs.json`, in `chatQuiet: { <screenId>: { <viewerId>: "mute" \| "hide" } }` and `chatQuietUsed: { <screenId>: <last change time> }`. An empty screen entry is removed |
| Keyed by | the internal `screenId` (not the screen code) and the 12-hex viewer id, which is stable for one device in one screen | the same |
| Eviction | none | more than 200 screens: the least recently changed are removed first (`LocalPrefs.cs:77`, `:129-135`) |
| Per profile | no: `?profile=2` uses the same keys (its viewer ids differ, so this rarely matters) | yes (the `<profile>` folder) |
| Loaded | when joining, before connecting (`session.ts:197`) | on every lookup from `_prefs` |

### 8.3 Where you set and undo it

| Place | Web | Windows |
|---|---|---|
| A message in the Chat tab | on hover or focus of someone else's message: **Mute pop-ups** (only when neither is set; title "No pop-ups from them; their messages stay here") and **Hide** (title "Hide their messages, GIFs and reactions on this device") (`Chat.tsx:177-196`) | right-click a non-system message from someone else: a menu headed by their name (disabled), with toggles **"Mute chat pop-ups (only for you)"** and **"Hide their chat (only for you)"** (`MainWindow.Chat.cs:376-398`) |
| A pop-up | the mute icon, near the pop-ups (sets `mute`) (§7.4) | the mute icon, near the pop-ups (sets `mute`) |
| The viewers list | the row's **⋯** menu (aria-label "Actions for *name*"), section **"Only for you"**: **"Mute chat pop-ups"** / **"Unmute chat pop-ups"** and **"Hide their chat"** / **"Show their chat"**. Section **"Screen"** follows when there are moderation actions (`Viewers.tsx:318-329`). Not offered on your own row, or on "Away:" co-host rows | click the row: the viewer menu ends (after a separator) with the same two toggles. Not offered on your own row (`MainWindow.Viewers.cs:145-150`) |
| "Show them" | the end of the message list: "*n* message(s) from people you hid." and the link **Show them**. It removes every `hide` in this screen, including people who have left (`Chat.tsx:81-88`, `quiet.ts:46-51`) | the row above the reaction bar: "*n* message(s) from people you hid." and the link **Show them**, which does the same (`MainWindow.Chat.cs:61-76`, `LocalPrefs.cs:139-143`) |

"*n* message(s)" is singular for 1 and plural otherwise ("message" / "messages"). Only non-system messages are counted.

Badges in the viewers list: web adds the badges "pop-ups muted" (title "You muted their chat pop-ups") and "chat hidden" (title "You hid their chat") next to the name (`Viewers.tsx:155-164`). Windows adds "pop-ups muted" or "chat hidden" at the end of the " · "-separated badge line (`kino-enhanced-windows/src/Kino.App/ViewerRow.cs:42-44`).

When you mute or hide someone, their pop-ups that are showing go at once (web filters them as it renders, `ScreenView.tsx:680`; Windows removes them, `MainWindow.Chat.cs:367-369`). Windows also rebuilds the chat list and the viewers list (`MainWindow.Chat.cs:371-372`).

---

## 9. Ready checks

### 9.1 Theatre rules

- `ready.start {}` needs `screen.ready_check`. By default that is the host and co-hosts (`kino/theatre/src/rbac.ts:58-70`). It creates `{ id: ++readySeq, by: <starter's name>, deadline: now + 30 000, answers: { <starter id>: true }, done: false }`, so the starter counts as ready. It broadcasts `ready` and arms the alarm (`kino/theatre/src/screen.ts:461-468`). A new start **replaces** a check that is still open. The theatre doesn't guard against this.
- `ready.answer { id, ready }` from anyone joined. If there is no check, it is done, or the id is different, the theatre answers `bad_request`, "that ready check is over". An answer can be changed until the check ends (`kino/theatre/src/screen.ts:470-476`).
- The check ends (`done: true`) as soon as every **connected** viewer has answered, or at the deadline (alarm). A viewer leaving also triggers the "everyone answered?" test (`kino/theatre/src/screen.ts:933-955`, `:275`, `:1194`). While it is open, every answer is broadcast as `ready`.
- On the end the theatre posts a system message: **"Everyone is ready"** if every connected viewer answered `true`, else **"Ready check: *n* of *m* ready"** (*n* = connected viewers who answered true, *m* = connected viewers) (`kino/theatre/src/screen.ts:952-953`).
- The theatre keeps the last check in state, so `welcome.ready` holds it even when it is done.
- A ready check doesn't change playback. "The host can start at any time" simply means pressing play.

### 9.2 Starting one

- Web: **Ready check** button (icon `readyCheck`, title "Ask everyone if they're ready") in the Viewers tab. It is shown only with the permission and is disabled while a check is open (`kino-enhanced-web/src/ui/Viewers.tsx:128-138`).
- Windows: **Ready check** button in the Viewers section. It is shown only with the permission and is never disabled (`kino-enhanced-windows/src/Kino.App/MainWindow.xaml:156`, `MainWindow.Viewers.cs:34`).

### 9.3 The prompt

| | Web (`kino-enhanced-web/src/ui/Ready.tsx`) | Windows (`kino-enhanced-windows/src/Kino.App/MainWindow.Notices.cs`) |
|---|---|---|
| Where | a banner at the top centre of the video, 12 px from the top, or 60 px when a hold banner is also showing (`ScreenView.tsx:547`; `styles.css:452-467`). In fullscreen, while the bars show, it moves down 56 px | the notice popup at the top centre: left = `max(16, W/2 − 170)`, top = 24 + the fullscreen top bar's height (`MainWindow.xaml.cs:375-376`). Background `#E0202020`, radius 10, padding 16,10, min width 280; text 15 white (max 360 wide); detail 12 `#CCFFFFFF` (`MainWindow.xaml:529-541`) |
| Title while open | "**{by}** asks: ready?" for everyone, the starter included | "{by} asks: ready?" if you haven't answered; "Ready check by {by}" once you have (the starter always has) |
| Tally | "*n* of *m* ready · *s* s". *n* = connected viewers whose answer is true; *m* = connected viewers; *s* = `ceil((deadline − theatre now) / 1000)`, at least 0. Re-rendered on every engine tick (4/s) | "*n* of *m* ready · *s* s". *n* = connected viewers whose answer is true; *m* = connected viewers; *s* = `(deadline − theatre now) / 1000`, at least 0, rounded to a whole number (format `0`, not rounded up). Theatre now is the synced clock, or the PC's clock before the first sync. Re-rendered every 1 s (`MainWindow.Notices.cs:58-64`, `:72`) |
| Buttons | **Ready** and **Not yet**. They stay after answering. Your current answer is shown as primary, with `aria-pressed`, and you can change it | **✅ Ready** and **❌ Not yet**. They are hidden once you have answered (you can't change your answer) |
| Result | "Everyone is ready" or "Ready check: *n* of *m* ready" (the same tally as above), for 5 s. Not shown for a check that was already done when the view opened (`Ready.tsx:21-39`) | "✅ Everyone is ready" if *n* ≥ *m*, else "Ready check: *n* of *m* ready", for 5 s after a `ready` message with `done`, and only for a check this app saw open (`_openReadyId`) and hasn't shown the result of yet (`_doneReadyId`). A check that was already done when the app joined is not shown (`MainWindow.Notices.cs:11-12`, `:20-30`, `:56`, `:65-68`) |
| Hold and ready together | both banners show | the hold notice wins; the ready check isn't shown while a hold is on (`MainWindow.Notices.cs:51-56`) |

The banner has `role="status"` on web.

---

## 10. Wait for everyone (buffering holds)

### 10.1 Setting

The screen setting `bufferingPolicy` is `"keep"` (default) or `"wait"`. It needs `screen.settings`. Web shows it in Screen settings as "When someone is buffering": **"Keep playing (they catch up)"** / **"Wait for everyone"** (`kino-enhanced-web/src/ui/Settings.tsx:162-181`). See [[Reference-Lobby-and-Screens]] for the settings page.

### 10.2 Theatre rules (`kino/theatre/src/screen.ts:882-930`)

- A client reports `status: "buffering"` only after 2 s of continuous buffering (`StatusReporter`), and reports only on changes.
- A hold starts only when all of these hold:
  - the policy is `wait`;
  - no hold is on;
  - the anchor is playing;
  - at least one connected viewer is buffering and not on the ignore list;
  - at least 10 s have passed since the last hold **ended by itself** (`HOLD_COOLDOWN_MS`).
- Then the theatre pauses the anchor now, sets `hold` to the names, broadcasts `hold`, and posts the system message **"Waiting for *A*, *B*…"** (names joined by ", ", then "…").
- While held, a change in the names updates `hold`, with no new system message.
- When nobody is left buffering, the hold clears by itself. The theatre records `holdEndedAt` (which starts the 10 s cooldown) and resumes with a scheduled start.
- **Resume anyway** (`hold.release`) needs `playback.toggle`.
  - Everyone buffering at that moment goes on the ignore list. They come off it once they report something other than buffering.
  - The hold clears, a system message **"*name* resumed without waiting"** is posted, and playback resumes.
  - This doesn't start the 10 s cooldown.
- Pressing **play** while held does the same as Resume anyway (`screen.ts:518-521`).
- Pressing **pause** while held clears the hold with no message and no cooldown, and stays paused (`screen.ts:523-526`).
- A new item clears the hold (`screen.ts:1143`). Switching the policy to `keep` while held resumes with no system message (`screen.ts:805`).
- A viewer who disconnects no longer counts (`screen.ts:1193`).

### 10.3 Clients

| | Web (`ScreenView.tsx:537-546`) | Windows (`MainWindow.Notices.cs:51-55`) |
|---|---|---|
| Text | "⏸ Waiting for *A*, *B*" | "Waiting for *A*, *B*…" |
| Button | **Resume anyway**, if you have `playback.toggle` | **Resume anyway**, if you have `playback.toggle` |
| Where | banner at the top centre of the video, 12 px from the top | the notice popup (§9.3) |

---

## 11. System messages

All are posted by the theatre as `kind: "system"`, stored in history and shown in the chat. They never pop up and never count as unread. Every text, verbatim:

| Text | When | Source (`kino/theatre/src/screen.ts`) |
|---|---|---|
| `{name} joined` | first connection, not a reconnect within the 60 s grace and not a replaced connection | `:334`, `:358` |
| `{name} left` | explicit `leave`, or the 60 s reconnect grace ran out | `:767`, `:266-271` |
| `{name} was removed by {mod}` | kick, only if the kicked viewer was connected or in their reconnect grace | `:709-710` |
| `{name} was banned by {mod}` | ban | `:724` |
| `{name} is now a co-host` / `{name} is no longer a co-host` | `cohosts.set` (one message per change) | `:736-737` |
| `{name} is now {role}` / `{name} is no longer {role}` | `roles.assign` | `:670` |
| `{name} is now the host` | `host.transfer` | `:753` |
| `{old name} is now called {new name}` | `name.set` changed the name (not posted for chat-muted viewers, nor for an unchanged name) | `:432-451`, `disclose.ts:44-46` |
| `{name} is standing in for the host` | the acting host changes to someone | `:1092` |
| `The host is back` | the host returns while someone was acting host | `:1093` |
| `Now playing: {item name}` | an item becomes current | `:1152` |
| `{name} shared subtitles: {file} (for {item})` | a shared subtitle upload | `:1000` |
| `Waiting for {A, B}…` | a hold starts | `:896` |
| `{name} resumed without waiting` | Resume anyway, or play pressed during a hold | `:921` |
| `Everyone is ready` / `Ready check: {n} of {m} ready` | a ready check ends | `:953` |
| `{name} changed the audio track for {item}` / `{name} changed the subtitles for {item}` / `{name} changed the audio track and subtitles for {item}` | `item.tracks` set or cleared a part (feature `tracks.control`, 2026-12-13); not posted when nothing changed | `tracks.ts` `tracksNotice` |

Not posted: chat-mute or unmute, subtitle unshare, settings changes, role create, edit or delete, the screen code changing.

---

## 12. Toasts and other notices

### 12.1 Web toasts (`kino-enhanced-web/src/ui/ScreenView.tsx:145-156`, `:669-677`; `styles.css:499-516`)

- Every `error` from the theatre (except `closed`, `kicked` and `banned`, which end the session) becomes a toast with the text `describeError(code, message)` (§13).
- The only other toast in a screen is "Couldn't load the subtitles: *reason*" (`ScreenView.tsx:321`).
- Playing alone (outside a screen), the player has the same toast stack, timing and look (`kino-enhanced-web/src/ui/SoloView.tsx:74-78`, `:364-372`), with these toasts: "Resumed at *m:ss* · Home restarts" (*h:mm:ss* from an hour) when a saved position is applied, "Those aren't video or audio files." after a pick or drop with neither, and a subtitle file's read error ("Kino reads .srt, .vtt, .ass and .ssa subtitle files.", "No subtitle lines found in *name*.").
- Each toast is removed after **5 s**. Adding one keeps the last 2 and adds the new one, so up to **3** show at once, as on Windows. The same text isn't merged.
- None is sticky, and there is no dismiss button.
- Look: panel background, 1 px border, radius 8 px, padding 8 × 12 px, 0.9rem, at most 320 px wide. They sit bottom right, above the chat pop-ups in the same corner stack (§7.3).

Other web notices over the video are banners (`.banner`, top centre, or `.banner.bottom`, bottom centre 12 px up) from the player controller: "Reading *n* of *m*: *file*", "Reading *file*…", "There are no files on the playlist to match yet.", "Matched *n* of *m* items." (6 s). Also "⚠ Your file's length differs from the host's; it may not line up.", the resume offer and format warnings. Those are covered in [[Reference-Playlist-and-Media]] and [[Reference-Player-Layout]].

### 12.2 Windows toasts (`kino-enhanced-windows/src/Kino.App/MainWindow.Toasts.cs`)

- A timed toast stays **6 s**. A sticky toast stays until **Dismiss** is pressed or the item changes (`ClearStickyToasts` on every item change, `MainWindow.xaml.cs:300`).
- At most **3**: a 4th removes the oldest. The same text again replaces the old toast and restarts its time (`MainWindow.Toasts.cs:19-55`).
- Look: background `#E6202020`, radius 8, padding 12,8,8,8, white wrapping text. Sticky toasts have a **Dismiss** button (padding 8,2, dark theme). A toast may have an action button before it (accent, dark theme; pressing it also closes the toast; 0.4.0, used by the resume offer) (`MainWindow.Toasts.cs:22-75`).
- Placement: centred at the bottom of the video. Width `min(380, max(200, W − 32))`, left at least 16. Bottom 16 + the fullscreen bottom bar's height (while it shows), lifted above chat pop-ups when they would overlap (§7.6).
- All toasts are cleared on leaving the screen (`MainWindow.xaml.cs:270`).

| Toast text | Sticky | Source |
|---|---|---|
| a theatre error in plain words (0.4.0, C-19.1, `ErrorText.Describe`, §13.3): e.g. "Slow down a little.", "You don't have permission to do that (Send GIFs).", "Messages must be 1-500 characters.", when on the video page. On the Roles or Screen settings pages it shows next to the form instead. Before 0.4.0 the `message` as sent ("slow down a little") | no | `MainWindow.xaml.cs:202-208`, `MainWindow.Viewers.cs:44-60` |
| "This link didn't play here. The server may refuse it (private, expired, or blocked on your network), it may be a web page rather than a video file, or the format isn't supported." for a link libmpv can't play; then, once the server has been asked (`LinkProbe.ExplainAsync`: HEAD, or the first byte when HEAD isn't allowed; 5 s), replaced by "The link answered *status reason*: the video isn't there any more." (404, 410) / "…: it may be private, expired, or blocked on your network." (other ≥ 400), "That link is a web page, not a video file. Use a direct link to the video itself (for example one ending in .mp4 or .webm)." (`text/html`), or "The link couldn't be reached (network error). Check the connection and try again." (no answer); a slow server keeps the first text (C-14.11, 0.4.0) | yes | `MainWindow.Toasts.cs:125-149`, `Kino.Core/Media/LinkProbe.cs` |
| "You were at *m:ss* last time." with **Resume from *m:ss*** (accent; seeks the screen there) and **Dismiss**: in a screen, for someone with `playback.seek`, when the current item's file has a saved position and the screen is still under 10 s into it; it goes once the screen passes 10 s or the permission goes, and isn't offered again for that file after an answer (C-13.21, 0.4.0, the web's rule) | yes | `MainWindow.Player.cs:227-262`, `LocalPrefs.ResumeOffer` |
| libmpv errors (a link's "Can't play" becomes the link text above) | yes if it starts with "Can't play" or mentions "codec", else no | `MainWindow.xaml.cs:96`, `MainWindow.Toasts.cs:125-152` |
| YouTube player errors (e.g. "The owner of this YouTube video doesn't allow it to be played in other apps."); the item then counts as finished on this device | yes | `MainWindow.YouTube.cs:24`, `:106-113`, `YouTubePlayer.cs:228` |
| "This YouTube link isn't valid." | yes | `MainWindow.YouTube.cs:75` |
| "Resumed at *h:mm:ss* · Home restarts" (outside a screen; the web shows the same toast alone, see §12.1) | no | `MainWindow.Player.cs:54` |
| "Nothing to add: drop video or audio files (or a folder of them)." | no | `MainWindow.Drop.cs:64` |
| "Using *file* as your copy of *item*." | no | `MainWindow.Drop.cs:71` |
| "Added *file*." (one file, added) / "Added *n* files." (all added) / "Added *n* file(s); *k* already on the playlist." (`file` when *n* is 1) / "Already on the playlist: matched as your copy." (one file, none added) / "Already on the playlist: matched as your copies." (several, none added) | no | `MainWindow.Drop.cs:74-80` |
| "Matched *n* of *m* items." | no | `MainWindow.Drop.cs:85` |
| "Give the role a name." / "The screen needs a name." / "Set a password to make the screen private." (only when not on those pages) | no | `MainWindow.Roles.cs:192`, `MainWindow.Screen.cs:120-121` |

### 12.3 Web in-chat notice

When an `error` arrives within 3 s of a chat action (send, GIF or reaction), the Chat tab shows a red line under the reaction bar for 4 s (`kino-enhanced-web/src/ui/Chat.tsx:38-47`, `:105`):

- `rate_limited` → **"Slow down a little."**
- anything else → `describeError(code, message)`.

The toast (§12.1) shows as well. Windows has no in-chat notice.

---

## 13. Error texts per error code

### 13.1 Theatre codes and messages (`kino/theatre/src/protocol.ts:169-179`)

| Code | Messages the theatre sends (verbatim) | Closes the socket |
|---|---|---|
| `bad_request` | e.g. "messages must be 1-500 characters", "GIFs must come from a supported GIF service", "a reaction must be one emoji" (before 2026-12-12 "unsupported reaction"), "that ready check is over", "title must be 1-100 characters", "url must be 1-2048 characters", "message too large", "send hello first" (closes), "already joined" | only "send hello first" |
| `update_required` | "please update Kino" | yes |
| `not_found` | "no screen with that code on this theatre" (HTTP), "no such item", "no such subtitles" | no |
| `forbidden` | "you don't have permission: *perm*", "you are muted in this screen", "only the host can do that", "you can only do that to viewers ranked below you", and others in [[Reference-People-and-Roles]] | no |
| `wrong_password` | "wrong password" | yes |
| `full` | "screen is full" | yes |
| `banned` | "you are banned from this screen" | yes |
| `rate_limited` | "slow down a little" (chat or reaction limit), "too many messages; slow down" (connection budget), "too many messages" (closes after 25 strikes), "too many wrong passwords; try again in a minute" (closes), "too many screens created from here recently; try again in a few minutes" (HTTP 429) | see text |
| `kicked` | "you were removed from the screen" | yes |
| `closed` | "screen closed", "the host closed the screen", "the host has left, so the screen closed" | yes |

A rejection that closes the socket uses close code 4001 with the error code as the reason. A replaced connection is closed with 4000, "replaced by a newer connection" (`kino/theatre/src/screen.ts:1284-1293`, `:342`). `replaced` isn't a theatre error code. Clients make it up from close code 4000.

### 13.2 Web: `describeError(code, fallback)` (`kino-enhanced-web/src/ui/common.tsx:44-71`)

It is used for toasts, the in-chat notice, join and create failures, and the lobby message after a session ends (`kino-enhanced-web/src/ui/App.tsx:182`, `:238`, `:251`).

| Code | Text |
|---|---|
| starts with "couldn't reconnect" (the session-end reason after the reconnect window) | The connection to the screen dropped and couldn't be restored within a minute. (`common.tsx:46`) |
| `wrong_password` | Wrong password. |
| `full` | This screen is full. |
| `banned` | You can't join this screen. |
| `not_found` | That screen doesn't exist (any more). |
| `closed` | The screen has closed. |
| `kicked` | You were removed from the screen. |
| `replaced` | You joined this screen from another tab or device. |
| `update_required` | This theatre needs a newer version of Kino. Reload the page. |
| `rate_limited` | the theatre's message, or "Too many attempts. Try again in a minute." when it is empty |
| `forbidden` | the theatre's message, or "You don't have permission to do that." when it is empty |
| anything else | the theatre's message (or the reason string, e.g. "rate_limited") as it is |

After `closed`, `kicked` or `banned`, the web keeps the theatre's own message and shows it in the lobby with its first letter in capitals and a full stop added, e.g. "The host closed the screen." (`kino-enhanced-web/src/core/session.ts:427-430`, `kino-enhanced-web/src/ui/App.tsx:251-252`).

### 13.3 Windows

**Joining or creating** (`kino-enhanced-windows/src/Kino.App/MainWindow.Lobby.cs:480-501`, `FriendlyError`):

| Case | Text |
|---|---|
| `wrong_password` | Wrong password. |
| `full` | That screen is full. |
| `banned` | You are banned from that screen. |
| `closed` | That screen has closed. |
| `update_required` | This version of Kino is too old for that theatre. Please update. |
| HTTP 429 | Too many attempts. Wait a few minutes and try again. |
| network failure or timeout | Couldn't reach the theatre. Check your connection and try again. |
| any other theatre error with a code (HTTP error bodies are parsed into code and message) | the theatre's message as a sentence: trimmed, first letter in capitals, a full stop added unless it ends in `.`, `!`, `?` or `)` (`Sentence`), e.g. "Private screens need a password (1-128 characters)." |
| other | the exception's message (a non-JSON HTTP error body: "Theatre returned *status*: *body*") |

**Session ended** (lobby message, `kino-enhanced-windows/src/Kino.Core/SessionEnd.cs:10-22`). After `kicked`, `banned` or `closed`, the theatre's own message is used instead, with its first letter in capitals and a full stop (`MainWindow.xaml.cs:198-209`).

| Reason | Text |
|---|---|
| starts with "couldn't reconnect" | The connection to the screen dropped and couldn't be restored within a minute. |
| contains "replaced" | You opened this screen again somewhere else with the same profile, so this window left it. |
| `closed`, `not_found` | The screen has closed. |
| `kicked` | You were removed from the screen. |
| `banned` | You're banned from this screen. |
| `full` | The screen is full. |
| `update_required` | This version of Kino is too old for the theatre. Download the latest version. |
| other | You left the screen ({reason}). |

**In a screen (0.4.0, C-19.1):** non-fatal errors go through `ErrorText.Describe(code, message)`
(`kino-enhanced-windows/src/Kino.Core/ErrorText.cs`; unit `ErrorTextTests`), also used for join refusals that carry a
code (`FriendlyError`):

| Code | Text |
|---|---|
| `rate_limited` | the theatre's message as a sentence (first letter upper-cased, a full stop added unless it ends in `.`, `!`, `?` or `)`), e.g. `Slow down a little.`; empty: `Too many attempts. Try again in a minute.` |
| `forbidden` | `you don't have permission: <key>` → `You don't have permission to do that (<label>).` with the key's label from the permission catalogue (`Send GIFs`, `Seek`…), or without the brackets for a key Windows doesn't know; any other message as a sentence (`You are muted in this screen.`); empty: `You don't have permission to do that.` |
| anything else | the message as a sentence, or the code when there is no message |

Before 0.4.0 the message was shown exactly as sent, in lower case and with no full stop.

---

## 14. Reconnecting indicator

When the socket drops without a final rejection, playback continues on the last anchor. The client then rejoins with the same token. It tries after 300 ms, 1 s, 2 s, 3 s, then every 5 s, for up to 60 s. It stops at once on a real rejection (an error code) (`kino-enhanced-web/src/core/session.ts:291-326`; `kino-enhanced-windows/src/Kino.Core/ScreenSession.cs:251-288`). The web also checks `/resolve/<code>` after a failed attempt, because browsers hide a refused upgrade's status. If the screen is gone, it ends with `closed`.

| | Web | Windows |
|---|---|---|
| Own indicator | **"Reconnecting…"** in the warning colour, at the end of the top bar's screen line, after the theatre name (`ScreenView.tsx:520`, `styles.css:401-403`) | 0.4.0 (C-19.3): **"Reconnecting…"** (`SystemFillColorCautionBrush` of the always-dark bar) at the end of the room pill, after the theatre name, with the pill's dot amber (`MainWindow.Chrome.cs:139-145`); **"Reconnecting… (playback continues)"** in the top bar's status text (`MainWindow.xaml.cs:296-301`); and the same line over the video in the sync overlay, shown even with the sync details off (title "Reconnecting…" with them on), set again on every sync tick so nothing overwrites it (`MainWindow.xaml.cs:338-345`). The overlay is a windowed popup over the video, and the pill is in the fullscreen top bar, so both show in fullscreen. Before 0.4.0 the overlay title was set once and the next tick overwrote it |
| Cleared | when the welcome arrives | on `Reconnected` (and on the next tick for the overlay) (`MainWindow.xaml.cs:198-199`, `:296-301`) |
| Others see | the viewer stays in the list with the detail "reconnecting…" (web `Viewers.tsx:180-183`; Windows `ViewerRow.cs:52`) for up to 60 s, then "{name} left" | the same |
| Gave up | lobby message "The connection to the screen dropped and couldn't be restored within a minute." (`describeError`, `common.tsx:46`) | lobby message "The connection to the screen dropped and couldn't be restored within a minute." |

---

## 14a. Android (2026-12-08)

`kino-enhanced-android/app/src/main/kotlin/me/sriharan/kino/ui/screen/ChatUi.kt`, `ChatModel.kt`, `ChatOverlay.kt`;
rules in `core/src/main/kotlin/me/sriharan/kino/core/chat/` (`ChatRules.kt`, `GiphyClient.kt`, `ChatQuiet.kt`). The same
rules and limits as Windows and the web, with these Android specifics:

- **List:** name and time headers (24- or 12-hour as the phone is set); a message from the same sender within 120 s
  has no header (as Windows); system lines centred, italic, with a time (as the web). GIFs animate (Coil 3), fit
  220 × 180 and are never enlarged; one from a host not on the allow-list reads `(a GIF from a host Kino doesn't
  show)`. Empty: `No messages yet. Say hello!`. The list follows new messages only while it is at the bottom.
- **Input:** 500 characters, cleaned as the theatre does; `n left` after 400; a message that is only a GIF link is
  sent as a GIF. Muted or without permission the controls are disabled (the web's way), with `You are muted in this
  screen.` / `You can't chat in this screen.`. No Enter-to-send: the box takes new lines; Send sends.
- **Reactions:** the 8 as a bar between the list and the input; received ones rise 40 dp and fade over 3 s, at most 6,
  with the sender's name; with Android's "Remove animations" they fade without rising (as Windows). Placed as on
  Windows (centre at 8–78% of the width), 12 dp above the video's bottom, left of the pop-ups when there is room
  (right of them before 0.4.2, when the pop-ups were at the bottom left); they
  draw over the pop-ups where both meet (the narrow portrait video).
- **Pop-ups** (the bubble of §7.4, since 2026-12-08; `ChatOverlay.kt` `Pop`, colours `core/chat/ChatColors.kt`): while
  the chat isn't in view (another tab, or fullscreen with the chat panel closed): bottom right of the video, 16 dp in,
  right-aligned (0.4.2; bottom left, 12 dp in, before), at most min(320 dp, 80 % of the video's width); in fullscreen
  the outline and pulsing ring (0.4.2; the screen glow of §7.3 replaces it), at most 3, 6 s (8 s for a GIF); lifted by the fullscreen bottom bar's
  height while it shows, and kept below the top bar (72 dp) then. A stack taller than the video grows upwards and loses
  the oldest at the top, so the newest always shows. The Chat tab shows the unread count (`99+` above 99).
  **Tap** a bubble: the Chat tab, or in fullscreen the chat panel (fullscreen stays); this clears the pop-ups and the
  count. **Long-press**: a menu with `Mute pop-ups from <name>` (a phone has no hover, so no button on the bubble).
  TalkBack reads `<name>: <message>` or `<name> sent a GIF`, with the actions `Open the chat` and the mute.
- **Typing** (owner report 2026-12-08): the screen is edge to edge; its bottom is padded by the navigation bar or the
  keyboard, whichever is taller (`ScreenUi.kt` `BottomInsets`, the player alone too). While the keyboard is up on the
  Chat tab, the top line, the controls, the notices and the tab row are hidden: the video stays at the top, the list
  shrinks and scrolls to the newest message, and the input sits right above the keyboard.
- **Fullscreen chat panel:** a Chat button in the fullscreen controls (before fullscreen's own; the chat icon with the
  unread badge, `Chat` / `Chat, n unread`) opens a panel on the right: min(360 dp, 45 % of the width), the surface
  colour (flat), `Chat` and a close button (`Close the chat`) above the Chat tab itself (messages, reactions, input).
  The video keeps the rest. The chat counts as in view while the panel is open; pop-ups show while it is closed. With
  the keyboard up only the panel's input moves up (its bottom is padded by the keyboard). Compose sets
  `IME_FLAG_NO_FULLSCREEN` on every text field, so a landscape keyboard never covers the panel with its own text box.
- **Mute or hide, only for you:** long-press a message, or the viewer's sheet (`Only for you`): `Mute chat pop-ups`
  and `Hide their chat` as toggles; badges `pop-ups muted` / `chat hidden` in the viewers list; `n message(s) from
  people you hid.` with **Show them**. Stored in SharedPreferences `kino_chat`, key `chatQuiet` (Windows' JSON shape),
  at most 200 screens; per profile (`kino_chat.<profile>` for a profile other than the default, C-3.9).
- **GIFs:** Kino's own GIPHY key, built in (`BuildConfig.GIPHY_API_KEY`, [§5.1](#51-how-it-works)); no key setting, and
  a key saved before 2026-12-08 (`kino_chat` / `giphyApiKey`) is deleted. No GIF button without a built-in key. Search
  350 ms after typing stops, trending when empty, 3 columns, `Powered by GIPHY`. Calls use the app's OkHttp client
  (10 s).
- **In-chat notice:** an error within 3 s of a chat action shows in red for 4 s; a rate limit reads `Slow down a
  little.`; other theatre texts become a sentence.
- **Notices** (C-19.4, 2026-12-09; rules `core/.../NoticeStack.kt`, unit-tested; `ScreenController.kt` `showNotice`,
  `ScreenUi.kt` `Notices`), Windows' toast rules: a timed notice stays **6 s**; a sticky one (a codec the device can't
  decode, a picked file whose length differs from the host's) stays until **Dismiss** or until another item becomes
  current; at most **3** (a 4th removes the oldest); the same text again replaces the old one and restarts its time;
  all are cleared on leaving. Every theatre `error` in the screen that doesn't end it (all but `closed`, `kicked`,
  `banned`, `full`, `wrong_password`, `update_required`) is a timed notice in plain words (0.4.1, C-19.1: `core/.../ErrorText.kt`, a port of Windows'
  `ErrorText.Describe`, §13.3): `rate_limited` reads `Slow down a little.` (name changes, chat, reactions), a missing
  permission is named (`You don't have permission to do that (Seek).`), anything else is the theatre's message as a
  sentence; the chat's red line and an open page's error line show as well (the web shows its toast
  as well as the in-chat notice). The other notices: adding and matching files (`Matched n of m items.`, `Already on
  the playlist.`, `Added n; k already on the playlist.`, `No media files in that folder.`), a failed add or link,
  diagnostics saved or not. Work in progress (`Reading i of n: <file>`, `Looking up the YouTube video…`) is a line of
  its own above them, not a notice. Where: in portrait under the controls (above the tabs), full width; in fullscreen
  over the video, bottom right, 16 dp in, at most 320 dp wide, 16 dp above the bottom bar while it shows (12 dp before
  0.4.2), above the chat pop-ups or left of them (§7.6). Flat
  `secondaryContainer`, radius 12 dp, a polite live region for TalkBack. Errors that stop the video (`Can't play
  here`) stay in the video area until resolved (§9.2 of [[Reference-Playlist-and-Media]]).

## 15. Differences from the spec

This compares [[docs]] with the code. **Spec updated 2026-12-09 (C-0.10):** items 7 (anyone with `playback.toggle`
can resume anyway, §14.10) and 8 (§19.3 lists every implemented message) are resolved.

1. **§18 GIFs:** there is **no GIF search proxy** in the theatre. Windows and Android search GIPHY directly with Kino's built-in key; the web asks its own Worker (`/api/gifs`), which holds the key ([§5.1](#51-how-it-works)).
2. **§18 Reactions:** "optionally floating over the video". Reactions always float. Neither client has an option to turn them off. The spec doesn't give the 10 per 5 s reaction limit (`kino/theatre/src/chat.ts:9`) or the cap of 6 on screen.
3. **§18 Permissions:** "Chat-muted viewers can't send". Chat-muted viewers also can't send GIFs or react (`kino/theatre/src/screen.ts:483`, `:511`).
4. **§18 System messages:** the spec lists "joins, leaves, role changes, host handover, item changes, subtitle shares". The theatre also posts kicks, bans, co-host changes, acting host, "The host is back", hold start and release, and ready-check results (§11).
5. **§18 Pop-ups:** "a closed panel" applies only to Windows. The web side panel can't be closed. On Windows, pop-ups don't show on the Roles or Screen settings pages.
6. **§14.14 Ready check:** "Every viewer sees a prompt with ✅ Ready / ❌ Not yet. The host sees a live tally." Everyone sees the tally on both clients. The web buttons are "Ready" / "Not yet" with no emoji. The starter counts as ready at once. There is no separate "start" action: the host just presses play.
7. **§14.10 Wait for everyone:** "The host or Acting Host can override". Anyone with `playback.toggle` can override, by **Resume anyway** or by pressing play. Pause also ends a hold. The 10 s cooldown applies only after a hold that ended by itself.
8. **§19.3** still lists chat, reactions, ready checks and system messages as "Planned". They are implemented. The theatre also has `chat.gif`, `hold.release`, `status` and `hold`, which §19.3 doesn't list (known, `kino/ROADMAP.md:2564`).
9. **Roadmap C-23.7.9** asks for a counter "shown from 450" and a new-message pill. The web counter shows from 401 characters ("> 400"). Windows has no counter. Neither has a pill.

---

## 16. Known inconsistencies and likely bugs

The first group are likely bugs.

1. **Windows ready countdown rounds instead of rounding up.** It formats the seconds left with `0`, so 4.4 s shows as 4 s; the web uses `ceil` (`MainWindow.Notices.cs:64`, `:72`; `Ready.tsx:44`). Both now count on theatre time.
2. **Windows: a GIF message whose URL can't be parsed** pops up as a text card with an empty line (`MainWindow.Chat.cs:265`, `:297`), and shows as an empty row in the chat (`ChatRow.cs:21-30`). The web shows "sent a GIF" and "(a GIF from a host Kino doesn't show)". The theatre validates URLs, so this only happens with a bad theatre.
3. **Both clients toast the theatre's raw lower-case message** for most errors, e.g. "slow down a little". The web adds "Slow down a little." in the chat.

The second group are design differences between the clients, not bugs:

4. Windows can't type newlines; the web can (Shift+Enter).
5. Windows always scrolls to the newest message; the web keeps the reader's place when scrolled up.
6. Windows doesn't show times on system messages and groups messages sent within 120 s; the web shows a time on every message and doesn't group.
7. Windows hides the GIF and reaction controls without permission; the web disables them and says why.
8. Windows lets a new ready check replace an open one (the button is never disabled); the web disables the button while a check is open.
9. The web keeps mute/hide choices for any number of screens and shares them between `?profile=` profiles. Windows evicts past 200 screens and keeps them per profile.

Fixed on 2026-12-03:

- Windows GIF titles the theatre rejects: titles are trimmed and cut to 100, and only allowed hosts are offered (§5.1).
- Windows old ready-check result shown for ever (or again after a reconnect): a result shows only for a check seen open, once (§9.3).
- Windows ready tally counted people who left: it counts connected viewers only (§9.3).
- Windows ready countdown on the PC's clock: it uses the synced theatre clock (§9.3).
- Web reactions under the fullscreen bottom bar: they start at `bottom: 108px` while the bars show (§6.3).
- Web toasts allowed 4: now 3 (§12.1).
- Web raw reason after a failed reconnect: it shows the Windows sentence (§13.2).
- Comments saying pop-ups are "bottom left": both now say bottom right (`ScreenView.tsx:169`, `MainWindow.Chat.cs:237`).

### Not determined from the code

- How a WinUI `Border` with `CornerRadius` 10 clips a GIF pop-up's image on Windows (rounded or square corners). Only a run on a real machine would show it.
- The exact rise in pixels of a web reaction, because it depends on the font's rendered height (55 % of the element, about 30 px at the default font size).
