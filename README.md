# FALCONE

A real-time chat app: one-to-one messages, group rooms, a friend system, and Gemini answers inside any chat when you tag it. Built on Bun's own HTTP and WebSocket server, with no Express or Socket.IO.

## What it does

- **Live messaging:** messages, typing indicators and room events go over one WebSocket per user. The server publishes to per-user and per-room topics.
- **Rooms:** create rooms, invite people or ask to join, and chat in the room.
- **Friends and message requests:** a first message to a stranger becomes a request they accept or reject, like Instagram. Also accept or reject friend requests, unfriend, block and unblock.
- **Chat features:** read receipts, emoji reactions, online status, and user search.
- **AI in the chat:** start a message with `@gemini` (or open the Gemini chat) and the reply appears in the conversation, written as short Markdown.
- **Accounts:** Better Auth handles email and password sign-up and Google sign-in.

## Stack

| Layer | Tech |
|---|---|
| Server | Bun (`Bun.serve` with native WebSockets), TypeScript |
| Database | SQLite through `bun:sqlite` |
| Auth | Better Auth (email and password, Google) |
| AI | Gemini via `@google/genai` |
| Client | React 19, Vite, Tailwind CSS v4, react-markdown |

## Run it locally

```bash
cd server && bun install
# server/.env: BETTER_AUTH_SECRET, GEMINI_API_KEY, GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET
bun run dev

cd ../client && npm install && npm run dev
```

The data model and API are written up in [`PRD.md`](PRD.md).

## Next

`src/server.ts` is one long route file. Next step is splitting it into route modules, starting with `chat/` and `friends/`.
