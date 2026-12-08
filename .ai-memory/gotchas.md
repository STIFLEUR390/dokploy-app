# Gotchas — pièges vérifiés

## Spec OpenAPI

1. **Enveloppe MCP.** `openapi.json` = `{result:{data:{json:{…}}}}`. Sans `.result.data.json`,
   `.paths` est `null` et `jq '.paths|keys'` échoue avec
   `jq: error (at openapi.json:0): null (null) has no keys`.
2. **Réponses non typées.** `properties: {}` partout → aucun type généré possible.
   `components.schemas` ne contient que les 5 erreurs HTTP. Écrire les types à la main.
3. **Pas de pagination.** `*.all` retourne l'intégralité de la collection.
4. **GET *et* POST.** Ne pas déduire le verbe du nom : `settings.getUpdateData` est un POST.
5. **Erreurs.** Toujours `{ "message": "…" }`, codes 400/401/403/404/500. Pas de code applicatif
   structuré. Un 401 = clé absente ou révoquée.

## HTTP depuis Tauri

6. **CORS.** L'instance Dokploy self-hosted n'envoie pas d'en-têtes CORS : un `fetch` webview vers
   `https://dokploy.example.com/api/...` échoue. Utiliser `@tauri-apps/plugin-http` (reqwest côté
   Rust) — c'est la raison d'être du plugin.
7. **Portée du plugin-http.** `capabilities/default.json` doit contenir `http:default` avec une
   portée `allow`/`deny` en motifs d'URL :
   `{"identifier":"http:default","allow":[{"url":"https://*.example.com"}]}`.
   Sans entrée `allow`, la requête renvoie `UrlNotAllowed`.
8. **Cleartext Android.** Une instance en `http://192.168.x.x:3000` demande
   `android:usesCleartextTraffic="true"` (ou un `network_security_config`) dans le manifest
   généré ; à documenter pour les utilisateurs en LAN.
9. **Le plugin-http n'existe pas encore dans ce repo** : `Cargo.toml` n'a que
   `tauri-plugin-opener`. Il faut ajouter `tauri-plugin-http` (Rust) + `@tauri-apps/plugin-http` (JS)
   + `.plugin(tauri_plugin_http::init())` dans `lib.rs` + la permission.

## Tauri / Vue

10. **Port 1420 strict.** `vite.config.ts` met `strictPort: true` : un autre serveur sur 1420 casse
    `tauri dev`. Ne pas changer le port sans changer `devUrl` et `devHost`.
11. **`src-tauri` ignoré par le watcher.** Modifier du Rust ne recharge pas la page (recompilation
    Tauri à la place) ; modifier le Vue ne recompile pas le Rust.
12. **Vue-router.** Le webview Tauri sert un `file://`-like en prod : utiliser
    `createWebHashHistory()`, pas `createWebHistory()`, sinon les routes profondes cassent au
    rechargement.
13. **Tailwind v4.** Pas de `tailwind.config.js` : `tailwind.config` reste `""` dans
    `components.json`, le thème passe par `@theme inline` dans le CSS.
14. **shadcn-vue.** Les composants sont copiés dans `src/components/ui`, il faut l'alias `@` dans
    `vite.config.ts` **et** dans `tsconfig.json` (`baseUrl` + `paths`), sinon le CLI écrit des
    imports qui ne résolvent pas.
15. **`tsconfig.json` est strict** (`noUnusedLocals`, `noUnusedParameters`) : une variable
    déclarée et non utilisée casse `bun run build`.

## Réseau / mobile

16. **Pas de WebSocket dans l'API publique.** Les logs et statuts se font par polling de
    `application.readLogs` / `deployment.all` / `docker.getEvents`. Prévoir un intervalle
    raisonnable (≥ 2 s) et un arrêt quand l'écran n'est pas visible.
17. **`build.devUrl` en mobile.** `bun tauri android dev` charge `http://<TAURI_DEV_HOST>:1420` ;
    sans `TAURI_DEV_HOST`, l'émulateur peut ne pas résoudre `localhost` de l'hôte (utiliser
    `10.0.2.2` sur l'AVD ou l'IP LAN sur un vrai appareil).
18. **Pas de clé API en clair dans le repo.** Aucun `.env` commité ; la clé est saisie dans l'UI
    et stockée par `tauri-plugin-store`.
