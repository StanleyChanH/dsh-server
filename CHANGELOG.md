# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.0.2] - 2026-11-30

### Security

- auth-gate builds with Go 1.27 and `golang.org/x/crypto` 0.59.0 (was Go 1.24 and 0.48.0).
  0.48.0 carries 13 published advisories (CVE-2026-39827 to 39835, 42508, 46595 to 46598),
  all in the SSH, agent-forwarding and certificate code that auth-gate does not use (it
  only hashes passwords with bcrypt), so none was reachable through the login gate. The
  dependency graph flagged them all the same. Dependabot no longer skips newer x/crypto
  releases, now that the build image is current.

## [1.0.1] - 2026-11-29

### Fixed

- The login audit log quotes both the user name and the client IP (`strconv.Quote`, then
  `strings.ReplaceAll` for line endings). `log` with `%q` leaves newlines alone, and the
  IP is the first element of `X-Forwarded-For`, a header the client controls, so either
  could forge a second audit line. Found by CodeQL; covers all three outcomes
  (success, fail, ratelimited).

## [1.0.0] - 2026-11-29

### Added

- Initial public revision of the stack: caddy, auth-gate and dsh under Docker Compose,
  with a login per member, automatic sign-in on dsh's 401, HTTPS from an internal CA, and
  the end-to-end smoke test (`scripts/smoke.sh`).
- Documentation in English and Chinese: a short README and a full operations runbook, plus
  the design record.
- Continuous integration: Go format, vet and race tests; ShellCheck; hadolint; Compose and
  Caddyfile validation; image builds.
- Static analysis with CodeQL (`security-extended`) for auth-gate and for the workflows
  themselves, on every push, pull request and weekly schedule.
- A documented update procedure (recreate containers, never only restart them), and a
  smoke test that refuses a stack whose token is not being synced.
- `scripts/check.sh` runs the same checks locally, in containers.
- Community files: MIT license, contributing guide, security policy, code of conduct,
  issue and pull request templates.
- An optional public entrance through a Cloudflare Tunnel: `compose.tunnel.yml` adds a
  `cloudflared` container that reaches caddy only, caddy serves the same login-gated routes
  on a second, unpublished listener, dsh accepts the public hostname, and the smoke test
  checks the tunnel and that Cloudflare Access is in front of the public hostname.
  `TUNNEL_PROTOCOL` fixes how cloudflared reaches Cloudflare (`http2` where QUIC does not
  get through).

### Changed

- The site address is configured once, in `DSH_TRUSTED_HOST`, and read by the Caddyfile
  (through an environment placeholder), compose, the dsh entrypoint and the scripts. None
  of them carries a default address any more.
- `DSH_VERSION` and `DSH_TRUSTED_HOST` are required in `.env`; compose refuses to render
  without them instead of falling back to a stale default.
- `scripts/smoke.sh` takes its default target from the deployed configuration and resolves
  containers through Compose, so it works for any project or directory name.
- pnpm is pinned in the dsh image, the dsh version has no silent default in the
  Dockerfile, and both images carry OCI labels.

[Unreleased]: https://github.com/StanleyChanH/dsh-server/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/StanleyChanH/dsh-server/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/StanleyChanH/dsh-server/releases/tag/v1.0.0
