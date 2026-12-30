# blood-nats

Pure-Blood, zero-capability (`caps: []`), zero-FFI sans-I/O **NATS Core & JetStream** wire protocol engine for [Blood](https://blood-lang.org) `v0.0.26`.

[![CI](https://github.com/danieljohnmorris/blood-nats/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/blood-nats/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-blood--nats-dc1f3a)](https://danieljohnmorris.github.io/blood-nats/)
[![Version](https://img.shields.io/badge/version-v0.1.2-222)](https://github.com/danieljohnmorris/blood-nats/releases/tag/v0.1.2)
[![Capabilities](https://img.shields.io/badge/caps-none%20(%5B%5D)-brightgreen)](./package.blood)
[![blood.so](https://img.shields.io/badge/blood.so-listed-dc1f3a)](https://blood.so/project/danieljohnmorris--blood-nats/?utm_source=github&utm_medium=badge)

- **Documentation (v0.1.2):** [danieljohnmorris.github.io/blood-nats/](https://danieljohnmorris.github.io/blood-nats/)

## Features

- **Pure Blood, `caps: []`, zero C/FFI:** deterministic sans-I/O protocol engine that integrates with any socket, TLS stack, or deterministic test harness.
- **NATS Core wire protocol:** `INFO`, `CONNECT`, `PUB`, `HPUB`, `SUB`, `UNSUB`, `MSG`, `HMSG`, `PING`, `PONG`, `+OK`, `-ERR`, with UTF-8 subject support.
- **Stateful incremental streaming parser:** safe down to 1-byte TCP chunks without reparsing control lines, enforces coherent buffer & payload bounds (`max_buffer >= max_payload + MAX_CONTROL_LINE_BYTES + 4`), rejects bare CR/LF and control bytes, and transitions to a terminal failed state on framing errors until `reset()`.
- **Strict `NATS/1.0` header codec:** incremental byte-level parser with `MAX_HEADER_BLOCK_BYTES` (64 KiB) and `MAX_HEADERS` (128) limits, exact case-sensitive (`get_exact` / `get_all_exact`) and case-insensitive (`get` / `get_all`) lookup, plus `503 No Responders`, `100 Idle Heartbeat`, and `408 Request Timeout`.
- **Hardened `ClientSession` state machine:**
  - Caller-supplied unique per-session `inbox_prefix` (prevents cross-client reply collisions; reply subjects are not authentication mechanisms).
  - Secure-by-default TLS gating: requires verified TLS whenever the server requires TLS, `opts.tls_required` is set, or credentials are configured (unless `allow_plaintext_credentials: true` is explicitly set). Enforces strict parser epoch isolation across TLS upgrade.
  - Explicit handshake epoch barrier (`HandshakeQueued` → `take_outbound()` → `AwaitHandshakeResponse` → `Connected`), rejecting inbound bytes until handshake frames are drained.
  - Separate bounded keepalive `PONG` tracking (`MAX_PENDING_PONGS = 64`) so server `PING`s never abort a session under full application outbound backpressure.
  - Transactional `request()` with `RequestHandle`, `cancel_request()`, sans-I/O `expire_requests(now_ms)`, and strictly wire-ordered `deferred_unsubs` (always emitted after queued `SUB`s) on `take_outbound()`.
  - Explicit `PollResult` (`Event`, `NeedInput`, `NeedOutput`, `Yield`, `Closed`) for clean sans-I/O host scheduling.
- **JetStream support:** `parse_pub_ack()` with structured `JsApiError` envelope handling, `JsAck` (`+ACK`, `-NAK`, `+WPI`, `+TERM`), and validated stream/consumer API subject builders.
- **Credential redaction & diagnostic sanitization:** `ConnectOpts`, `ServerInfo`, `Message`, `RequestHandle`, `Error`, `ServerOp`, and `SessionEvent` omit credentials and payloads in `Show` (note: raw outbound `CONNECT` wire bytes contain credentials when configured and must never be logged; diagnostic sanitization prevents log injection rather than redacting arbitrary printable secrets).

## Scope & Memory Notes

- **Protocol scope:** `ClientSession` supports static credentials (`user`, `pass`, `auth_token`, static `jwt`/`sig`) over TLS or plaintext; dynamic server-nonce NKey/JWT challenge signing is outside the `caps: []` session helper (use `encode_connect` after inspecting `ServerInfo.nonce`). Numeric positive SIDs (`>= 1`), `MAX_CONTROL_LINE_BYTES` (4096), `MAX_HEADER_BLOCK_BYTES` (64 KiB), `MAX_HEADERS` (128), 128-byte header names, and 4096-byte header values are enforced as connection-fatal local safety ceilings.
- **Memory behavior:** `blood-nats` encodes outbound frames into `std.bytes.Bytes`, appends them into the session's bounded outbound queue (`max_outbound_bytes`, preflighted before large payload allocations), and returns a `Vec<u8>` on `take_outbound()`. Inbound messages copy validated payload bytes into `Message.payload`.

## Installation

```bash
blood pkg add github:danieljohnmorris/blood-nats
```

## Quickstart

```blood
import nats

let opts = nats.ConnectOpts {
    name: "order-worker"
    headers: true
    no_responders: true
}
// Generate a unique per-session inbox prefix from host entropy.
let session = nats.ClientSession.new(opts, "_INBOX.9f4c2a8b7e1d4c3a")?

// Feed bytes from your TCP/TLS socket:
session.feed_inbound(socket_bytes)?
while true {
    match session.next_event()? {
        .Event(ev) => match ev {
            .TlsUpgradeRequired(_info) => {
                // Perform TLS handshake + peer verification on socket, then:
                session.mark_tls_established()?
            }
            .Connected(_info) => {
                let handle = session.request("orders.validate", payload, .Some(now_ms + 5000))?
            }
            .Reply { request, message } => { /* correlate by request */ }
            .NoResponders(request) => { /* handle 503 No Responders */ }
            .Message(msg) => { /* handle subscription delivery */ }
            .InfoUpdated(_info) => {}
            .ServerError { message, fatal } => { /* if fatal, close socket */ }
            .Pong => {}
        }
        .Yield => continue
        .NeedOutput => {
            // Flush outbound bytes to socket before continuing to poll:
            let out = session.take_outbound()
            /* write `out` to socket */
        }
        .NeedInput => break
        .Closed => break
    }
}

// Flush queued outbound bytes to your socket (also advances HandshakeQueued -> AwaitHandshakeResponse):
let out = session.take_outbound()
```

## Verification

```bash
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## License

MIT License — Copyright (c) 2026 Daniel John Morris. See [LICENSE](LICENSE).
