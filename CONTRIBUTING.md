# Contributing

Thanks for contributing to playwrong.

## Scope

playwrong intentionally keeps a small API:

- CDP-first Chromium/Edge automation
- optional Firefox backend
- Playwright-like ergonomics, not full Playwright parity

Please keep features focused and avoid large abstractions unless they materially improve reliability.

## Development setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

## Guidelines

- Prefer backward-compatible API changes in `0.x` when practical.
- Add comments for non-obvious protocol behavior (especially CDP endpoint quirks).
- Keep platform behavior explicit (Windows/Linux path handling).
- Avoid adding heavy dependencies without a strong justification.

## Pull requests

Please include:

- problem statement
- behavior before/after
- minimal repro or smoke test steps

## Legal and compliance responsibility

Contributors should preserve the project's legal/compliance stance:

- `playwrong` is a general-purpose automation library and does not grant permission to access any website/service.
- End users/operators are solely responsible for lawful and authorized use.
- Contributions should not imply that maintainers/publishers assume legal responsibility for user actions.
