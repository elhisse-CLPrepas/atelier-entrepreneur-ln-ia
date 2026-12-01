# Déploiement GitHub Pages — 1 décembre 2026

- Destination : `elhisse-CLPrepas/atelier-entrepreneur-ln-ia`, branche `main`.
- Commit applicatif déployé : `490aa43`.
- [Exécution Actions réussie](https://github.com/elhisse-CLPrepas/atelier-entrepreneur-ln-ia/actions/runs/46550391777).
- [URL publique retournée par GitHub](https://elhisse-clprepas.github.io/atelier-entrepreneur-ln-ia/).
- Source Pages : GitHub Actions ; HTTPS imposé ; publication de `dist/` uniquement.
- Workflow manuel : `.github/workflows/deploy.yml`.

## Recette technique publique

RÉUSSI : build Node, révision du cache `be87414f4e97fc4a`.

RÉUSSI : les 11 fichiers publics (HTML, manifeste, worker, JS, CSS, images et icônes) répondent HTTP 200 et leurs SHA-256 correspondent exactement au build local.

RÉUSSI : `00-SOURCE-ORIGINALE/PROVENANCE.json` répond HTTP 404. Cette archive reste locale et dans les anciens commits, hors du site publié.

RÉUSSI : manifeste configuré avec `display: standalone`, icônes 192/512, `start_url` et `scope` relatifs. Le HTML enregistre le worker dans le sous-dossier de l’application. Ceci vérifie la configuration, sans prouver une installation réelle.

NON TESTÉ : rendu interactif, langues, RTL, mobile, installation sur appareil, activation effective du worker, rechargement hors connexion et mise à jour. L’outil navigateur a quitté de manière inattendue pendant l’ouverture publique. Aucun essai lecteur ni validation pédagogique n’est déclaré.

## Installer et reprendre

Ouvrir l’URL publique dans un navigateur compatible, puis utiliser « Installer l’application » ou « Ajouter à l’écran d’accueil » dans son menu. La disponibilité et le libellé dépendent du navigateur. Les liens vers les services IA externes nécessitent Internet.

Après modification, construire, relire et pousser, puis lancer manuellement le workflow Pages. Vérifier son résultat et les fichiers publics. Un simple push ne déclenche pas le déploiement.
