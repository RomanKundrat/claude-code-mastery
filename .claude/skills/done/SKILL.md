---
name: done
description: Uzavři úkol kurzu — zaškrtni ho, aktualizuj PROGRESS.md a deník. Použij, když uživatel zadá /done nebo napíše „hotovo“, „úkol splněn“.
disable-model-invocation: true
---

# /done [N.NN] [poznámka]

1. Urči úkol: číslo z `$ARGUMENTS`, jinak úkol, na kterém se v této session pracovalo. Když si nejsi jistý, zeptej se.
2. **Ověř kritérium hotovosti** (spusť test, zkontroluj soubor). Když neplatí, úkol nezaškrtávej a řekni, co chybí.
3. V `course/0N-*.md` změň `- [ ] **N.NN**` na `- [x] **N.NN**`.
4. V `PROGRESS.md` přepočítej sloupec Hotovo pro modul a celkový součet (spočítej `- [x]` v souborech, nehádej) a do „Poslední dokončené“ přidej nahoru řádek `YYYY-MM-DD · N.NN · krátký popis`.
5. Zkontroluj, že `study/0N-<modul>.md` obsahuje blok úkolu N.NN (formát v `study/_template.md`). Když chybí — např. úkol se dělal bez `/next-task` — doplň ho teď, stručně, jen z toho, co se v session opravdu dělalo.
6. Do `journal/YYYY-MM-DD.md` (založ, když chybí, podle `journal/_template.md`) připiš: úkol, co se povedlo, co ne, jedno poučení. Poznámku z `$ARGUMENTS` použij doslova.
7. Navrhni commit message (anglicky, conventional commits). Commit neprováděj, dokud ho uživatel neschválí.
