# API — contrat Dokploy côté client

Référence machine : `openapi.json` (Dokploy **v0.31.8**, 692 opérations, 55 tags).
Ce document ne décrit que ce que l'app appelle, et comment.

## 1. Connexion

```
baseUrl = https://<hôte>/api        (préfixe /api obligatoire, pas de slash final)
header  = x-api-key: <clé>
```

La clé se génère dans le dashboard : **Settings → Profile → API/CLI Keys → Generate New Key**.
Elle est admin par défaut et peut être créée avec une expiration (`user.createApiKey`).

Vérifié en direct : `GET /api/settings.health` → `401 {"message":"Unauthorized"}` sans clé.
`servers[0].url` de la spec = `https://dokploy.applix.fr/api`.

## 2. Conventions

| Sujet | Règle |
|---|---|
| Chemins | plats avec un point : `/application.one`, `/project.all` — pas de ressource REST |
| Lecture | `GET` + query string |
| Écriture | `POST` + corps JSON |
| Exceptions | certains "getters" sont en `POST` (`settings.getUpdateData`) ; toujours lire la spec |
| Erreurs | HTTP 400/401/403/404/500, corps `{ "message": "…" }` |
| Typage | réponses **non typées** dans la spec (`properties: {}`) → types TS manuels |
| Pagination | aucune ; `*.all` retourne tout |
| IDs | nanoid (`klZKsyw5g-QT_jrWJ5T-w`) |
| Temps réel | aucun WebSocket/SSE → polling |

## 3. Opérations retenues

### 3.1 Instance / santé

| Op | M | Paramètres | Usage |
|---|---|---|---|
| `settings.health` | GET | — | tester la connexion |
| `settings.getDokployVersion` | GET | — | afficher la version |
| `settings.isCloud` | GET | — | masquer les features self-hosted |
| `settings.getDockerDiskUsage` | GET | — | tuile disque |
| `settings.cleanUnusedImages` | POST | — | entretien (confirmé) |
| `settings.cleanUnusedVolumes` | POST | — | entretien (confirmé) |
| `settings.cleanStoppedContainers` | POST | — | entretien (confirmé) |

### 3.2 Projets / environnements

| Op | M | Paramètres |
|---|---|---|
| `project.all` | GET | — |
| `project.one` | GET | `projectId` |
| `project.create` | POST | `name`*, `description`, `env` |
| `project.update` | POST | `projectId`*, `name`, `description`, `env` |
| `project.remove` | POST | `projectId`* |
| `project.search` | GET | `q` |
| `environment.byProjectId` | GET | `projectId` |
| `environment.create` | POST | `projectId`, `name`, `description` |
| `environment.update` | POST | `environmentId`, `name`, `description` |
| `environment.remove` | POST | `environmentId` |

### 3.3 Applications

| Op | M | Paramètres |
|---|---|---|
| `application.create` | POST | `name`*, `environmentId`*, `appName`, `description`, `serverId`, `sourceType` |
| `application.one` | GET | `applicationId`* |
| `application.search` | GET | `q` |
| `application.deploy` | POST | `applicationId`*, `title`, `description` |
| `application.redeploy` | POST | `applicationId`*, `title`, `description` |
| `application.start` / `.stop` | POST | `applicationId`* |
| `application.reload` | POST | `appName`*, `applicationId`* |
| `application.cancelDeployment` | POST | `applicationId`* |
| `application.killBuild` | POST | `applicationId`* |
| `application.readLogs` | GET | `applicationId`*, `tail`, `since`, `search` |
| `application.saveEnvironment` | POST | `applicationId`*, `env`, `buildArgs`, `buildSecrets`, `createEnvFile` |
| `application.saveBuildType` | POST | `applicationId`*, `buildType`, `dockerfile`, `dockerContextPath`, `dockerBuildStage`, `publishDirectory`, `isStaticSpa`, `herokuVersion`, `railpackVersion` |
| `application.saveGithubProvider` | POST | `applicationId`*, `githubId`, `owner`, `repository`, `branch`, `buildPath`, `triggerType`, `enableSubmodules`, `watchPaths` |
| `application.saveDockerProvider` | POST | `applicationId`*, `dockerImage`, `username`, `password`, `registryUrl` |
| `application.move` | POST | `applicationId`*, `targetEnvironmentId`* |
| `application.delete` | POST | `applicationId`* |

Enums vérifiés :

```
sourceType = github | docker | git | gitlab | bitbucket | gitea | drop
buildType  = dockerfile | heroku_buildpacks | paketo_buildpacks | nixpacks | static | railpack
appName    : ^[a-zA-Z0-9._-]+$   (max 63)
```

### 3.4 Compose

`compose.create` : `name`*, `environmentId`*, `appName`, `description`, `composeFile`,
`composeType`, `serverId`, `sourceType`. Puis même surface que `application`
(`one`, `deploy`, `redeploy`, `start`, `stop`, `reload`, `delete`, `readLogs`, `saveEnvironment`,
`cancelDeployment`, `killBuild`) plus `compose.loadServices` (services de la stack) et
`compose.getConvertedCompose`.

### 3.5 Bases de données

`mysql`, `postgres`, `mariadb`, `mongo`, `redis` partagent **exactement** :

```
one, create, deploy, start, stop, reload, rebuild, move, remove, update,
saveEnvironment, saveExternalPort, changePassword, changeStatus, readLogs, search
```

`libsql` : identique sauf `saveExternalPorts` (pluriel), pas de `search` ni `changePassword`.

→ une seule fabrique `makeDatabaseApi(kind)` avec `kind: 'mysql' | 'postgres' | 'mariadb' |
'mongo' | 'redis' | 'libsql'`.

### 3.6 Déploiements

| Op | M | Paramètres |
|---|---|---|
| `deployment.all` | GET | `applicationId` |
| `deployment.allByCompose` | GET | `composeId` |
| `deployment.allByServer` | GET | `serverId` |
| `deployment.allCentralized` | GET | filtres globaux (dashboard) |
| `deployment.queueList` | GET | — |
| `deployment.readLogs` | GET | `logPath` |
| `deployment.killProcess` | POST | `deploymentId` |

### 3.7 Domaines, ports, redirects

`domain.create` : `applicationId` | `composeId`, `host`, `path`, `port`, `https`,
`certificateType`, `customCertResolver`, `domainType`, `forwardAuthEnabled`, …
`domain.byApplicationId`, `domain.byComposeId`, `domain.delete`, `domain.update`.
`port.create/delete/update/one`, `redirects.create/update/delete/one`.

### 3.8 Serveurs

`server.all`, `server.one`, `server.create`, `server.update`, `server.remove`, `server.setup`,
`server.validate`, `server.connectStatus`, `server.getServerMetrics`, `server.getServerTime`,
`server.security`, `sshKey.all/create/remove`.

### 3.9 Pas dans le périmètre client

`cloudServer.*`, `stripe.*`, `licenseKey.*`, `whitelabeling.*`, `sso.*`, `scim.*`, `sandbox.*`,
`ai.*`, `cluster.*`, `swarm.*`, `notification.*` (v2), `docker.*` (v2, sauf besoin de restart).

## 4. Modèle de données (types à écrire)

La spec ne fournit aucun schéma de réponse. Types minimaux à dériver d'une capture réelle :

```ts
export type ServiceStatus = 'idle' | 'running' | 'done' | 'error' | (string & {})

export interface ServiceSummary {
  applicationId?: string; composeId?: string
  mysqlId?: string; postgresId?: string; mariadbId?: string
  mongoId?: string; redisId?: string; libsqlId?: string
  name: string
  applicationStatus?: ServiceStatus
}

export interface Environment {
  environmentId: string
  name: string
  isDefault: boolean
  applications: ServiceSummary[]
  compose: ServiceSummary[]
  mysql: ServiceSummary[]; postgres: ServiceSummary[]; mariadb: ServiceSummary[]
  mongo: ServiceSummary[]; redis: ServiceSummary[]; libsql: ServiceSummary[]
}

export interface Project {
  projectId: string
  name: string
  description: string | null
  createdAt: string
  organizationId: string
  env: string | null
  environments: Environment[]
  projectTags?: unknown[]
}
```

Forme vérifiée dans la doc officielle (`GET /project.all`) — c'est le seul objet dont la structure
est documentée. Les autres (`application.one`, `compose.one`, `*.one`) doivent être capturés sur
une instance réelle et figés en fixture avant d'être typés.

## 5. Gestion d'erreurs côté client

```ts
try { await api.deploy(id) }
catch (e) {
  if (e instanceof ApiError && e.status === 401) → écran « clé refusée » + lien réglages
  else if (e.status === 403)                     → « action non autorisée pour cette clé »
  else if (e.status === 404)                     → « ressource introuvable, rafraîchir »
  else                                           → toast destructif avec e.message
}
```

Ne jamais afficher un message d'erreur brut sans contexte : un 500 peut contenir une sortie
Docker/SSH multiligne. Tronquer et mettre le texte complet derrière « Détails ».

## 6. Limites connues

- Pas de pagination : prévoir la virtualisation des listes.
- Pas de streaming : polling uniquement (2–5 s selon l'écran).
- Pas de schéma de réponse : parsing défensif obligatoire.
- Les features cloud renvoient 403 ou des données vides sur une instance self-hosted.
