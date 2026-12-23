# Development and releases · Développement et publication

## Local setup · Démarrage local

With Node 24, use the repository lockfile. Start the website first. The 3D tour and campaign catalogue work without a database. / Avec Node 24, utiliser le fichier de verrouillage. Démarrer le site en premier. La visite et le catalogue fonctionnent sans base.

```sh
git clone https://github.com/Albagher/Faverton-3.git
cd Faverton-3
git switch feature/frontend-3d
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). For the optional test API, create a local .env from .env.example if absent. Verify APP_ORIGIN matches the browser address. Run `npm run api` in another terminal. Temporary storage is discarded on exit. See [Platform](https://github.com/Albagher/Faverton-3/wiki/Platform) for persistent storage and provider credentials.

Ouvrir [localhost:5173](http://localhost:5173). Pour l’API facultative, créer .env depuis .env.example si nécessaire. Vérifier APP_ORIGIN puis lancer `npm run api` dans un second terminal. La base temporaire disparaît à l’arrêt. Consulter [la configuration](https://github.com/Albagher/Faverton-3/wiki/Platform#français) pour la persistance.

## Data path · Parcours des données

| Component / Composant | Responsibility / Fonction |
|---|---|
| React, Vite, Three.js, React Three Fiber | Render the farm, project 3D anchors and draw SVG routes. / Afficher la ferme, projeter les repères et tracer les liaisons SVG. |
| RESOURCE_FLOWS.json | Stable IDs, bilingual names, coordinates and directed links. / Identifiants stables, noms bilingues, coordonnées et liaisons orientées. |
| src/Support.jsx and src/campaigns.js | Hash navigation, catalogue and forms with offline seed data when the API is unavailable. / Navigation par fragment, catalogue et formulaires avec données locales si l’API est indisponible. |
| Node and PostgreSQL | Validate requests, check verified identities, authorize roles, persist records and audit actions. / Vérifier requêtes, identités et rôles, enregistrer les opérations et les journaliser. |
| Stripe and notification worker | Hosted test checkout, verified event processing and queued confirmations. / Paiement hébergé de test, vérification des événements et confirmations en file. |

## Acceptance checks · Recette

1. Run `npm test` and `npm run build`. Use a disposable database for migration checks. / Exécuter les tests et la compilation. Tester les migrations sur une base jetable.
2. Keep Vite running on port 5173. Stop the local API. With ports 4242 and 4243 free, run `npm run test:e2e`. Set CHROMIUM to the browser executable if needed. / Garder Vite actif, arrêter l’API, libérer les ports 4242 et 4243 et lancer le test de bout en bout avec Chromium.
3. Check both languages, mobile and desktop, keyboard focus, motion settings, map fallback and [lighter rendering](https://faverton-3.vercel.app/?quality=lite). Inspect a conditional link and a node with no connections. / Vérifier langues, écrans, clavier, animations, carte, rendu allégé, liaison sous conditions et nœud isolé.
4. Review the exact commit in a preview. Test anonymous access in a private window. A successful build alone cannot establish domain access. Require approval before changing main or production. Record the last working deployment for rollback. / Tester la révision exacte en prévisualisation et en fenêtre privée. Une compilation réussie ne valide pas l’accès. Obtenir l’accord avant toute modification de main ou de la production. Conserver la référence du dernier déploiement fonctionnel.

## Maintenance

The site and Wiki use separate Git repositories. Update source docs alongside code changes. Clone `https://github.com/Albagher/Faverton-3.wiki.git` for Wiki edits. On graph changes, regenerate the diagrams, verify each endpoint and refresh the reference commit on Home. Preserve earlier decisions and record any differences in counts.

Le site et le wiki utilisent deux dépôts distincts. Tenir à jour les documents sources avec le code. Pour le wiki, cloner le dépôt indiqué. Après modification du graphe, régénérer les schémas, contrôler les extrémités et actualiser la révision de référence sur la page d’accueil. Conserver les décisions et expliquer les variations de décompte.
