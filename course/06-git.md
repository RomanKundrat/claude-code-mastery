# Modul 6 — Git Integration + capstone (týden 11–12, 41 úkolů)

**Cíl:** zapojit Clauda do celého životního cyklu změny — od commitu přes PR a review po CI — bezpečně a auditovatelně. Pak vše složit do **firemního implementačního kitu**, který nasadíš kdekoli.

**Výstup:** 🚢 **Ship #4** — `kit/` v1.0 (bootstrap, playbooky, politika, školení, ROI) + anonymizovaná case study; tag `v1.0`.

---

## Týden 11

### A. Git lokálně
- [ ] **6.01** Commity s Claudem: conventional commits, pravidlo v CLAUDE.md, ukázky dobré a špatné zprávy.
- [ ] **6.02** Velkou změnu rozděl do logických commitů.
- [ ] **6.03** Merge konflikt: Claude nejdřív vysvětlí záměr obou stran, pak řeší.
- [ ] **6.04** `git bisect` s Claudem — najdi commit, který rozbil test.
- [ ] **6.05** Archeologie: „proč je tenhle kód takhle?“ (`git log -L`, `blame`, PR historie).
- [ ] **6.06** Úklid větve před PR (neinteraktivní rebase, squash).
- [ ] **6.07** Konvence pojmenování větví — hook kontroluje, Claude dodržuje.
- [ ] **6.08** Git pre-commit hook + Claude hook: kontrola tajemství před commitem.
- [ ] **6.09** Co se necommituje: `CLAUDE.local.md`, `settings.local.json`, `.env` — `.gitignore` šablona do kitu.
- [ ] **6.10** Worktree workflow od založení větve po úklid.

### B. GitHub a PR
- [ ] **6.11** `gh` + Claude: issue → větev → implementace → PR.
- [ ] **6.12** Šablona PR description; Claude ji vyplní z diffu a issue.
- [ ] **6.13** `/review` lokálně před pushem.
- [ ] **6.14** `/security-review` na větvi.
- [ ] **6.15** Zapracování review: Claude přečte vlákna PR, opraví, odpoví.
- [ ] **6.16** `/install-github-app` — Claude GitHub App.
- [ ] **6.17** `anthropics/claude-code-action`: `@claude` v issue a PR.
- [ ] **6.18** Automatické review každého PR podle pravidel z CLAUDE.md.
- [ ] **6.19** Issue s labelem → draft PR automaticky; merge jen po lidském review.
- [ ] **6.20** Release notes / changelog při tagu.
- [ ] **6.21** Selhalé CI → Claude navrhne opravu komentářem v PR.

### C. Bezpečnost a governance
- [ ] **6.22** 🏢 Tajemství v CI: API klíč v Secrets, nebo Bedrock/Vertex přes OIDC. Nikdy v kódu.
- [ ] **6.23** 🏢 Branch protection: AI nemerguje, povinný lidský review.
- [ ] **6.24** 🏢 Minimální `permissions:` workflow a omezené nástroje v Action.
- [ ] **6.25** 🏢 Prompt injection přes text issue/PR — demo a obrana.
- [ ] **6.26** 🏢 Atribuce AI commitů (`Co-Authored-By`) a firemní politika k ní.
- [ ] **6.27** 🏢 Varianta pro Azure DevOps / GitLab: headless `claude -p` v pipeline.
- [ ] **6.28** 🏢 Náklady CI: cena review na PR, limity, kdy review spouštět.
- [ ] **6.29** 🏢 Audit: kde je stopa toho, co AI udělala a kdo to schválil.

## Týden 12 — Capstone: implementace ve firmě

### D. Kit v1.0
- [ ] **6.30** `kit/playbook/04-rollout.md`: pilot (1 tým) → rozšíření → celá firma; kritéria přechodu mezi fázemi.
- [ ] **6.31** `kit/playbook/05-ai-policy.md`: šablona politiky (jaká data smí ven, tajemství, licence kódu, odpovědnost za merge).
- [ ] **6.32** `kit/settings/managed-settings.json`: povolené nástroje, MCP allowlist, deny pravidla pro celou firmu.
- [ ] **6.33** `kit/playbook/06-onboarding.md`: první den vývojáře v AI workflow.
- [ ] **6.34** `kit/training/`: dvoudenní firemní školení (zkrácená verze tohoto kurzu) — osnova, cvičení, slides.
- [ ] **6.35** `kit/playbook/07-roi.md`: ROI kalkulačka z tvých metrik (1.31, 3.04, 3.19, 4.32).
- [ ] **6.36** `kit/bootstrap/`: skript, který do libovolného repa nainstaluje CLAUDE.md šablonu, settings, hooks, skills, agenty a CI workflow — s detekcí stacku.
- [ ] **6.37** Bootstrap vyzkoušej na 3 open-source repech v různých jazycích; zapiš, co selhalo, a oprav.
- [ ] **6.38** Case study: pilot u skutečného týmu (anonymizovaně) — stav před, zásah, výsledky, poučení.
- [ ] **6.39** 🚢 **Ship #4:** tag `v1.0`, GitHub Release, README repa jako portfolio (co umíš, odkazy na všechny shipy).
- [ ] **6.40** 45min workshop „Zavedení Claude Code ve firmě“ — odprezentuj (tým, meetup, nahrávka).
- [ ] **6.41** Závěrečné retro + plán dál: co prohloubit, komunita, konzultační nabídka.
