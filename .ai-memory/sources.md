# Sources consultées et niveau de confiance

Session du 2026-12-08. Chaque fait du dossier `.ai-memory` vient d'une de ces sources.

## context7 (MCP)

| Library ID | Question posée | Ce qui en a été retenu |
|---|---|---|
| `/websites/dokploy` | auth + usage de l'API | clé via dashboard `/dashboard/settings/profile` → **API/CLI Keys** → `Generate New Key`, header **`x-api-key`**, exemple `curl GET /api/project.all` et forme de la réponse (project → environments → services) |
| `/dokploy/mcp` | catalogue d'endpoints | corps exacts de `project.create`, `project.update`, `application.deploy`, `application.create`, `application.saveBuildType`, `application.saveGithubProvider`, `deployment.all` + enum `buildType` |
| `/tauri-apps/tauri-docs` | prérequis Android | SDK Platform / Platform-Tools / NDK side-by-side / Build-Tools / Command-line Tools, `JAVA_HOME`, `ANDROID_HOME`, `NDK_HOME`, `rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android` |
| `/tauri-apps/plugins-workspace` | http / store / notification | `fetch` du plugin-http, portée `allow`/`deny` par motifs d'URL, erreur `UrlNotAllowed`, `tauri_plugin_http::init()`, `Store.load('settings.json')` + `get`/`set`, `tauri_plugin_notification::init()` |
| `/llmstxt/tauri_app_llms_txt` | CLI mobile | `tauri android init`, `tauri android dev` (utilise `build.devUrl` et `beforeDevCommand`) |
| `/llmstxt/shadcn-vue_llms_txt` | installation Vite + Tailwind v4 | `components.json` (`style: new-york`, `tailwind.config: ""` en v4, alias `@`), `@tailwindcss/vite`, bloc `globals.css` complet, `vite.config.ts` avec alias |
| `/llmstxt/shadcn-vue_llms-full_txt` | deps manuelles | `class-variance-authority clsx tailwind-merge lucide-vue-next tw-animate-css reka-ui`, utilitaire `cn()` |
| `/vuejs/docs` | TypeScript | `defineProps<{}>()`, `defineEmits<{ change: [id: number] }>()` (syntaxe tuple 3.3+), `InjectionKey` pour provide/inject typé |

## searxng (MCP)

| Requête | Résultat utile |
|---|---|
| `Dokploy API x-api-key application.deploy endpoint documentation` | confirme `docs.dokploy.com/docs/api` (clé API en `x-api-key`) et `docs.dokploy.com/docs/api/reference-application` (paramètre `x-api-key` en header sur `application.redeploy`) |
| `Tauri 2 Android build prerequisites NDK target aarch64-linux-android` | confirme `v2.tauri.app/start/prerequisites/` et la ligne `rustup target add aarch64-linux-android …` |

## Fichiers locaux

| Fichier | Usage |
|---|---|
| `openapi.json` | inventaire des 692 opérations, 55 tags, paramètres, enums, `servers[0].url`, schémas d'erreur |
| `package.json`, `vite.config.ts`, `tsconfig.json` | versions réelles (Vue 3.5, Vite 8, TS ~6.0, bun) et contraintes (port 1420, strict) |
| `src-tauri/Cargo.toml`, `tauri.conf.json`, `capabilities/default.json` | edition 2024, plugins présents (`opener` seulement), permissions actuelles |

## Vérifications en direct

```
GET https://dokploy.applix.fr/api/settings.health  → 401 {"message":"Unauthorized"}
GET https://dokploy.applix.fr/api/project.all      → 401 {"message":"Unauthorized"}
```
→ base `/api` correcte, tout est authentifié, erreurs au format `{"message": …}`.

## À vérifier plus tard (non confirmé)

- Comportement réel de `applicationStatus` (`idle|running|done|error`) sur une instance vivante :
  déduit des valeurs observées dans la doc, pas d'un enum dans la spec.
- Forme exacte de la réponse de `application.one` (la spec ne la type pas) — à capturer avec une
  vraie clé et à enregistrer en fixture.
- `compose.loadServices` / `compose.getConvertedCompose` : structure de retour inconnue.
- Support d'un `http://` en clair depuis Android (manifest généré) : à tester, pas de doc trouvée.
- Existence d'un endpoint de streaming de logs (aucun WebSocket/SSE dans la spec publique).
