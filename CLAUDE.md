# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`copilot-proxy` is a local HTTP proxy that lets OpenAI-compatible (and Anthropic `/v1/messages`) coding agents talk to the GitHub Copilot API (`https://api.githubcopilot.com`). It handles GitHub device-flow login and Copilot token exchange/refresh, then transparently forwards requests (including SSE streams). **Pure Go standard library — do not add external dependencies.** Requires Go 1.23+.

## Commands

```sh
go build -o copilot-proxy .                       # build (copilot-proxy.exe on Windows)
go test ./...                                     # all tests
go test ./internal/proxy -run TestName -v         # single test
go vet ./...
copilot-proxy login | serve [-p 8080 --host 127.0.0.1 -v] | status | logout
```

## Architecture

- `main.go` — CLI subcommand dispatch (`serve` is default), HTTP client setup, and a startup query of Copilot's `/models` whose ids are printed and passed to the proxy for the `/healthz` status page.
- `internal/config` — persists the GitHub OAuth token to the user config dir (`%AppData%\copilot-proxy\config.json` / `~/.config/copilot-proxy/config.json`, owner-only perms).
- `internal/copilot` — device-flow auth (`auth.go`), editor header/endpoint constants (`constants.go`), and `token.Manager`, which exchanges the long-lived GitHub token for the short-lived Copilot token and refreshes it on demand (`Token(ctx)`).
- `internal/models` — hardcoded client→Copilot model name map (`Translate`), e.g. `claude-opus-4-8` → `claude-opus-4.8`. Unmapped names pass through. Keep the README table in sync when editing.
- `internal/proxy` — the server. `route` serves `/healthz` locally and sends everything else to `handleProxy`, which:
  - rewrites the `model` field in JSON bodies via `models.Translate` (`maybeTranslateModel`/`rewriteModelBody`),
  - normalizes paths: `/v1/...` has the `/v1` prefix stripped **except** `/v1/messages...`, which is forwarded as-is,
  - replaces the client's `Authorization` with the Copilot token and injects editor headers,
  - streams responses through a flushing `statusWriter`.

## Logging conventions

Access logs (one line per request, plus model translations; with `-v`, status + duration) go to **stdout**; proxy/token errors go to **stderr**. Preserve this split.
