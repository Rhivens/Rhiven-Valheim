# Journal — essais, historiques et incidents

Ce fichier centralise les observations, anomalies et tests à poursuivre, positifs comme négatifs. Pour les ajouts effectivement retenus, consulter le [changelog](CHANGELOG.md). Les fiches techniques liées restent les références détaillées.

## 22 décembre 2026 — Bilan des essais du 21 décembre

[Inventaire actualisé](MODLIST.md) · quatre joueurs potentiels au lancement.

- **06B** — [VikingsForHire](Documentation/Lot-06B-Compagnons.md) retenu avec Companions et Factions. Objectif d’un compagnon par joueur. Recrutement effectif et plafond à confirmer.
- **06C** — Mines fonctionnelles malgré des placements incomplets, dont 0/70 pour la première variante de mine de fer et 6/70 pour la seconde. Contrôler la répartition sur la carte finale et le renouvellement des minerais. Château d’Ancient Heart observé sur le sommet de repli.
- **07A** — BetterBuildMenu, CorewoodFortified, OdinArchitect et PairedDrawbridges chargés. Selective Free Build désactivé après un essai comparatif sur le support de tannage en monde gratuit. Le coût maintenu par la catégorie `Crafting` est une explication plausible. Aucun conflit avec AzuCraftyBoxes démontré.
- **Dernière session** — 35 avertissements, aucune erreur ni exception relevée. Neuf messages `Trying to add item to occupied slot -1, -1` après ouverture d’un coffre en bois et un `Failed to find rpc method 327122920` à l’ouverture d’un coffre des Prairies. Origine indéterminée.

### Contrôle à prévoir avant les mods de stockage

Sur le monde de test, désactiver la gratuité du monde et du mode debug. Vider le bois de l’inventaire, déposer une quantité connue dans un coffre proche, puis comparer le stock avant et après construction et fabrication. Refaire à deux avec ouverture manuelle du coffre. Si Selective Free Build est réessayé, activer `LogDecisions` et vérifier les remboursements au démontage. L’ancien essai proposé utilisait le modificateur de monde gratuit, `GrantFreeBuild` désactivé, `PaidTags` réglé pour conserver les coûts et `NeverPay` pour les pièces ciblées. Contrôler à deux qu’une pièce gratuite ne rend rien au démontage et qu’un atelier ou une baliste reste payant. Réactivation non décidée.

## 2026-12-21 — État du profil hébergé

- [Inventaire actuel des 44 paquets Gale](MODLIST.md). Les 15 paquets de la v0.2.0 restent aux mêmes versions. Le relevé inclut 29 paquets supplémentaires.
- Test en jeu avec mot de passe rapporté par Fabien. Serveur dédié et profils Classic et HD simultanés à vérifier.

- Compléments lot 07A : tester les marteaux spécialisés (Odin’s Hammer dans le marteau vanilla, recettes du keg hammer de ValheimCuisine si SearsCatalog est utilisé), les règles de culture des jardinières et le rechargement de la baliste. PairedDrawbridges : même version serveur/clients, vérifier deux ponts identiques face à face, d’abord vanilla puis OdinArchitect ; CorewoodFortified non confirmé.
- OreMines : tester séparément l’accès à un donjon RtDLegends, les erreurs de génération/entrée dans `LogOutput.log` et le renouvellement des minerais. L’alerte publiée vise RtDDungeons, non installé.
- VikingsForHire : obtenir le premier compagnon après Eikthyr, contrôler le plafond d’un par joueur et la reconnexion. Voir la [fiche 06B](Documentation/Lot-06B-Compagnons.md).
- LivingFactions : chute à 30 FPS et 6 384 exceptions `ZNetScene.RemoveObjects` lors du test avec ProceduralRoads ; cause non établie. VikingSettlements : bâtiments incomplets reproduits, mod écarté.

## 16 décembre 2026 — Lots 00 et 01

[Compte rendu technique complet](Tests/2026-12-16.md) : 10 plugins puis 16, aucune erreur/exception rapportée, respectivement 22 et 29 avertissements. Le ConfigurationManager officiel laissait passer les commandes du personnage ; la version UnOfficial a résolu le problème. Test RhivenTest02 d’environ 11 minutes, patch HD fonctionnel selon son contrôle interne. La stabilité en campagne et la génération complète restent à valider.

## Contrôles avant ajout

| Domaine | Points à comparer et essai ciblé |
|---|---|
| Dépendances | Comparer les versions requises de BepInEx, Jötunn, YamlDotNet et JsonDotNET. Vérifier les DLL facultatives et les exigences côté serveur et clients. |
| Monde et performances | Avec RtDBiomes, More World Locations, Procedural Roads et LivingVillages, vérifier le placement, les routes, les collisions et les FPS. Changer de zone et revenir. Surveiller les exceptions répétées dans `ZNetScene.RemoveObjects` observées lors d’un essai avec LivingFactions, sans cause établie. |
| Rendu | Tester Seasonality, le pack Willybach, le correctif RtDBiomes et WeatherOverhaul sur les deux profils. Vérifier le dossier de textures après synchronisation et au changement de saison. Comparer les performances à réglages constants avec ValPerfPatcher. |
| Combat et progression | Contrôler les attaques secondaires de RtDLegends avec DualWield, l’XP d’Evasion via DodgeShortcut, le cumul des attributs de LivingVillages et les touches F7, F8 et F9. |
| Inventaire et mort | Tester Resurrection et SmartSkills, la récupération d’une tombe avec inventaire plein, puis la reconnexion. Refaire le test lors de l’ajout d’AzuEPI. |
| Cuisine, fabrication et stockage | Comparer les recettes à ValheimCuisine et RtDOcean. Tester AAA Crafting et AzuCraftyBoxes à deux sur un même coffre. Finaliser le YAML après sélection des conteneurs. |

## Fiches et archives

- [Compagnons et factions](Documentation/Lot-06B-Compagnons.md) ; [Ancient Cult](Documentation/Aventures-Ancient-Cult.md) ; [recette Classic/HD](Documentation/Profils-graphiques.md).
- [Profil d’hébergement vanilla distinct](Documentation/Server-Hosted.md) ; [configuration et sauvegardes](Configurations/README.md).
- [Ancienne feuille de route](Documentation/Archives/ROADMAP-2026-12-22.md) ; [inventaire historique v0.2.0](Modlists/v0.2.0.md) ; [recette du 16 décembre](Tests/2026-12-16.md).
- [État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).
