# 01 — Mobile chat sheet + host chat pop-out

Builds on: [`../../intent/piik-lite.md`](../../intent/piik-lite.md) · Repo has no master PLAN.md; this is plan 01.

## Goal
- Phone users can always read and send chat without the video reloading, pausing or resizing.
- A desktop host can read and reply to chat while viewing the shared tab/another app.

## Audit (why it is broken today)
- `style.css` `@media (max-width: 820px)`: `.layout` rows are `minmax(240px,46vh) 1fr`; `.sidebar` stacks the long host panel above `.panel.chat` (`flex:1; min-height:0`), so chat is squeezed to the leftover height, often ~0.
- Chat DOM lives only in `public/index.html` in the main tab; host sharing another tab has no view of it (only `afterAppend`/unread logic in `app.js` ~L996).

## Decisions (already made; do not revisit)
| # | Decision |
| --- | --- |
| P1 | **Mobile layout (<=820px).** Stage stays fixed at the top (`46vh`, never re-parented, so the `<video>` and WebRTC are untouched). Sidebar becomes a bottom sheet area below it with a segmented toggle bar `Controls \| Chat` (new `#sheetTabs`). Only one of host/viewer panel or `.panel.chat` is displayed at a time; the chat pane gets the full remaining height with `100dvh`-based sizing (fallback `vh`). Default tab: Chat for viewers, Controls for host. Desktop (>820px) layout unchanged. |
| P2 | **Unread badge.** Chat tab shows a count of messages received while it is not the active tab (reuse `state.unread` semantics but separate counter `state.sheetUnread`); cleared when Chat tab opens. System lines don't count. |
| P3 | **Pop-out transport.** Host-only button "Pop out chat" (`#popoutBtn`, desktop only, hidden on <=820px and for viewers) opens `window.open('/chat-popout.html','piikchat','popup,width=380,height=560')` from the click handler. Main tab stays the sole WebSocket owner; pop-out talks via `BroadcastChannel('piik-chat')`. **No server.js changes.** |
| P4 | **Channel protocol (JSON).** main→popout: `{k:'log',items:[...]}` (full snapshot, sent on `{k:'hello'}`), `{k:'item',item}` (each new chat/system line), `{k:'status',connected:bool,room:string}`. popout→main: `{k:'hello'}`, `{k:'send',text}`. `item` = `{type:'chat'\|'sys', name, text, ts, mine:bool}`. Main validates `send` (string, trimmed, 1..1000 chars) then calls the existing `wsSend({type:'chat',text})`. |
| P5 | **History.** Main already keeps `state.log` (appended in `appendChat`/`appendSystem`); cap it at 200, dropping oldest. Popout rebuilds from snapshot, so reopening loses nothing. |
| P6 | **Tab title badge.** When `document.hidden` and a chat line from someone else arrives, title becomes `(N) <original>`; reset on `visibilitychange` to visible. Applies to host and viewers. |
| P7 | **Pop-out page.** Static `public/chat-popout.html` (+ small inline script/style, theme via `prefers-color-scheme`, no new dependency): message list, input, send; shows "Main Piik tab closed" and disables input if no `status` heartbeat for 5s (main sends status every 2s). Escapes all text via `textContent`. |
| P8 | **Out of scope.** Document-PiP, desktop notifications, TURN, server changes, viewer pop-out, chat history persistence. |

## Status
- [ ] 01 — Mobile Controls/Chat sheet
- [ ] 02 — Host chat pop-out + tab-title badge

## Dependencies and parallel tracks
| Slice | Prerequisites | Parallel with | Model | Files touched |
| --- | --- | --- | --- | --- |
| 01 | none | none (shares `app.js`, `index.html`, `style.css` with 02) | Sonnet | `public/index.html`, `public/style.css`, `public/app.js` |
| 02 | 01 | none | Sonnet | `public/chat-popout.html`, `public/app.js`, `public/index.html`, `public/style.css` |

**Rules for every slice:** vanilla JS only, no new dependencies, no bundler; keep `app.js` IIFE style; do not touch `server.js`; do not move or re-create `#video`/stage nodes. Run `node --check public/app.js` and manual browser check at 390x844 and 1280x800.

## Acceptance checklist
- [ ] At 390x844, host and viewer can switch Controls/Chat; chat fills remaining height, input visible above keyboard-safe area; video keeps playing across switches.
- [ ] Unread count shows on Chat tab for messages received while on Controls.
- [ ] >820px layout looks identical to before.
- [ ] Host clicks Pop out chat, sees history, receives live messages, and can send one that viewers receive.
- [ ] Closing the main tab shows the offline state in the pop-out; reopening pop-out restores history.
- [ ] Hidden tab shows `(N)` in title and clears on focus.
