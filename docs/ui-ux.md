# UI / UX

## 1. Principes

1. **Une action principale par écran.** L'écran application sert à déployer ; les réglages de build
   sont un onglet, pas une deuxième colonne concurrente.
2. **L'état avant l'action.** Un service montre son statut (couleur + libellé) avant de proposer un
   bouton.
3. **Rien d'irréversible sans confirmation.** Toute action destructrice passe par un dialogue
   nommant la cible (« Supprimer l'application `api-prod` ? »).
4. **Mobile d'abord, desktop enrichi.** La disposition mobile est la référence ; le desktop ajoute
   de la largeur, jamais de nouveaux chemins.
5. **Pas de faux temps réel.** Si une donnée est rafraîchie toutes les 3 s, le dire (petit indicateur
   « actualisé il y a 2 s ») plutôt que de laisser croire à du live.

## 2. Navigation

### Mobile (< 768 px)

- **Bottom nav** 4 entrées : Projets · Déploiements · Serveurs · Réglages.
- Header compact : sélecteur d'instance à gauche, `…` (actions secondaires) à droite.
- Parcours en profondeur : Projet → Environnement (accordéon) → Application (page empilée).
- Retour natif Android : géré par vue-router (pas de bouton retour custom).

### Desktop (≥ 1024 px)

- **Sidebar 260 px** : instance en haut, arbre projets dépliable, entrées globales en bas.
- Zone principale : fil d'Ariane + header d'écran + contenu en max 1100 px.
- Onglets d'application affichés en haut de la zone principale.

### Tablette (768–1023 px)

Sidebar réduite en rail d'icônes avec tooltips ; l'arbre s'ouvre en drawer.

### Sélecteur d'instance (multi-serveurs)

Élément central, pas un réglage caché.

- **Desktop** : en haut de la sidebar, carte cliquable `[pastille] label ▸` + badge `PROD` si
  production + pastille d'état (verte = joignable, grise = non testée, rouge = injoignable).
  Ouvre un `Command` (palette) listant toutes les instances avec recherche, état et version ;
  `⌘/Ctrl+K` puis `I` pour l'ouvrir.
- **Mobile** : même carte dans le header, ouverte en `Sheet` plein écran (liste + « Ajouter un
  serveur »).
- Bascule : réécrit `:instanceId` dans la route courante et conserve l'écran équivalent quand il
  existe, sinon revient à la vue d'ensemble de l'instance.
- **Couleurs d'instance** (jeu fermé de 6) : `slate` (défaut), `blue`, `violet`, `amber`, `rose`,
  `emerald`. Elles colorent la pastille, le liseré gauche de la sidebar et le badge du header.
  Jamais utilisées seules pour un statut (le statut a ses propres tokens).
- **`PROD`** : badge `destructive` monospace, toujours affiché à côté du nom, et bordure supérieure
  de fenêtre teintée. Sur mobile, le badge reste visible quand le header est réduit.
- Instance injoignable : la carte reste cliquable (on entre dans l'écran pour voir l'erreur), mais
  la pastille est rouge et un `Tooltip` donne le message (`401`, DNS, timeout).
- L'état de santé se rafraîchit au démarrage et toutes les 60 s, sans spinner visible (mise à jour
  silencieuse de la pastille).

## 3. Design system

- **shadcn-vue**, style `new-york`, base `neutral`, `lucide-vue-next`, rayon `0.625rem`.
- Thème par variables CSS (light + dark), dark par défaut si le système l'est.
- Ne jamais styler un composant `ui/` depuis l'extérieur avec des couleurs en dur : passer par les
  tokens (`bg-background`, `text-muted-foreground`, `border-border`).

### Statuts de service

| `applicationStatus` | Couleur token | Libellé | Icône |
|---|---|---|---|
| `running` | `--chart-2` (vert) | En marche | `CirclePlay` |
| `done` | `--chart-2` | Déployé | `CircleCheck` |
| `idle` | `--muted-foreground` | Arrêté | `CirclePause` |
| `error` | `--destructive` | Erreur | `CircleAlert` |
| inconnu | `--muted-foreground` | Inconnu | `CircleHelp` |

Toujours couleur **+** texte **+** icône (jamais la couleur seule).

### Typographie

- Titre d'écran : `text-xl font-semibold`.
- Titre de section : `text-sm font-medium text-muted-foreground uppercase tracking-wide`.
- Corps : `text-sm`.
- Données techniques (ids, `appName`, images docker, env) : `font-mono text-xs`.

## 4. Écrans

### 4.1 Onboarding / ajout d'instance

Champs : nom lisible, URL de base (placeholder `https://dokploy.example.com/api`), clé API
(`type=password` + bouton œil), **couleur d'identification** (6 pastilles) et case
**« Ce serveur est en production »**. Bouton « Tester la connexion » → `settings.health` puis
`project.all`. Succès : encart vert avec la version Dokploy. Échec 401 : message explicite pointant
vers `Settings → Profile → API/CLI Keys`.

L'étape 1 est répétable : après le premier serveur, l'écran propose « Ajouter un autre serveur »
ou « Continuer » vers le dashboard agrégé.

URL normalisée : si l'utilisateur saisit `https://hôte`, ajouter `/api` ; retirer le slash final.

### 4.2 Dashboard (agrégé multi-instance)

Deux niveaux :

1. **Global** (`/dashboard`) — une ligne par instance : pastille, label, badge `PROD`, version,
   nombre de projets, services en marche, erreurs, déploiements en file, « actualisé il y a X ».
   Tri par ordre défini dans les réglages. Clic sur une ligne → vue de l'instance. Instances
   injoignables regroupées en bas, ligne atténuée avec le message d'erreur tronqué.
   Bouton `Tout rafraîchir` + rafraîchissement à l'ouverture.
2. **Par instance** (`/s/:instanceId`) — 4 tuiles (projets, services en marche, file, erreurs 24 h),
   activité récente (`deployment.allCentralized`, 20 dernières) et action principale
   `Déployer` sur la dernière application utilisée **de cette instance**.

Aucune vue agrégée ne doit masquer une instance en échec : une erreur locale reste locale, mais
elle est toujours visible.

### 4.3 Projet

Accordéon par environnement (`production` en premier). Chaque ligne de service : icône de type
(app/compose/db), nom, domaine ou port, badge de statut, chevron. Menu `…` par ligne :
Déployer, Redémarrer, Arrêter, Logs, Supprimer.

Création : `+ Application`, `+ Compose`, `+ Base de données` → dialogue avec nom, `appName`
(validé contre `^[a-zA-Z0-9._-]+$`, max 63) et source.

### 4.4 Application

En-tête : nom, `appName` monospace, badge de statut, bouton **Déployer** pleine largeur sur mobile.

Onglets :

| Onglet | Contenu |
|---|---|
| Vue d'ensemble | source git/docker, buildType, domaine, image, dernière mise à jour |
| Déploiements | liste (statut, commit, durée, déclencheur), détail + logs |
| Logs | `readLogs` avec `tail` (100/500/2000), recherche, pause/reprise, téléchargement |
| Variables | éditeur de `env` (monospace, pleine hauteur), `buildArgs`, `buildSecrets`, `createEnvFile` |
| Domaines | liste + ajout (`host`, `path`, `port`, `https`) |
| Paramètres | buildType, provider, volumes, actions destructives |

### 4.5 Déploiement en cours

- Barre de progression indéterminée + journal défilant (pas de pourcentage, l'API n'en donne pas).
- Statut lisible : « En file », « Build », « Déploiement », « Terminé », « Échec ».
- Bouton **Annuler** (`cancelDeployment` / `killBuild`) toujours accessible.
- À la fin : encart succès/échec + bouton « Voir les logs ».

### 4.6 Éditeur de variables

`Textarea` monospace avec numéros de ligne, `resize-none`, hauteur `min-h-[320px]`.
Avertissement : la sauvegarde remplace **tout** le bloc (`saveEnvironment` écrit la chaîne
complète). Bouton désactivé si aucune modification. Ne jamais parser/réécrire les valeurs :
on renvoie exactement le texte édité.

### 4.7 Serveurs

Carte par serveur : nom, IP, statut de connexion, uptime, CPU/RAM (sparkline simple), usage disque.
Actions : valider la connexion, voir les métriques, setup monitoring.

### 4.8 Réglages

Instance (URL, clé masquée, couleur, `PROD`, tester, supprimer, réordonner), apparence (thème),
comportement (intervalle de polling, autoriser HTTP non chiffré), à propos (version app + version
Dokploy de chaque instance).

## 5. États d'écran (obligatoires)

Chaque écran de liste doit rendre les 5 états :

1. **Chargement** — `Skeleton` de 5 lignes, pas de spinner plein écran.
2. **Vide** — icône + phrase + action (« Aucun projet. Crée ton premier projet. »).
3. **Erreur** — message issu de `ApiError.message` + bouton « Réessayer » + lien vers Réglages si 401.
4. **Nominal** — données.
5. **Dégradé** — données + bandeau « Dernière actualisation il y a X » si le refresh a échoué.

## 6. Retours utilisateur

- Action lancée → toast « Déploiement lancé » avec lien vers le suivi.
- Action terminée → toast succès (3 s) ; échec → toast destructif persistant avec « Détails ».
- Jamais d'`alert()`/`confirm()` navigateur : utiliser `AlertDialog` et `Sonner` (shadcn-vue).
- Un bouton en cours d'exécution passe en `disabled` + spinner et ne peut pas être recliqué.

## 7. Accessibilité

- Contraste ≥ 4.5:1 (tokens shadcn-vue par défaut, vérifier le mode sombre).
- Cibles tactiles ≥ 44×44 px sur mobile.
- Tout bouton icône a un `aria-label`.
- Focus visible (`outline-ring`) conservé ; navigation clavier complète sur desktop.
- Le statut n'est jamais porté uniquement par la couleur.
- `prefers-reduced-motion` : désactiver les animations de transition de page.

## 8. Responsive — règles concrètes

| Élément | Mobile | Desktop |
|---|---|---|
| Navigation | bottom nav 4 items | sidebar 260 px |
| Listes projets | 1 colonne, cartes | 2–3 colonnes |
| Onglets application | scroll horizontal, `Tabs` | `Tabs` fixes |
| Tableaux (déploiements) | cartes empilées | `DataTable` |
| Logs | plein écran, bouton copier | panneau 60 % hauteur |
| Dialogues | bottom sheet pleine largeur | modale centrée |
| Actions destructives | dans un menu `…` | bouton visible + confirmation |

## 9. Microcopy (français)

- Verbes à l'infinitif pour les actions : « Déployer », « Redémarrer », « Supprimer ».
- Pas de jargon : « Variables d'environnement » plutôt que « env block ».
- Erreurs orientées action : « Clé API refusée. Vérifie Settings → Profile → API/CLI Keys. »
- Confirmation destructive : nom de la cible + conséquence (« Cette action supprime aussi ses
  volumes et son historique de déploiements. »).
