# Versionnement V1 — 30 novembre 2026

Dépôt autonome sur `main`. Destination fournie par le pilote : https://github.com/elhisse-CLPrepas/atelier-entrepreneur-ln-ia.git ; accessible et sans référence lors du contrôle préalable.

Les trois commits existants et les tags `v1.0.0-reference` et `v1.0.1-reference` sont conservés. Le présent commit documente le lancement local et exclut les journaux serveur. L’application et le clone V2 restent hors de ce changement.

## Contrôles

- RÉUSSI : intégrité Git (`git fsck --full`) ; deux arbres non référencés conservés, aucune corruption signalée.
- RÉUSSI : build (`node tools/build.mjs`), 11 fichiers avant génération du worker, révision `382b415ca7216e9d`.
- RÉUSSI : contrôle des tailles et SHA-256 de la capture contre `PROVENANCE.json`.
- RÉUSSI : recherche ciblée de formats de secrets dans les fichiers suivis, sans correspondance ; contrôle non exhaustif.
- Les journaux, dépendances, fichiers `.env*`, ZIP et `dist/` sont exclus du versionnement.
- Navigation, langues, RTL, accessibilité et hors connexion : NON TESTÉ dans cette opération.
- Déploiement Pages et contrôle public : NON TESTÉ, non exécutés dans ce mandat.

## Reprise

`origin` de V1 doit désigner le dépôt GitHub indiqué. Ne pas changer le distant du clone V2 dans cette opération.

```powershell
git push -u origin main
git push origin refs/tags/v1.0.0-reference refs/tags/v1.0.1-reference
git fetch origin
git rev-parse HEAD origin/main
git status --short
```

La synchronisation Git ne déploie pas le site. L’URL dans `deployment.json` reste vide. Pour la suite, examiner l’état Git et comparer les références avant toute nouvelle modification.
