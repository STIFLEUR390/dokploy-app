<p align="center">
  <img src="docs/assets/app-icon.png" width="120" alt="Dokploy App" />
</p>

<h1 align="center">Dokploy App</h1>

<p align="center">
  Client natif <strong>bureau (Linux · Windows · macOS) + Android</strong> pour piloter
  <strong>plusieurs serveurs Dokploy</strong> depuis une seule application.
</p>

<p align="center">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white" />
  <img alt="Vue" src="https://img.shields.io/badge/Vue-3-42B883?logo=vue.js&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2024-000000?logo=rust&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" />
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white" />
</p>

---

## Le problème

Dokploy se pilote depuis un dashboard web. Sur mobile c'est une page desktop dans un navigateur :
illisible, lente, sans notifications. Sur desktop il faut garder un onglet ouvert. Et quand on gère
plusieurs clients ou plusieurs environnements, il faut jongler entre plusieurs URLs et plusieurs
clés API.

## La solution

Une app **Tauri 2** (binaire léger, même code pour le bureau et Android) qui parle directement à
l'API Dokploy (`/api`, clé `x-api-key`) et traite le **multi-serveurs** comme un cas d'usage de
premier rang :

- **N instances Dokploy** enregistrées, chacune avec son URL, sa clé, sa couleur et son état de
  santé — bascule instantanée, sans redémarrage.
- **Tableau de bord agrégé** : une ligne par instance (projets, services en marche, erreurs,
  déploiements en file). Une instance hors ligne n'empêche pas les autres de s'afficher.
- **Badge `PROD`** et confirmation par saisie du nom avant toute action destructive sur une
  instance de production.

## Fonctionnalités (cible v1)

| Domaine | Ce que l'app fait |
|---|---|
| Serveurs Dokploy | ajouter / éditer / supprimer / réordonner, tester la connexion, version, santé |
| Projets | arbre projet → environnement → services, création / renommage / suppression |
| Applications | détail, déployer, redéployer, stop / start / reload, annuler un build, variables d'env, build type, provider git/docker |
| Compose | cycle de vie complet, services de la stack |
| Bases de données | MySQL, PostgreSQL, MariaDB, MongoDB, Redis, libSQL — deploy, stop, reload, rebuild, mot de passe, ports, logs |
| Déploiements | historique par application, vue globale, file d'attente, suivi en direct, logs |
| Logs | lecture (`tail`, recherche), pause / reprise |
| Domaines | liste, ajout, suppression, état HTTPS |
| Serveurs gérés | statut de connexion, métriques, validation |
| Entretien | espace disque Docker, nettoyage des images et volumes inutilisés (confirmé) |

> **Statut : en cours de développement.** Le socle Tauri/Vue est en place, la conception complète
> est écrite (voir [`docs/`](docs/)), l'implémentation des écrans démarre. Voir la
> [feuille de route](docs/roadmap.md).

## Stack

| Couche | Techno |
|---|---|
| Shell natif | Tauri 2 (Rust, edition 2024) — desktop + Android |
| UI | Vue 3 `<script setup lang="ts">`, Vite, vue-router (hash), Pinia |
| Design | Tailwind CSS v4 + shadcn-vue (Reka UI) + lucide-vue-next |
| Réseau | `@tauri-apps/plugin-http` (reqwest côté Rust → pas de CORS, fonctionne sur Android) |
| Persistance | `@tauri-apps/plugin-store` (instances, préférences) |
| Package manager | bun |

## Démarrage

Prérequis : [Rust](https://rustup.rs) ≥ 1.94, [bun](https://bun.sh), et les dépendances système
Tauri. Sur Fedora :

```bash
sudo dnf install webkit2gtk4.1-devel gtk3-devel librsvg2-devel openssl-devel libsoup3-devel
```

```bash
bun install
bun run tauri dev        # app desktop complète
bun run dev              # UI seule dans le navigateur (localhost:1420)
bun run build            # typecheck + build front
bun run tauri build      # binaires et bundles
```

### Android

```bash
# Android Studio : SDK Platform, Platform-Tools, NDK (side by side), Build-Tools, Command-line Tools
export JAVA_HOME=/opt/android-studio/jbr
export ANDROID_HOME="$HOME/Android/Sdk"
export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android

bun tauri android init       # une seule fois
bun tauri android dev        # appareil ou émulateur
bun tauri android build --apk
```

Sur appareil physique, pointer le serveur de dev vers l'IP de la machine :
`TAURI_DEV_HOST=<ip-lan> bun tauri android dev`.

### Connecter une instance Dokploy

1. Dans Dokploy : **Settings → Profile → API/CLI Keys → Generate New Key**.
2. Dans l'app : ajouter un serveur avec l'URL de base **incluant `/api`**
   (ex. `https://dokploy.example.com/api`) et la clé générée.
3. L'app teste la connexion (`settings.health` + `project.all`) avant d'enregistrer.

La clé reste locale (stockée par le plugin store de l'app), n'est jamais envoyée ailleurs qu'à
l'instance configurée, et n'est jamais affichée en clair.

## Documentation

| Document | Contenu |
|---|---|
| [`docs/spec.md`](docs/spec.md) | périmètre, personas, user stories, critères d'acceptation |
| [`docs/architecture.md`](docs/architecture.md) | couches, modules, flux, multi-instance, Android, décisions (ADR) |
| [`docs/ui-ux.md`](docs/ui-ux.md) | navigation, design system, états d'écran, responsive, accessibilité |
| [`docs/api.md`](docs/api.md) | contrat de l'API Dokploy, endpoints retenus, types |
| [`docs/rules.md`](docs/rules.md) | conventions de code, git, tests, interdits |
| [`docs/roadmap.md`](docs/roadmap.md) | jalons J0 → J7 et critères de sortie |
| [`.ai-memory/`](.ai-memory/index.md) | contexte technique vérifié : pièges, commandes, erreurs, sources |

La référence machine de l'API est [`openapi.json`](openapi.json) (Dokploy v0.31.8, 692
opérations, 55 tags).

## Structure

```
src/            # Vue 3 + TS (pages, composants, composables, client API)
src-tauri/      # shell Rust, plugins, capacités, icônes
docs/           # spec, architecture, ui/ux, api, règles, roadmap
.ai-memory/     # contexte persistant pour les agents de codage
openapi.json    # spec OpenAPI de l'instance Dokploy ciblée
app-icon.png    # icône source 1024×1024 (génère src-tauri/icons via `bun tauri icon`)
```

## Crédits

Projet non officiel, sans affiliation avec Dokploy. L'icône est générée par modèle puis retravaillée
avec ImageMagick ; les icônes de plateforme sont produites par `tauri icon`.
