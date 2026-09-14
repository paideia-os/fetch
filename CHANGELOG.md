# Changelog

All notable changes to `fetch` are recorded here. Format: keep-a-
changelog-style, semver-ordered, newest first.

## [1.1.0] - 2026-09-14 - Wave mu-01: https:// path (fetch#5)

### Added
- **`https://` scheme support.** `src/main.pdx`'s scheme check now
  accepts `https://` alongside `http://`: a real `fetch_is_https` .bss
  flag is latched at parse time, the authority-scan start offset and
  the default port (443 vs 80) both key off it, and -- right after
  `sys_connect` succeeds -- a new locally defined, `net_tls_wrap`-
  shaped function (`fetch_net_tls_wrap`) is called with the real
  socket fd + resolved host pointer/length.
- **`fetch_net_tls_wrap(sock_fd, trust_cap, hostname_ptr,
  hostname_len)`.** A WEAK unconditional-success passthrough --
  `libpdx-net` is not linkable from a satellite repo yet (no
  cross-repo `extern`, no STB_WEAK binding in this toolchain) and
  libpdx-net's own `net_tls_wrap` is itself still scaffold-only. The
  request proceeds in plaintext over the raw TCP socket; the one call
  site is the only edit a future real libpdx-net landing needs.

### Known gaps
- No real TLS handshake, no certificate/trust verification -- see
  `fetch_net_tls_wrap`'s own header. DNS-name hosts are still refused
  (IPv4 dotted-quad only, unchanged from v1.0.0).

## [1.0.0] - 2026-09-13

First tagged release. Closes fetch#1 (M1-003 repo bootstrap), fetch#2
(M1-004 real HTTP/1.1 GET body), and fetch#3 (M1-006 STATUS + retro +
`r80-closed` tag).

### Added
- **Repo bootstrap (fetch#1, M1-003).** `README.md`, `LICENSE` (MIT),
  `caps.decl` (`KIND_USER` + `KIND_TCP_CONNECT` + `KIND_TTY`, all
  mandatory -- see `caps.decl`'s own header note on why
  `KIND_TCP_CONNECT` resolves against the kernel's real
  `KIND_TCP_SOCKET` kind), `tools/build.sh` + `link.ld` (mirrors
  `tools/user/pdxsock`'s satellite-linking template, `paideia-as
  >= 0.36.0`), `manifest.pdxsig` (source-form dual-sign manifest,
  every hash/signature slot a documented `PENDING` placeholder).

- **`fetch <url>` real HTTP/1.1 GET body (fetch#2, M1-004).**
  `src/main.pdx` (module `Main`, single `_start` entry point):
  - Own crude URL scanner (no `libpdx-url` link): verifies the
    literal `http://` prefix, bounds the host by scanning for the
    first of `:`/`/`/NUL, optionally parses a decimal port (default
    80), optionally scans an explicit path to its terminating NUL
    (default `/`).
  - Host must be an IPv4 dotted-quad literal (adapted from
    `pdxsock_ip_field`/`pdxsock_ip_digit_loop`'s proven bounded-scan
    shape) -- no DNS resolver exists on this path; a non-IPv4 host is
    a hard refusal (exit 4).
  - TCP connect via a direct `sys_socket`/`sys_connect` sequence (SC+
    87/91) -- real network I/O, the WEAK stand-in for
    `libpdx-net.net_tcp_connect` pending that library's satellite-repo
    linkage. The socket fd is stashed across the connect syscall via
    `push rax; ...; pop rax` (no 7th callee-save register is free
    while ip_u32/port still occupy two of the six).
  - Request composed as a 5-`sys_send` chain (SC+ 92) directly from
    `argv[1]`-relative pointers -- no scratch-buffer copy.
  - Response streamed through a 4-byte `\r\n\r\n` match-position state
    machine (0..4, restart-on-`\r`) that discards header bytes and
    writes every body byte verbatim to fd 1, across as many `sys_recv`
    (SC+ 93) chunks as the peer sends.
  - Exit codes: 0 (clean), 2 (usage), 3 (bad scheme), 4 (bad host), 5
    (bad port), 6 (socket fail), 7 (connect fail), 8 (send fail) --
    each with its own one-line fd-2 diagnostic.

- **STATUS + retro + `r80-closed` tag (fetch#3, M1-006).**
  `STATUS.md` documenting the M1 close and the tool's honest
  floor-scope statement (no HTTPS/TLS, no DNS, no redirects, no
  chunked-encoding awareness, no semantic-pipe output -- all
  deliberate, all deferred to `paideia-os/pdxcurl`, not to a future
  `fetch` milestone). Tag `r80-closed` cut alongside `v1.0.0`.
