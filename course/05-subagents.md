# Modul 5 — Parallel Subagents (týden 9–10, 26 úkolů)

**Cíl:** škálovat práci — delegovat na specializované agenty, pouštět práci paralelně, postavit vlastního agenta nad Agent SDK. A vědět, kdy se to **nevyplatí**.

**Výstup:** 🚢 **Ship #3** — AI triage bot pro Ticketly (Agent SDK + `ticketly-mcp`); `kit/agents/`.

---

## Týden 9

### A. Subagenti
- [ ] **5.01** Vestavění agenti (Explore, Plan, general-purpose): kdy je Claude volá sám? Sleduj v transcriptu.
- [ ] **5.02** `/agents` — `code-reviewer` v `.claude/agents/code-reviewer.md`, jen čtecí nástroje.
- [ ] **5.03** `test-writer` s levnějším modelem pro rutinu. Kvalita vs. cena.
- [ ] **5.04** `security-auditor` napojený na skill secure-coding z kitu.
- [ ] **5.05** Delegace průzkumu: agent vrací závěr, ne výpis souborů. Změř úsporu kontextu hlavní session.
- [ ] **5.06** Tři agenti paralelně na nezávislých částech (FE, BE, testy).
- [ ] **5.07** Šablona briefu pro agenta: cíl, co je vyloučeno, kde hledat, jak vypadá hotovo → `kit/agents/brief-template.md`.
- [ ] **5.08** Nezávislý reviewer: dej mu kód, ne svůj závěr (anti-anchoring). Porovnej s „zkontroluj, že je to dobře“.
- [ ] **5.09** Agent si vymyslí výsledek — jak to odhalit (požadované důkazy, `soubor:řádek`, ověřovací krok).

### B. Paralelní práce
- [ ] **5.10** `git worktree` + více Claude sessions na různých featurách současně.
- [ ] **5.11** Řízení 3 sessions najednou (terminály / desktop app) a spojení výsledků.
- [ ] **5.12** Session na pozadí + notifikace po dokončení.
- [ ] **5.13** Fan-out review: dimenze bugs / perf / security paralelně, každý nález ověřit druhým agentem.

## Týden 10

- [ ] **5.14** Cena paralelismu: tokeny vs. ušetřený čas — tabulka pro 3 scénáře.
- [ ] **5.15** Dva agenti na stejných souborech — co se pokazí? Pravidla vlastnictví souborů.
- [ ] **5.16** Claude Agent SDK (TypeScript nebo Python): vlastní agent s vlastními tooly do 50 řádků.
- [ ] **5.17** Agent SDK: subagenti, hooks a oprávnění programově.

### C. Ship a firma
- [ ] **5.18** Pipeline planner → todoer → executor → reviewer pro feature v Ticketly.
- [ ] **5.19** Auditní stopa: artefakty v `.workspace/<feature>/` (plán, todo, kroky, review) commitované s PR.
- [ ] **5.20** 🏢 `kit/agents/`: reviewer, tester, docs-writer, migrator, security-auditor.
- [ ] **5.21** 🏢 Rozhodovací strom „agent / skill / hook / prostý prompt?“ do kitu.
- [ ] **5.22** Velká migrace paralelně (30+ souborů na nové API) s ověřením po každé dávce.
- [ ] **5.23** Vlastní agent jako služba: triage nových ticketů (kategorie, priorita, návrh odpovědi).
- [ ] **5.24** 🏢 Limity a náklady: rate limits, rozpočet na běh, co dělat při přerušení.
- [ ] **5.25** 🚢 **Ship #3:** AI triage bot (Agent SDK + ticketly-mcp), demo + README.
- [ ] **5.26** Retro modulu.
