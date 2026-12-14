# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm install` then `npm start` — runs `node server.js` on `PORT` (default 8787); open http://localhost:8787 (`localhost` is a secure context, so screen capture works without HTTPS).
- There is no build step, linter, or test suite. The frontend is served as static files from `public/`.
- `GET /healthz` returns `{"status":"ok"}`; `GET /qr?text=` returns a QR SVG.

## Architecture

Piik-lite is a self-hosted screen-share + chat app: one host shares their screen, 2–5 viewers watch via an invite link. Media is pure WebRTC P2P (host → each viewer); the server never sees media.

- `server.js` (Express + `ws`): signaling and chat only. Rooms live in memory (`roomId -> { host, viewers, password, quality, paused, recording, banned, muted, approval, pending, tokens }`) and are deleted when the host disconnects. No accounts, no database, no chat history. All messages are JSON over a single WebSocket, dispatched by a `switch (msg.type)` — offer/answer/ice are relayed between host and a specific viewer; chat/reaction are broadcast. Host-only actions (quality, presentation/pause, recording, kick, mute, set-password, set-approval, decide) are enforced server-side; reactions are allowlisted and rate-limited.
- `public/app.js` (single ~1300-line client, no framework/bundler), `index.html`, `style.css`: both the host and viewer UIs. Adding a new message type means touching both the `server.js` switch and the client's message handler.
- Moderation (kick/mute/ban) matches on case-insensitive display name, so it is intentionally a soft control.
- Only `PORT` is read from env; invite links are built from the browser's own `location`, so the host must open the public URL, not `localhost`.
- No TURN server — only public STUN; restrictive NATs may fail to connect.

## Deployment

`piik-lite.service` (systemd; hardcodes `User=ubuntu` and `/home/ubuntu/piik-lite`) runs the Node server, and `Caddyfile` terminates HTTPS and proxies HTTP + WebSocket to `127.0.0.1:8787`. HTTPS is mandatory in production because `getDisplayMedia` refuses insecure origins. README.md has the full Oracle Cloud + DuckDNS walkthrough; `docs/intent/piik-lite.md` states scope (max ~5 viewers, no SFU, no accounts, $0 hosting).
