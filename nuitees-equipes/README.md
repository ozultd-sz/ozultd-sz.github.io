# Nuitées Équipes

Application web pour trouver, à la dernière minute, des logements pour les équipes de chauffeurs (2 chambres, boîte à clés ou réception 24h/24, parking, ≤ 130 € la nuit).

## Version en service

L'application qui fonctionne est hébergée sur claude.ai :
https://claude.ai/artifact/StQ2tt8CpiHLzAHafRREQR

## À propos de ce dossier

Ce dossier est une **sauvegarde du code** (`index.html`). Ouverte depuis GitHub Pages, la page s'affiche, mais elle ne peut ni enregistrer de demande ni recevoir de résultats : la base de données des demandes (`window.claude.use("db")`) et le lancement de la recherche par Claude n'existent que sur claude.ai.

Pour la faire tourner ailleurs, il faudrait remplacer ces appels par une base de données à soi (Supabase, Firebase…) et un service de recherche.
