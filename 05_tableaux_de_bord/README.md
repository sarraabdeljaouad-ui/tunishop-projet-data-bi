# TuniShop · Étape 5 : tableaux de bord

```
Cubes SSAS TuniShop_OLAP (localhost\DEV) ──► 6 rapports Power BI, connexion active, un par cube
TuniShop_DWH (vues tab.v_*)              ──► 2 tableaux de bord Tableau : Direction, Ventes
```

Tous les KPI sont comparés à l'année précédente : valeur N-1, évolution, statut et couleur.

## Contenu

| Dossier | Contenu |
|---|---|
| [`maquettes`](maquettes) | 7 maquettes des pages des rapports |
| [`powerbi`](powerbi) | 6 projets Power BI (.pbip) : Direction, Ventes, Stock, Achats, Livraisons, Marketing et clients. Mode d'emploi : `powerbi/LISEZMOI.md` |
| [`tableau`](tableau) | 2 classeurs Tableau (.twb) et le script `19_Vues_Tableau.sql` qui crée leurs vues. Mode d'emploi : `tableau/LISEZMOI.md` |
| [`validation`](validation) | Rapport de validation, cahier de recette, procès-verbal du 11/11/2026, 57 captures, cahier de conception, dictionnaire des indicateurs, documentations techniques, guide utilisateur |

## Recette

Phase validée sans réserve le 11/11/2026 : 214 valeurs, évolutions et couleurs conformes aux cubes, 0 écart ; 33 tests de fonctionnement réussis sur 33.

## À savoir

- Les rapports Power BI se connectent en direct aux cubes : il faut d'abord déployer les cubes de l'étape 4 (`04_cubes_ssas`).
- Diffusion dans Power BI Desktop, sans publication en ligne ni rôles de sécurité (décision D-21 du registre de suivi).
- Depuis le 02/12/2026, le CA net ne déduit plus les gestes commerciaux (décision D-28). Les documents de recette du 11/11/2026 gardent les valeurs d'avant cette correction.
