# Dokploy App — instructions agents

Client natif **Tauri 2** (bureau Linux/Windows/macOS + **Android**) pour piloter **plusieurs
serveurs Dokploy**. UI **Vue 3 + TypeScript + Vite**, **shadcn-vue** (Reka UI), **Tailwind CSS v4**.

Ce fichier est le point d'entrée pour tout agent de codage. Il ne contient que le **spécifique au
projet** : les règles globales de la machine sont déjà chargées par ailleurs (`~/.claude/CLAUDE.md`,
`~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`) — ne pas les recopier ici.

## Commandes

```bash
bun install                                  # dépendances
bun run tauri dev                            # app desktop complète (recommandé)
bun run dev                                  # UI seule dans le navigateur, :1420
bun run build                                # typecheck (vue-tsc) + build front
bun run tauri build                          # binaires et bundles
cargo check --manifest-path src-tauri/Cargo.toml
bun tauri android init                       # une seule fois
bun tauri android dev                        # appareil ou émulateur
bun tauri android build --apk
bun tauri icon app-icon.png                  # régénère src-tauri/icons depuis le master racine
```

Pas de runner de tests pour l'instant. `phpstan` est cassé sur cette machine, ne pas l'invoquer.

## Carte du code

| Chemin | Rôle |
|---|---|
| `src/lib/api/client.ts` | `createClient(instance)`, `request()`, `ApiError`, header `x-api-key` |
| `src/lib/api/<tag>.ts` | un fichier par tag Dokploy (`applications.ts`, `projects.ts`, `databases.ts`…) |
| `src/stores/` | Pinia : `instances`, `settings`, puis un store par domaine |
| `src/pages/`, `src/components/` | vues et composants ; shell dans `AppShell` |
| `src/components/ui/` | **généré par shadcn-vue — ne pas éditer à la main** |
| `docs/` | spec, architecture, ui-ux, api, règles, roadmap (la conception fait foi) |
| `.ai-memory/` | contexte vérifié : pièges, commandes, erreurs, sources |
| `openapi.json` | référence API — **enveloppée** : `jq '.result.data.json'` pour le vrai document |

Routes : `/` (liste des instances), `/dashboard` (agrégé), `/s/:instanceId/...` (tout le reste).
Hash history obligatoire (webview Tauri).

## Invariants (non négociables)

1. **Multi-instance structurel.** Toute fonction de `src/lib/api/*` prend l'`instance` ou
   l'`instanceId` en premier argument ; le client vient de `createClient(instance)`. Jamais de
   singleton, jamais d'« instance active » implicite, jamais de clé API globale. Toute clé de cache
   est préfixée par l'`instanceId`. Fan-out : `Promise.allSettled`, jamais `Promise.all`.
   Une fuite de données entre deux instances est l'incident le plus grave possible ici.
2. **Garde-fou production.** Le nom de l'instance et le badge `PROD` sont toujours visibles. Toute
   action destructive sur une instance `isProd` (deploy, stop, delete, rebuild, clean*, prune) exige
   la saisie de son label.
3. **Deux cibles dès le premier écran.** Chaque écran doit tenir à 360 px *et* en 1440 px, et toute
   liste a ses 5 états : chargement, vide, erreur, **instance injoignable**, contenu.
4. **Interdits** : `any`, couleur en dur, `fetch`/`axios` direct dans un composant, dépendance
   ajoutée sans nécessité, features cloud Dokploy dans l'UI (`cloudServer`, `stripe`, `licenseKey`,
   `whitelabeling`, `sso`, `scim`, `ai`).

## API Dokploy — pièges vérifiés

- Endpoints **plats** de type tRPC : `GET /project.all`, `POST /application.deploy`. Quelques
  getters sont en **POST** (`/settings.getUpdateData`).
- Auth : header `x-api-key`. `baseUrl` **inclut `/api`** et ne doit pas finir par un slash.
- **Pas de pagination**, **pas de WebSocket** ni SSE → tout suivi passe par du **polling**.
- Réponses **non typées** dans l'OpenAPI (`properties: {}`) : typer à la main, valider à l'usage.
- IDs nanoid (`klZKsyw5g-QT_jrWJ5T-w`), pas des entiers.
- Erreur = `{"message": "..."}` avec un code HTTP.

## Suivi des tâches — Kaneo

Le board du projet est la source de vérité pour l'avancement (le code et `docs/` restent la
référence technique).

| Élément | Valeur |
|---|---|
| Serveur MCP | `kaneo` |
| Workspace | `GAiYlKA3Nr2yEh3Ea40IY0f0tvK4rjQ0` |
| Projet | `p2nknb2o116nrmyapananv4g` — clé `DA` (« Dokploy App ») |
| Colonnes | `to-do` → `in-progress` → `in-review` → `done` |
| Priorités | `no-priority`, `low`, `medium`, `high`, `urgent` |

**Structure du board** : une tâche parente par jalon (`J0`…`J7`) plus `Outillage`, et une
sous-tâche par livrable vérifiable, titrée `J2.3 — …`.

**Une sous-tâche est une tâche à part entière** : la créer avec `kaneo_create_task`, puis la lier au
parent :

```jsonc
// kaneo_create_task_relation
{ "sourceTaskId": "<parent>", "targetTaskId": "<enfant>", "relationType": "subtask" }
```

**Labels utiles** (workspace) : `v1`, `v1.5`, `v2`, `mvp`, `backend`, `frontend`, `docs`, `infra`,
`security`, `blocked`, `ready-for-agent`.

**Boucle de travail**

1. Choisir une tâche `to-do` → `kaneo_update_task_status { status: "in-progress" }`.
2. Implémenter, en respectant les invariants ci-dessus et `docs/rules.md`.
3. Mettre à jour `docs/` et `.ai-memory/` si un fait nouveau a été appris.
4. `bun run build` + `cargo check` + test desktop **et** Android.
5. Passer la tâche en `in-review`, la clore en `done` après validation.

**Limite d'outillage** : ne pas lancer plus de **5 appels MCP Kaneo en parallèle**, au-delà le
serveur répond `fetch failed` (il suffit de réessayer). Les créations parallèles arrivent dans un
ordre de `position` quelconque : corriger avec `kaneo_update_task { position }`.

## Fichiers d'instructions par outil (pour information)

| Outil | Ce qu'il lit | Particularité |
|---|---|---|
| **Claude Code** | `CLAUDE.md` (racine ou `.claude/`), `~/.claude/CLAUDE.md`, policy managée | les fichiers sont **concaténés** (du plus large au plus précis, pas d'override) ; imports `@chemin/fichier` (4 niveaux max) ; peut aussi charger `AGENTS.md` |
| **Codex** | `~/.codex/AGENTS.md` puis chaque dossier de la racine du repo vers le CWD | fusionnés, **les plus profonds gagnent** ; `AGENTS.override.md` prioritaire ; plafond de taille → rester court |
| **OpenCode** | `AGENTS.md` global (`~/.config/opencode/`), puis du workspace vers le home | le tableau `instructions` de `opencode.json` charge des fichiers/globs/URL **après** les `AGENTS.md` ; **aucun arbitrage de conflits** entre fichiers |
| **Pi** | `AGENTS.md` | — |

Conséquence : `AGENTS.md` est la **source unique**, `CLAUDE.md` ne fait que l'importer. Ne jamais
dupliquer une règle dans deux fichiers — les conflits ne sont pas résolus automatiquement.

## Où lire la suite

- `docs/rules.md` — conventions de code, git, tests, interdits (le détail).
- `docs/architecture.md` — couches, modules, flux, §5 multi-instance, ADR.
- `docs/spec.md`, `docs/ui-ux.md`, `docs/api.md`, `docs/roadmap.md`.
- `.ai-memory/index.md` — à lire en premier sur un nouvel environnement : pièges Tauri/Android,
  erreurs déjà rencontrées, commandes qui marchent.

## Définition de « terminé »

1. `bun run build` et `cargo check` passent.
2. Testé sur desktop **et** Android (`bun tauri android dev`).
3. Aucun secret, aucune couleur en dur, aucun `any`, aucun `fetch` hors `src/lib/api`.
4. Les 5 états d'écran existent sur toute nouvelle liste.
5. `docs/` et `.ai-memory/` à jour, tâche Kaneo en `done`.
