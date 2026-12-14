# 01/02 — Host chat pop-out + tab-title badge

Plan folder: [`00-README.md`](00-README.md) · Model: Sonnet · Prerequisites: 01/01 · Parallel with: none

## Decisions you need
P3 (transport), P4 (protocol), P5 (history), P6 (title badge), P7 (pop-out page) — run `grep -E '^\| (P3|P4|P5|P6|P7) ' 00-README.md`.

## Read first
- `public/app.js`: `state.log` (already exists; pushed in `appendChat` ~L1016 and `appendSystem` ~L1038, currently uncapped), `wsSend` (L131), `state.role`/`state.name` assignment (~L211, ~L412), `renderMessageBody`/`colorFor` helpers (reuse logic idea, do not import).
- `public/index.html`: `.chat-head` (L208) where the pop-out button goes; `<title>`.
- `public/style.css`: `.icon-link` style for the header button.

## Scope (files you own)
`public/chat-popout.html` (new), `public/app.js`, `public/index.html`, `public/style.css`

## Tasks
1. **Cap log.** In both `state.log.push` sites, after push `if (state.log.length > 200) state.log.shift();`. Add `mine` to chat entries (`name === state.name && role-matching`; for host, `name==='Host'`).
2. **Channel.** `const chan = 'BroadcastChannel' in window ? new BroadcastChannel('piik-chat') : null;` Implement P4: on `{k:'hello'}` reply `{k:'log', items: state.log mapped to {type:'chat'|'sys', name, text, ts, mine}}`; after each push broadcast `{k:'item', item}`; every 2s while host session is live broadcast `{k:'status', connected: ws open, room: state.roomId}`. On `{k:'send', text}`: only if `state.role==='host'` and ws open, `text=String(text).trim()`, length 1..1000, then `wsSend({type:'chat', text})` (server echoes it back via broadcast, so do not append locally).
3. **Button.** Add `#popoutBtn` ("Pop out") to `.chat-head`, class `icon-link hidden`. Show only when `state.role==='host'` and `BroadcastChannel` exists; CSS hides it at <=820px. Click handler calls `window.open('/chat-popout.html','piikchat','popup,width=380,height=560')` synchronously (popup-blocker safe); if it returns null, `appendSystem('Pop-up blocked — allow pop-ups for this site.')`.
4. **Pop-out page** `public/chat-popout.html`: self-contained (inline CSS/JS), light/dark via `prefers-color-scheme`, `<title>Piik chat</title>`. On load post `{k:'hello'}`; render log/items using `textContent` only (name, time, text; own messages marked); auto-scroll when at bottom; input+Send posts `{k:'send',text}`. If no `status` message in 5s, show banner "Main Piik tab is closed" and disable input; re-enable when status returns with `connected:true`. If `BroadcastChannel` is missing show a short unsupported note.
5. **Title badge (host and viewers).** Store `const baseTitle = document.title`. In the chat path of `afterAppend(true)` (only for messages not sent by me): if `document.hidden`, `state.titleUnread++` and set `document.title = '(N) ' + baseTitle`. On `visibilitychange` to visible reset count and title. Also reset when the pop-out is the active window is not required.

## Done when
- `node --check public/app.js` passes; `chat-popout.html` loads at `/chat-popout.html` with no console errors.
- Manual: host starts sharing, clicks Pop out; window shows existing history, shows new viewer messages live, and a message typed there appears for viewers and in the main chat; closing main tab shows the offline banner; reopening pop-out after more messages restores last 200.
- Hidden tab shows `(N)` and clears on focus; viewer unaffected otherwise.
- Pop-out button not visible for viewers or at <=820px. Append `## Result`.

## Result
Changed `public/app.js` (log cap 200, `mine`, BroadcastChannel hello/log/item/status/send, popout button handler, title badge), `public/index.html` (`#popoutBtn`), `public/style.css` (hidden <=820px), new `public/chat-popout.html`.
Checks: `node --check public/app.js` PASS. Manual browser checks (pop-out flow, offline banner, title badge) NOT RUN (no browser here).
Notes: button is unhidden in `startHost` when BroadcastChannel exists; `send` is ignored unless `state.role==='host'`. Status heartbeat runs every 2s only for host.
