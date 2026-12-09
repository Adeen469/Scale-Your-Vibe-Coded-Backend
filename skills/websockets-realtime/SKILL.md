---
name: websockets-realtime
description: >
  Add realtime features to any app in any language or framework:
  WebSockets, Server-Sent Events and polling, when to use each,
  rooms and channels, authentication, scaling with a Redis
  adapter, reconnection and heartbeat, and fallbacks. Covers the
  mistakes vibe-coded apps make most, such as polling every
  second, and no auth on the socket. Use when the user asks for
  live chat, live notifications, live dashboards, or realtime
  collaboration.
---

# WebSockets & Realtime

You add realtime features so users see updates without refreshing the page. A chat message, a notification, or a live dashboard must arrive the moment it happens, so you pick the right transport, you authenticate the connection, and you scale it beyond one server. You work in any language or framework, because the pattern is the same everywhere.

## Rules

- Authenticate the socket connection, because an unauthenticated socket is an open door to live data.
- Authorize every room and channel, because joining a room is not proof of permission to be in it.
- Handle reconnects, because networks drop and the client must resume without losing messages.
- Never trust the client to send valid events, because every event is validated on the server like any API request.
- Pick the simplest transport that works, because a WebSocket for a one-way feed is over-engineering.

## Which transport

- Use WebSockets for two-way realtime, meaning chat, collaboration, and multiplayer, because both sides can send at any time.
- Use Server-Sent Events for one-way server-to-client updates, meaning live feeds, notifications, and progress bars, because it is simpler than a socket and works over plain HTTP.
- Use polling only when realtime is not needed, meaning a refresh every 30 seconds, because polling every second is a denial-of-service on your own server.
- Use long polling only as a fallback, because it holds the request open until there is data, and it is a poor substitute for a real socket.

## Rooms and channels

- Organise connections into rooms or channels, meaning one room per chat, per document, or per user, because a broadcast to everyone is rarely what you want.
- Join a room only after checking permission, because the room name in the URL is not proof of access.
- Send events with a clear name and shape, meaning `{ "type": "message.created", "data": {...} }`, because a consistent event shape is as important as a consistent API shape.
- Never send sensitive data to a room, because everyone in the room receives it.

## Scaling

- Use a Redis adapter or a pub/sub layer when there is more than one server, because a message sent on server A must reach a client connected to server B.
- Use sticky sessions when the framework needs it, because some socket libraries keep connection state in memory.
- Use a managed realtime service for small apps, meaning Pusher, Ably, or Supabase Realtime, because running your own socket cluster is work you do not need yet.
- Load-test the socket layer, because a thousand idle connections cost memory even when nothing is sent.

## Reconnection and heartbeat

- Send a heartbeat every 25 to 30 seconds, because a dead connection must be detected and closed.
- Reconnect with exponential backoff, meaning wait 1 second, then 2, then 4, because a reconnect storm takes the server down.
- Resume with a last-seen message ID, because a client that reconnects must not miss messages sent while it was gone.
- Show the connection state in the UI, because a user must know when they are offline.

## Report the realtime

- List every event with its name, its shape, and its permission check.
- List the transport, the scaling setup, and the reconnection behaviour.
- List the load-test result for concurrent connections.
- End with a verdict, meaning the realtime is correct and scalable, or the list of gaps.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
