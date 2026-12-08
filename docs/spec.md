# Spécification produit

## 1. Problème

Dokploy se pilote aujourd'hui uniquement depuis son dashboard web. Sur mobile, c'est une page
desktop dans un navigateur : navigation illisible, actions lentes, pas de notifications, pas de
raccourcis. Sur desktop, il faut garder un onglet ouvert et se réauthentifier.

## 2. Solution

Une application **Tauri 2** unique, compilée pour Linux/Windows/macOS et Android, qui parle
directement à l'API Dokploy (`/api`, clé `x-api-key`) et offre les gestes du quotidien :
voir l'état des services, déployer, suivre un déploiement, lire les logs, couper un service
qui consomme, gérer les domaines.

Elle gère **plusieurs serveurs Dokploy** (plusieurs instances, plusieurs clients) comme un cas
d'usage de premier rang et non comme une option : chaque instance a son URL, sa clé API, sa
couleur et son état de santé ; on bascule de l'une à l'autre sans quitter l'app, et un tableau
de bord agrégé montre toutes les instances d'un coup d'œil.

## 3. Personas

| Persona | Contexte | Attentes |
|---|---|---|
| **Dev solo** | 1 instance, 2–10 services | déployer depuis le canapé, voir si c'est passé, lire l'erreur de build |
| **Ops / SRE** | plusieurs serveurs, plusieurs environnements | vue d'ensemble, métriques serveur, redémarrer un container, audit |
| **Freelance / agence** | plusieurs clients = plusieurs instances | switcher d'instance vite, ne pas se tromper de cible |

## 4. Périmètre v1 (must have)

### 4.1 Serveurs Dokploy — multi-instance (cœur du produit)

Un **serveur** = une instance Dokploy = `{ id, label, baseUrl, apiKey, color, isProd }`.

- Ajouter un serveur : label, URL de base (`https://hôte/api`), clé API, couleur d'identification,
  case « production ».
- **Tester la connexion avant d'enregistrer** (`settings.health` puis `project.all`) et refuser
  l'enregistrement si l'un des deux échoue.
- Stocker **N serveurs**, tous avec leur propre clé. Aucune clé partagée entre instances.
- **Sélecteur d'instance** permanent (header) : nom, pastille de couleur, badge `PROD`, statut de
  connexion. Bascule en un geste, sans rechargement complet.
- **Tableau de bord agrégé** : interroge toutes les instances en parallèle et affiche, par serveur,
  nombre de projets, services en marche, erreurs et déploiements en file. Une instance injoignable
  n'empêche pas les autres de s'afficher (ligne en erreur, pas d'écran bloqué).
- Édition et suppression d'un serveur ; réordonnancement de la liste ; serveur par défaut au
  démarrage.
- Rafraîchir la santé de toutes les instances (bouton global + auto au démarrage).
- Portée stricte : toute lecture ou écriture est envoyée **à l'instance de la route courante**,
  jamais à « la dernière instance utilisée » de façon implicite.
- Garde-fou anti-confusion : si le serveur est marqué production, les actions destructives
  demandent la saisie du nom du serveur en plus de la confirmation standard.

### 4.2 Arbre projet
- Liste des projets (`project.all`), avec environnements et services.
- Ouvrir un projet → environnements → applications / compose / bases.
- Badge d'état par service (`idle | running | done | error`).
- Créer / renommer / supprimer un projet et un environnement.

### 4.3 Applications
- Détail : nom, `appName`, source (github/docker/git/…), buildType, domaine, statut.
- Actions : deploy, redeploy, stop, start, reload, cancelDeployment, killBuild.
- Modifier les variables d'environnement (`saveEnvironment`).
- Changer le build type (`saveBuildType`) et la source (`saveGithubProvider`,
  `saveDockerProvider`, …).
- Lire les logs (`readLogs` avec `tail`, `search`).

### 4.4 Déploiements
- Historique par application (`deployment.all`) et global (`deployment.allCentralized`).
- File d'attente (`deployment.queueList`).
- Détail d'un déploiement : statut, commit, déclencheur, logs (`deployment.readLogs`).
- Suivi en direct par polling pendant un déploiement, avec arrêt automatique en fin d'état.

### 4.5 Compose
- Même cycle de vie que les applications, plus `loadServices` (liste des services de la stack).

### 4.6 Bases de données
- MySQL, PostgreSQL, MariaDB, MongoDB, Redis, libSQL : create, deploy, start, stop, reload,
  rebuild, changePassword, ports externes, logs.
- Un seul écran générique paramétré par le type.

### 4.7 Serveurs
- Liste (`server.all`), statut de connexion, métriques (`getServerMetrics`), temps serveur.
- Actions de maintenance autorisées : `server.setup`, `server.validate`.

### 4.8 Domaines
- Liste par application/compose, ajout/suppression, état HTTPS.

### 4.9 Réglages / entretien
- Version, `isCloud`, espace disque Docker.
- Nettoyage explicite et confirmé : images inutilisées, volumes inutilisés.

## 5. Périmètre v2 (should have)

- Notifications locales de fin de déploiement (plugin-notification) + polling en arrière-plan.
- Vue côte à côte de deux instances (comparaison de versions / de services).
- Gestion des registries et destinations de backup.
- Sauvegarde manuelle d'une base (`backup.manualBackup*`) avec suivi.
- Journal d'audit (`auditLog.all`) filtrable.
- Gestion des clés SSH et des utilisateurs.
- Transfert de fichiers / lecture de fichiers container (`docker.readContainerFile`).
- Raccourcis clavier desktop, palette de commandes.

## 6. Hors périmètre (explicite)

- Features cloud/entreprise : `cloudServer`, `stripe`, `licenseKey`, `whitelabeling`, `sso`,
  `scim`, `sandbox`, `ai`. L'app cible une instance self-hosted.
- Création de compte / login par mot de passe : l'API n'expose pas d'authentification par session,
  seulement des clés API.
- Édition inline du fichier compose complet (lecture + ouverture externe v1).
- iOS.
- Auto-update de l'app (v1 : release manuelle).
- Toute écriture dans les repos git des utilisateurs.

## 7. Contraintes

- Une clé API Dokploy est **admin par défaut** : l'app ne doit jamais l'afficher après saisie
  (masquée, copiable), ni la logger.
- Les réponses API ne sont pas typées : le client tolère les champs absents.
- Pas de pagination serveur : les grosses instances (> 500 services) doivent rester utilisables
  (virtualisation des listes).
- Doit fonctionner sur Android ≥ 8 (API 26) et sur les 3 OS desktop.
- Aucune télémétrie, aucun appel réseau hors de l'instance configurée.

## 8. Critères d'acceptation v1

1. Ajouter une instance avec une URL + clé valides, puis voir ses projets, sans redémarrage.
2. Déployer une application depuis l'app et voir le statut passer à `done` sans action manuelle.
3. Lire les 200 dernières lignes de logs d'une application.
4. Arrêter puis démarrer une application.
5. Créer un projet, un environnement, une application dans cet environnement.
6. Ajouter puis supprimer un domaine.
7. Même parcours réalisable sur Android et sur desktop, sans scroll horizontal.
8. Une clé invalide produit un message clair, jamais une page blanche ni un crash.
9. Ajouter trois serveurs, en mettre un hors ligne (URL fausse) : les deux autres restent
   utilisables et le troisième affiche une erreur ciblée dans le sélecteur et le dashboard.
10. Basculer d'un serveur à l'autre depuis n'importe quel écran et voir les données du bon
    serveur, sans redémarrage ni rechargement manuel.
11. Sur un serveur marqué production, une suppression demande le nom du serveur.
