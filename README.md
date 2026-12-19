# dev-skills

Marketplace de skills Claude Code, sous licence MIT.

## Plugins

### `fix-until-clean`

Boucle d'avant PR : revue par agents (`pr-review-toolkit:review-pr`), tri des constats,
correction de ce qui est évident, contrôles du projet, nouvelle revue — jusqu'à une revue sans
constat critique ni important (5 tours au plus). Les constats qui demandent une décision sont
présentés en une fois à la fin ; ce qui est reporté devient un ticket dans l'outil du projet.

- **Seul** : `/fix-until-clean` sur une branche en cours. Sans profil, il déduit les contrôles du
  `Makefile`, de `composer.json` et du `CLAUDE.md`, et l'annonce.
- **Depuis le `pre-pr` d'un projet** : l'étape de revue appelle `fix-until-clean`, et le
  `pre-pr` décrit son **profil de boucle** dans une section du même nom :

  | Clé | Contenu |
  |---|---|
  | Base | branche de base (`dev`, `main`…) |
  | Contrôles | commandes à rejouer après chaque tour, dans l'ordre |
  | Contrôles conditionnels | ce qui ne se rejoue que si un tour touche certains fichiers |
  | Revue | contexte à transmettre à la revue (ADR, cadrage, points sensibles) |
  | Langue | langue des commits et du corps de PR |
  | Suivi | où vont les reports (outil de tickets, projet) |
  | Garde-fous propres | interdits en plus de ceux du skill |


## Installation

**Dans un projet** (recommandé) : déclarer la marketplace et les plugins dans le
`.claude/settings.json` du dépôt. Chaque développeur se les voit proposer quand il fait confiance
au dossier ; sinon, une fois :
`claude plugin install fix-until-clean@dev-skills --scope user`.

```json
{
    "extraKnownMarketplaces": {
        "dev-skills": {
            "source": { "source": "github", "repo": "DamienHarper/dev-skills" }
        }
    },
    "enabledPlugins": {
        "fix-until-clean@dev-skills": true,
        "pr-review-toolkit@claude-plugins-official": true
    }
}
```

**Pour soi** :

```bash
claude plugin marketplace add DamienHarper/dev-skills --scope user
claude plugin install fix-until-clean@dev-skills --scope user
claude plugin install pr-review-toolkit@claude-plugins-official --scope user
```

## Ajouter un plugin

Un dossier `plugins/<nom>/` avec `.claude-plugin/plugin.json` et ses `skills/<skill>/SKILL.md`,
déclaré dans `.claude-plugin/marketplace.json`. Toute modification d'un skill monte la version du
plugin (dans les deux fichiers), sinon les installations ne la reprennent pas.

## Licence

MIT, voir [LICENSE](LICENSE).
