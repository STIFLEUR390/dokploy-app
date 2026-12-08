# Architecture technique

## 1. Vue d'ensemble

```
┌──────────────────────────────────────────────────────────────┐
│  App Tauri 2 (desktop + Android)                             │
│                                                              │
│  Vue 3 / TS          composables          lib/api            │
│  ┌───────────┐      ┌────────────┐      ┌─────────────────┐  │
│  │ pages     │─────▶│ useProjects│─────▶│ client.ts       │  │
│  │ components│◀─────│ useDeploy… │◀─────│ projects.ts     │  │
│  └───────────┘      └────────────┘      │ applications.ts │  │
│        │                  │             └────────┬────────┘  │
│        ▼                  ▼                      ▼           │
│  ┌───────────┐      ┌────────────┐      ┌─────────────────┐  │
│  │ components│      │ stores     │      │ plugin-http     │  │
│  │ /ui       │      │ (Pinia)    │      │ (reqwest, Rust) │  │
│  └───────────┘      └────────────┘      └────────┬────────┘  │
└──────────────────────────────────────────────────┼───────────┘
                                                   ▼
                                    https://<hôte>/api  (Dokploy)
```

Aucun serveur intermédiaire, aucun backend propre : l'app est un client direct de l'API Dokploy.
Le seul code Rust est le shell Tauri et les plugins (http, store, notification).

## 2. Arborescence cible

```
src/
├── main.ts
├── App.vue
├── assets/
│   └── styles/globals.css        # Tailwind v4 + variables shadcn-vue
├── components/
│   ├── ui/                       # shadcn-vue (généré, ne pas éditer à la main hors thème)
│   ├── layout/
│   │   ├── AppShell.vue          # sidebar desktop / bottom-nav mobile
│   │   ├── InstanceSwitcher.vue  # bascule d'instance + badge PROD
│   │   ├── InstanceHealthDot.vue # pastille reachable/version
│   │   └── PageHeader.vue
│   ├── projects/
│   │   ├── ProjectCard.vue
│   │   ├── EnvironmentList.vue
│   │   └── ServiceRow.vue
│   ├── applications/
│   │   ├── ApplicationTabs.vue
│   │   ├── StatusBadge.vue
│   │   ├── EnvironmentEditor.vue
│   │   ├── BuildSettings.vue
│   │   └── LogViewer.vue
│   ├── deployments/
│   │   ├── DeploymentList.vue
│   │   └── DeploymentProgress.vue
│   └── databases/
│       └── DatabaseCard.vue
├── composables/
│   ├── useInstance.ts            # résolution instance depuis la route + test de connexion
│   ├── useInstancesHealth.ts     # fan-out allSettled sur toutes les instances
│   ├── useProjects.ts
│   ├── useApplications.ts
│   ├── useDeployments.ts         # historique + polling
│   ├── useLogs.ts                # polling readLogs + pause/reprise
│   └── useConfirm.ts             # confirmation des actions destructives
├── lib/
│   ├── api/
│   │   ├── client.ts
│   │   ├── projects.ts
│   │   ├── environments.ts
│   │   ├── applications.ts
│   │   ├── compose.ts
│   │   ├── databases.ts          # fabrique pour les 6 types
│   │   ├── deployments.ts
│   │   ├── servers.ts
│   │   ├── domains.ts
│   │   └── settings.ts
│   ├── types/                    # types écrits à la main (spec non typée)
│   │   ├── project.ts
│   │   ├── application.ts
│   │   ├── deployment.ts
│   │   ├── database.ts
│   │   └── server.ts
│   └── utils.ts                  # cn(), formatDate, formatBytes, statusMeta
├── stores/
│   ├── instances.ts
│   └── preferences.ts            # thème, langue, polling interval
├── router/index.ts               # createWebHashHistory
└── pages/
    ├── OnboardingPage.vue
    ├── InstancesPage.vue         # liste + santé de toutes les instances
    ├── DashboardPage.vue         # agrégé multi-instance
    ├── InstancePage.vue          # vue d'une instance (/s/:instanceId)
    ├── ProjectPage.vue
    ├── ApplicationPage.vue
    ├── ComposePage.vue
    ├── DatabasePage.vue
    ├── ServersPage.vue
    └── SettingsPage.vue
```

## 3. Flux de données

1. `stores/instances.ts` charge la liste des instances au démarrage depuis le store persistant
   (`instances.json`) et expose `instances`, `health`, `add/update/remove`. **Pas d'« instance
   active » globale** : l'instance courante vient de la route (`:instanceId`).
2. `lib/api/client.ts` expose `createClient(instance)` → `{ request<T>(path, init) }` lié à une
   URL et une clé. Aucun état mutable partagé.
3. Un composable reçoit l'id d'instance (ou le lit depuis `route.params`) et expose
   `{ data, loading, error, refresh }`.
4. Les pages consomment le composable ; les composants `ui/` ne font que présenter.

Pas de cache global des données serveur en v1 (l'état Dokploy change trop vite).
Seuls les **projets** peuvent être gardés en mémoire le temps de la session, avec un bouton
« rafraîchir » — clé de cache toujours préfixée par l'`instanceId`. Un cache disque n'est pas
justifié.

## 4. Client API

### 4.1 Contrat

```ts
// lib/api/client.ts
export class ApiError extends Error {
  constructor(public status: number, message: string, public path: string) { super(message) }
}

export async function request<T = unknown>(
  path: string,                       // "/project.all" ou "/application.one?applicationId=…"
  init: { method?: 'GET' | 'POST'; body?: unknown; signal?: AbortSignal } = {},
): Promise<T>
```

- Base = `instance.baseUrl` (doit finir par `/api`, sans slash final — normalisé à l'entrée).
- Header `x-api-key`.
- `POST` sérialise `body` en JSON et pose `content-type: application/json`.
- Non-2xx → `ApiError(status, body?.message ?? statusText, path)`.
- 401 → message actionnable : « Clé API refusée — vérifie Settings → Profile → API/CLI Keys ».
- Timeout : 30 s (`connectTimeout` du plugin-http), annulable via `AbortSignal`.

### 4.2 Pas de couche générée

La spec ne type pas les réponses et n'a pas de `operationId` utilisable comme nom de fonction.
On écrit **à la main** les ~60 opérations dont l'app a besoin, regroupées par tag. Toute opération
ajoutée doit être copiée de `openapi.json` (paramètres + corps), pas devinée.

### 4.3 Formes de données

Dokploy n'a pas de modèle uniforme. Trois formes à retenir :

- **Arbre** (`project.all`, `project.one`) : projets → environnements → listes typées par service
  (`applications`, `compose`, `mysql`, `postgres`, `mariadb`, `mongo`, `redis`, `libsql`).
  Chaque service est résumé par son id, son nom et `applicationStatus`.
- **Détail** (`application.one`, `compose.one`, `mysql.one`) : objet complet, champs hétérogènes.
- **Primitive/objet ad hoc** : beaucoup d'endpoints renvoient une string, un boolean ou un objet
  `{ message }`. Toujours typer explicitement au point d'appel.

Le parsing est défensif : `?? null`, `?? []`, jamais `!` sur un champ venu du réseau.

## 5. Multi-instance (exigence de premier rang)

L'app pilote **plusieurs serveurs Dokploy** en parallèle. Ce n'est pas un réglage secondaire :
la topologie multi-instance est visible partout (header, dashboard, routes).

### Modèle

```ts
// stores/instances.ts
export interface Instance {
  id: string                 // uuid local, jamais l'id Dokploy
  label: string              // "prod ovh", "client X"
  baseUrl: string            // https://hôte/api
  apiKey: string             // secret, jamais loggé
  color: InstanceColor       // identifie visuellement l'instance
  isProd: boolean            // active les confirmations renforcées
  order: number              // ordre d'affichage
}

export interface InstanceHealth {
  instanceId: string
  reachable: boolean
  version?: string           // settings.getDokployVersion
  isCloud?: boolean
  checkedAt: number
  error?: string             // message ApiError, sans la clé
}
```

### Règles

1. **Une clé par instance.** Aucun fallback, aucune clé « globale ».
2. **Instance explicite.** `request()` reçoit toujours l'`instanceId` (ou un objet
   `Instance`), jamais « l'instance active » implicite. Le client n'a pas d'état global mutable :
   `createClient(instance)` fabrique un client lié. C'est ce qui rend le fan-out et les requêtes
   parallèles sûrs.
3. **Route porteuse d'instance.** `/s/:instanceId/...` : un lien est auto-suffisant, l'onglet
   desktop garde son contexte, et une bascule dans le header réécrit seulement le segment.
4. **Fan-out tolérant aux pannes.** Le dashboard interroge toutes les instances avec
   `Promise.allSettled` ; une instance en échec produit une ligne `reachable: false`, jamais un
   écran d'erreur global ni une exception non gérée.
5. **Pas de cache partagé.** Les données ne sont jamais indexées par clé seule : toute clé de
   cache inclut l'`instanceId` (sinon fuite de données entre clients — incident grave).
6. **Garde-fou production.** `isProd` ⇒ confirmation par saisie du label pour toute action
   destructive, et badge `PROD` visible dans le header.
7. **Santé en arrière-plan.** Un rafraîchissement (au démarrage, puis toutes les 60 s si la
   fenêtre est visible) met à jour `InstanceHealth[]` sans bloquer l'UI.

### Coût

N instances ⇒ N requêtes par rafraîchissement. Le dashboard agrégé ne fait qu'**un** appel par
instance (`project.all` suffit : il contient les environnements et les services), pas un appel par
projet. Au-delà de ~8 instances, sérialiser les appels ou espacer l'intervalle.

## 6. État

### Pinia (2 stores seulement en v1)

- `instances` : liste des instances Dokploy, `InstanceHealth`, persistance, ajout/édition/suppression,
  réordonnancement, test de connexion. Seul store global (avec `preferences`).
- `preferences` : thème (light/dark/system), intervalle de polling, dernière route.

Le reste est local au composable (`ref`/`computed`) : une liste de déploiements n'a pas besoin
d'être globale.

### Persistance

`tauri-plugin-store` → un fichier JSON par store (`instances.json`, `preferences.json`).
La clé API y est en clair dans le dossier de données de l'app (comportement standard Tauri).
Pour un durcissement : plugin keyring (hors v1).

## 7. Routing

`vue-router` en `createWebHashHistory()` (obligatoire dans un webview Tauri).

Le segment `:instanceId` est obligatoire dès qu'un écran dépend de données serveur :

```
/                                     → InstancesPage (liste, ajout, état de santé)
/dashboard                            → DashboardPage (agrégé, toutes les instances)
/s/:instanceId                        → OverviewPage de l'instance
/s/:instanceId/projects/:projectId    → ProjectPage
/s/:instanceId/apps/:applicationId    → ApplicationPage (onglets en query : ?tab=logs)
/s/:instanceId/compose/:composeId     → ComposePage
/s/:instanceId/db/:kind/:id           → DatabasePage (kind = mysql|postgres|…)
/s/:instanceId/servers                → ServersPage (serveurs Dokploy gérés *par* cette instance)
/settings                             → SettingsPage (app : thème, polling, gestion des instances)
```

Chaque route déclare `meta: { title, requiresInstance: true }` ; un guard global redirige vers
`/` si l'`:instanceId` demandé n'existe pas dans le store.

Note de vocabulaire : un **serveur Dokploy géré** (`server.all`, machine distante ajoutée à
l'instance) n'est pas une **instance** (une installation Dokploy). L'app gère plusieurs
instances ; chaque instance gère ses propres serveurs. Ne pas confondre dans le code :
`instances` (store local) vs `servers` (données distantes).

## 8. Temps réel et polling

Pas de WebSocket dans l'API publique. Stratégie :

| Écran | Polling | Intervalle |
|---|---|---|
| Déploiement en cours | `deployment.all` + `application.one` | 3 s, stop à `done`/`error` |
| Logs (build / app) | `readLogs` / `deployment.readLogs` | 2 s, avec `tail` croissant |
| File d'attente | `deployment.queueList` | 5 s |
| Dashboard | `project.all` | à la demande + pull-to-refresh |

Règles : pas de polling si `document.hidden`, arrêt au `onUnmounted`, une seule requête en vol par
écran (abandon de la précédente via `AbortSignal`).

## 9. Rust / Tauri

### Plugins requis

| Plugin | Crate / package | Raison |
|---|---|---|
| `http` | `tauri-plugin-http` / `@tauri-apps/plugin-http` | contourne CORS, nécessaire sur Android |
| `store` | `tauri-plugin-store` / `@tauri-apps/plugin-store` | persistance instances/préférences |
| `opener` | déjà présent | ouvrir un domaine dans le navigateur |
| `notification` (v2) | `tauri-plugin-notification` | fin de déploiement |

### Capacités

`capabilities/default.json` doit inclure `http:default` avec une portée explicite. Comme l'hôte
est saisi par l'utilisateur au runtime, la portée doit rester large (`http://*`/`https://*`) en v1 :
c'est un compromis assumé, à documenter dans l'écran d'ajout d'instance, avec un TODO pour une
restriction dynamique côté Rust (commande `set_http_scope`).

### Code Rust minimal

Aucune logique métier en Rust. Le shell sert au titre de fenêtre, aux plugins, et éventuellement
plus tard à un `single-instance` et à un `deep-link`.

## 10. Android

- `tauri android init` génère `gen/android`. Ne pas committer `gen/android/app/build/`.
- Manifest : `INTERNET` est nécessaire ; `usesCleartextTraffic` uniquement si l'utilisateur cible
  une instance `http://` (à exposer comme réglage « autoriser HTTP non chiffré »).
- Layout : navigation par bottom bar (4 entrées) + drawer pour le reste ; cibles tactiles ≥ 44 px.
- Pas de processus en arrière-plan en v1 : les notifications demandent un polling actif.

## 11. Décisions (ADR courts)

| Décision | Raison |
|---|---|
| Tauri plutôt qu'Electron | binaires légers, support Android officiel, Rust déjà utilisé |
| Multi-instance dès la v1 | le besoin réel (agences, plusieurs clients) précède la fonctionnalité ; rétro-fitter un `instanceId` dans un client mono-instance coûte plus cher que de le prévoir |
| `createClient(instance)` plutôt qu'un client global | rend le fan-out parallèle sûr et empêche structurellement les fuites entre instances |
| `:instanceId` dans la route | liens auto-suffisants, onglets desktop indépendants, bascule sans perte de contexte |
| Vue 3 plutôt que Nuxt | pas de SSR, pas de SEO ; Vite pur suffit et réduit la surface |
| shadcn-vue + Tailwind v4 | composants possédés (copiés), pas de dépendance UI lourde, thème par variables CSS |
| `plugin-http` plutôt que `fetch` | CORS absent côté Dokploy, indispensable sur Android |
| Pas de client OpenAPI généré | réponses non typées, pas d'`operationId` propre → génération inutile |
| Pas de cache serveur | l'état Dokploy change en continu ; un cache crée des faux positifs dangereux |
| Hash router | webview Tauri en production |
