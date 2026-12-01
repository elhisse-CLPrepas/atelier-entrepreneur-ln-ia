# Atelier Entrepreneur LN-IA — V1 de référence

Projet pédagogique repris du contenu public de https://guide-entrepreneurship-ai.vercel.app/ le 30 novembre 2026. Le guide conserve ses contenus français, anglais et arabes, ses journées et ses liens vers les assistants IA. Les ressources publiques sont intégralement locales ; les services externes restent en ligne.

## Ce qui est conservé

`00-SOURCE-ORIGINALE/site/` contient les octets téléchargés ; `PROVENANCE.json` donne URL, taille et SHA-256. `CONTENU-EDITABLE` conserve les 18 vues et les **90 prompts entièrement dépliés** dans les trois langues, en JSON et Markdown. C’est un build public React, **pas le dépôt source de développement ni un accès à un serveur privé**. L’attribution de la source ne transfère pas ses droits ; vérifier les autorisations avant redistribution publique. Le dossier de travail adapte les chemins, le titre, les icônes et ajoute le manifeste ainsi qu’un service worker isolé.

## Lancer V1

**[Ouvrir le site sur le serveur local](http://127.0.0.1:8092/)**

Le serveur doit être actif sur cet ordinateur. Depuis PowerShell, rejoindre le dossier puis lancer :

```powershell
cd 'D:\ATELIERS-Challenge-100-AUTOMNE\ATELIERS-MODULE-05\atelier-seance-20-ln-ia\atelier-entrepreneur-ln-ia'
node tools/build.mjs
python -m http.server 8092 --bind 127.0.0.1 --directory dist
```

Garder ce terminal ouvert ; `Ctrl+C` arrête le serveur. Seul le site construit dans `dist` est servi. Le lien ci-dessus fonctionne sur cet ordinateur.

Le worker nécessite localhost ou HTTPS. Pour tester le mode hors connexion : attendre sa première activation, couper le réseau et recharger, puis vérifier les journées. ChatGPT et Gemini demandent une connexion. Le mode hors ligne n’est pas synonyme d’accès hors ligne à ces services.

Contrôle du 30 novembre 2026 : build RÉUSSI ; accueil et manifeste HTTP 200 sur `http://127.0.0.1:8092/`. Navigation interactive, langues et mode hors connexion : NON TESTÉ lors de ce démarrage.

## Préparer V2 par clonage

La référence Git `v1.0.0-reference` conserve la première capture adaptée. `v1.0.1-reference` complète l’extraction des prompts et exclut le fichier technique `.nojekyll` du cache. Ces deux références sont conservées. Le dossier frère `atelier-entrepreneur-ln-ia-v2` est un clone distinct, sur `atelier/v2`, à partir de V1 corrigée. Sa base applicative est identique : la correction V2 reste à produire avec le paquet des trois fichiers. Aucun succès lecteur n’est prérempli.

```powershell
git clone --no-hardlinks atelier-entrepreneur-ln-ia atelier-entrepreneur-ln-ia-v2
git -C atelier-entrepreneur-ln-ia-v2 switch -c atelier/v2
```

Lancer le clone sur un autre port (8093) : chaque installation PWA a sa portée propre. Lire `INSTRUCTIONS.md`, puis `PROMPT-MAITRE.md` et `AGENTS.md`. Comparer les mêmes tâches sur V1 et V2, enregistrer des commits ciblés, conserver les observations réelles. La comparaison utilise `git diff v1.0.1-reference..HEAD` dans le clone. `origin` du clone désigne V1 localement : ne pas pousser vers ce dépôt de référence ; configurer une destination V2 distincte seulement lorsqu’elle est connue.

## Périmètre de livraison

La V1 est préparée pour le versionnement GitHub ; le clone V2 reste distinct. Aucun déploiement entrepreneur n’est annoncé. Le build publie uniquement les fichiers explicitement listés dans `deployment.json` ; les archives sources et documents de travail restent hors du site.

## Versionnement

Voir [VERSIONNEMENT.md](VERSIONNEMENT.md) pour la destination GitHub, les contrôles et les commandes de reprise.

## Archive source locale

Le dossier `00-SOURCE-ORIGINALE/` est conservé uniquement sur cet ordinateur et exclu du suivi Git courant. Un nouveau clone ne contient pas cette archive. Les anciens commits et tags la conservent dans leur historique. Aucun déploiement ne fait partie de ce retrait.

## Application publique - 1 decembre 2026

Application : https://elhisse-clprepas.github.io/atelier-entrepreneur-ln-ia/ . Utiliser le menu du navigateur pour installer ou ajouter cette application sur votre appareil. Voir [la preuve de deploiement](PREUVE-DEPLOIEMENT-PAGES.md) pour les controles et leurs limites. Les mentions anterieures de non-deploiement decrivent les operations precedentes.
