# Modul 4 — MCP Servers (týden 7–8, 37 úkolů)

**Cíl:** napojit Clauda na libovolný firemní systém. Umět vybrat, nakonfigurovat a zabezpečit cizí MCP servery a napsat vlastní — to je nejprodávanější dovednost při zavádění AI ve firmě.

**Výstup:** 🚢 **Ship #2** — `ticketly-mcp` (TypeScript + C# varianta) publikovaný; `kit/mcp/` (katalog, šablona), `kit/playbook/03-mcp-security.md`.

---

## Týden 7

### A. Používání MCP
- [ ] **4.01** Architektura MCP: host / client / server, tools / resources / prompts, transport stdio vs. HTTP. Nákres → `notes/mcp.md`.
- [ ] **4.02** `claude mcp add` — GitHub MCP. Rozdíl scope local / project / user.
- [ ] **4.03** `.mcp.json` v repu sdílený týmem; tajemství přes proměnné prostředí, ne v souboru.
- [ ] **4.04** Playwright MCP: nech Clauda proklikat a otestovat UI Ticketly.
- [ ] **4.05** Databázový MCP (SQLite/Postgres) jen pro čtení — dotazy nad daty Ticketly.
- [ ] **4.06** Dokumentační MCP (aktuální docs knihoven) — porovnej odpovědi s ním a bez něj.
- [ ] **4.07** `/mcp`: stav serverů, OAuth u vzdáleného serveru.
- [ ] **4.08** Kolik kontextu stojí MCP (`/context`)? Jak pomáhá odložené načítání nástrojů (tool search)?
- [ ] **4.09** MCP resources (`@server:…`) a prompts (`/mcp__server__prompt`).
- [ ] **4.10** 🏢 `kit/mcp/catalog.md`: 10 MCP serverů pro typickou firmu (ticketing, wiki, DB, monitoring, CRM, CI) s hodnocením rizika.

### B. Vlastní MCP server
- [ ] **4.11** MCP Inspector (`npx @modelcontextprotocol/inspector`) — prohlédni cizí server.
- [ ] **4.12** Hello-world server v TypeScriptu (oficiální SDK), stdio.
- [ ] **4.13** `ticketly-mcp`: tool `list_tickets` s filtry a schématem vstupu.
- [ ] **4.14** Tooly `create_ticket`, `add_comment`, `change_status`.
- [ ] **4.15** Popisy toolů píšeš pro model: A/B test dvou verzí popisů — jak často volá Claude správný tool se správnými parametry?
- [ ] **4.16** Resource `ticket://{id}`.
- [ ] **4.17** Prompt `triage` (šablona pro třídění ticketu).

## Týden 8

- [ ] **4.18** Chyby a validace: chybové hlášky srozumitelné pro model (co je špatně a jak to opravit).
- [ ] **4.19** Stránkování a limit velikosti výstupu — nástroj nesmí vyplivnout 50k tokenů.
- [ ] **4.20** Unit a integrační testy serveru.
- [ ] **4.21** 🏢 Varianta v C# (NuGet `ModelContextProtocol`) — stejné tooly. Pro .NET firmy.
- [ ] **4.22** Streamable HTTP transport + Docker image.
- [ ] **4.23** Autentizace (OAuth / API klíč v hlavičce) a oprávnění podle uživatele.
- [ ] **4.24** Logování a observabilita volání toolů (kdo, co, kdy, jak dlouho).

### C. Bezpečnost a firma
- [ ] **4.25** 🏢 Threat model MCP: prompt injection přes data, tool poisoning, exfiltrace, přílišná oprávnění → `kit/playbook/03-mcp-security.md`.
- [ ] **4.26** Demo prompt injection: ticket se škodlivým textem. Sleduj chování, navrhni a ověř obranu.
- [ ] **4.27** Nejmenší oprávnění: read-only vs. zapisující tooly, oddělené servery.
- [ ] **4.28** 🏢 Allow/deny MCP toolů v settings (`mcp__server__tool`), managed settings pro celou firmu.
- [ ] **4.29** 🏢 Checklist pro schválení MCP serveru třetí strany.
- [ ] **4.30** Napojení na reálný systém v testovacím prostoru (vlastní Jira / Azure DevOps / Notion — ne firemní).
- [ ] **4.31** Tentýž server jako konektor v Claude Desktop / claude.ai — pro netechnické kolegy.
- [ ] **4.32** 🏢 Business case: kolik hodin měsíčně ušetří MCP nad helpdeskem — výpočet s předpoklady.

### D. Ship
- [ ] **4.33** Zabal server do pluginu (plugin s `.mcp.json`).
- [ ] **4.34** Publikuj na npm (nebo GitHub Packages); README s instalací jedním příkazem.
- [ ] **4.35** 🚢 **Ship #2:** 2–3min video „Claude řeší helpdesk přes ticketly-mcp“.
- [ ] **4.36** 🏢 `kit/mcp/template-ts/` (+ `template-cs/`): šablona pro rychlé napojení libovolného interního REST API.
- [ ] **4.37** Retro + článek „Jak napsat MCP server, který model opravdu používá správně“.
