# fetch -- status

**Wave:** R100 (user-space networking tools -- paideia-os
`design/networking/r100-user-tools-plan.md`).
**Overall status:** `fetch <url>` is a real, self-contained HTTP/1.1
GET client: own crude URL scanner, a direct-syscall TCP connect
standing in for `libpdx-net.net_tcp_connect` until that library is
linkable, and a real 5-`sys_send` request + scanning `sys_recv`
response loop that streams the body to stdout. Wave mu-01
(paideia-os/fetch#5) adds an `https://` path: real scheme detection, a
real 443 default port, and a real post-connect call site to a locally
defined `net_tls_wrap`-shaped WEAK-passthrough function (`libpdx-net`
is not yet linkable from a satellite repo) -- the request still
travels in plaintext.
**Version:** 1.1.0 (tag `v1.1.0`; prior tag `v1.0.0`, retro tag
`r80-closed`).

## Milestone checklist

### M1 -- bootstrap, real GET, release

- [x] **M1-003** -- repo bootstrap. `README.md`, `LICENSE` (MIT),
      `CHANGELOG.md`, `caps.decl` (`KIND_USER` + `KIND_TCP_CONNECT` +
      `KIND_TTY`, all mandatory), `tools/build.sh` + `link.ld`
      (mirrors `tools/user/pdxsock`'s template), `manifest.pdxsig`
      (source-form, every signature/hash slot a documented `PENDING`
      placeholder pending live signing-key custody).
- [x] **M1-004** -- `fetch <url>` HTTP/1.1 GET over TCP. `src/main.pdx`
      (module `Main`, single `_start` entry point):
      - URL parsing is `fetch`'s own crude scanner (no `libpdx-url`
        link): verifies the literal `http://` prefix, scans the
        authority for the first of `:`, `/`, or NUL to bound the
        host, optionally parses a decimal port (default 80), and
        optionally scans an explicit path to its terminating NUL
        (default `/`).
      - Host MUST be an IPv4 dotted-quad literal -- there is no DNS
        resolver on this tool's path (exit 4 on anything else). This
        is a harder scope-cut than `paideia-os/ping`'s "always answer
        a fixed IP" stub: `fetch` does not even pretend to resolve a
        hostname.
      - TCP connect is a direct `sys_socket`/`sys_connect` sequence
        (SC+ IDs 87/91) -- real network I/O, and the honest WEAK
        stand-in for `libpdx-net.net_tcp_connect` pending that
        library's satellite-repo linkage.
      - The GET request is composed as a 5-`sys_send` chain (`"GET "`,
        path, `" HTTP/1.1\r\nHost: "`, host, `"\r\n\r\n"`) straight from
        pointers into `argv[1]` -- no scratch-buffer copy needed.
      - The response is streamed through a hand-rolled 4-byte
        `\r\n\r\n` match-position state machine that discards header
        bytes and writes every body byte (in the completing chunk and
        every subsequent chunk) verbatim to fd 1.
      - Exit codes 2 (usage) / 3 (bad scheme) / 4 (bad host) / 5 (bad
        port) / 6 (socket fail) / 7 (connect fail) / 8 (send fail) all
        emit a distinct one-line diagnostic on fd 2 before exiting.
- [x] **M1-006** -- STATUS + retro + `r80-closed` tag. This file; tag
      `r80-closed` cut alongside the `v1.0.0` release tag.

## Honest-scope statement

`fetch` v1.0.0 is a floor-scope HTTP client, not `paideia-os/pdxcurl`.
What it deliberately does NOT do, all documented in `src/main.pdx`'s
file header and `README.md`:

1. **No HTTPS/TLS.** `http://` only; the trust-anchor / pinned-key
   machinery `pdxcurl-design.md` §3 describes is out of scope
   entirely, not deferred.
2. **No DNS.** Host must be a literal IPv4 dotted-quad. An
   unresolvable host is a hard parse-time refusal (exit 4), never a
   silent wrong answer.
3. **No redirects, no chunked-encoding awareness.** One GET, one
   response, streamed byte-for-byte; a chunked response's framing
   passes through to stdout unmodified.
4. **No semantic-pipe / typed-record output.** The response body goes
   to stdout as plain bytes; no `HttpRequestRecord`-shaped audit trail
   exists at this milestone (unlike `pdxcurl-design.md` §4's audit-
   first pipeline).

These are the same class of honest floor-scope constraints every
other satellite tool in this wave documents (`pdxsock`'s UDP-server
refusal, `ping`'s WEAK DNS/ICMP stubs) -- a later, larger effort
(`paideia-os/pdxcurl`) is where the full feature set belongs.
