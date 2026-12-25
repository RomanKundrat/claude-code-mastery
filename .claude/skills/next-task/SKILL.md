---
name: next-task
description: Veď uživatele dalším úkolem kurzu — nejdřív souhrn lekce, pak krok za krokem, a průběžně zapisuj učební pomůcku. Použij, když uživatel zadá /next-task, nebo napíše „co dál“, „další úkol“, „pokračujeme v kurzu“.
---

# /next-task [N.NN]

Lekce = jeden úkol. Uživatel se učí, takže **ty instruuješ a on dělá** — příkazy spouští sám, ne ty (výjimka: když o to výslovně požádá).

## 1. Najdi úkol

Projdi `course/01-*.md` až `course/07-*.md` v pořadí a najdi první `- [ ] **N.NN**`. Když `$ARGUMENTS` obsahuje číslo úkolu, vezmi ten. Přečti z modulu **Cíl** a sekci, do které úkol patří.

## 2. Souhrn lekce (jedna zpráva, pak čekej)

Když je úkol **první ve své sekci** (A, B, C…), začni dvěma větami o celé sekci: co se v ní naučí a proč.

Pak souhrn úkolu:

- **Úkol N.NN** — zadání vlastními slovy (1 věta).
- **Co se naučíš** — funkce Claude Code / dovednost a k čemu je ve firmě (1–2 věty).
- **Co budeme dělat** — kroky jako číslovaný přehled, každý na jeden řádek, 3–7 kroků.
- **Hotovo, když** — ověřitelné kritérium.
- **Čas** — odhad v minutách.

Zakonči otázkou „Jdeme na krok 1?“ a **počkej**.

## 3. Krok za krokem

Na každý krok **jedna zpráva**:

1. **Krok X/Y: název**
2. Co udělat — přesně: kam kliknout / co napsat / jaký příkaz spustit (příkaz v bloku kódu). Kde krok trénuje konkrétní funkci (plan mode, hook, MCP…), musí ji použít.
3. Co by měl vidět, když se to povede.
4. Výzva: „Napiš, co se stalo (nebo vlož výstup).“

Pak **čekej na odpověď**. Než pustíš další krok:
- výsledek zkontroluj (přečti soubor, výstup, screenshot); když neodpovídá, vysvětli proč a dej opravný krok,
- odpověz na otázky, které po cestě vzniknou,
- když něco zajímavého vyplyne (past, trik, rozdíl oproti očekávání), poznač si to do učební pomůcky (bod 4).

Nikdy nedávej víc kroků najednou, i kdyby se uživatel zdál rychlý — když chce zrychlit, řekne „dej mi zbytek“.

## 4. Učební pomůcka (průběžně)

Soubor `study/0N-<modul>.md` (podle čísla modulu, např. `study/01-claude-cli.md`). Když chybí, založ ho podle `study/_template.md`.

Po posledním kroku úkolu do něj přidej (nebo uprav, pokud už sekce úkolu existuje) blok úkolu ve formátu ze šablony:
- **stručně** — celý blok max. ~12 řádků,
- jen to, co se uživatel **opravdu** v lekci naučil a vyzkoušel, včetně pastí, na které narazil,
- příkazy a zkratky do tabulky „Tahák“ nahoře v souboru (bez duplicit),
- 1–2 opakovací otázky s odpovědí schovanou v `<details>`.

Ukaž uživateli, co jsi zapsal (jen ten blok), a navrhni `/done N.NN`.
