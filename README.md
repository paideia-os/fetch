# fetch

Minimal `fetch <url>` HTTP/1.1 GET client. Parses the URL with its own
crude scanner (no `libpdx-url` link yet), opens a TCP connection with a
direct syscall path that stands in for `libpdx-net.net_tcp_connect`
until that library is linkable from a satellite repo, sends one
`GET / HTTP/1.1` request, and streams the response body (everything
after the first blank line) to stdout.

## Scope (M1, v1.0.0)

- `http://` only (no HTTPS/TLS -- see `paideia-os/pdxcurl`'s trust-model
  design for why a public-CA HTTPS mode is a separate, much larger
  effort).
- Host must be an IPv4 dotted-quad literal (`http://93.184.216.34/`).
  There is no DNS resolver on this tool's path yet -- `fetch` does not
  attempt one and refuses cleanly (exit 4) rather than silently doing
  the wrong thing. `paideia-os/ping` documents the sibling honest-stub
  convention for a resolver that returns a fixed answer; `fetch` does
  not even go that far at v1.0.0 -- an unresolvable host is a hard
  parse-time refusal.
- One GET request, one response, no redirects, no chunked-encoding
  awareness (the body is streamed byte-for-byte from the socket; a
  chunked response's framing bytes pass through unmodified).

## Spec

Full design lives in the paideia-os monorepo's
[`design/networking/r100-user-tools-plan.md`](https://github.com/paideia-os/paideia-os/blob/main/design/networking/r100-user-tools-plan.md)
and [`design/networking/pdxcurl-design.md`](https://github.com/paideia-os/paideia-os/blob/main/design/networking/pdxcurl-design.md)
(the flagship HTTP client `fetch` is a floor-scope sibling of).

## License

MIT.
