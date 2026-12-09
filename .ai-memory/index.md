# .ai-memory — dokploy-app

## Résumé

Client **desktop (Linux/Windows/macOS) + Android** pour piloter **plusieurs serveurs
Dokploy** via leur API HTTP. Construit avec **Tauri 2 + Rust**, **Vue 3 + TypeScript + Vite**,
UI **shadcn-vue** (Reka UI) + **Tailwind CSS v4**.

Le but est de remplacer le dashboard web Dokploy par une app native légère : lister projets /
environnements / applications / bases de données, déployer, suivre les déploiements, lire les logs,
gérer les domaines, les serveurs, les sauvegardes — **sur N instances Dokploy** (plusieurs
clients, plusieurs environnements), avec un dashboard agrégé et une bascule instantanée.

- Racine : `/home/herold/Projects/tauri/dokploy-app`
- Cible API : Dokploy `v0.31.8` — 692 opérations, 55 tags (spec : `openapi.json`)
- Instance de dev/test : `https://dokploy.applix.fr/api`

## Fichiers de ce dossier

| Fichier | Contenu |
|---|---|
| `architecture.md` | Stack réelle, structure des dossiers, flux de données, modules prévus |
| `dokploy-api.md` | Contrat API Dokploy : auth, nommage, enums, groupes d'endpoints, pièges |
| `commands.md` | Commandes bun / tauri / android / rust / vérifications |
| `gotchas.md` | Pièges vérifiés (webview, CORS, plugin-http, Android, spec OpenAPI) |
| `errors.md` | Erreurs déjà rencontrées et leur solution |
| `sources.md` | D'où viennent les infos (context7, searxng, OpenAPI) et ce qui reste à vérifier |

Point d'entrée des agents de codage : **`AGENTS.md`** à la racine (source unique, importée par
`CLAUDE.md`). Il contient les commandes, les invariants et le workflow de tickets.

## Règles du projet

1. **Une seule source de vérité pour l'API** : `openapi.json` à la racine. Toute route ajoutée au
   client doit exister dans la spec. Ne pas inventer d'endpoint.
2. **Aucun secret en dur.** La clé API et l'URL de l'instance sont saisies par l'utilisateur et
   stockées via `tauri-plugin-store` (jamais dans le code, jamais dans le repo).
3. **Pas d'appel HTTP direct depuis la webview** vers l'instance Dokploy : passer par le client
   `src/lib/api` qui utilise `@tauri-apps/plugin-http` (contourne CORS et fonctionne sur Android).
4. **Multi-instance dès la conception.** Pas d'« instance active » implicite : le client est
   fabriqué par `createClient(instance)`, l'`instanceId` est dans la route, et toute clé de cache
   le contient. Une fuite de données entre deux instances est l'incident le plus grave possible.
5. **Deux targets dès le départ** : chaque écran doit être testé en desktop *et* avec
   `bun tauri android dev`. Le layout doit être responsive (drawer en mobile, sidebar en desktop).
6. **Pas de dépendance ajoutée sans nécessité** (règle ponytail du propriétaire du repo).
7. **Ne jamais exposer les features cloud Dokploy** dans l'UI v1 (`cloudServer`, `stripe`,
   `licenseKey`, `whitelabeling`) : elles n'ont pas de sens sur une instance self-hosted.
8. **Actions destructives** (delete, redeploy, rebuild, clean*, prune, stop en masse) :
   confirmation explicite obligatoire (et saisie du label si l'instance est `isProd`), et jamais de
   bouton destructif en un clic sur mobile.

## Suivi des tâches — Kaneo

Le board Kaneo suit l'avancement ; `docs/` reste la référence technique.

- Serveur MCP : `kaneo` — workspace `GAiYlKA3Nr2yEh3Ea40IY0f0tvK4rjQ0`
- Projet : `p2nknb2o116nrmyapananv4g` (clé `DA`, « Dokploy App »)
- Colonnes : `to-do` → `in-progress` → `in-review` → `done` ; priorités
  `no-priority|low|medium|high|urgent`
- Structure : un parent par jalon (`J0`…`J7`) + `Outillage`, une sous-tâche par livrable (`J2.3 — …`)
- Une sous-tâche est une tâche séparée, liée au parent par
  `kaneo_create_task_relation { sourceTaskId: parent, targetTaskId: enfant, relationType: "subtask" }`
- Ne pas dépasser **5 appels MCP Kaneo en parallèle** (`fetch failed` au-delà) ; les créations
  parallèles désordonnent `position`, corrigeable avec `kaneo_update_task { position }`.

## Erreurs fréquentes (voir `errors.md` et `gotchas.md`)

- La spec `openapi.json` n'est pas un document OpenAPI racine : elle est **enveloppée** dans
  `{"result":{"data":{"json":{...}}}}`. `jq '.paths'` renvoie `null` si on oublie de dérouler.
- `401 {"message":"Unauthorized"}` = clé API absente/invalide. Le header attendu est `x-api-key`
  (la spec déclare aussi un schéma `Authorization`, les deux marchent, `x-api-key` est la voie
  documentée).
- Les réponses n'ont **pas de schéma typé** (`properties: {}`) : les types TypeScript doivent être
  écrits à la main, et le parsing doit être défensif.
- `POST` est utilisé pour toutes les mutations *et* certains reads (`/settings.getUpdateData`) :
  ne pas déduire le verbe du sens de l'opération, lire la spec.
