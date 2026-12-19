---
name: fix-until-clean
description: >
  Boucle « fix until clean » d'avant PR : revue par agents, tri des constats, correction de ce
  qui est évident, contrôles du projet (QA, tests, diagnostics, discrimination des gardes),
  nouvelle revue, jusqu'à une revue sans constat critique ni important. Les constats qui
  demandent une décision sont mis de côté et présentés en une fois à la fin. Appelé par l'étape
  « Revue » du skill pre-pr d'un projet, qui lui passe son
  profil de boucle. Aussi utilisable seul (« fix until clean », « corrige jusqu'à ce que la
  revue soit propre », /fix-until-clean) sur une branche en cours. Une simple revue sans
  correction n'est pas ce skill : lancer pr-review-toolkit:review-pr directement.
argument-hint: "[worktree, optionnel]"
---

# Fix until clean

Revue → tri → corrections → contrôles → revue, jusqu'à une revue propre. Ce skill ne crée pas
la PR : il rend la main à son appelant (le `pre-pr` du projet) avec un verdict.

## Profil de boucle

Ce qui change d'un projet à l'autre vient du **profil de boucle** :

1. la section « Profil de boucle » du `pre-pr` appelant ;
2. appelé seul : la même section dans le `pre-pr` du projet (`.claude/skills/pre-pr/SKILL.md`
   ou le plugin du projet), à défaut dans le `CLAUDE.md` ;
3. aucun profil : le déduire du `Makefile`, de `composer.json` et du `CLAUDE.md`, l'annoncer en
   tête de compte rendu, et ne pas aller plus loin que la boucle.

Le profil donne :

| Clé | Contenu |
|---|---|
| Base | branche de base (`dev`, `master`, `main`) |
| Contrôles | commandes à rejouer après chaque tour, dans l'ordre, avec leur règle d'arrêt |
| Contrôles conditionnels | ce qui ne se rejoue que si un tour touche certains fichiers (recette navigateur, matrice de bases, symfony-check complet…) |
| Revue | ce qu'on transmet à `pr-review-toolkit:review-pr` : contexte (ADR, cadrage), points sensibles |
| Langue | langue des commits et du corps de PR |
| Suivi | où consigner ce qui est reporté : outil de tickets et projet (GitHub Issues, Jira, Linear…), et comment y écrire |
| Garde-fous propres | interdits en plus de ceux ci-dessous |

## Garde-fous (toujours)

Une correction ne fait jamais :

- `@phpstan-ignore`, `@phpstan-ignore-next-line`, `@var` de complaisance, ajout à une baseline
  (PHPStan, symfony-lsp, Psalm, Rector `skip`) ;
- suppression, `markTestSkipped`, `@group` d'exclusion ou affaiblissement d'un test ou d'une
  assertion pour le faire passer ;
- affaiblissement d'une garde (droit, voter, validation, verrou, cloisonnement, état requis) ;
- modification d'un fichier hors du périmètre de la branche, sauf si le constat le désigne
  explicitement — et alors c'est écrit dans le registre ;
- nouvelle fonctionnalité, refactoring opportuniste, renommage non demandé par un constat ;
- migration de schéma, changement d'API publique ou de rétrocompatibilité : ce sont des
  **décisions** (voir le tri).

Une correction qui ne passe qu'en enfreignant un garde-fou devient une décision.

## Registre

Un fichier du dossier de travail de la session (jamais dans le dépôt),
`fix-until-clean-<branche>.md`, tenu d'un tour à l'autre :

```markdown
| # | Tour | Sévérité | Fichier:ligne | Constat (une ligne) | Statut | Suite |
|---|------|----------|---------------|---------------------|--------|-------|
| 1 | 1 | important | src/…:42 | … | corrigé (tour 1, a1b2c3d) | vérifié tour 2 |
| 2 | 1 | important | src/…:88 | … | décision | à présenter |
| 3 | 1 | nit | templates/…:12 | … | non retenu | ticket PROJ-412 |
| 4 | 2 | important | src/…:15 | … | faux positif | preuve : test X couvre déjà |
```

Statuts : `corrigé`, `décision`, `faux positif` (avec sa preuve), `non retenu`, `escaladé`.
Un constat se reconnaît d'un tour à l'autre par son fichier, sa zone et sa nature, pas par son
libellé exact.

## La boucle

Plafond : **5 tours**. Un tour :

### 1. Revue

`pr-review-toolkit:review-pr` sur la branche, avec le chemin du worktree, la base et le contexte
du profil. À partir du tour 2, lui transmettre en plus :

- le registre (constats corrigés à **vérifier**, faux positifs et décisions à **ne pas
  relancer** sauf élément nouveau) ;
- `git diff <commit de début du tour précédent>..HEAD` : ce que les corrections ont changé, à
  relire avec la même exigence que le reste.

La revue porte toujours sur toute la branche, pas seulement sur le dernier diff : une
correction peut casser ailleurs.

### 2. Tri

Chaque constat reçoit un statut :

- **À corriger** : critique ou important, valide, avec une correction évidente dans le
  périmètre et sans choix à faire ; ou nit valide qui se corrige en quelques lignes sans
  choix.
- **Décision** : plusieurs corrections raisonnables ; changement de comportement ou de
  périmètre non convenu au cadrage ; contradiction avec un ADR, le cadrage ou une maquette
  validée ; garde morte ou impossible à tester ; correction qui enfreint un garde-fou ;
  doute sur la validité du constat sans preuve possible.
- **Faux positif** : seulement avec une preuve (test, ligne de code, doc). Sans preuve, c'est
  une décision.
- **Non retenu** : nit valide mais coûteux ou discutable. Si c'est une dette réelle, il va au
  **suivi** du profil (ticket en Backlog, sans redemander si le profil le permet) ; sinon il est simplement noté.

Une décision ne bloque pas le tour : on corrige le reste et on la garde pour la fin.

### 3. Corrections

Corriger les constats « à corriger », un par un, en respectant les garde-fous. Pour une garde
ajoutée ou modifiée par une correction, écrire ou compléter le test qui la couvre.

### 4. Contrôles

Rejouer les **contrôles** du profil, dans l'ordre, puis les contrôles conditionnels concernés
par les fichiers du tour. Un contrôle cassé par une correction :

- se corrige dans le même tour (QA relancée tant que rector / cs-fixer modifient des fichiers) ;
- si ce n'est pas possible en deux essais : annuler la correction en cause
  (`git checkout -- <fichiers>` avant le commit), passer le constat en **décision** avec la
  sortie du contrôle, et continuer.

La discrimination des gardes se rejoue sur les gardes que le tour a ajoutées ou modifiées
(même procédure que dans le `pre-pr` : arbre propre, dégradation une à une, restauration par
`git checkout --`, donc après le commit du tour).

### 5. Commit du tour

Un commit par tour, dans la langue du profil, Conventional Commits, scope du `git log` :
`fix(<scope>): traiter les constats de revue (tour N)` ou
`fix(<scope>): address review findings (round N)`, avec le trailer d'attribution. Un test
ajouté peut partir dans un commit `test(<scope>): …` séparé. Noter le hash dans le registre.

### 6. Sortie ou tour suivant

- **Revue propre** : aucun constat critique ou important nouveau ou non résolu, toutes les
  corrections vérifiées, tous les contrôles verts. Les nits restants sont corrigés ou
  consignés. → sortie.
- **Non-convergence** → sortie anticipée :
  - le même constat revient après avoir été marqué `corrigé` deux fois : `escaladé` ;
  - le nombre de constats critiques et importants ne baisse pas pendant deux tours de suite ;
  - plafond de 5 tours atteint.
- Sinon : tour suivant.

## Verdict rendu à l'appelant

- **Propre** : revue propre et aucune décision en attente. L'appelant enchaîne sur la PR.
- **Propre, décisions en attente** : présenter les décisions numérotées, chacune avec le
  constat, les options et ce que je propose ; ne pas ouvrir la PR. Après les choix de
  l'utilisateur : appliquer, puis **un nouveau passage de la boucle** (au moins un tour de
  revue) avant de rendre « Propre ».
- **Non convergé** : présenter le registre, les constats escaladés et le dernier état des
  contrôles ; ne pas ouvrir la PR.

Dans tous les cas, ce qui est reporté (non retenu avec dette réelle, décision tranchée
« plus tard ») va au **suivi** du profil et y est cité par sa référence. Jamais de report en
prose dans le code, la doc ou le corps de PR.

## Ce que l'appelant reprend

Pour le compte rendu et le corps de la PR :

- nombre de tours ;
- constats corrigés (par sévérité), faux positifs écartés avec leur preuve en une ligne,
  décisions prises, tickets créés ;
- ligne de PR : « Revue par agents en N tours jusqu'à une revue propre ; X constats corrigés,
  Y écartés (faux positifs), tickets : … ».
