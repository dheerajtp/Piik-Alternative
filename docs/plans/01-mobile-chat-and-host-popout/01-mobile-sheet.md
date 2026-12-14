# 01/01 — Mobile Controls/Chat sheet

Plan folder: [`00-README.md`](00-README.md) · Model: Sonnet · Prerequisites: none · Parallel with: none

## Decisions you need
P1 (layout), P2 (unread) — run `grep -E '^\| (P1|P2) ' 00-README.md`.

## Read first
- `public/style.css`: `.layout` (~L297), `.sidebar`/`.panel`/`.panel.chat` (~L551-575), the `@media (max-width: 820px)` block (~L897).
- `public/index.html`: `<aside class="sidebar">` (L145) holding `#sharePanel`, `#viewerPanel`, `.panel.chat`.
- `public/app.js`: `state` object (~L85), `afterAppend`/`updateChatNew` (~L996-1014), where `sharePanel` is shown (~L251) and `viewerPanel` shown (~L773).

## Scope (files you own)
`public/index.html`, `public/style.css`, `public/app.js`

## Tasks
1. **Markup.** Inside `<aside class="sidebar">`, before `#sharePanel`, add `<div id="sheetTabs" class="sheet-tabs" role="tablist">` with two buttons `#tabControls` ("Controls") and `#tabChat` ("Chat" + `<span id="tabChatBadge" class="badge hidden"></span>`), each `role="tab"` with `aria-selected`. Hidden by default on desktop via CSS (`display:none`).
2. **CSS (<=820px only).** `.layout` rows: `auto 1fr` with stage `height:46dvh` (add `vh` fallback line first); `.layout` and `.sidebar` `min-height:0`; `.sheet-tabs` visible as a two-button segmented bar. Add `data-sheet="controls|chat"` on `.sidebar`: when `chat`, hide `#sharePanel` and `#viewerPanel`; when `controls`, hide `.panel.chat`. Visible pane `flex:1; min-height:0; overflow-y:auto` (chat's `#messages` keeps its own scroll). Add `padding-bottom: env(safe-area-inset-bottom)` to `.chat-form`. >820px: no change, all panels shown as today.
3. **JS.** `setSheet(which)` sets `sidebar.dataset.sheet`, updates `aria-selected`, and when `chat`: scroll `#messages` to bottom, set `state.chatPinned=true`, `state.sheetUnread=0`, refresh badge. Default: `controls` when role is host (call after `sharePanel` is shown), `chat` for viewers (call after `viewerPanel` is shown). Wire tab clicks. Use `matchMedia('(max-width: 820px)')` only to avoid needless work; the CSS gates behaviour.
4. **Unread.** Add `state.sheetUnread: 0`. In `appendChat` path (via `afterAppend(true)`): if `sidebar.dataset.sheet==='controls'` increment and show `#tabChatBadge` (`textContent` = count, cap "9+"). System lines must not count.
5. Do not move or recreate `#stage`/`#video`; no `server.js` change.

## Done when
- `node --check public/app.js` passes.
- Browser at 390x844 (host and viewer): tabs switch; chat pane fills all height under the video; video keeps playing/ same element across switches; badge increments while on Controls and clears on opening Chat.
- At 1280x800 the layout is visually unchanged and `#sheetTabs` is not visible.
- Append `## Result`.

## Result
Changed `public/index.html` (sheetTabs, `data-sheet` on sidebar), `public/style.css` (hidden tabs by default; <=820px segmented bar, stage 46dvh with vh fallback, pane switching, safe-area padding), `public/app.js` (`state.sheetUnread`, `setSheet`, badge, unread counted in `afterAppend` for chat only; host defaults to controls, viewer to chat).
Checks: `node --check public/app.js` PASS. Browser checks (390x844, 1280x800) NOT RUN (no browser here).
Note: sheetUnread also increments on desktop for host (tabs/badge hidden there; harmless).
