# Modul 1 — Claude CLI (týden 1–2, 32 úkolů)

**Cíl:** ovládat CLI tak, aby ruce nemusely myslet: kontext, režimy, oprávnění, headless skriptování. Na konci stojí první aplikace postavená s Claudem.

**Výstup:** `notes/cli-cheatsheet.md`, `notes/prompting.md`, `scripts/`, `playground/ticketly` MVP.

---

## Týden 1

### A. Instalace a orientace
- [ ] **1.01** Nainstaluj Claude Code (native installer), ověř `claude --version`, přihlas se. Do deníku zapiš, jaký účet/plán používáš a proč.
- [ ] **1.02** Založ toto repo na GitHubu (`gh repo create`, viz README), naklonuj ho a spusť v něm `claude`.
- [ ] **1.03** Projdi `/help` a vypiš do `notes/cli-cheatsheet.md` 15 příkazů a zkratek, které budeš používat nejčastěji.
- [ ] **1.04** Zeptej se Clauda „vysvětli mi tohle repo“. Porovnej s realitou — co trefil, co si domyslel?
- [ ] **1.05** `/model`: stejnou úlohu zadej dvěma modelům. Porovnej kvalitu, rychlost a cenu (`/cost`). Závěr do cheatsheetu.
- [ ] **1.06** Nastav statusline (`/statusline`) — model, větev, zaplnění kontextu.

### B. Kontext a konverzace
- [ ] **1.07** `@soubor` — nech vysvětlit konkrétní soubor; pak `@složka/`. Jaký je rozdíl oproti „najdi si to“?
- [ ] **1.08** `!` bash mode — spusť příkaz a nech Clauda reagovat na výstup.
- [ ] **1.09** Vlož screenshot (chyba, UI návrh) a nech ho analyzovat / převést na kód.
- [ ] **1.10** `/clear` vs `/compact` na dlouhé konverzaci. Kdy který? Zapiš.
- [ ] **1.11** `claude --continue` a `claude --resume` — naváž na včerejší práci.
- [ ] **1.12** Rewind (`Esc Esc` / `/rewind`): nech Clauda udělat špatnou změnu a vrať kód i konverzaci.
- [ ] **1.13** `/context` — co zabírá kontextové okno? Co z toho můžeš ovlivnit?
- [ ] **1.14** Tři verze téhož zadání: vágní / konkrétní / s kritérii hotovosti a způsobem ověření. Porovnej výsledky → `notes/prompting.md`.

### C. Režimy, oprávnění, nastavení
- [ ] **1.15** Projdi režimy přes `Shift+Tab` (default, accept edits, plan, auto). Ke každému: kdy ho použít a kdy nikdy.
- [ ] **1.16** `.claude/settings.json`: allow pro `npm test`/`git status`, deny pro čtení `.env` a `rm -rf`. Ověř, že deny opravdu blokuje.
- [ ] **1.17** User vs project vs local settings — vytvoř všechny tři s kolidujícím pravidlem a zjisti prioritu.
- [ ] **1.18** Zapni sandbox (`/sandbox`). Co projde, co ne? Kdy ho firmě doporučíš jako výchozí?
- [ ] **1.19** `/config` — vyzkoušej output styles (Explanatory, Learning). Který ti pomáhá se učit?

## Týden 2

### D. Headless a skriptování
- [ ] **1.20** `claude -p "…"` — jednorázový dotaz, výstup do souboru.
- [ ] **1.21** `--output-format json` + `jq` — vytáhni výsledek, počet tahů a cenu.
- [ ] **1.22** Pipe: `git diff --staged | claude -p "napiš commit message"` → alias / skript.
- [ ] **1.23** `scripts/explain-error` (bash i PowerShell): log chyby na vstupu → vysvětlení a návrh opravy.
- [ ] **1.24** Headless bezpečně: `--allowedTools`, `--permission-mode`, `--max-turns`. Co se stane, když nástroj chybí?
- [ ] **1.25** `--output-format stream-json` — zpracuj stream malým Node/Python skriptem (průběžný výpis toolů).

### E. Ticketly MVP (první skutečná aplikace)
- [ ] **1.26** S Claudem navrhni doménu a API Ticketly (tickety, komentáře, stavy, priority) → `playground/ticketly/docs/design.md`. Kód zatím ne.
- [ ] **1.27** Nech vygenerovat kostru ve zvoleném stacku; ověř, že běží a má test runner.
- [ ] **1.28** CRUD + validace + testy. Ty jen zadáváš a reviewuješ — ani řádek ručně.
- [ ] **1.29** Jednoduché web UI (seznam, detail, nový ticket).
- [ ] **1.30** Bug hunt: záměrně zanes 3 chyby (v jiné session), pak nech Clauda je najít jen z popisu symptomů.
- [ ] **1.31** 🏢 Metriky: u 1.27–1.29 zapiš odhad bez AI vs. reálný čas s AI → `journal/metrics.md`. Použiješ je v ROI (6.35).
- [ ] **1.32** Retro modulu → `journal/retro-01.md`: co fungovalo, kde Claude selhal a proč (kontext? zadání? chybějící ověření?).
