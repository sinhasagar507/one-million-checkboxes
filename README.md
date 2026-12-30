# 1,000,000 Checkboxes

**[Watch the demo (1:26)](demo/demo.mp4)** | **[Live site](https://one-million-checkboxes-0zzk.onrender.com)**

One million checkboxes shared by everyone, synced live over **Socket.IO**. State is a Redis bitmap, so the app can run on several servers.

## Architecture

```
 Browser A --- Server 1 ---+          +--- Server 2 --- Browser B
                           |          |
                           +-- Redis -+
              bitmap        checkbox state (125,000 bytes)
              pub/sub       relays broadcasts between servers
              rl:* keys     rate-limit counts shared by all servers
```

| File | Job |
|---|---|
| `server.js` | Creates and connects everything |
| `src/socket.js` | Handles connect, toggle and disconnect |
| `src/auth.js` | Google login and the session cookie |
| `src/rateLimit.js`, `src/state/redisRateLimit.js` | Rate limiter: in memory, or shared in Redis |
| `src/state/memoryStore.js`, `src/state/redisStore.js` | Checkbox state: in memory, or in Redis |
| `src/clientIp.js` | Finds the real client IP behind proxies |
| `public/client.js` | Virtualized grid and live updates |

### What happens on a toggle

1. The browser flips the box at once (optimistic update) and emits `toggle {index, checked}`.
2. The server validates the input, checks login, and checks the rate limit.
3. It saves the bit. Saving comes before broadcasting, because the save can fail.
4. It broadcasts `toggled` to everyone except the sender. The Redis adapter relays it to other servers.
5. It acknowledges the sender. If the answer is no, the browser undoes the flip.

The client sends the **desired value**, not "flip", so two simultaneous clicks resolve as last write wins.

### Events

| Direction | Event | Payload |
|---|---|---|
| Server to client, on connect | `init` | Full bitmap, 125,000 bytes |
| Client to server | `toggle` | `{index, checked}`, acknowledged with `{ok, reason?}` |
| Server to other clients | `toggled` | `{index, checked}` |
| Server to all | `presence` | Number of open connections |

### Design decisions

- **Bitmap:** one bit per box. Bit `i` is in byte `i >> 3` with mask `0x80 >> (i & 7)`, the layout Redis `SETBIT` uses.
- **Atomic rate limiting:** a Lua script increments the count and sets its expiry in one step, so simultaneous requests on different servers cannot both take the last slot.
- **Rate-limit key:** the user ID when signed in, otherwise the IP. Opening more tabs gives no extra quota.
- **Login:** OpenID Connect with PKCE. The session is a signed JWT in an `HttpOnly` cookie, checked during the socket handshake.
- **Virtualized grid:** only rows near the screen exist in the DOM.
- **Early updates:** an update can overtake the snapshot, so the client holds early ones and applies them after `init`.

### Known limits

- The rate limiter uses a fixed window, so a burst across a window edge can reach twice the limit.
- Every toggle is sent to every client. At very large scale, updates should be batched.
- A signed JWT stays valid until it expires (7 days), even after signing out, if someone copied it.

## Run

```bash
npm install
cp .env.example .env
npm run dev              # in memory, http://localhost:3000
```

With Redis and two servers:

```bash
npm run db:up
STATE_BACKEND=redis PORT=3000 npm start
STATE_BACKEND=redis PORT=3001 npm start   # second terminal
npm run spam http://localhost:3000,http://localhost:3001   # third terminal: 5 accepted in total
```

### Google login (optional locally)

1. In Google Cloud Console, create an OAuth client of type **Web application**.
2. Add the redirect URI `http://localhost:3000/auth/callback`.
3. Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `SESSION_SECRET` in `.env`.

While the Google values are empty, login is off and anyone can toggle.

## Test

```bash
npm run db:up            # tests use Redis database 15 and clear it
npm test
```

The tests start real servers and cover sync, validation, rate limits across two servers, persistence, and login against a stand-in for Google.

## Deploy (Render + Upstash)

1. Create an Upstash Redis database and copy its `rediss://` URL.
2. In Render, create a Blueprint from this repository. It reads `render.yaml` and asks for the Redis URL and the Google values.
3. Add `https://<your-app>.onrender.com/auth/callback` to the Google client's redirect URIs.
4. Set `TRUST_PROXY_HOPS` to the number of proxies that append to `X-Forwarded-For`. While it is 0, all visitors share one HTTP quota.

On Render's free plan, the server sleeps after 15 idle minutes and takes about a minute to wake.
