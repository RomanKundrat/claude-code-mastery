---
name: next-task
description: Najdi další nesplněný úkol kurzu a připrav ho. Použij, když uživatel zadá /next-task, nebo napíše „co dál“, „další úkol“, „pokračujeme v kurzu“.
---

# /next-task

1. Projdi `course/01-*.md` až `course/06-*.md` v pořadí a najdi první řádek `- [ ] **N.NN**`. Pokud `$ARGUMENTS` obsahuje číslo úkolu (např. `2.17`), vezmi ten.
2. Přečti z modulu úvodní **Cíl** a sekci, do které úkol patří — kvůli kontextu.
3. Odpověz uživateli krátce:
   - **Úkol N.NN** — zadání vlastními slovy.
   - **Co trénuješ** — jaká funkce Claude Code / dovednost, a proč je důležitá při zavádění ve firmě.
   - **Postup** — 3–6 kroků. Kde úkol cvičí konkrétní funkci (plan mode, hook, MCP…), postup ji musí použít.
   - **Hotovo, když** — ověřitelné kritérium (test prošel, soubor existuje, příkaz vrací X).
   - U úkolů s 🏢 navíc jednou větou: co z toho patří do `kit/`.
4. Nic nezačínej implementovat, dokud uživatel neřekne.
