# specup-workflow — plugin Claude Code `dw`

Marketplace Claude Code personnelle contenant un seul plugin, **`dw`** : un workflow de développement multi-agents réutilisable sur des monorepos TypeScript (NestJS, Next.js, Postgres, Turborepo).

- Tickets : **Linear** (serveur MCP officiel, OAuth).
- Design : **Claude Design** (canvas d'artboards publié comme artifact claude.ai, via les outils artifacts de Claude Code), phase optionnelle entre produit et spec.
- Code : **git** uniquement (fetch, pull, branches, commits, push).
- PR : abstraction **forge** configurée par projet (`.claude/workflow.json` → `forge`), GitHub MCP par défaut.
- Exécution : Claude Code en local (abonnement Max), aucune clé d'API.

```
.claude-plugin/marketplace.json     marketplace "specup-workflow"
plugins/dw/
  .claude-plugin/plugin.json        plugin "dw"
  agents/                           product-engineer, designer, em, dev, qa, doc
  skills/                           bootstrap, epic, design, spec, run, ask, doc
  hooks/                            garde-fous (guard.mjs) et notifications (notify.mjs)
  .mcp.json                         serveurs MCP linear et github
  templates/                        epic, design, spec-technique, ticket, rapport-qa, pr, adr, doc-module
  reference/                        schéma workflow.json, machine à états, conventions docs, adaptateurs forge
```

## Prérequis

- Claude Code ≥ 2.1.295, connecté avec ton abonnement (`claude` puis `/login`). La phase design (optionnelle) utilise les **artifacts** de Claude Code, donc une connexion claude.ai (Pro, Max, Team ou Enterprise), pas une clé d'API ni Bedrock/Vertex.
- `git` et **Node.js ≥ 20** dans le `PATH` (les hooks sont des scripts Node, cross-platform).
- Sous Windows : Git for Windows (fournit Git Bash, utilisé par Claude Code).
- Docker (pour Postgres des tests d'intégration des projets cibles).
- Côté **Linear**, pour chaque équipe utilisée (`/dw:bootstrap` affiche la checklist) :
  - les statuts du workflow : Backlog, Product Ready, Todo, In Progress, In QA, QA Failed, Ready for Review, Done (ou tes propres noms, mappés dans `.claude/workflow.json`) ;
  - l'intégration GitHub activée, avec « passer à Done au merge de la PR ». Sans elle, aucun bloqueur n'atteint Done et `/dw:run` ne trouve jamais de ticket prêt ;
  - recommandé : « auto-close parent issues », pour qu'une user story passe à Done quand tous ses tickets le sont.

## Installation

### Depuis le clone local (développement du plugin)

```bash
claude plugin marketplace add C:/Users/coren/dev/specup-claude-plugin
claude plugin install dw@specup-workflow
```

Une marketplace ajoutée depuis un dossier local est lue **en place** : une modification des fichiers du plugin est prise en compte par `/reload-plugins` dans une session ouverte, ou au démarrage de la session suivante.

Pour tester sans installer : `claude --plugin-dir C:/Users/coren/dev/specup-claude-plugin/plugins/dw`.

### Depuis GitHub (repo privé, autre machine)

Le repo est privé : Claude Code le clone avec **tes identifiants git** (clé SSH ou credential manager). Vérifie d'abord que `git clone` du repo fonctionne dans un terminal.

```bash
claude plugin marketplace add <owner>/<repo>          # ex. corentinbras/specup-claude-plugin
claude plugin install dw@specup-workflow
```

## Mise à jour

```bash
claude plugin marketplace update specup-workflow    # récupère le dernier commit de la marketplace
claude plugin update dw@specup-workflow             # met à jour le plugin installé
```

Dans une session : `/plugin` → onglet **Installed** → `dw`, puis `/reload-plugins`.

Côté auteur : incrémente `version` dans `plugins/dw/.claude-plugin/plugin.json` à chaque release, sinon les installations depuis GitHub restent sur la version précédente.

## Réinstallation sur une nouvelle machine

1. Installer Claude Code, git, Node.js ≥ 20, Docker ; `claude` puis `/login`.
2. Vérifier l'accès git au repo privé (`git clone` de test).
3. `claude plugin marketplace add <owner>/<repo>` puis `claude plugin install dw@specup-workflow`.
4. Recréer la variable d'environnement `GITHUB_PERSONAL_ACCESS_TOKEN` (voir ci-dessous).
5. Ouvrir `claude`, lancer `/mcp` et s'authentifier sur Linear.
6. Dans chaque projet, rien à réinstaller : `.claude/workflow.json`, `.claude/settings.json`, `CLAUDE.md` et `docs/` sont versionnés dans le projet.

Aucun secret n'est stocké dans ce repo ni dans les projets : le token GitHub vit dans une variable d'environnement de la machine, la session Linear dans le stockage sécurisé de Claude Code.

## Authentification des serveurs MCP

Le plugin déclare deux serveurs dans `plugins/dw/.mcp.json`. Ils apparaissent dans `/mcp` sous `plugin:dw:linear` et `plugin:dw:github`.

### Linear (OAuth)

1. Lancer `claude` dans n'importe quel dossier.
2. `/mcp` → `plugin:dw:linear` → **Authenticate** → valider dans le navigateur.

Si tu as déjà un connecteur Linear ailleurs (claude.ai, config utilisateur), les agents `dw` n'utilisent que `plugin:dw:linear`.

### GitHub (Personal Access Token)

Le serveur MCP distant de GitHub ne propose pas l'OAuth à Claude Code : il faut un PAT. Le plugin ne charge que les outils de lecture et de création de PR (en-tête `X-MCP-Tools`) ; l'outil de merge n'est pas exposé. En plus, le hook `guard.mjs` refuse tout outil MCP de forge dont le nom contient `merge`, `accept` ou `approve`, sauf les outils de lecture.

1. GitHub → Settings → Developer settings → **Fine-grained tokens** → Generate new token.
   - Repository access : uniquement les repos des projets.
   - Permissions : **Contents : Read-only**, **Pull requests : Read and write**, Metadata : Read-only (imposé).
   - Expiration : 90 jours conseillés.
2. Définir la variable d'environnement **utilisateur** `GITHUB_PERSONAL_ACCESS_TOKEN` :
   - Windows (PowerShell) : `[Environment]::SetEnvironmentVariable('GITHUB_PERSONAL_ACCESS_TOKEN', '<token>', 'User')` puis rouvrir le terminal.
   - macOS / Linux : `export GITHUB_PERSONAL_ACCESS_TOKEN=<token>` dans `~/.zshrc` ou `~/.bashrc`.
3. Relancer `claude`, puis `/mcp` : `plugin:dw:github` doit être **connected**.

Le push et le pull n'utilisent pas ce token : ils passent par tes identifiants git habituels.

## Utilisation dans un projet

| Commande | Rôle | Gate humain |
| :- | :- | :- |
| `/dw:bootstrap` | Repo existant : scanne et génère `CLAUDE.md`, `.claude/workflow.json`, `.claude/settings.json`, `docs/`, labels Linear, et te fait choisir le Project Linear de travail (existant, nouveau, ou aucun) ; avec la phase design, propose de capturer le langage visuel existant dans un artifact Design System. Projet vide : discovery produit, ADR de stack, **design des fondations** (design system, shell applicatif, états globaux) si la phase design est activée, puis tickets Fondations dans un Project existant ou créé (« Fondations » proposé). | Validation avant écriture ; validation de la stack avant tout code ; validation du design des fondations |
| `/dw:epic` | Session avec le product-engineer → Project Linear + user stories | Validation du Project |
| `/dw:design <project> [changements]` | (si `design.enabled`) Le designer conçoit écrans, états et parcours sur un canvas Claude Design, itère avec le product-engineer (≤ `design.maxProductRounds`), puis te soumet le canvas. À l'approbation : snapshot dans `docs/design/`, section « Design » et label `dw:designed` sur chaque story. Relancé sur un Project déjà designé, il révise le même canvas. | Validation du canvas |
| `/dw:spec <project>` | L'em écrit la spec technique, les ADR et les tickets (section Design par ticket, dérivée du design validé) | Validation avant le dev |
| `/dw:run` | Boucle : ticket prêt → dev (implémente en suivant les artboards du ticket) → qa (≤ 3 allers-retours, vérifie aussi la conformité au design) → suivant ; un ticket à la fois, ou jusqu'à `run.parallel` tickets en parallèle, chacun dans son worktree git ; récapitulatif des PR à relire | Relecture et merge des PR |
| `/dw:ask <question>` | Répond depuis `docs/` en citant les fichiers | — |
| `/dw:doc [project]` | Avec un Project : doc de fin de Project. Sans argument : met `docs/modules/` à jour pour les tickets mergés pas encore documentés. Ouvre une PR de documentation. (`/dw:run` le fait aussi automatiquement au démarrage.) | Relecture de la PR |

Rien n'est jamais poussé sur la branche de base : bootstrap, doc produit, design, spec et doc de modules arrivent chacun par une PR que tu merges. Merge la PR de bootstrap avant `/dw:epic`, celle de la doc produit avant `/dw:design` (ou `/dw:spec`), celle du design avant `/dw:spec`, et celle de la spec avant `/dw:run`.

Garde-fous (hook `guard.mjs`, actif uniquement dans les projets qui ont un `.claude/workflow.json`) : pas de force-push, pas de push sur la branche de base, pas de suppression hors du repo, pas de `git worktree remove --force` ni de worktree hors du repo, pas de merge via MCP, pas de suppression d'artifact. En cas d'erreur interne, le hook refuse l'appel par sécurité.

### Phase design (Claude Design)

Depuis le 14 décembre 2026, Claude Design n'existe plus comme produit autonome (claude.ai/design) : il vit dans les **artifacts** de Claude Code, sous la forme d'un canvas de type « Design » (artboards HTML visibles, commentables et éditables sur claude.ai). La phase design du plugin repose dessus :

1. `/dw:design <project>` lance l'agent **designer**. Il lit les stories validées (Product Ready), la doc produit et le front existant (lecture seule), dresse l'inventaire écrans × états, puis **discute avec le product-engineer** (questions, revue du canvas) via la skill, jusqu'à `design.maxProductRounds` allers-retours.
2. Quand le product-engineer approuve, le canvas t'est soumis : lien claude.ai (privé à ton compte tant que tu ne le partages pas), tableau écran → artboard → stories/AC, points ouverts. Tu peux aussi commenter directement sur le canvas.
3. À ton approbation, le designer **snapshote** le canvas dans `docs/design/<slug>.md` (écrans, parcours, textes définitifs, règles) et `docs/design/<slug>/` (sources des artboards), ajoute une section « Design » et le label `dw:designed` à chaque story, et poste `[dw:designer] design validated`. Une PR `docs/<slug>-design` est ouverte.
4. `/dw:spec` exige ce label (sauf refus explicite pour un Project sans UI) : l'em dérive la section front de la spec et la section **Design** de chaque ticket (artboards à respecter, textes, règles, écarts acceptés).
5. `/dw:run` : le dev implémente en suivant les artboards avec les composants et conventions de l'app (jamais en collant le HTML du canvas) et documente tout écart dans la PR ; la QA compare élément par élément (présence, ordre, textes mot pour mot, états, contrôles accessibles) et fait échouer tout écart non documenté.

Configuration dans `.claude/workflow.json` : `design.enabled`, `design.designSystem` (lien d'un artifact « Design System » claude.ai, ou `null`), `design.maxProductRounds`, et le label `linear.labels.designed`. `/dw:bootstrap` pose la question (recommandé « oui » dès qu'une app front existe).

Au bootstrap, le design n'attend pas le premier `/dw:epic` :
- **projet vide** : après la validation de l'architecture, le designer conçoit les fondations visuelles (design system en artifact claude.ai si tu l'acceptes, shell applicatif, écran d'accueil vide, authentification si prévue, états globaux, écrans de patterns formulaire et liste), revus par le product-engineer puis par toi. L'em s'en sert pour écrire les tickets Fondations du front (tokens et thème, shell, composants de base) avec leur section Design ;
- **repo existant** : le designer peut capturer le langage visuel déjà en place (tokens, composants, patterns lus dans le code) dans un artifact Design System, qui devient `design.designSystem`. Les agents ne changent jamais le partage d'un canvas et ne suppriment jamais d'artifact (hook + liste d'autorisations).

### Exécutions parallèles (`run.parallel`)

Par défaut `/dw:run` construit un ticket à la fois dans le checkout principal. Avec `run.parallel` > 1 (maximum 4), il ouvre jusqu'à N **lanes** en même temps. Une lane est le cycle complet d'un ticket : dev → QA → (rework → QA)… jusqu'à Ready for Review, escalade ou blocage. Dans une lane tout reste séquentiel, et dev et QA restent deux agents à contextes séparés ; seules les lanes tournent en parallèle.

Configuration dans `.claude/workflow.json` :

```json
"run": { "parallel": 2, "worktreesDir": ".dw/worktrees", "install": null }
```

- `parallel` : nombre de lanes (1 = comportement d'origine, aucun worktree, commentaires Linear et récapitulatif identiques).
- `worktreesDir` : dossier des worktrees, un par ticket (`.dw/worktrees/<ID>`), sous le repo. Le bootstrap ajoute `.dw/` à `.gitignore` (et à `.prettierignore` s'il existe) ; Turborepo hache via git et ignore donc ce dossier. Sur un projet déjà bootstrappé, `/dw:run` l'ajoute à `.git/info/exclude` s'il manque.
- `install` : commande d'installation lancée dans chaque worktree neuf ; `null` = dérivée de `packageManager` (`pnpm install --frozen-lockfile`, `npm ci`, …).

Déroulé : l'orchestrateur garde le checkout principal sur la branche de base, tire la base une fois par round, crée le worktree de chaque ticket (`git worktree add … <remote>/<base>` pour un nouveau ticket, la branche existante pour un rework ou une reprise), passe `workdir` au dev et à la QA, puis supprime le worktree quand la lane se termine (`git worktree remove`, jamais de `rm -rf`, jamais de suppression de branche). Avant de compter un ticket comme livré, il vérifie que la branche se merge encore proprement dans la base (`git merge-tree`) ; sinon le dev reprend la branche pour merger la base et relancer la vérification, sans changement de statut. Un blocage ou une escalade arrête le run comme avant, mais laisse les autres lanes finir leur étape en cours ; leurs worktrees restent en place, listés dans le récapitulatif, et sont réutilisés au run suivant.

Règles de sélection : l'ordre reste In QA, QA Failed, In Progress, puis Todo prêts par priorité et ancienneté. Deux tickets portant le même ensemble de labels d'app ne démarrent pas dans le même round, sauf s'il n'y a rien d'autre. Les tickets qui touchent le packaging, les login items, les notifications ou l'installation de l'app sur la machine sont **sérialisés** : jamais deux en même temps, en dev comme en QA, mais les autres lanes tournent à côté (elles ne lancent que des tests et au plus une app headless avec son propre dossier de données). Un ticket dont la description contient la ligne exacte `Run alone: yes` (posée par l'em quand une vérification manuelle a besoin de toute la machine) est **solo** : rien d'autre ne tourne pendant lui. Les deux niveaux se déduisent du ticket, sans réglage.

Ce qui reste séquentiel et ce que ça coûte : les itérations QA d'une lane ; la doc de début de run ; `env.start` lancé une fois pour toutes les lanes, donc les suites d'intégration partagent la même base de données locale (à isoler côté projet si elles s'écrivent dessus). Plus de lanes = plus de conflits sur les fichiers partagés (index d'exports de packages, lockfile, `INDEX.md`), que le dev résout en mergeant la base avant chaque PR et chaque rework. Règle pratique : 2 à 3 lanes quand les tickets prêts touchent des apps différentes ; 1 pour les tickets Fondations, qui touchent tous les mêmes fichiers.

Détails : `plugins/dw/reference/` (schéma de `workflow.json`, machine à états Linear, conventions de documentation, adaptateurs forge).

## Développement du plugin

```bash
claude plugin validate .                 # marketplace + plugin
claude plugin validate plugins/dw --strict
node --test plugins/dw/hooks/scripts/guard.test.mjs   # tests des garde-fous
```
