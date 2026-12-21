# Contributing to ARA 2906 — Organizer · Garden

Thanks for helping this local-first, trilingual garden organizer grow.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for core features. Zone maps, seed inventories and watering rotas stay on the device.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES across `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
- **Organizer focus:** zones, labels, tools, seeds, compost and seasonal rotation — not generic to-do lists.

## Develop and test
1. Open `index.html` directly; there is no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

3. CI runs the same command on Node 20 for every push and pull request.

## Pull requests
- Small, descriptive commits; update `CHANGELOG.md` for user-visible changes.
- Test narrow (phone) and wide layouts; screenshots welcome.
- Never commit personal data: real addresses, garden photos with location, or household schedules.
