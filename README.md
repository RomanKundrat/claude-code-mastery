# Claude Code Mastery — 12 týdnů, 6 modulů, 202 úkolů

Samostudijní kurz, jehož výstupem není certifikát, ale **repozitář, který dokazuje, že umíš zavést AI-assisted vývoj v jakékoli firmě**.

> Cíl: po 12 týdnech umět (1) sám efektivně vyvíjet s Claude Code, (2) postavit k němu firemní infrastrukturu
> (pravidla, skills, hooks, MCP servery, agenty, CI) a (3) tu infrastrukturu nasadit u cizího týmu — včetně bezpečnosti, nákladů a školení lidí.

## Osnova

| Týdny | Modul | Úkolů | Výstup (ship) |
|---|---|---|---|
| 1–2 | [Claude CLI](course/01-claude-cli.md) | 32 | Ticketly MVP postavené s Claudem, headless skripty |
| 3–4 | [CLAUDE.md, skills, hooks](course/02-claude-md.md) | 45 | 🚢 **Ship #1** — Ticketly v1 + vlastní plugin a marketplace |
| 5–6 | [Plan & Loop Modes](course/03-plan-loop.md) | 21 | Feature dodaná cyklem plán → smyčka → ověření, týmový workflow |
| 7–8 | [MCP Servers](course/04-mcp.md) | 37 | 🚢 **Ship #2** — `ticketly-mcp` publikovaný (TS + C# varianta) |
| 9–10 | [Parallel Subagents](course/05-subagents.md) | 26 | 🚢 **Ship #3** — AI triage bot (Agent SDK) |
| 11–12 | [Git Integration + capstone](course/06-git.md) | 41 | 🚢 **Ship #4** — Firemní implementační kit v1.0 + case study |

**Pravidla kurzu:** 80 % praxe · vlastní tempo (ale ship milníky drž) · každý úkol končí commitem · každý modul končí retrem.

## Struktura repa

```
course/        6 modulů s úkoly (checkboxy) — tvoje osnova
playground/    Ticketly — cvičná aplikace (mini helpdesk), na které vše zkoušíš
kit/           ⭐ firemní implementační kit — to, co si odneseš do každé firmy
  claude-md-templates/  šablony CLAUDE.md pro .NET, Node/TS, Python, monorepo
  skills/  agents/  hooks/  mcp/   znovupoužitelné stavební bloky
  playbook/             audit, workflow, bezpečnost, rollout, politika, ROI
  bootstrap/            skript, který kit nainstaluje do libovolného repa
study/         učební pomůcka k opakování — tahák + shrnutí a otázky ke každému úkolu
notes/         tvoje vlastní poznámky a experimenty
journal/       deník: denní zápisy, metriky, retra
.claude/       nastavení a skills tohoto repa (/next-task, /done)
PROGRESS.md    přehled plnění
```

Proč dvě větve práce: **playground** je místo, kde se učíš a děláš chyby; **kit** je destilát — co se osvědčí v playgroundu, přesuneš do kitu v obecné podobě. Kit je to, co ukazuješ firmám.

## Jak pracovat (denní rytmus, ~60–90 min)

1. `claude` v kořeni repa → `/next-task` — Claude najde další úkol a shrne, co se v lekci bude dělat.
2. Pak tě vede **krok za krokem**: jeden krok, ty ho uděláš a napíšeš výsledek, Claude zkontroluje a dá další.
3. Na konci lekce zapíše shrnutí do učební pomůcky `study/` (tahák, postup, pasti, opakovací otázky).
4. `/done` — zaškrtne úkol, aktualizuje `PROGRESS.md`, připraví zápis do `journal/`.
5. Commit (`git commit` — zprávu ti napíše Claude, ty ji schválíš).

**Opakování:** před každým novým modulem projdi `study/` předchozího modulu a odpověz na otázky.

Úkoly označené **🏢** jsou firemní: governance, bezpečnost, náklady, školení. Ty tě odlišují od „umím prompt“ k „umím to zavést“.

## Stack

- **Ticketly**: libovolný stack; doporučeno TypeScript (Node) — je to jazyk ekosystému MCP a Agent SDK.
- **MCP a Agent SDK**: TypeScript jako hlavní, **C# varianta** u klíčových úkolů — .NET firmy jsou tvůj přirozený trh.
- **CI**: GitHub Actions; u úkolů 🏢 i varianta pro Azure DevOps.

## ⚠️ Repo je veřejné

Nikdy sem nedávej kód, data, názvy systémů ani tikety zaměstnavatele či klientů. Case studies vždy anonymizuj. Klíče patří do `.env` (je v `.gitignore`) nebo do GitHub Secrets.

## Publikace na GitHub

```bash
gh repo create claude-code-mastery --public --source . --remote origin --push
```
