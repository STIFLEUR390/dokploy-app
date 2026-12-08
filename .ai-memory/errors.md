# Erreurs rencontrées et solutions

| Erreur | Cause | Solution |
|---|---|---|
| `jq: error (at openapi.json:0): null (null) has no keys` | spec enveloppée par MCP | `jq '.result.data.json' openapi.json > /tmp/dokploy-openapi.json` |
| `401 {"message":"Unauthorized"}` sur toute route | clé absente/invalide/expirée, ou base URL sans le préfixe `/api` | vérifier `x-api-key`, régénérer la clé (Settings → Profile → API/CLI Keys), vérifier `https://<hôte>/api` |
| `403` sur une route | rôle/limite de l'organisation **ou** clé non-admin sans permissions | `user.getPermissions`, clé créée par un admin |
| `404` sur `/<tag>.<op>` | faute de frappe/nom inexistant : les routes ont un point | vérifier dans `openapi.json` (`jq -r '.paths|keys[]'`) |
| `UrlNotAllowed` (plugin-http) | URL absente de la portée `http:default` | ajouter un motif `allow` dans `capabilities/default.json` |
| Échec `fetch` silencieux / CORS dans la webview | appel direct `window.fetch` | passer par `@tauri-apps/plugin-http` |
| `bun run build` échoue sur une variable inutilisée | `noUnusedLocals` / `noUnusedParameters` | supprimer ou préfixer par `_` |
| `tauri dev` ne démarre pas | port 1420 occupé | libérer 1420 (`ss -lptn 'sport = :1420'`) |
| Routes cassées après rechargement en build | `createWebHistory` en webview | `createWebHashHistory` |
| Build Android : `NDK not found` | `NDK_HOME` absent ou `ndk/` vide | SDK Manager → NDK (Side by side) puis `export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"` |
| Build Android : `linker aarch64-linux-android not found` | target rust manquant | `rustup target add aarch64-linux-android` (les 4 targets) |
| `bun tauri android dev` : page blanche | device ne joint pas le serveur Vite | `TAURI_DEV_HOST=<ip-lan>`, pare-feu ouvert sur 1420/1421 |

Notes :
- Un 500 Dokploy renvoie aussi `{"message": …}` mais peut être un message Docker/SSH brut :
  ne jamais le concaténer dans une URL ni l'exposer tel quel sans contexte.
- La clé API a les droits de son créateur : sur une instance partagée, créer une clé dédiée
  plutôt que réutiliser celle de l'admin.
