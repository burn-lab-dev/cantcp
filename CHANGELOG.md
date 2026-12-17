# Changelog

All notable changes to this project are documented in this file. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project adheres to [Semantic Versioning](https://semver.org/). Until
v1.0.0 the command line, the configuration and the JSON API may change.

## [Unreleased]

## [0.1.4] - 2026-12-17

### Security

- the binaries are built with Go 1.26.12, which fixes three `net/http`
  advisories in the standard library: GO-2026-7049 (HTTPS proxy HTTP/2
  connections pooled under the target authority), GO-2026-7051 (excessive
  CPU consumption in IDNA processing) and GO-2026-7052 (excessive CPU usage
  in `ReverseProxy` when forwarding many trailers). The CI vulnerability
  gate and the release build share the patched pin.

## [0.1.3] - 2026-11-12

### Security

- the binaries are built with Go 1.26.11, which fixes GO-2026-6859
  (CVE-2026-97054) in `net/http`: the `Connection: close` header that
  `MaxBytesReader` sets when the limit is exceeded races with a header set by
  the handler, and an HTTP/1 server can crash with a runtime panic. `cantcpd`
  does not use `MaxBytesReader` or `MaxBytesHandler`, so the reported path is
  symbolic; the release build and the CI vulnerability gate now share the
  patched pin.

## [0.1.2] - 2026-10-21

### Fixed

- the smoke scripts (`vcan-smoke.sh`, `hw-smoke.sh`) kill only the processes
  they started (the previous `pkill -x` touched a user daemon and parallel
  tests), take `--listen/--stats/--bin` and `--fd`, and compare the expected
  frames instead of line counts.

### Security

- the binaries are built with Go 1.26.10: the previous releases carried
  GO-2026-6809 (`crypto/x509`, "distrust compromised intermediate
  certificates"), which is reachable from the TLS client path. The CI
  vulnerability gate and the release build are now pinned to a patched
  toolchain instead of a floating `1.26.x`, which was served from the runner
  toolcache and kept reporting advisories that were already fixed upstream;
  `govulncheck` is pinned as well.

## [0.1.1] - 2026-09-29

### Fixed

- `cantcpd` enables the SocketCAN loopback (`CAN_RAW_RECV_OWN_MSGS`): frames
  sent by a client are broadcast to every client (including the sender), so
  gateway traffic is visible to all monitors, not only frames from other bus
  nodes. Found in the virtual-bus test run.
- the packaged systemd unit allows `AF_NETLINK`: the daemon resolves the CAN
  interface index with netlink, and the sandbox made the service exit at
  startup. Found on the physical test bench.

## [0.1.0] - 2026-09-28

### Added

- `cantcpd`: SocketCAN-to-TCP gateway with the cantcp frame stream
  (`github.com/burn-lab-dev/cantcp-lib-go`).
- Plain and TLS 1.3 modes, optional mutual TLS (`verify_if_given`,
  `require_and_verify`); plain mode outside loopback requires `--allow-plain`.
- JSON configuration, `CANTCP_*` environment variables and flags with full
  startup validation and the precedence flags > environment > file >
  defaults.
- Per-client frame queues with drop counters, connection/queue/timeout/rate
  limits, graceful shutdown and SIGHUP reload of the TLS material, the log
  level and the limits.
- HTTP statistics: `/healthz`, `/api/v1/stats` (JSON) and `/metrics`
  (Prometheus text format).
- `cantcp-cli`: `listen` (candump and JSON output, id/mask filter), `send`
  (flags and candump-style files) and `stats` commands with the same TLS
  options.
- `.deb` packages for amd64, arm64 and armhf with a hardened systemd unit,
  man pages and configuration examples; an APT repository built on GitHub
  Pages and a release workflow.
- Tests: table-driven unit tests, TLS policy tests (1.3 only, mTLS), an
  end-to-end test over `vcan`, fuzz tests for the candump parser; CI runs
  `gofmt`, `go vet`, `go test -race`, cross builds, `govulncheck` and
  CodeQL.
