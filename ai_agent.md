# ai_agent.md

This document is for AI coding assistants working on `projects/playwrong`.

It explains what the package is, why it exists, and how the code is organized so agents can make safe, focused changes.

## What playwrong is for

`playwrong` is a small browser automation library optimized for practical CDP-first workflows.

Primary goals:

- attach to an already-running Chromium/Edge debug browser
- launch a new debug browser when no endpoint is available
- offer a Playwright-like surface for common scraping/automation tasks
- keep dependencies and surface area intentionally small

It is **not** intended to be full Playwright parity.

## Why this package exists

`playwrong` exists to provide predictable behavior in environments where:

- direct CDP attach is needed
- users frequently run pre-opened Edge/Chrome sessions
- a thin, controllable abstraction is preferred over a much larger framework

It also allows this repo to avoid tightly coupling higher-level scraping logic to one specific browser backend.

## Project structure

- `playwrong/__init__.py`
  - package metadata (`__version__`)

- `playwrong/core.py`
  - runtime settings
  - endpoint parsing/reachability checks
  - env var configuration (`PLAYWRONG_*`)

- `playwrong/cdp.py` (expected in this package)
  - CDP endpoint discovery (`/json/version`)
  - browser launch + endpoint wait loop
  - websocket CDP session wrapper
  - target lifecycle (`/json/new`, `/json/close`)

- `playwrong/sync_api.py` (expected in this package)
  - user-facing sync API (`sync_playwright`)
  - browser/page abstractions
  - `chromium.launch`, `chromium.connect_over_cdp`, `firefox.launch`

- `playwrong/async_api.py`
  - async wrapper around sync context manager

- `undetected_geckodriver/__init__.py` (optional companion package)
  - local Selenium-based Firefox wrapper

- `pyproject.toml`
  - packaging metadata and dependencies

- `README.md`
  - public-facing usage + legal responsibility statement

- `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`
  - OSS and release hygiene

## Behavioral invariants (important)

1. Chromium/Edge CDP attach should work with explicit endpoint URLs.
2. CDP target creation should remain Edge-compatible (`PUT /json/new?url=...`).
3. If open-browser attach is unavailable, Chromium launch should still work.
4. API should stay small and stable unless there is a strong reason to expand.
5. Error messages should be actionable and user-facing.

## Common pitfalls

- Multiple local `playwrong` installs can cause confusion about which code is active.
- Edge/CDP HTTP endpoint behaviors vary by version; avoid assumptions about verbs.
- Over-expanding API to mimic full Playwright makes maintenance harder.

## Change guidance for AI agents

- Keep modifications minimal and explicit.
- Prefer additive compatibility changes over breaking surface changes.
- Preserve public README examples when changing signatures.
- Update changelog when behavior changes in a user-visible way.
- Do not add heavy dependencies without clear justification.
