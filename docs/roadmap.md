# Roadmap

Chaque jalon est utilisable et testable seul. Pas de jalon « refactoring » : la dette se solde
dans le jalon qui la crée.

## J0 — Fondations (base saine)

- [ ] Tailwind CSS v4 + `@tailwindcss/vite` + alias `@` (vite + tsconfig + components.json)
- [ ] shadcn-vue init (`new-york`, neutral, lucide), `globals.css` avec les tokens light/dark
- [ ] `vue-router` en hash history + 2 routes vides
- [ ] Pinia
- [ ] `tauri-plugin-http` + `tauri-plugin-store` (Cargo + JS + `lib.rs` + capacités)
- [ ] `lib/api/client.ts` (`request`, `ApiError`, normalisation d'URL, header `x-api-key`)
- [ ] `lib/utils.ts` (`cn`, `formatDate`, `formatBytes`)

**Sortie** : l'app démarre, applique le thème, et un `GET /settings.health` authentifié renvoie 200
depuis un bouton de test.

## J1 — Instances multiples et projets (lecture seule)

- [ ] Onboarding : ajouter un serveur Dokploy (label, URL, clé, couleur, `PROD`), tester,
      persister, lister, éditer, supprimer, réordonner
- [ ] `stores/instances.ts` + `createClient(instance)` + `InstanceSwitcher` (palette, desktop +
      sheet mobile)
- [ ] Santé multi-instance : `Promise.allSettled` sur `settings.health` +
      `settings.getDokployVersion`, pastilles, refresh 60 s
- [ ] Dashboard agrégé (une ligne par instance, instances injoignables visibles)
- [ ] `AppShell` : sidebar desktop / bottom-nav mobile
- [ ] `project.all` → arbre projet/environnement/services avec badges de statut, routes
      `/s/:instanceId/...`
- [ ] Page projet, vue d'ensemble d'une instance
- [ ] Les 5 états d'écran sur les listes, y compris « instance injoignable »

**Sortie** : on voit tous ses serveurs Dokploy, leur état, leurs projets et l'état de chaque
service, sur desktop et Android ; couper le réseau d'une instance ne bloque pas les autres.

## J2 — Applications et déploiements (le cœur)

- [ ] `application.one` + page application à onglets
- [ ] Déployer / redéployer / stop / start / reload / annuler
- [ ] Suivi de déploiement par polling (`deployment.all`) avec journal
- [ ] Historique des déploiements + file d'attente
- [ ] `readLogs` : viewer avec `tail`, recherche, pause
- [ ] Garde-fou production : confirmation par saisie du label sur instance `isProd`

**Sortie** : déployer une app depuis le téléphone et voir le résultat sans ouvrir le dashboard.

## J3 — Édition

- [ ] `saveEnvironment` : éditeur `env` / `buildArgs` / `buildSecrets` + `createEnvFile`
- [ ] `saveBuildType` : sélection du build type (6 valeurs) et du chemin de Dockerfile
- [ ] Providers : GitHub, Docker (image + registry)
- [ ] Création d'application / compose / base depuis l'UI

**Sortie** : créer et configurer un service de bout en bout dans l'app.

## J4 — Compose, bases, domaines

- [ ] `compose.one`, cycle de vie, `loadServices`
- [ ] Fabrique `makeDatabaseApi` + page base générique (6 types)
- [ ] Domaines : liste/ajout/suppression par application et compose
- [ ] Ports publiés

**Sortie** : parité fonctionnelle avec le dashboard pour les tâches courantes.

## J5 — Serveurs et entretien

- [ ] `server.all` / `one` / `connectStatus` / `getServerMetrics`
- [ ] Docker disk usage, nettoyages confirmés
- [ ] Réglages : thème, intervalle de polling, HTTP non chiffré, à propos

**Sortie** : gérer plusieurs serveurs et l'entretien disque.

## J6 — Android sérieux

- [ ] `tauri android init`, icônes, splash, nom d'app
- [ ] Vérification de chaque écran à 360 px et sur tablette
- [ ] Back Android, fermeture propre, absence de polling en arrière-plan
- [ ] APK signé + procédure de release documentée

**Sortie** : APK installable et utilisable par une personne extérieure.

## J7 — v2 (après validation)

- Notifications locales de fin de déploiement (polling actif) ou via `notification.createNtfy`
- Multi-instance comparé
- Registries, destinations de backup, sauvegardes manuelles
- Audit log filtrable
- Clés SSH, utilisateurs
- Palette de commandes desktop

## Définition de « terminé » (tous jalons)

1. `bun run build` et `cargo check` passent.
2. Testé desktop **et** Android.
3. Aucun secret, aucune couleur en dur, aucun `any`.
4. Les 5 états d'écran existent sur toute nouvelle liste.
5. `.ai-memory/` mis à jour si un fait nouveau a été appris.
