# Architecture

## État réel du repo (vérifié sur disque)

```
/home/herold/Projects/tauri/dokploy-app
├── openapi.json                 # spec Dokploy v0.31.8 (enveloppée, 1.1 Mo)
├── package.json                 # bun, vue 3.5, vite 8, typescript ~6.0, @tauri-apps/api 2
├── vite.config.ts               # port 1420 strict, HMR 1421, TAURI_DEV_HOST
├── tsconfig.json                # strict, noUnusedLocals, noUnusedParameters
├── index.html
├── public/
├── src/
│   ├── main.ts                  # createApp(App).mount('#app')
│   ├── App.vue                  # scaffold Tauri par défaut (à remplacer)
│   └── assets/vue.svg
└── src-tauri/
    ├── Cargo.toml               # edition 2024, tauri 2, tauri-plugin-opener, serde
    ├── tauri.conf.json          # beforeDevCommand "bun run dev", devUrl :1420
    ├── capabilities/default.json# core:default + opener:default
    ├── build.rs
    └── src/                     # lib.rs + main.rs (entrée standard Tauri 2)
```

Rien d'autre n'existe encore : **pas de router, pas de Pinia, pas de Tailwind, pas de shadcn-vue,
pas de dossier `src/lib`**. Tout est à créer.

## Stack cible

| Couche | Techno | Version / note |
|---|---|---|
| Shell natif | Tauri 2 (Rust, edition 2024) | desktop + Android |
| UI | Vue 3.5 `<script setup lang="ts">` | Composition API uniquement |
| Build | Vite 8 + `@vitejs/plugin-vue` 6 | port 1420 imposé par Tauri |
| Gestionnaire de paquets | bun (`bun.lock` présent) | ne pas mélanger avec npm |
| Style | Tailwind CSS v4 (`@tailwindcss/vite`) | pas de `tailwind.config.js` en v4 |
| Composants | shadcn-vue + Reka UI + lucide-vue-next | copie dans `src/components/ui` |
| Icônes | lucide-vue-next | |
| État | Pinia (à ajouter) | 1 store par domaine |
| Routes | vue-router 4 (à ajouter) | `createWebHashHistory` pour le webview |
| HTTP | `@tauri-apps/plugin-http` (à ajouter) | `fetch` natif Rust, pas de CORS |
| Persistance | `@tauri-apps/plugin-store` (à ajouter) | URL instance + clé API |
| Notifications | `@tauri-apps/plugin-notification` (optionnel v2) | fin de déploiement |

## Couches (sens des dépendances, jamais l'inverse)

```
components/ui/**        ← primitives shadcn-vue, aucune logique métier
components/<domaine>/** ← présentation + events, pas d'appel réseau
pages/**                ← assemblage, chargement via composables
composables/**          ← état de vue, appels au client API, cache local
lib/api/**              ← client HTTP typé, 1 fichier par tag Dokploy
lib/types/**            ← types TS écrits à la main depuis openapi.json
stores/**               ← état global (instance active, utilisateur, préférences)
src-tauri/**            ← uniquement si une opération exige du natif
```

Règle : un composant ne connaît jamais `invoke` ni `plugin-http`. Si l'UI a besoin d'une donnée,
elle passe par un composable.

## Client API

### Configuration

```ts
type DokployInstance = {
  id: string          // uuid local
  label: string       // "prod ovl", "client X"
  baseUrl: string     // https://dokploy.example.com/api  (avec /api, sans slash final)
  apiKey: string      // clé générée dans dashboard/settings/profile → API/CLI Keys
  color: string       // jeu fermé de 6, identifie l'instance dans l'UI
  isProd: boolean     // confirme par saisie du label sur toute action destructive
  order: number
}
```

La clé se crée côté Dokploy : **Settings → Profile → API/CLI Keys → Generate New Key**.
Elle peut avoir une expiration (`user.createApiKey` accepte `expiresAt`).

### Transport

`fetch` de `@tauri-apps/plugin-http`, jamais le `fetch` du webview :

```ts
import { fetch } from '@tauri-apps/plugin-http'

const res = await fetch(`${baseUrl}${path}`, {
  method,                                   // GET ou POST selon la spec
  headers: { 'x-api-key': apiKey, 'content-type': 'application/json' },
  body: body ? JSON.stringify(body) : undefined,
  connectTimeout: 30,
})
```

Pourquoi : la webview d'Android et WKWebView bloquent les requêtes cross-origin vers l'instance
Dokploy (pas de header CORS `Access-Control-Allow-Origin`), et `http://` en clair est interdit
par défaut. Le plugin passe par reqwest côté Rust.

### Formes d'appel Dokploy (important)

L'API n'est pas REST : c'est du tRPC exposé en chemins plats.

- Lecture → `GET /project.all`, `GET /application.one?applicationId=...`
- Écriture → `POST /application.deploy` avec un corps JSON
- Paramètres simples → query string sur GET, corps JSON sur POST
- Erreurs → HTTP 400/401/403/404/500, corps `{ "message": "..." }`

Le client expose donc une fonction par opération utilisée, pas un `get/post` générique exposé à
l'UI :

```
lib/api/client.ts        # instance(), request(), ApiError
lib/api/projects.ts      # all, one, create, update, remove
lib/api/environments.ts  # byProjectId, create, remove
lib/api/applications.ts  # one, create, deploy, redeploy, stop, start, reload, readLogs, saveEnvironment...
lib/api/compose.ts       # idem pour les stacks docker-compose
lib/api/databases.ts     # fabrique générique (mysql/postgres/redis/mongo/mariadb partagent la même forme)
lib/api/deployments.ts   # all, allByCompose, queueList, readLogs, killProcess
lib/api/servers.ts       # all, one, create, setup, getMetrics, security
lib/api/domains.ts       # par application/compose
```

### Bases de données : un seul module générique

`mysql`, `postgres`, `redis`, `mongo`, `mariadb` exposent **exactement la même surface**
(`.one`, `.create`, `.deploy`, `.start`, `.stop`, `.reload`, `.rebuild`, `.move`, `.remove`,
`.saveEnvironment`, `.saveExternalPort`, `.changePassword`, `.changeStatus`, `.readLogs`,
`.search`, `.update`). `libsql` est presque identique (`saveExternalPorts` au pluriel, pas de
`.search`/`.changePassword`). Écrire **une** fabrique `makeDatabaseApi(kind)` et non cinq clients.

## Navigation / modèle mental

Dokploy imbrique : **Project → Environment → (Application | Compose | Database)**.
Le `project.one` / `project.all` renvoie déjà l'arbre complet avec les environnements et les
services (id + nom + `applicationStatus`), ce qui permet d'afficher l'arbre sans requête N+1.

```
/                       → liste des instances + santé + onboarding
/dashboard              → agrégé : une ligne par instance
/s/:instanceId          → vue d'ensemble de l'instance
/s/:instanceId/projects/:projectId
/s/:instanceId/apps/:applicationId       (onglets : général, déploiements, logs, env, domaines, volumes)
/s/:instanceId/compose/:composeId
/s/:instanceId/db/:kind/:dbId
/s/:instanceId/servers                   (serveurs gérés PAR cette instance)
/settings                                (réglages de l'app)
```

## Android

- Prérequis : Android Studio (SDK Platform, Platform-Tools, NDK side-by-side, Build-Tools,
  Command-line Tools), `JAVA_HOME`, `ANDROID_HOME`, `NDK_HOME`, puis
  `rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android`.
- `bun tauri android init` génère `src-tauri/gen/android`.
- `bun tauri android dev` réutilise `build.devUrl` (port 1420) : le serveur Vite doit écouter sur
  le réseau, d'où `TAURI_DEV_HOST` déjà géré dans `vite.config.ts`.
- Pas d'iOS dans le périmètre.

## Sécurité

- La clé API est un secret à privilèges élevés (admin par défaut) : stockage via plugin-store,
  jamais loggée, jamais dans une URL, jamais dans un message d'erreur affiché.
- **Une clé par instance.** `Instance = { id, label, baseUrl, apiKey, color, isProd, order }`,
  persistée dans `instances.json`. Aucune clé globale, aucun fallback.
- `createClient(instance)` renvoie un client fermé sur une URL + une clé ; pas de singleton.
  C'est ce qui permet le fan-out `Promise.allSettled` du dashboard agrégé sans risque de mélange.
- `isProd` → confirmation par saisie du label pour toute action destructive, badge `PROD` permanent.
- Ne pas activer `danger` / `maxRedirections` permissifs dans le plugin-http. La portée
  `http:default` doit être restreinte aux origines déclarées par l'utilisateur au runtime quand
  c'est possible, sinon documenter la portée large dans `capabilities/default.json`.

## Multi-instance (résumé)

- Routes : `/` (liste), `/dashboard` (agrégé), `/s/:instanceId/...` (tout le reste).
- Le dashboard ne fait **qu'un appel par instance** (`project.all` contient déjà environnements et
  services) ; au-delà de ~8 instances, sérialiser.
- Une instance injoignable produit une ligne en erreur, jamais un écran global en échec.
- Vocabulaire : **instance** = une installation Dokploy ; **serveur** = une machine ajoutée à une
  instance (`server.all`). Ne pas confondre dans le code (`instances` local vs `servers` distant).
