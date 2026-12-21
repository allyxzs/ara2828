# Contributing to ARA 2828 — Time Chronicler · Old Maps

Thanks for helping this local-first, trilingual history & heritage agent.

## Ground rules
- **Local-first**: no accounts, trackers, external APIs or network calls; works offline from disk.
- **i18n parity**: every string in English, Português (PT-BR) and Español; update all three READMEs and `docs/guide.md` together.
- **Chronology honesty**: date ranges over false precision; distinguish print, survey and information dates.

## Develop & test
```sh
node tests/run.mjs
```
Must pass before a PR; CI runs the same command.

## Pull requests
One topic per PR; state languages touched and how you verified EN/PT/ES.

## Português
Mantenha local-first, paridade EN/PT/ES e rode `node tests/run.mjs` antes do PR; use intervalos de datas.

## Español
Mantén local-first, paridad EN/PT/ES y ejecuta `node tests/run.mjs` antes del PR; usa intervalos de fechas.
