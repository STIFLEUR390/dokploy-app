# Règles du projet

Règles normatives. En cas de doute, c'est ce document qui tranche.

## 1. Avant d'écrire du code

- Lire `.ai-memory/index.md` puis le fichier `.ai-memory/` correspondant au domaine touché.
- Vérifier l'endpoint dans `openapi.json` (`jq -r '.paths|keys[]'`) avant d'appeler l'API.
- Vérifier la doc de la lib (context7 : `/tauri-apps/plugins-workspace`,
  `/llmstxt/shadcn-vue_llms_txt`, `/vuejs/docs`, `/websites/dokploy`) avant une nouvelle API.
- Ne pas supposer une signature : la mémoire du modèle n'est pas une source.

## 2. Règle de la plus petite modification

- Une tâche = le plus petit changement qui la résout complètement.
- Pas d'abstraction, d'option, de couche de config ou de helper « pour plus tard ».
- Pas de dépendance ajoutée pour quelques lignes. Si une lib est déjà là (Vue, plugin-http,
  shadcn-vue), l'utiliser.
- Supprimer bat ajouter : si le code d'à côté devient inutile à cause du changement, le retirer.
- Un raccourci assumé laisse un commentaire `shortcut: <limite>, <quand améliorer>`.

## 3. TypeScript

- `strict` est activé : aucun `any`, aucun `as` non justifié, aucun `!` sur une valeur venue du
  réseau.
- Types réseau définis dans `src/lib/types/*.ts`, jamais inline dans un composant.
- Réponses API parsées défensivement : `?? null`, `?? []`, validation légère aux frontières
  (id non vide, statut connu ramené à `'unknown'`).
- Un fichier = un domaine. Pas de type exporté depuis un composant `.vue`.

## 4. Vue 3

- `<script setup lang="ts">` uniquement, Composition API.
- Ordre dans un SFC : `script setup` → `template` → `style` (et `style` seulement si Tailwind ne
  suffit pas).
- Props typées en génériques ; emits en syntaxe tuple (`defineEmits<{ change: [id: string] }>()`).
- Un composant qui a besoin du réseau reçoit des props ; il n'appelle pas l'API.
- `v-for` toujours avec `:key` stable (id Dokploy, pas l'index).
- Pas de `watch` pour dériver un état : `computed`.
- Nettoyage obligatoire : `onUnmounted` pour tout interval/timeout/AbortController.

## 5. API client

- Tout appel réseau passe par `src/lib/api/*`. Interdits : `fetch`, `window.fetch`, `axios`
  directement dans un composant ou une page.
- Un fichier par tag Dokploy ; nom de fonction = nom de l'opération sans le tag
  (`application.deploy` → `deploy(applicationId)` dans `applications.ts`).
- **Signature multi-instance** : `deploy(client, applicationId)`, ou
  `createApplicationsApi(client).deploy(applicationId)`, où `client = createClient(instance)`.
  Jamais de singleton de client, jamais de lecture d'un store depuis `lib/api`.
- Toute mutation renvoie le résultat brut ; c'est le composable qui décide du refetch.
- Jamais de clé API en argument d'une fonction d'UI : le client la lit depuis l'objet `Instance`.
- Fan-out : `Promise.allSettled`, jamais `Promise.all`, pour toutes les opérations multi-instances.

## 6. UI

- Tokens shadcn-vue uniquement (`bg-background`, `text-muted-foreground`…). Aucune couleur
  arbitraire (`text-[#f00]`).
- Tout écran de liste implémente les 5 états : chargement, vide, erreur, nominal, dégradé.
- Actions destructives → `AlertDialog` nommant la cible. Jamais `confirm()`.
- Statut = couleur + icône + texte.
- Responsive : vérifier à 360 px, 768 px et 1280 px.
- Textes d'interface en français, tutoiement cohérent, verbes à l'infinitif pour les actions.

## 7. Rust / Tauri

- Pas de logique métier en Rust. Uniquement plugins et commandes techniques.
- Toute permission ajoutée dans `capabilities/default.json` est justifiée en commentaire (ou dans
  ce doc) par l'usage qui la nécessite.
- `cargo fmt` + `cargo clippy -D warnings` avant commit.
- Ne pas committer `src-tauri/target/`, `src-tauri/gen/android/app/build/`.

## 8. Git

- Branches : `feat/<sujet>`, `fix/<sujet>`, `docs/<sujet>`, `chore/<sujet>`.
- Commits en français, format conventionnel : `feat(apps): déployer depuis la page application`.
- Un commit = un sujet. Pas de « wip » ni de « fix » fourre-tout.
- Avant commit : `bun run build` et `cargo check` doivent passer.

## 9. Tests

- Pas de test pour du rendu trivial ; un test pour toute logique non triviale (parsing, fabrique
  de base de données, gestion d'erreur, polling).
- Tests unitaires colocalisés : `*.test.ts` à côté du fichier testé.
- Le client API se teste avec un `fetch` injecté (stub), pas avec un mock global de module.
- Les fixtures de réponses réelles vivent dans `src/lib/api/__fixtures__/`.

## 10. Sécurité et données

- Aucun secret dans le code, les tests, les fixtures, les captures d'écran ou les logs.
- La clé API n'est jamais réaffichée en clair : champ masqué, `copier` explicite.
- Pas de télémétrie, pas d'appel réseau vers un domaine non configuré par l'utilisateur.
- Une confusion d'instance (déployer sur la prod d'un client en croyant être sur le staging) est
  l'incident le plus grave possible dans cette app. Trois garde-fous obligatoires :
  1. **Aucune API d'UI ne suppose d'instance implicite.** Toute fonction de `lib/api/*` prend
     l'instance (ou l'`instanceId`) en premier argument ; le client est fabriqué par
     `createClient(instance)`.
  2. **Toute clé de cache inclut l'`instanceId`.**
  3. **Le nom de l'instance et le badge `PROD` sont toujours visibles** dans le header, et toute
     action destructive sur une instance `isProd` exige la saisie de son label.

## 11. Documentation

- Toute décision de conception non triviale → une ligne dans `docs/architecture.md` (tableau ADR).
- Tout piège rencontré (et sa solution) → `.ai-memory/errors.md` ou `gotchas.md`.
- Un fait non vérifié est marqué comme tel (voir `.ai-memory/sources.md`, section « À vérifier »).

## 12. Interdits

- Ajouter un backend, un proxy ou un serveur intermédiaire.
- Un client API global ou une notion d'« instance active » implicite dans `lib/api`.
- Mélanger les données de deux instances dans une même liste sans label d'instance.
- Utiliser le `fetch` du webview pour joindre Dokploy.
- Exposer `cloudServer`/`stripe`/`licenseKey`/`whitelabeling` dans l'UI.
- Ajouter iOS au périmètre sans décision explicite.
- Générer les types depuis `openapi.json` (les réponses n'ont pas de schéma).
- Passer `createWebHistory` au router.
