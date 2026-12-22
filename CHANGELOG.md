# Historique

## 22 décembre 2026 — Bilan des essais du 21 décembre

[Inventaire actualisé](Modlists/LoadOrder.md) · quatre joueurs potentiels au lancement.

- **06B** — [VikingsForHire](Documentation/Lot-06B-Compagnons.md) retenu avec Companions et Factions. Objectif d’un compagnon par joueur. Recrutement effectif et plafond à confirmer.
- **06C** — Mines fonctionnelles malgré des placements incomplets, dont 0/70 pour la première variante de mine de fer et 6/70 pour la seconde. Contrôler la répartition sur la carte finale et le renouvellement des minerais. Château d’Ancient Heart observé sur le sommet de repli.
- **07A** — BetterBuildMenu, CorewoodFortified, OdinArchitect et PairedDrawbridges chargés. Selective Free Build désactivé après un essai comparatif sur le support de tannage en monde gratuit. Le coût maintenu par la catégorie `Crafting` est une explication plausible. Aucun conflit avec AzuCraftyBoxes démontré.
- **Dernière session** — 35 avertissements, aucune erreur ni exception relevée. Neuf messages `Trying to add item to occupied slot -1, -1` après ouverture d’un coffre en bois et un `Failed to find rpc method 327122920` à l’ouverture d’un coffre des Prairies. Origine indéterminée.

### Contrôle à prévoir avant les mods de stockage

Sur le monde de test, désactiver la gratuité du monde et du mode debug. Vider le bois de l’inventaire, déposer une quantité connue dans un coffre proche, puis comparer le stock avant et après construction et fabrication. Refaire à deux avec ouverture manuelle du coffre. Si Selective Free Build est réessayé, activer `LogDecisions` et vérifier les remboursements au démontage.

## 2026-12-21 — État du profil hébergé

- [Inventaire actuel des 44 paquets Gale](Modlists/LoadOrder.md). Les 15 paquets de la v0.2.0 restent aux mêmes versions. Le relevé inclut 29 paquets supplémentaires.
- Test en jeu avec mot de passe rapporté par Fabien. Serveur dédié et profils Classic et HD simultanés à vérifier.

## 0.2.0 — 2026-12-16
- Ajout de Jötunn 2.30.3, RtDBiomes 3.2.8, RtDLegends 1.4.5, RtDMythics 1.4.5, RtDOcean 2.3.5 et du patch HD RtDBiomes 1.2.0.
- Remplacement du ConfigurationManager officiel 19.0.0 par Azus UnOfficial ConfigManager 19.5.0 : interface améliorée, commandes du personnage bloquées pendant son ouverture selon test utilisateur.
- Recette solo RhivenTest02 : 16 plugins chargés, zéro erreur/exception rapportée, 29 avertissements ; patch HD fonctionnel selon son contrôle interne.
- Configurations RtD par défaut conservées. Export de profil recommandé, réalisation non confirmée.
- Lot 02 à préparer ; Seasonality retenu, patch HD facultatif.
- Reconstruction documentaire après blocage du chat ; aucune modification supplémentaire du jeu effectuée par cette opération.

## 0.1.0 — 2026-12-16
- Socle initial de neuf packages, monde RhivenTest et personnage de test.
- 10 plugins chargés (8 du profil + 2 graphiques externes), aucune erreur/exception rapportée, 22 avertissements Unity.
- ConfigurationManager officiel fonctionnel mais laisse passer les commandes du jeu ; remplacement décidé.
