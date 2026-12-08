# Commandes

Toutes depuis `/home/herold/Projects/tauri/dokploy-app`. Le repo utilise **bun**.

## Dev

```bash
bun install                 # dépendances
bun run dev                 # Vite seul (http://localhost:1420) — UI sans le shell natif
bun run tauri dev           # app desktop complète (Rust + webview)
bun run build               # vue-tsc --noEmit && vite build
bun run tauri build         # binaires + bundles (deb/rpm/appimage…)
```

## Android

Prérequis shell (à remettre dans chaque terminal) :

```bash
export JAVA_HOME=/opt/android-studio/jbr
export ANDROID_HOME="$HOME/Android/Sdk"
export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

```bash
bun tauri android init                 # une seule fois → src-tauri/gen/android
bun tauri android dev                  # device/émulateur branché
bun tauri android build --apk          # APK
bun tauri android build --aab          # bundle Play Store
```

Dev sur appareil physique : `TAURI_DEV_HOST=<ip-lan> bun tauri android dev`
(déjà câblé dans `vite.config.ts`, port HMR 1421).

## Vérifications avant commit

```bash
bun run build        # typecheck + build
cd src-tauri && cargo check
cd src-tauri && cargo fmt --check && cargo clippy -- -D warnings
```

## Inspecter la spec Dokploy

```bash
jq '.result.data.json' openapi.json > /tmp/dokploy-openapi.json

jq -r '.paths | keys | length' /tmp/dokploy-openapi.json          # 692
jq -r '.paths | keys[]' /tmp/dokploy-openapi.json | sort          # toutes les routes
jq -r '.paths | to_entries[] | .key as $p | (.value|to_entries[]) |
      "\(.value.tags[0] // "-")|\(.key|ascii_upcase)|\($p)"' /tmp/dokploy-openapi.json | sort
jq -r '.paths["/application.create"].post.requestBody.content."application/json".schema' /tmp/dokploy-openapi.json
```

## Tester l'instance

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://dokploy.applix.fr/api/settings.health   # 401 attendu
curl -s -H "x-api-key: $DOKPLOY_KEY" https://dokploy.applix.fr/api/project.all | jq
curl -s -H "x-api-key: $DOKPLOY_KEY" https://dokploy.applix.fr/api/settings.getDokployVersion
```

## Environnement de dev local

`openapi.json` est la référence ; il n'y a pas de mock server. Pour tester hors ligne, enregistrer
quelques réponses réelles en fixtures JSON plutôt que de mocker le client.
