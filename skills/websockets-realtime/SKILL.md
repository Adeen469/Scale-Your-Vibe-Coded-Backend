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

## Socket.io vs raw WebSocket

- Use raw WebSockets when the client and server are both under your control, the protocol is simple, and you want the smallest overhead, because raw WebSocket has no extra framing, no fallback layer, and no dependency to keep updated.
- Use Socket.io (or an equivalent library) when clients are browsers behind flaky networks, corporate proxies, or old load balancers, because it falls back to HTTP long polling when the WebSocket upgrade is blocked, and it reconnects automatically.
- Use Socket.io when you need rooms, namespaces, acknowledgements, and broadcast helpers built in, because re-implementing those on raw WebSockets is a week of bugs you do not need.
- Use raw WebSockets when you need a non-JavaScript client, a strict protocol, or sub-millisecond overhead control, because Socket.io speaks its own protocol on top of WebSocket and a plain client cannot talk to it without a Socket.io client library.
- Remember the fallback cost: Socket.io long polling holds one HTTP request open per client and sends a heartbeat every 25 seconds, so a polling client costs roughly 2-3x the server CPU of a WebSocket client at the same message rate.
- Remember the room semantics difference: Socket.io rooms are server-side sets, so `socket.join("chat:42")` then `io.to("chat:42").emit(...)` reaches only that room; raw WebSockets have no rooms, so you keep your own `Map<roomId, Set<socket>>` and broadcast by iterating it.
- Never mix the two on the same endpoint, because a Socket.io client sends a handshake the raw server rejects, and a raw client cannot parse Socket.io packets.

```javascript
// Raw WebSocket server (Node, ws package) — rooms kept in a plain Map
import { WebSocketServer } from "ws";
const rooms = new Map(); // roomId -> Set<socket>
const wss = new WebSocketServer({ port: 8080 });
wss.on("connection", (socket, req) => {
  const user = authenticate(req); // throws 401 if the token is invalid
  socket.on("message", (raw) => {
    const msg = JSON.parse(raw);
    if (msg.type === "join") {
      if (!canJoin(user, msg.room)) return socket.close(4403, "forbidden");
      if (!rooms.has(msg.room)) rooms.set(msg.room, new Set());
      rooms.get(msg.room).add(socket);
      socket.room = msg.room;
    }
    if (msg.type === "chat") {
      const out = JSON.stringify({ type: "message.created", seq: nextSeq(msg.room), data: msg.data });
      for (const s of rooms.get(socket.room) ?? []) s.send(out);
    }
  });
  socket.on("close", () => rooms.get(socket.room)?.delete(socket));
});
```

```javascript
// Socket.io server — rooms, auth, and acks built in
import { Server } from "socket.io";
const io = new Server(3000, { cors: { origin: "https://app.example.com" } });
io.use((socket, next) => { // auth runs before the connection is accepted
  const user = verifyToken(socket.handshake.auth.token);
  if (!user) return next(new Error("unauthorized"));
  socket.data.user = user; next();
});
io.on("connection", (socket) => {
  socket.on("join", async (room, ack) => {
    if (!await canJoin(socket.data.user, room)) return ack({ ok: false, error: "forbidden" });
    await socket.join(room);
    ack({ ok: true });
  });
  socket.on("chat", (msg, ack) => {
    io.to(msg.room).emit("message.created", { seq: nextSeq(msg.room), data: msg.data });
    ack({ ok: true }); // sender knows the server received it
  });
});
```

## Scaling numbers

- Budget 50-100 KB of server memory per idle connection, because each socket holds buffers, timers, and room membership; 10,000 idle connections need 500 MB-1 GB of RAM before a single message is sent.
- Budget 10,000-50,000 concurrent connections per single server, because a tuned Node.js server holds about 10,000-20,000, Go or Rust holds 50,000+, and the limit is usually file descriptors and memory, not CPU.
- Raise the file-descriptor limit before load testing, because the default 1,024 open files caps a server at about 1,000 connections; set `ulimit -n 65535` or higher.
- Use a Redis adapter (Socket.io Redis adapter, or Redis pub/sub you wire yourself) once there is more than one server, because a message published on server A must reach the client connected to server B, and the adapter is the bus that carries it.
- Enable sticky sessions at the load balancer when using the Socket.io Redis adapter with polling fallback, because a polling client must hit the same server for the handshake and the upgrade; with pure WebSocket transport, sticky sessions are not needed.
- Set the Redis adapter channel prefix per environment (`prod:`, `staging:`), because a staging server publishing into the production channel broadcasts test messages to real users.
- Expect Redis pub/sub to add 1-5 ms of latency per broadcast, and budget Redis for the peak fan-out: 10,000 messages per second across 10 servers means 10,000 publishes and 100,000 deliveries.
- Load-test with real idle connections plus a message rate, because a test with 10,000 connections sending nothing proves nothing about the 1,000 messages per second the real system sends.

## Message ordering, gap detection, dedupe

- Give every message in a room a monotonically increasing sequence number, because TCP ordering only holds per connection, and a client that reconnects to a different server can receive messages out of order.
- Store the last 100-1,000 messages per room in Redis (a list, capped with `LTRIM`), because a reconnecting client asks for everything after its last-seen sequence number and the server must have it to replay.
- Detect a gap on the client: if the last received sequence is 41 and the next message is 44, request a replay from 42, because silently skipping 42 and 43 loses messages the user never sees.
- Dedupe by message ID on the client, because a replay after reconnect can deliver a message the client already has; keep a set of the last 1,000 message IDs and drop duplicates.
- Send an acknowledgement for messages the client sends, because a message sent during a network drop is lost unless the client retries it after reconnecting with the same client-generated ID, and the server dedupes by that ID.

```javascript
// Server: sequence numbers + replay buffer in Redis
const seq = await redis.incr(`room:${room}:seq`); // 1, 2, 3, ... per room
const msg = { id: crypto.randomUUID(), seq, type: "message.created", data };
await redis.rpush(`room:${room}:log`, JSON.stringify(msg));
await redis.ltrim(`room:${room}:log`, -500, -1); // keep the last 500
io.to(room).emit("message.created", msg);

// Client: gap detection, replay request, dedupe
let lastSeq = 0; const seen = new Set();
socket.on("message.created", (msg) => {
  if (seen.has(msg.id)) return; // duplicate from a replay
  seen.add(msg.id);
  if (msg.seq !== lastSeq + 1) socket.emit("replay", { from: lastSeq + 1 }); // gap
  lastSeq = Math.max(lastSeq, msg.seq);
  render(msg);
});
socket.on("replay", (msgs) => msgs.forEach((m) => { if (!seen.has(m.id)) { seen.add(m.id); render(m); } }));
```

## Heartbeat and reconnect timings

- Send a ping every 25 seconds and close the connection if no pong arrives within 60 seconds, because a dead connection that is never closed holds memory and a room slot forever.
- Use the library defaults as a starting point and tune only with data: Socket.io pings every 25 seconds with a 20-second timeout by default; raise the timeout to 60 seconds on mobile networks, because a 20-second timeout drops clients on a slow train.
- Reconnect with exponential backoff capped at 30 seconds: wait 1s, 2s, 4s, 8s, 16s, then 30s, because an instant retry from 10,000 clients at once is a reconnect storm that takes the server down.
- Add jitter of up to 50% to the backoff, because 10,000 clients retrying at exactly 8 seconds is still a storm.
- Stop retrying after 5 minutes and show a "Reconnect" button, because a client retrying forever burns battery and hides the fact that the server is down.
- On reconnect, re-authenticate with a fresh token, because the old token may have expired while the client was offline, and a stale token fails the handshake.
- Resume with the last-seen message ID or sequence number in the handshake, because the server replays only what the client missed.

```javascript
// Client reconnect: backoff with jitter, max 30s, give up after 5 minutes
let attempt = 0; const started = Date.now();
function connect() {
  const socket = io("https://api.example.com", { auth: { token: freshToken() } });
  socket.on("disconnect", () => {
    if (Date.now() - started > 5 * 60 * 1000) { showReconnectButton(); return; }
    const delay = Math.min(1000 * 2 ** attempt, 30000) * (1 + Math.random() * 0.5);
    attempt++;
    setTimeout(connect, delay);
  });
  socket.on("connect", () => { attempt = 0; socket.emit("resume", { lastSeq }); });
}
```

## Auth on the socket handshake

- Authenticate during the handshake, before the socket is accepted, because a connection accepted first and checked later has already received the first broadcast.
- Pass the token in the handshake auth payload or an `Authorization` header, never in the URL query string, because URLs are logged by proxies and load balancers, and a token in a log is a leaked token.
- Verify the token the same way the REST API does, meaning the same secret, the same expiry, and the same revocation check, because a socket token that skips revocation stays valid after logout.
- Reject with a 401-style error and close the connection when auth fails, because a socket that stays open unauthenticated is an open door.
- Re-check the token on room join, not just on connect, because a user who could connect yesterday may have lost access to that room today.
- Rotate short-lived tokens (15-minute expiry) and refresh them over the existing socket or a REST call, because a long-lived socket token is a long-lived credential.

```javascript
// Node: verify a JWT in the handshake, same secret as the REST API
import jwt from "jsonwebtoken";
io.use((socket, next) => {
  try {
    const token = socket.handshake.auth.token; // never socket.handshake.query.token
    socket.data.user = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ["EdDSA"] });
    next();
  } catch { next(new Error("unauthorized")); }
});
```

## Worked example: live chat room end to end

- Build a chat room for 5,000 concurrent users across 3 servers, because that is the size where one server stops being enough and the Redis adapter starts earning its place.
- Put Socket.io behind an NGINX load balancer with sticky sessions, because the polling fallback needs them, and set `proxy_read_timeout 60s` so the balancer does not kill an idle socket.
- Run a Redis instance for the adapter and the replay buffer, and budget 100 MB of Redis memory for 5,000 users at 500 messages per room.
- Authenticate the handshake with a 15-minute JWT, check `canJoin(user, room)` on every `join`, and reject with an ack error, because the room name in the event is not proof of access.
- Assign sequence numbers per room from Redis, keep the last 500 messages per room, and replay on reconnect from the client's last-seen sequence, because a user on a train drops and rejoins constantly.
- Set ping 25s, timeout 60s, backoff 1s doubling to 30s with jitter, and give up after 5 minutes with a Reconnect button, because those numbers survive real mobile networks.
- Load-test with 5,000 idle connections plus 100 messages per second, and watch memory: at 50-100 KB per connection the 3 servers need 250-500 MB just for idle sockets, so size them at 2 GB RAM each.
- Measure the result: p95 message delivery under 200 ms within one server, under 250 ms across servers through Redis, and zero lost messages in a 10-minute reconnect chaos test.

## Pass/fail checklist

- [ ] Handshake rejects unauthenticated clients before any event is sent.
- [ ] Every room join checks permission, and a forbidden join returns an error, not silence.
- [ ] Sequence numbers are monotonic per room, and a gap triggers a replay request.
- [ ] Reconnect replays missed messages and dedupes by message ID.
- [ ] Ping 25s, timeout 60s, backoff 1s doubling to a 30s cap with jitter, give up after 5 minutes.
- [ ] Redis adapter is configured when there is more than one server, and staging and production use different channel prefixes.
- [ ] Load test holds the target concurrent connections at 50-100 KB each without running out of memory or file descriptors.
- [ ] No token appears in a URL query string, a log line, or an error message.

## Report the realtime

- List every event with its name, its shape, and its permission check.
- List the transport, the scaling setup, and the reconnection behaviour.
- List the load-test result for concurrent connections.
- End with a verdict, meaning the realtime is correct and scalable, or the list of gaps.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
