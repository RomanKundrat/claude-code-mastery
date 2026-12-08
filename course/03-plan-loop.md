# Modul 3 — Plan & Loop Modes (týden 5–6, 21 úkolů)

**Cíl:** přestat „chatovat s AI“ a začít řídit proces: nejdřív plán, pak smyčka, která se sama ověřuje, a autonomní běhy s pojistkami.

**Výstup:** feature „SLA a eskalace“ v Ticketly, `kit/playbook/02-workflow.md`, metriky přínosu.

---

## Týden 5

### A. Plan mode
- [ ] **3.01** Plan mode (`Shift+Tab` / `--permission-mode plan`): naplánuj „přiřazování ticketů + notifikace“ bez jediné změny v kódu.
- [ ] **3.02** Iteruj plán ve 3 kolech připomínek. Co Claude v první verzi vynechal?
- [ ] **3.03** Ulož plán do `docs/plans/`, implementuj z něj v **nové** session. Stačil plán sám o sobě?
- [ ] **3.04** Tatáž velikost feature bez plánu vs. s plánem — počet oprav, čas, tokeny → `journal/metrics.md`.
- [ ] **3.05** Úroveň přemýšlení (effort / „think hard“) — na 3 úlohách zjisti, kdy se vyplatí.
- [ ] **3.06** Spike: nech rozebrat 3 varianty architektury s doporučením, bez kódu → `docs/spikes/`.
- [ ] **3.07** Vzor planner → executor: plán jako číslovaný checklist, executor dělá vždy jen jednu položku a odškrtne ji.

### B. Smyčky
- [ ] **3.08** TDD smyčka: failing test → implementace → zelená. Ty jen schvaluješ test před implementací.
- [ ] **3.09** Verify loop: dej Claudovi způsob ověření (testy, `curl`, screenshot přes Playwright) a nech iterovat do splnění kritéria.
- [ ] **3.10** Auto mode na delší úkol. Kde se zastavil a proč? Co by ses bál pustit bez dozoru?

## Týden 6

- [ ] **3.11** `/loop 10m …` — pravidelná kontrola (stav CI, nové issues).
- [ ] **3.12** `/loop` bez intervalu (self-paced): refaktoring po malých krocích, dokud neplatí měřitelné kritérium.
- [ ] **3.13** Headless smyčka: `claude -p` ve skriptu přes seznam souborů (hromadná migrace, např. nový logger).
- [ ] **3.14** Pojistky proti ujetí: limit iterací, `--max-turns`, rozpočet, stop podmínka, Stop hook.
- [ ] **3.15** Plánovaná úloha (`/schedule` — routine): noční kontrola závislostí → issue.

### C. Ship a firma
- [ ] **3.16** Feature „SLA a eskalace“ v Ticketly kompletně: plán → TDD smyčka → verify loop.
- [ ] **3.17** Procesy na pozadí: dev server / test watcher běží, Claude reaguje na jejich výstup.
- [ ] **3.18** 🏢 `kit/playbook/02-workflow.md`: standardní týmový postup (spike → plán → TDD → review) s příklady promptů.
- [ ] **3.19** 🏢 Jak měřit přínos: lead time, počet iterací, náklady na tokeny, defekty po merge. Šablona do kitu.
- [ ] **3.20** 🏢 10min prezentace „Plan mode pro tým“ — trénink na budoucí firemní školení.
- [ ] **3.21** Retro modulu.
