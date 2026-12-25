# Modul 7 — Vývoj AI systémů (týden 13–18, 50 úkolů)

**Cíl:** moduly 1–6 tě naučily vyvíjet *s* AI. Tady stavíš **systémy, které mají AI uvnitř**: hledají ve firemních znalostech, pamatují si, volají nástroje, spolupracují a běží v produkci — s měřenou kvalitou, náklady a bezpečností.

**Výstup:** 🚢 **Ship #5** — Ticketly Assistant nasazený v cloudu; `kit/ai-systems/` (referenční architektura, eval sada, bezpečnostní checklist).

**Předpoklady:** moduly 4 (MCP) a 5 (Agent SDK). Z modulu 6 stačí část A–C.

**Stack:** hlavní jazyk C# (.NET), ať se to dá nasadit ve .NET firmách; Python tam, kde jsou knihovny výrazně dál (GraphRAG, evaly). Model a embeddingy drž za vlastním rozhraním, ať jdou vyměnit.

**Projekt modulu — Ticketly Assistant:** odpovídá na dotazy podpory z historie ticketů a znalostní báze, cituje zdroje a umí ticket založit nebo upravit. Data jsou vždy syntetická.

**Pravidlo modulu:** nejdřív změř, pak vylepšuj. Každá technika musí v evalech porazit jednodušší variantu, jinak ji zahoď.

---

## Týden 13

### A. Základy a měření kvality
- [ ] **7.01** Volání LLM API přímo z C#: zpráva, streaming, volání nástroje, strukturovaný výstup podle JSON schématu. Bez frameworku, ať víš, co framework schovává.
- [ ] **7.02** Syntetická data: nech vygenerovat 200 ticketů a 30 článků znalostní báze, včetně duplicit, zastaralých verzí a protichůdných informací.
- [ ] **7.03** Eval sada: 40 otázek se správnou odpovědí a zdrojem, z toho 8 takových, na které data odpověď **nemají**.
- [ ] **7.04** Eval runner: měř nalezení správného zdroje (recall@k), správnost odpovědi, cenu a latenci. Výsledky ukládej, ať jdou porovnat mezi verzemi.
- [ ] **7.05** LLM jako hodnotitel: porovnej ho s vlastním ručním hodnocením 20 odpovědí. Kde se rozchází a dá se mu věřit?

### B. Hybridní RAG
- [ ] **7.06** Baseline bez RAG: celou znalostní bázi dej do kontextu. Kdy to stačí a RAG vůbec nepotřebuješ?
- [ ] **7.07** Chunking: pevná délka vs. podle struktury dokumentu. Porovnej v evalech.
- [ ] **7.08** Embeddingy a vektorové hledání (pgvector nebo SQL Server s vektorovým typem).

## Týden 14

- [ ] **7.09** Fulltext (BM25): najdi 5 dotazů, kde poráží vektory (kódy chyb, čísla ticketů, názvy), a 5, kde prohrává.
- [ ] **7.10** Hybrid: spoj oba výsledky přes Reciprocal Rank Fusion. O kolik stoupl recall?
- [ ] **7.11** Reranking výsledků. Vyplatí se jeho cena a latence?
- [ ] **7.12** Citace a „nevím“: každé tvrzení má zdroj, na 8 otázek bez odpovědi systém přizná, že neví.
- [ ] **7.13** 🏢 Oprávnění v RAG: uživatel nesmí dostat obsah, ke kterému nemá přístup. Filtruj **při hledání**, ne v promptu, a dolož to testem.

### C. Knowledge graph
- [ ] **7.14** Navrhni ontologii Ticketly: zákazník, produkt, závada, řešení a vztahy mezi nimi.
- [ ] **7.15** Extrakce entit a vztahů z textu ticketů do grafu (Neo4j nebo tabulky v SQL). Změř přesnost na 20 ticketech.
- [ ] **7.16** Sloučení duplicitních entit („Novák s.r.o.“ = „Novák, sro“).
- [ ] **7.17** GraphRAG: otázky přes více skoků („které závady sdílí zákazníci se stejným produktem?“). Porovnej s hybridním RAG.
- [ ] **7.18** 🏢 Rozhodovací tabulka: dlouhý kontext / hybridní RAG / graf / obyčejné SQL. Kdy co a za kolik → `kit/ai-systems/retrieval-decision.md`.

## Týden 15

### D. Context engineering a paměť
- [ ] **7.19** Rozpočet kontextu: změř, kolik tokenů berou instrukce, nástroje, historie a nalezené dokumenty. Co jde pryč bez ztráty kvality?
- [ ] **7.20** Prompt caching: uspořádej kontext od stabilního po proměnlivý a změř úsporu.
- [ ] **7.21** Dlouhá konverzace: kompakce a shrnutí. Ověř evalem, co se při nich ztratí.
- [ ] **7.22** Krátkodobá paměť: stav konverzace přežije restart služby.
- [ ] **7.23** Dlouhodobá paměť: co si o uživateli pamatovat, kdy zapsat, jak opravit zastaralé.
- [ ] **7.24** 🏢 Paměť a GDPR: výpis, výmaz a doba uchování. Otestuj, že smazaný údaj se v odpovědi už neobjeví.

### E. Multimodalita a code interpreter
- [ ] **7.25** Screenshot chyby jako vstup: systém z něj vytáhne text chyby a najde řešení.
- [ ] **7.26** Dokumenty: strukturovaná data ze skenu faktury nebo dodacího listu, s validací a označením nejistých polí.
- [ ] **7.27** Obrázky a tabulky v RAG: jak indexovat PDF, kde je odpověď jen v grafu nebo tabulce.
- [ ] **7.28** Code interpreter: „ukaž trend ticketů za půl roku“ → model napíše kód, ten proběhne v izolovaném kontejneru a vrátí graf.
- [ ] **7.29** Zabezpeč sandbox: bez sítě, limit času a paměti, jen dočasný disk. Zkus z něj utéct a zapiš výsledek.

## Týden 16

### F. Harness, orchestrace, multiagentní systémy
- [ ] **7.30** Vlastní agent harness: smyčka model → nástroj → výsledek, s limitem kroků, rozpočtem a zrušením. Do 150 řádků.
- [ ] **7.31** Připoj `ticketly-mcp` z modulu 4 jako zdroj nástrojů harnessu.
- [ ] **7.32** Totéž ve frameworku (Microsoft Agent Framework nebo Claude Agent SDK). Co ušetřil a co ti vzal z rukou?
- [ ] **7.33** Workflow vs. agent: vyřízení reklamace jako pevný graf kroků a jako volný agent. Porovnej spolehlivost, cenu a laditelnost.
- [ ] **7.34** Odolný běh: workflow přežije pád procesu, kroky jsou idempotentní, opakování nezaloží ticket dvakrát.
- [ ] **7.35** Člověk ve smyčce: rizikový krok (vrácení peněz, smazání) čeká na schválení, klidně do druhého dne.
- [ ] **7.36** Multiagentní verze: koordinátor + specialisté (hledání, analýza, odpověď). Předávej strukturovaně, ne celou konverzaci.
- [ ] **7.37** Porovnej 7.36 s jedním agentem v evalech. Napiš poctivě, jestli se víc agentů vyplatilo.

## Týden 17

### G. Bezpečnost
- [ ] **7.38** 🏢 Threat model podle OWASP Top 10 for LLM Applications → `kit/ai-systems/threat-model.md`.
- [ ] **7.39** Nepřímý prompt injection: útok schovaný v článku znalostní báze, v ticketu a v obrázku. Zaveď obranu mimo prompt (oprávnění, schvalování, oddělení dat od instrukcí).
- [ ] **7.40** Nástroje běží pod identitou uživatele, ne pod všemocným servisním účtem.
- [ ] **7.41** Únik dat: osobní údaje v promptech a lozích, tajemství, odkazy a obrázky v odpovědi jako cesta ven.
- [ ] **7.42** Red-team sada 25 útoků, spouští se v CI jako regresní test.

### H. Nasazení do produkce
- [ ] **7.43** Docker image a `compose` celého systému (API, databáze, sandbox).
- [ ] **7.44** Nasazení do cloudu (Azure Container Apps nebo obdoba), infrastruktura jako kód, přístupy přes managed identity. Nastav rozpočtový alert **před** prvním nasazením.
- [ ] **7.45** Observabilita: OpenTelemetry trace celého běhu (model, nástroje, hledání), s tokeny a cenou na dotaz.

## Týden 18

- [ ] **7.46** Evaly jako brána v CI: změna promptu, modelu nebo indexu, která zhorší kvalitu, neprojde.
- [ ] **7.47** Provoz: rate limity, timeouty, záložní model, postupné nasazení nové verze a rollback promptu.
- [ ] **7.48** 🏢 Náklady a předpisy: cena na dotaz a na měsíc při 1 000 uživatelích; zařazení systému podle EU AI Act a povinnosti, které z toho plynou.

### I. Ship
- [ ] **7.49** 🚢 **Ship #5:** Ticketly Assistant v cloudu + `kit/ai-systems/` (referenční architektura, eval šablona, checklisty), README s výsledky evalů a demo video. Tag `v2.0`.
- [ ] **7.50** Retro modulu + 10min obhajoba architektury: proč tyhle volby, co jsi zahodil a jaká čísla k tomu vedla.

---

## Kde najdeš která témata

| Téma | Úkoly |
|---|---|
| Hybridní RAG | 7.06–7.13 |
| Knowledge graph | 7.14–7.18 |
| MCP a agent harness | modul 4, 7.30–7.32 |
| Context engineering | 7.19–7.21 |
| Multimodalita | 7.25–7.27 |
| Paměť | 7.22–7.24 |
| Code interpreter | 7.28–7.29 |
| Orchestrace workflow | 7.33–7.35 |
| Multiagentní systémy | modul 5, 7.36–7.37 |
| Bezpečnost | 7.13, 7.29, 7.38–7.42 |
| Nasazení do produkce | 7.43–7.48 |
| Evaly (měření kvality) | 7.03–7.05, 7.46 |
