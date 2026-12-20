# Contributing to ARA 2666 — Meteorologist · Seasons

Thanks for helping this local-first, trilingual (EN/PT/ES) earth & climate agent grow.

## Principles
- **Local-first:** works offline from `index.html`; no accounts, trackers or required network. User data stays in the browser.
- **i18n parity:** every string in English, Português (Brasil) and Español with equal coverage.
- **Meteorological honesty:** distinguish forecast probability from certainty, seasonal outlooks from daily forecasts, and never present educational content as an official warning.

## Workflow
1. Open `index.html` locally; test in all three languages.
2. Run `node tests/run.mjs` — must pass before committing.
3. Update `docs/guide.md` and `examples/scenarios.md` with EN/PT/ES parity when behavior changes.
4. Add a `CHANGELOG.md` entry; keep commits small and descriptive.

## Português
Mantenha local-first, paridade EN/PT/ES e honestidade meteorológica. Rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first, paridad EN/PT/ES y honestidad meteorológica. Ejecuta `node tests/run.mjs` antes de enviar.
