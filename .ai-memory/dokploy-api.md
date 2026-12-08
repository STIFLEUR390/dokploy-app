# API Dokploy — ce qu'on sait

Source unique : `openapi.json` (racine du repo), extrait de
`https://dokploy.applix.fr/api/settings.getOpenApiDocument`.
Version : **v0.31.8** — `openapi: 3.1.0`.

## Dérouler la spec

Le fichier est une réponse MCP enveloppée :

```
openapi.json  →  { "result": { "data": { "json": { <vrai document OpenAPI> } } } }
```

Extraction utilisée pour l'analyse :

```bash
jq '.result.data.json' openapi.json > /tmp/dokploy-openapi.json
jq -r '.paths | keys | length' /tmp/dokploy-openapi.json     # 692
```

## Connexion

- `servers[0].url` = `https://dokploy.applix.fr/api` → base = `https://<hôte>/api`
- Auth : `x-api-key: <clé>` (schéma `apiKey`, `in: header`, `name: x-api-key`)
- Les opérations déclarent aussi `security: [{ "Authorization": [] }]` → les deux headers
  fonctionnent ; `x-api-key` est la voie documentée.
- Clé générée dans le dashboard : `Settings → Profile → API/CLI Keys → Generate New Key`.
- Endpoint `user.createApiKey` (`name`, `prefix`, `expiresAt`, `metadata`?) permet d'en créer une
  par API — mais seulement si on possède déjà une clé valide (pas de login exposé).

Vérifié en réel :

```
GET https://dokploy.applix.fr/api/settings.health   → 401 {"message":"Unauthorized"}
GET https://dokploy.applix.fr/api/project.all       → 401 {"message":"Unauthorized"}
```

Donc : base `/api` correcte, tout est protégé, format d'erreur = `{ "message": "..." }`.

## Réponses non typées

`components.schemas` ne contient que les erreurs (`error.BAD_REQUEST`, `error.UNAUTHORIZED`,
`error.FORBIDDEN`, `error.NOT_FOUND`, `error.INTERNAL_SERVER_ERROR`). Toutes les réponses 200
déclarent `{"type":"object","properties":{}}`. **Aucun type de réponse n'est dérivable de la
spec** : les types TypeScript doivent être écrits à la main (voir exemples ci-dessous) et le
parsing doit tolérer les champs manquants.

## Forme de l'arbre (exemple documenté)

`GET /project.all` renvoie un tableau de :

```json
{
  "projectId": "klZKsyw5g-QT_jrWJ5T-w",
  "name": "Random",
  "description": "",
  "createdAt": "2026-06-19T15:05:58.785Z",
  "organizationId": "_WrKZbs7iJAA3p4N2Yfyu",
  "env": "",
  "environments": [
    {
      "environmentId": "...", "name": "production", "isDefault": true,
      "applications": [], "compose": [],
      "mysql": [{ "mysqlId": "...", "name": "mysql", "applicationStatus": "done" }],
      "postgres": [], "mariadb": [], "mongo": [], "redis": [], "libsql": []
    }
  ],
  "projectTags": []
}
```

`applicationStatus` vaut `idle | running | done | error` (valeur observée `done`).

## Groupes d'endpoints (55 tags, 692 opérations)

| Groupe | Ops | Rôle |
|---|---|---|
| `project` | 12 | projets, onboarding, duplication, stats |
| `environment` | 7 | environnements d'un projet |
| `application` | 36 | apps buildées (git/docker), cycle de vie, logs, HA |
| `compose` | 31 | stacks compose, templates, services |
| `mysql`/`postgres`/`redis`/`mongo`/`mariadb` | 16 chacun | bases managées (surface identique) |
| `libsql` | 14 | variante SQLite (ports au pluriel) |
| `deployment` | 10 | historique global, file d'attente, kill |
| `domain` | 11 | domaines + certificats/HTTPS |
| `mounts` | 7 | bind mounts / volumes nommés |
| `backup` | 14 | sauvegardes manuelles et planifiées |
| `server` | 23 | serveurs distants, setup, métriques |
| `serverSecurity` | 12 | fail2ban, SSH, ports exposés |
| `sshKey` | 7 | clés SSH |
| `registry` | 7 | registries docker privés |
| `destination` | 6 | destinations de backup S3 |
| `docker` | 25 | containers, exec, fichiers, events |
| `settings` | 57 | panneau, traefik, nettoyage, versions |
| `notification` | 41 | Discord/Slack/Email/Gotify/Lark/… |
| `user` | 30 | comptes, sessions, clés API, permissions |
| `organization` | 12 | orgs, membres, invitations |
| `auditLog` | 2 | journal d'audit + export |
| `tag` | 8 | tags de projets |
| `schedule` | 6 | cron jobs |
| `certificates` | 5 | certificats |
| `redirects` / `port` | 4 chacun | redirections, ports publiés |
| `network` / `swarm` / `cluster` | 9 / 4 / 4 | Docker swarm |
| `patch` | 12 | patchs de repo git |
| `previewDeployment` | 4 | environnements de preview |
| `sandbox` / `ai` | 11 / 13 | features cloud/IA (hors périmètre v1) |
| `cloudServer` / `stripe` / `licenseKey` / `whitelabeling` / `sso` / `scim` | 17/9/6/4/11/3 | features payantes/enterprise (hors périmètre v1) |

## Opérations clés (vérifiées dans la spec)

### Projet / environnement

| Op | Méthode | Paramètres |
|---|---|---|
| `project.all` | GET | — |
| `project.one` | GET | `projectId` (query) |
| `project.create` | POST | `name`*, `description`, `env` |
| `project.update` | POST | `projectId`*, `name`, `description`, `env`, `createdAt`, `organizationId` |
| `project.remove` | POST | `projectId`* |
| `project.duplicate` | POST | `projectId`, `name`, `description` |
| `environment.byProjectId` | GET | `projectId` |
| `environment.create` | POST | `projectId`, `name`, `description` |
| `environment.remove` | POST | `environmentId` |

### Application

| Op | Méthode | Paramètres |
|---|---|---|
| `application.create` | POST | `name`*, `environmentId`*, `appName` (`^[a-zA-Z0-9._-]+$`, max 63), `description`, `serverId`, `sourceType` |
| `application.one` | GET | `applicationId`* |
| `application.deploy` | POST | `applicationId`*, `title`, `description` |
| `application.redeploy` | POST | `applicationId`*, `title`, `description` |
| `application.stop` / `.start` / `.reload` | POST | `applicationId`* (+ `appName` pour `reload`) |
| `application.readLogs` | GET | `applicationId`*, `tail`, `since`, `search` |
| `application.saveEnvironment` | POST | `applicationId`*, `env`, `buildArgs`, `buildSecrets`, `createEnvFile` |
| `application.saveBuildType` | POST | `applicationId`*, `buildType` = `dockerfile \| heroku_buildpacks \| paketo_buildpacks \| nixpacks \| static \| railpack`, `dockerfile`, `dockerContextPath`, `dockerBuildStage`, `publishDirectory`, `isStaticSpa` |
| `application.saveGithubProvider` | POST | `applicationId`*, `githubId`, `owner`, `repository`, `branch`, `buildPath`, `triggerType`, `enableSubmodules`, `watchPaths` |
| `application.saveDockerProvider` | POST | `applicationId`*, `dockerImage`, `username`, `password`, `registryUrl` |
| `application.delete` | POST | `applicationId`* |
| `application.move` | POST | `applicationId`*, `targetEnvironmentId`* |
| `application.cancelDeployment` / `.killBuild` | POST | `applicationId`* |
| `application.search` | GET | `q` |
| `application.readAppMonitoring` | GET | `appName` |

`sourceType` = `github | docker | git | gitlab | bitbucket | gitea | drop`.

### Compose

`compose.create` : `name`*, `environmentId`*, `appName`, `description`, `composeFile`,
`composeType`, `serverId`, `sourceType`.
Cycle de vie identique à `application` + `compose.loadServices`, `compose.getConvertedCompose`,
`compose.templates`, `compose.deployTemplate`, `compose.previewTemplate`, `compose.import`,
`compose.randomizeCompose`.

### Déploiements

| Op | Méthode | Paramètres |
|---|---|---|
| `deployment.all` | GET | `applicationId` |
| `deployment.allByCompose` | GET | `composeId` |
| `deployment.allByServer` | GET | `serverId` |
| `deployment.allCentralized` | GET | filtres globaux |
| `deployment.queueList` | GET | — |
| `deployment.readLogs` | GET | `logPath` |
| `deployment.killProcess` | POST | `deploymentId` |

### Serveurs

`server.all`, `server.one`, `server.create`, `server.setup`, `server.validate`,
`server.connectStatus`, `server.getServerMetrics`, `server.getServerTime`, `server.remove`,
`server.update`, `server.security`, `server.setupMonitoring`.

### Docker

`docker.getContainers`, `docker.getConfig`, `docker.getEvents`, `docker.getServerHealth`,
`docker.getContainersByAppNameMatch`, `docker.killContainer`, `docker.restartContainer`,
`docker.stopContainer`, `docker.startContainer`, `docker.removeContainer`,
`docker.readContainerFile`, `docker.writeContainerFile`, `docker.listContainerFiles`,
`docker.uploadFileToContainer`, `docker.getStackContainersByAppName`.

### Domaines / réseau

`domain.create` : `applicationId`, `composeId`, `host`, `path`, `port`, `https`, `certificateType`,
`customCertResolver`, `domainType`, `forwardAuthEnabled`, … — plus `redirects.*` et `port.*`.

### Paramètres utiles au client

`settings.health`, `settings.getDokployVersion`, `settings.getReleaseTag`, `settings.isCloud`,
`settings.getIp`, `settings.getTraefikOverview`, `settings.getDockerDiskUsage`,
`settings.cleanUnusedImages`, `settings.cleanUnusedVolumes`, `settings.cleanDockerPrune`,
`settings.cleanStoppedContainers`, `settings.getUpdateData` (POST !).

## Pièges de nommage

- Chemins plats avec un point : `/application.one`, pas `/applications/{id}`.
- Certains "getters" sont en `POST` (`settings.getUpdateData`), et certains "getters" renvoient des
  mutations d'état (`server.setup`).
- `libsql.saveExternalPorts` (pluriel) alors que les autres bases utilisent `saveExternalPort`.
- Les IDs sont des nanoid (`"klZKsyw5g-QT_jrWJ5T-w"`), pas des UUID.
- Pas de pagination : `*.all` renvoie tout. Attention aux grosses instances.
- Aucun endpoint WebSocket/SSE dans l'API publique : les logs se récupèrent par polling de
  `*.readLogs` / `deployment.readLogs`.
