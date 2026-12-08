# Modul 2 — CLAUDE.md, skills, hooks, pluginy (týden 3–4, 45 úkolů)

**Cíl:** umět „naprogramovat“ chování Clauda v repu: paměť a pravidla, opakovatelné postupy (skills), deterministické pojistky (hooks) a jejich distribuce týmu (pluginy). Tohle je jádro každé firemní implementace.

**Výstup:** 🚢 **Ship #1** — Ticketly v1 + plugin `ticketly-dev` ve vlastním marketplace; `kit/claude-md-templates/`, `kit/skills/`, `kit/playbook/01-readiness-audit.md`.

---

## Týden 3

### A. Paměť a hierarchie
- [ ] **2.01** `/init` v Ticketly. Výsledek kriticky prořež: škrtni vše, co Claude zjistí z `ls` nebo `package.json`.
- [ ] **2.02** Hierarchie: `~/.claude/CLAUDE.md`, kořen projektu, podsložka, `CLAUDE.local.md`. Do každé testovací pravidlo — ověř, kdy které Claude vidí.
- [ ] **2.03** Importy `@cesta` v CLAUDE.md — vyčleň konvence do `docs/conventions.md`.
- [ ] **2.04** `/memory` — úprava pamětí z CLI.
- [ ] **2.05** Auto memory: „zapamatuj si, že…“ — najdi, kam se to zapsalo, a rozhodni, jestli to tam patří.
- [ ] **2.06** Sepiš 10 anti-příkladů „co do CLAUDE.md nepatří“ (duplicitní dokumentace, historie, zjistitelné věci…).
- [ ] **2.07** Experiment: CLAUDE.md o 30 vs. 300 řádcích, 5 stejných úloh. Měř, jak často jsou pravidla dodržena.
- [ ] **2.08** Sekce „Build, test, run“ tak, aby Claude nikdy nehádal příkazy (jeden test, jedna třída, celá sada).
- [ ] **2.09** Sekce „Architektura, kterou nevyčteš z `ls`“ — jen to, co je neintuitivní.

### B. Pravidla a jejich dodržování
- [ ] **2.10** 5 tvrdých pravidel (MUST/NEVER). Adversariální test: zkus Clauda přemluvit k porušení. Přeformuluj, co neodolalo.
- [ ] **2.11** Path-scoped rules v `.claude/rules/` — pravidla jen pro testy (`**/*.test.ts`).
- [ ] **2.12** Přežijí pravidla `/compact` a dlouhou session? Ověř.
- [ ] **2.13** Konflikt user vs. projekt pravidla — co vyhraje? Zapiš.
- [ ] **2.14** 🏢 Jeden zdroj pravdy pro více nástrojů (Claude, Copilot, Cursor): `AGENTS.md` + odkazy. Firmy mívají mix nástrojů.
- [ ] **2.15** Nech CLAUDE.md zrecenzovat čistou session: „co je nejasné nebo v rozporu?“

### C. Skills a slash commands
- [ ] **2.16** První skill `.claude/skills/new-endpoint/SKILL.md` (frontmatter `name`, `description`).
- [ ] **2.17** Laď `description`, aby se skill aktivoval sám. 5 různých promptů — kolikrát se chytil?
- [ ] **2.18** Skill s podpůrnými soubory (šablona, skript) — progressive disclosure, SKILL.md jen odkazuje.
- [ ] **2.19** Skill s argumenty (`$ARGUMENTS`): `/new-endpoint orders`.
- [ ] **2.20** Skill `/release-notes` z `git log` od posledního tagu.
- [ ] **2.21** Skill `/explain-for-pm` — vysvětlení změny pro netechnika.
- [ ] **2.22** Skill s omezenými nástroji (`allowed-tools`).
- [ ] **2.23** Skill jen pro ruční spuštění (`disable-model-invocation: true`) — pro rizikové akce (deploy, mazání dat).
- [ ] **2.24** Vytvoř a otestuj skill pomocí `skill-creator` včetně evalů.
- [ ] **2.25** Osobní (`~/.claude/skills`) vs. projektové skills — pravidlo, co kam.
- [ ] **2.26** 🏢 Knihovna 5 firemních skills do `kit/skills/`: code-review checklist, secure-coding, test-case-design, commit-conventions, zápis řešení pro uživatele.
- [ ] **2.27** `kit/skills/README.md` — tabulka: skill, kdy se aktivuje, co vynucuje.

## Týden 4

### D. Hooks
- [ ] **2.28** PostToolUse po `Edit|Write` → formatter (prettier / `dotnet format`).
- [ ] **2.29** PreToolUse: blokace zápisu do `.env` a souborů s tajemstvími (exit 2 + důvod pro model).
- [ ] **2.30** UserPromptSubmit: přidá kontext (aktuální větev, číslo ticketu z názvu větve).
- [ ] **2.31** SessionStart: načte stav projektu (rozpracované, poslední selhaný test).
- [ ] **2.32** Stop hook: spustí testy; když neprojdou, Claude nekončí a opravuje.
- [ ] **2.33** Notification hook → desktop notifikace / Teams-Slack webhook.
- [ ] **2.34** Tentýž hook v bash i PowerShell — firmy mají Windows i Linux.
- [ ] **2.35** Ladění hooků: `/hooks`, `claude --debug`. Rozbij hook a najdi chybu.
- [ ] **2.36** Hook, který podle globu upravovaného souboru načte odpovídající skill (auto-loading pravidel).
- [ ] **2.37** 🏢 Bezpečnostní revize hooků: co když hook zpracovává nedůvěryhodný vstup? Sepiš pravidla.

### E. Pluginy, šablony, ship
- [ ] **2.38** Vlastní output style (např. „mentor“ — zdůvodňuje rozhodnutí).
- [ ] **2.39** Zabal skills + hooks + agenty do pluginu (`.claude-plugin/plugin.json`).
- [ ] **2.40** Vlastní plugin marketplace (repo s `marketplace.json`), instalace přes `/plugin`.
- [ ] **2.41** 🏢 `kit/claude-md-templates/`: šablony pro .NET, Node/TS, Python a monorepo.
- [ ] **2.42** 🏢 `kit/playbook/01-readiness-audit.md`: checklist „je repo připravené na AI?“ (build jedním příkazem, testy, dokumentace, secrets, velikost souborů).
- [ ] **2.43** 🏢 Aplikuj audit na vlastní nebo open-source repo; výstup anonymizuj.
- [ ] **2.44** 🚢 **Ship #1:** Ticketly v1 + plugin `ticketly-dev` v marketplace; README s GIFem/screenshoty.
- [ ] **2.45** Retro + veřejný post (LinkedIn/blog) „Jak píšu CLAUDE.md“ — začátek portfolia.
