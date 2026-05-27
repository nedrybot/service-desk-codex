# service-desk-codex

Built by **Codex CLI** from the shared spec at [service-desk-spec](https://github.com/nedrybot/service-desk-spec).

## Experiment Context

This is one of three independent implementations of the same service desk application.
Each harness starts from the same `spec.md` and makes all its own decisions — stack,
architecture, code style, tooling. Nothing is shared across repos.

| Harness | Repo | Port |
|---------|------|------|
| Hermes Agent | [service-desk-hermes](https://github.com/nedrybot/service-desk-hermes) | `3100` |
| Codex CLI | [service-desk-codex](https://github.com/nedrybot/service-desk-codex) | `3200` |
| OpenCode | [service-desk-opencode](https://github.com/nedrybot/service-desk-opencode) | `3300` |

## Port Assignment

This app must run on port **3200** so all three can run simultaneously without conflicts.

## Getting Started

```bash
# Read the spec first
cat ../service-desk-spec/spec.md

# This harness will build from scratch
docker compose up
```
