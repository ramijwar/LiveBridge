# LiveBridge

Lightweight PHP real-time communication library. This package is being built in phases for PHP 8.2+ shared hosting.

## Phase 1 status: Core Engine + SQLite

Implemented:
- Automatic SQLite schema initialization and schema version marker.
- WAL mode for file-backed databases, foreign keys and configurable busy timeout.
- Channel-scoped event publishing and retrieval.
- Globally increasing event IDs and cursor-based reads.
- Optional idempotency keys to avoid duplicate publishes.
- Optional event TTL and expired-event cleanup.
- Health information for the SQLite engine.
- Basic executable tests.

The core storage layer is extended by the later SSE, Long Polling, browser client and security phases documented below.

## Requirements

- PHP 8.2 or newer.
- PDO and PDO_SQLite extensions.

No Composer, Node.js, Redis or external service is required for phase 1.

## Quick start

```php
require_once __DIR__ . '/LiveBridge/src/LiveBridge.php';

$live = new LiveBridge([
    'database' => __DIR__ . '/private/livebridge.sqlite',
    'retention' => 86400,
    'busy_timeout' => 5000,
]);

$event = $live->emit('user.15', 'notification', [
    'title' => 'New notification',
    'message' => 'Your task was accepted',
], 'unique-notification-123');

$events = $live->events('user.15', 0, 100);
$lastId = $live->latestEventId('user.15');
$deleted = $live->cleanup();
```

## API

### `new LiveBridge(array $config = [])`

Options:
- `database`: SQLite file path. Defaults to `storage/livebridge.sqlite` inside the package.
- `busy_timeout`: SQLite lock wait in milliseconds. Defaults to `5000`.
- `retention`: default event lifetime in seconds. Defaults to `86400`; use `0` to keep events until manually removed.

### `emit(string $channel, string $eventName, array $payload, ?string $idempotencyKey = null, ?int $ttlSeconds = null): array`

Stores and returns an event. A repeated idempotency key within the same channel returns the original event.

### `events(string $channel, int $afterId = 0, int $limit = 100): array`

Returns unexpired events for the channel with IDs greater than `afterId`. The limit is clamped to 1–500.

### `latestEventId(?string $channel = null): int`

Returns the latest global event ID, or the latest ID in one channel.

### `cleanup(): int`

Deletes expired events and returns the number of deleted rows.

### `health(): array`

Returns SQLite driver, SQLite version, schema version and journal mode.

## Security and deployment notes

- Store the SQLite file outside the public document root whenever possible.
- Do not expose a public event-publishing endpoint without authentication and authorization. Phase 1 intentionally provides a PHP API, not an unauthenticated HTTP endpoint.
- Channel and event names are validated, but channel authorization is not implemented yet; it will be part of the Security phase.
- SQLite WAL creates `-wal` and `-shm` sidecar files. The storage directory must be writable by PHP and must not be web-accessible.
- WAL improves reader/writer coexistence; it does not turn SQLite into a multi-writer database. Keep write transactions short.

## Run tests

```bash
php tests/run.php
```

## License

MIT. See `LICENSE`.

## Phase 2 status: SSE transport

Implemented:
- Bounded SSE streaming endpoint at `public/sse.php`.
- SSE event frames with `id`, `event` and JSON `data` fields.
- Resume cursor from the standard `Last-Event-ID` header (plus optional `lastEventId` query fallback).
- Heartbeat comments and a bounded stream lifetime so shared-hosting PHP workers are periodically released.
- Configurable stream duration, polling interval, heartbeat and batch size.
- Application-provided authorization callback. The endpoint denies access unless `config/sse.php` exists and returns a valid configuration.
- Example configuration at `config/sse.example.php`; copy it to `config/sse.php` and adapt the session check to the host application.

### Configure SSE

1. Copy `config/sse.example.php` to `config/sse.php`.
2. Change the database path to a private writable directory outside the public document root when possible.
3. Adapt the `authorize` callback to your application's authentication and channel permissions.
4. Point the browser's `EventSource` to `public/sse.php?channel=user.15` (use the actual authorized channel).

Example browser usage:

```html
<script>
const source = new EventSource('/LiveBridge/public/sse.php?channel=user.15');
source.addEventListener('notification', (message) => {
    const data = JSON.parse(message.data);
    console.log('Live notification:', data);
});
source.onerror = () => console.warn('SSE disconnected; EventSource will retry automatically.');
</script>
```

Publish from the authenticated PHP application:

```php
$live->emit('user.15', 'notification', [
    'title' => 'New notification',
    'message' => 'Your task was accepted',
]);
```

### SSE operational notes

- SSE is one-way (server to browser). Browser-to-server actions remain normal authenticated HTTP requests.
- The endpoint intentionally ends each stream after at most 25 seconds. Native `EventSource` reconnects automatically and sends `Last-Event-ID` so the stream resumes without replaying already delivered IDs.
- PHP output buffering and reverse-proxy buffering can still prevent immediate delivery on some hosting plans. `X-Accel-Buffering: no` is advisory and not honored by every shared host.
- Each active stream occupies a PHP worker. Do not assume 100 simultaneous streams are supported until tested against the actual hosting worker limits. Long Polling fallback is available through the phase 3 transport and phase 4 browser client.
- `config/sse.php` is intentionally not shipped with permissive defaults. Authorization must be configured by the host application before exposing the endpoint.

Run the transport formatting test without SQLite:

```bash
php tests/sse-format-test.php
```

The full `php tests/run.php` suite additionally requires PDO_SQLite.

## Phase 3 status: Long Polling transport

Implemented:
- Bounded Long Polling transport with configurable maximum wait time.
- Indexed channel/cursor reads through the existing SQLite event store.
- Bounded polling interval and response batch size.
- JSON response envelope containing `events`, `cursor`, `has_more` and `timed_out`.
- `public/poll.php` endpoint with GET-only handling, cache prevention and application-provided authorization.
- Example configuration at `config/polling.example.php`.
- Standalone response-format tests that do not require PDO_SQLite.

### Configure Long Polling

1. Copy `config/polling.example.php` to `config/polling.php`.
2. Set the SQLite database path to the same database used by SSE and the application.
3. Adapt the `authorize` callback to the application's actual login and channel policy.
4. Request `public/poll.php?channel=user.15&after=0`.

Example response:

```json
{
  "events": [{"id": 42, "channel": "user.15", "event": "notification", "payload": {"title": "New notification"}, "created_at": 1760000000, "expires_at": null}],
  "cursor": 42,
  "has_more": false,
  "timed_out": false
}
```

### Long Polling operational notes

- Each request waits for at most `max_wait_ms` (default 15 seconds, hard-capped at 20 seconds).
- Reads are scoped to the requested channel and IDs greater than the supplied cursor.
- An empty timed-out response preserves the cursor; the browser client should immediately issue the next request.
- `has_more` means the returned batch reached its configured limit; fetch the next batch without waiting.
- Long Polling still occupies a PHP worker while waiting. Actual concurrency depends on the hosting provider's PHP worker limits.
- The example authorization policy must be adapted to the host application's session model.

Run standalone response tests:

```bash
php tests/long-polling-format-test.php
```

The full integration test requires PDO_SQLite.


## Phase 4: JavaScript Client

The browser client is provided in `client/livebridge.js` and has no third-party dependencies.

### Browser usage

```html
<script src="/LiveBridge/client/livebridge.js"></script>
<script>
const live = new LiveBridge({
  url: '/LiveBridge/public/',
  channel: 'user.15',
  transport: 'auto',
  reconnect: true
});

live.on('notification', data => {
  console.log(data);
});

live.on('connected', () => console.log('Connected'));
live.on('reconnecting', () => console.log('Reconnecting'));
live.on('disconnected', () => console.log('Disconnected'));
live.connect();
</script>
```

### Client options

| Option | Default | Description |
|---|---|---|
| `url` | required | URL of the directory containing `sse.php` and `poll.php` |
| `channel` | required | Authorized channel name |
| `transport` | `auto` | `auto`, `sse`, or `polling` |
| `reconnect` | `true` | Reconnect after recoverable failures |
| `credentials` | `same-origin` | Fetch credential mode for Long Polling |
| `fallbackAfterErrors` | `2` | Consecutive SSE errors before fallback |
| `retryDelayMs` | `1500` | Initial retry delay |
| `maxRetryDelayMs` | `15000` | Maximum retry delay |
| `initialCursor` | `0` | Initial event cursor |
| `cursorStorage` | `memory` | `memory` or `session` |

### Events

- `connected`: transport is connected and ready.
- `reconnecting`: reconnect or fallback is in progress.
- `disconnected`: client was disconnected.
- `transport`: reports `{ transport: "sse" | "polling" }`.
- `event`: receives a normalized event envelope.
- Any application event name, such as `notification`, receives its payload.
- `error`: client-side transport or parsing error details.

### Important deployment and security notes

- The application must configure both `config/sse.php` and `config/polling.php` with the same database and equivalent authorization policies.
- The example channel `user.15` is illustrative. The server must derive the authenticated user from its own session and authorize the requested channel; never trust a user ID sent by JavaScript.
- `EventSource` sends same-origin cookies automatically. For cross-origin deployments, configure CORS and credential policies deliberately; this client currently uses the native EventSource behavior and should normally be deployed same-origin.
- The cursor is kept in memory by default. `cursorStorage: "session"` opts into `sessionStorage`; do not use persistent browser storage for sensitive multi-account shared-device scenarios.
- SSE fallback is based on repeated `EventSource` errors. A bounded SSE endpoint may close normally and be reconnected by the browser; this is expected behavior.
- Long Polling requests occupy PHP workers while waiting. The client cannot bypass hosting-provider process or concurrent-worker limits.
- The verified source build is `client/livebridge.js`; a minified build is intentionally not shipped until generated and checked in the release pipeline.

## Demo chat and performance probes

See [`examples/performance/README.md`](examples/performance/README.md) for a browser chat demo and four CLI performance/health probes. The chat publisher is `examples/performance/chat-send.php`; it checks the PHP session and CSRF header before publishing. The CLI probes are deliberately bounded and should be run against a test database on the target host.

## Phase 5 — Security and protected publishing

Implemented:
- `src/Security/AccessPolicy.php`: framework-neutral callbacks for subscribe authorization, publish authorization and CSRF verification.
- `src/Security/RateLimiter.php`: shared SQLite fixed-window limiter with an atomic UPSERT, suitable for multiple PHP workers using the same database.
- `public/publish.php`: POST-only JSON event publisher. It requires application callbacks for identity, publish permission and CSRF, caps request bodies at 64 KB, rejects non-JSON requests, and applies a configurable per-identity/per-channel rate limit.
- `config/publish.example.php`: example session-backed configuration. Copy it to `config/publish.php` and adapt the rules; never deploy example credentials or a permissive callback.
- SSE and Long Polling now prefer `authorize_subscribe` while retaining the legacy `authorize` callback for compatibility.
- SSE and Long Polling close the PHP session after authorization and before waiting/streaming. This prevents a long request from holding the session lock and blocking other requests from the same browser session.
- `tests/security-test.php`: tests the callback policy without requiring SQLite.

### Configure protected publishing

1. Copy `config/publish.example.php` to `config/publish.php`.
2. Use the same SQLite path as the main LiveBridge instance.
3. Adapt `authorize_publish`, `verify_csrf` and `identity` to the real application's login/session model. Do not trust a user ID supplied by the request body or query string.
4. Send JSON with `Content-Type: application/json` and the CSRF token in `X-CSRF-Token`.

Example:

```js
await fetch('/LiveBridge/public/publish.php', {
  method: 'POST',
  credentials: 'same-origin',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRF-Token': csrfToken
  },
  body: JSON.stringify({
    channel: 'user.15',
    event: 'notification',
    payload: { title: 'New notification' },
    idempotency_key: crypto.randomUUID()
  })
});
```

The `publish.php` endpoint is not enabled until the application creates `config/publish.php`. Keep the `config` and `storage` directories inaccessible from the public web. The rate limiter stores hashed bucket identifiers, not raw user IDs or IP addresses. Its fixed window is intentionally simple; tune limits to your application's traffic and shared-hosting constraints.

### Security test

```bash
php tests/security-test.php
```

The policy test does not require PDO_SQLite. The SQLite rate limiter, event storage, HTTP session integration and concurrency behavior must be tested on a PHP host with PDO_SQLite enabled. The rate limiter is applied to publishing; subscription endpoints still depend on the host's PHP worker limits and application authorization policy.

## المرحلة السادسة: واجهة القنوات المتعددة

أضيف الملف `client/livebridge-hub.js` كطبقة إدارة فوق عميل LiveBridge الأساسي. حمّل `livebridge.js` أولاً ثم `livebridge-hub.js`:

```html
<script src="/livebridge/client/livebridge.js"></script>
<script src="/livebridge/client/livebridge-hub.js"></script>
<script>
const hub = new LiveBridgeHub({
  url: '/livebridge/public/',
  transport: 'auto',
  cursorStorage: 'session',
  channels: ['user.15', 'room.support']
});
hub.on('event', item => console.log(item.channel, item.event, item.payload));
const stop = hub.subscribe('room.orders');
// stop(); // إلغاء اشتراك القناة التي أعادها subscribe
hub.unsubscribe('room.support');
console.log(hub.getStatus());
// hub.close(); // إغلاق كل الاتصالات
</script>
```

**ملاحظة معمارية مهمة:** هذه واجهة موحدة لإدارة عدة قنوات، لكن كل قناة تنشئ اتصال SSE أو Long Polling مستقلاً. لا يعني ذلك اتصال HTTP واحداً متعدد القنوات؛ تنفيذ ذلك يتطلب endpoint متعدد القنوات وتغيير بروتوكول النقل. يجب أن يصرّح الخادم بكل قناة عبر `authorize_subscribe`، ولا تعتبر أسماء القنوات التي يرسلها المتصفح موثوقة.

صفحة التجربة: `examples/multi-channel.html`. اختبار الواجهة: `node tests/hub-test.js`.


## Phase 7: Monitoring and performance diagnostics

Added:
- `examples/monitoring/dashboard.php`: administrator-only SQLite metrics dashboard.
- `config/monitoring.example.php`: example admin gate; copy to `config/monitoring.php` and integrate with the host application's real admin session.
- `examples/performance/benchmark.php`: sequential publish/read benchmark with throughput and p50/p95 latency output.

### Enable the monitoring dashboard

1. Copy `config/monitoring.example.php` to `config/monitoring.php`.
2. Change `authorize_admin` to check your application's actual administrator identity and permissions.
3. Confirm that the SQLite database path points to the same database used by LiveBridge.
4. Open `examples/monitoring/dashboard.php` only after deploying it behind the application's authentication.

The example checks `$_SESSION['is_admin']`; this is a placeholder integration contract, not a complete authentication system. Never enable it unchanged unless your application sets that session value securely.

### Run a sequential benchmark

```bash
php examples/performance/benchmark.php 1000
```

Optionally set `LIVEBRIDGE_DB` to the database path before running. The benchmark reports publish throughput and latency percentiles, then reads events in batches. It is sequential and does not represent 100 simultaneous connections.

### Important measurement limitation

LiveBridge uses bounded SSE and Long Polling requests. The number of concurrent connections a shared host can sustain depends on PHP-FPM/Apache worker limits, execution timeouts, memory and proxy buffering. The dashboard does not infer open connections from SQLite because connections are not persisted there. Measure real concurrent clients from an external load generator against a staging deployment before making capacity claims.

## Phase 8 — Core Performance (SQLite)

Phase 8 improves the SQLite hot path while preserving the PHP 8.2 + PDO SQLite deployment model:

- Reuses prepared statements within each PHP request.
- Adds `emitBatch()` for atomic batches of 1–500 events, reducing transaction overhead.
- Adds bounded cleanup (`cleanup($batchSize = 500)`) so expiration work does not hold a large write lock.
- Adds bounded retry with exponential backoff and jitter for SQLite busy/locked errors.
- Exposes database page, freelist, WAL size, journal mode, synchronous mode and busy-timeout metrics through `health()`.
- Adds an explicit WAL checkpoint API. Use `PASSIVE` for routine monitoring; reserve `TRUNCATE` for controlled maintenance.
- Keeps WAL + NORMAL as defaults for file-backed databases. Set `sqlite.synchronous` to `FULL` if durability is preferred over write throughput.

Example configuration:

```php
$live = new LiveBridge([
    'database' => __DIR__ . '/../storage/livebridge.sqlite',
    'busy_timeout' => 5000,
    'sqlite' => [
        'journal_mode' => 'WAL',
        'synchronous' => 'NORMAL',
        'busy_retries' => 2,
        'cache_size_kib' => -2000,
        'wal_autocheckpoint' => 1000,
    ],
]);
```

Batch publishing:

```php
$events = $live->emitBatch([
    ['channel' => 'orders', 'event' => 'created', 'payload' => ['order_id' => 101]],
    ['channel' => 'notifications', 'event' => 'new', 'payload' => ['title' => 'Order created']],
]);
```

Maintenance and diagnostics:

```php
$deleted = $live->cleanup(300); // at most 300 expired events
$metrics = $live->health();
$checkpoint = $live->checkpoint('PASSIVE');
```

`emitBatch()` is atomic: either all new events are committed or the transaction is rolled back. Existing idempotency keys return their original events. Batch size is capped at 500. Cleanup is intentionally bounded; call it periodically until it returns fewer than the requested batch size if a large backlog exists. Do not run `TRUNCATE` checkpoints on every request.

Performance claims must be measured on the target host. WAL improves reader/writer coexistence but SQLite still permits only one writer at a time, and each SSE/long-poll request still occupies a PHP worker.

## Phase 9 — Multiplexed SSE (one connection, many channels)

Phase 9 adds `public/multiplex.php`, `src/Transport/MultiplexedSSETransport.php` and `client/livebridge-multiplex.js`. A single `EventSource` subscribes to 1–20 channels. Each event is delivered as `livebridge.message` with `{channel,id,event,payload}`; the client keeps an independent cursor per channel and ignores duplicate/out-of-order IDs.

Copy `config/sse.example.php` to `config/sse.php` as for the regular SSE endpoint. The endpoint calls the configured `authorize_subscribe` callback **for every requested channel** before streaming. Channel names are validated and the endpoint rejects more than 20 channels. Do not weaken this callback or trust client-supplied user IDs.

```html
<script src="../client/livebridge-multiplex.js"></script>
<script>
const live = new LiveBridgeMultiplex({
  url: '../public/multiplex.php',
  channels: ['orders', 'notifications']
});
live.on('event', message => {
  console.log(message.channel, message.event, message.payload);
});
// live.subscribe('support'); live.unsubscribe('orders');
</script>
```

The `cursors` query parameter is base64url-encoded JSON containing only per-channel numeric event IDs. It is not a credential or authorization token; authorization is rechecked on every new request. The client recreates EventSource after a bounded stream ends or errors, sending its latest cursor map. No native `Last-Event-ID` is used because one scalar SSE cursor cannot represent independent channel cursors. Keep channel names short: URL length is bounded by the endpoint's 4096-character cursor-token check and the 20-channel limit. For sensitive deployments where URLs must not contain cursor state, implement a fetch-based POST streaming transport instead.

Multiplexing reduces the number of long-lived HTTP/PHP requests from one per channel to one per client connection, but does not reduce the PHP worker cost of that one open request. The 20-channel limit is a protocol guard, not a promise of 100 concurrent users; validate PHP-FPM worker limits, proxy timeouts and hosting policy with a load test on the target host.

## Phase 10 — Adaptive Connection Manager

Phase 10 adds a browser-side connection manager and a multiplexed Long Polling fallback:

- `client/livebridge-adaptive.js` prefers multiplexed SSE when `EventSource` is available, then falls back to one multiplexed Long Polling request for all subscribed channels after repeated SSE failures (or immediately when EventSource is unavailable).
- `public/multiplex-poll.php` validates every channel through the same server-side `authorize_subscribe` callback used by the regular polling endpoint.
- `src/Transport/MultiplexedLongPollingTransport.php` waits for events across 1–20 channels in one bounded request and returns independent channel cursors.
- The client uses exponential backoff with jitter after polling errors, avoids overlapping polling requests, and can pause transport activity while the page is hidden.

Configure `config/polling.php` by copying `config/polling.example.php`. Then load the scripts in this order:

```html
<script src="../client/livebridge-multiplex.js"></script>
<script src="../client/livebridge-adaptive.js"></script>
<script>
const live = new LiveBridgeAdaptive({
  sseUrl: '../public/multiplex.php',
  pollUrl: '../public/multiplex-poll.php',
  channels: ['orders', 'notifications'],
  fallbackAfterErrors: 2,
  pauseWhenHidden: true
});
live.on('event', message => {
  console.log(message.channel, message.event, message.payload);
});
live.on('transport', info => console.log('Transport:', info.transport));
live.connect();
</script>
```

The manager uses the same per-channel cursor map for both transports. Long Polling is multiplexed: it does not create one fetch request per channel. When the browser tab is hidden, the default behavior aborts the active request and resumes with the preserved cursors when visible again. Set `pauseWhenHidden: false` to keep background updates active.

Security notes: channel authorization is performed server-side for every request and every channel. Cursor values are client-controlled resume positions, not credentials; they must never be used to authorize access. Keep the existing application session/authentication checks in the `authorize_subscribe` callback. The cursor map is placed in the query string, so do not put secrets in it.

Adaptive fallback is a resilience mechanism, not a capacity guarantee. Both SSE and Long Polling hold a PHP worker while waiting; Long Polling releases the worker after its bounded wait and reconnects. Tune `max_wait_ms` (500–20000), `poll_interval_ms` (100–1500), and `batch_size` (1–100) in `config/polling.php` for the target host. Validate actual worker usage and proxy timeouts under load.

## Phase 11 — Connection Intelligence & Load Testing

Open `examples/performance/load-test.html` through your web server to run a browser-based SSE load probe. It creates 1–200 independent EventSource connections, each subscribing to 1–20 channels, and reports opened connections, errors, received events, duplicate event IDs, and latency average/P95 when event payloads include `sent_at_ms` (Unix milliseconds).

Before running: configure `config/sse.php`; ensure its `authorize_subscribe` callback explicitly permits the generated test channels (for example `loadtest.*`) only for an authenticated test account; and use a dedicated test database. Publish test events to the displayed channel names with `payload.sent_at_ms = (int) floor(microtime(true) * 1000)` and a unique `probe_id`. The test page does not publish events itself.

The browser probe measures real SSE requests from one browser and session, not independent user identities or a guaranteed PHP-FPM capacity. Browser connection limits, HTTP/2 multiplexing, reverse proxies, hosting worker limits and shared IP/session behavior affect results. Repeat from multiple devices and inspect hosting metrics. No 100/200-user capacity claim is made without target-host measurements.
