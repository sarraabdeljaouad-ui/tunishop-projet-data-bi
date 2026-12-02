# TuniShop · Étape 3 : modèle décisionnel

Le modèle décisionnel est le contrat entre l'entrepôt et les outils de restitution : quels faits, quelles dimensions partagées, à quel grain, et comment les relier.

```
TuniShop_DWH (vues bi.v_*) ──► constellation : 10 faits, 13 dimensions conformes ──► cubes SSAS (étape 4)
```

## Contenu

| Fichier | Rôle |
|---|---|
| `Conception_Modele_Decisionnel.pdf` | Dossier de conception : faits, grains, dimensions conformes, relations, hiérarchies, mesures |
| `schemas/00_constellation_matrice_bus.png` | Vue d'ensemble : la constellation et sa matrice en bus (quelles dimensions pour quels faits) |
| `schemas/01_fact_ventes.png` à `schemas/10_fact_stock_mensuel.png` | Un schéma en étoile par fait |

## Les 10 faits

Ventes, commandes, paiements, livraisons, remboursements, avis, marketing quotidien, achats fournisseurs, mouvements de stock, stock mensuel. Ils partagent 13 dimensions conformes (date, client, produit, géographie, entrepôt…), ce qui permet de croiser les domaines sans double comptage.

## De la conception à la réalisation

Le dossier de conception (version 1.0 du 22/10/2026) visait un modèle SSAS Tabular unique, avec des rôles de sécurité. Le modèle a été réalisé en SSAS multidimensionnel, sous la forme de 6 cubes qui reprennent ces faits et ces dimensions : voir [`04_cubes_ssas`](../04_cubes_ssas). Les rôles de sécurité n'ont pas été créés : la diffusion se fait dans Power BI Desktop, pour un seul utilisateur (décision D-21 du registre de suivi, dans `00_cadrage_conception/02_organisation_pilotage`).
