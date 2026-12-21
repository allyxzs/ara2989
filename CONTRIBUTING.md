# Contributing to ARA 2989 — Home Guardian · Music at Home

Thanks for helping the Home Guardian protect hearing, sleep, neighbours, children and the house while music plays.

## Local-first principles
- Works offline from `index.html`; no accounts, no tracking, no required network calls.
- Guardrails, quiet hours, room limits and checklists stay in browser storage.
- Safety guidance must never depend on a server being reachable.

## Run the tests
```sh
node tests/run.mjs
```
Tests must pass before and after your change. Add a check in `tests/run.mjs` for new strings or guard rules (volume ceilings, quiet hours, checklists).

## i18n parity (EN / PT / ES)
- Every user-facing string in English, Português (pt-BR) and Español.
- Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync: same sections, same meaning, natural wording.

## Making changes
1. Keep changes specific to the Guardian: hearing, sleep, neighbours, children, house safety.
2. Test offline; verify language switching, saved guardrails and checklist flows.
3. Run `node tests/run.mjs`; describe the risk reduced and the i18n updates.

## Accessibility
Keyboard navigation, visible focus, contrast, and warnings that do not rely on sound alone are part of done.
