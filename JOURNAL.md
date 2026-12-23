# Journal — essais, historiques et incidents

Ce fichier centralise les observations, anomalies et tests à poursuivre, positifs comme négatifs. Pour les ajouts effectivement retenus, consulter le [changelog](CHANGELOG.md). Les fiches techniques liées restent les références détaillées.

## 23 décembre 2026 — Lots 08D à 08G et bilan

### Lot 08D — Confort
- AutomaticFuel 1.6.5 (TastyChickenLegs, Thunderstore), Fermenting 1.1.8, FoodDurationMultiplier 1.1.7 et SleepSkip 1.3.2 chargés. 77 plugins ; aucun échec ni erreur, 134 avertissements.
- AutomaticFuel remplace BreatheEasy/EternalFires : viser torches, braseros, feux et foyers permanents ; production (fonderies, cuisson) toujours avec consommation normale ou alimentation depuis les coffres si décidée. Contrôler ServerSync et fonctionnement après reconnexion. Fermenting et FoodDurationMultiplier : gains modérés, pas de nouveau système de potions. SleepSkip : vote à deux.

### Lot 08E — Transport et catégories
- CraftyCartsRemake 3.2.4, BoatAdditions 1.4.5, DestroyIt 1.0.6 chargés ; premier essai 80 plugins, 8 erreurs identiques `NullReferenceException`, chaîne `Sailing.IncreaseHealth.Prefix → WearNTear.Awake → PieceManager.BuildPiece.SnapshotPiece` lors des aperçus au menu. Désactivation de Sailing seule : aucun message rouge au menu, puis bateaux et chariots fonctionnels en jeu. Sailing retiré ; aucun besoin d'un autre mod de navigation à ce stade. Tester l'ancrage et les déplacements avec RtDOcean en coop, destruction ciblée avec DestroyIt hors base.
- Fabien confirme que les chariots puisent dans les coffres via AzuCraftyBoxes. Garder construction payante.
- BetterBuildMenu 1.1.10 affichait 992 pièces sous Crafty Carts, dont des murs vanilla. Sans BetterBuildMenu, classement normal. BetterBuildMenu retiré ; le conflit se manifeste avec le lot des chariots, pas de faute exclusive attribuée à un seul mod.

### Lot 08F — Utilitaires
- AAABuildMenu 1.0.6 : catégories correctes, remplace BetterBuildMenu ; Low Health Indicator 1.3.0 : alerte et battements de cœur testés et appréciés.
- ValheimAdminForge 0.5.0 : `Insert` pour ouvrir/fermer, catalogue dynamique fonctionnel (objets vanilla et moddés), spawn confirmé. Configuration confirmée par Fabien : `General/AllowNonAdminWindow = false` ; conserver les limites et interdiction boss par défaut. Tester avec un non-admin sur la partie hébergée et vérifier refus effectif des commandes, pas seulement la visibilité de la fenêtre.
- Log : 81 plugins, 0 échec, 140 avertissements, 3 erreurs. Deux liées à l'interface Forge `ExitGUIException: GUILayout: Mismatched LayoutGroup.repaint` puis `GUIClips` ; troisième à la fermeture, `VariaChestFocus.Gui.ChestColorPicker.Cancel` lors de la destruction de l'interface. Pas de reproduction de l'erreur Forge au lot suivant. Son diagnostic interne indique bindings OK, avertissement version réseau du jeu 42 contre 40 dernière vérifiée par l'auteur. À surveiller en coop ; aucune action réseau nécessaire.
- Recycle N Reclaim écarté : préférence du groupe pour l'Oblitérateur vanilla.

### Lot 08G — Terrassement et mobilier
- MyDirtyHoe 2.4.9 : aplatissement et rampes testés positivement, PlantEasily détecté et grille de plantation désactivée automatiquement. Conserver coûts de ressources, éviter rivières/cascades/moats expérimentaux avant tests séparés, vérifier les réglages Classic/HD et le chevauchement de raccourcis Alt+H (Low Health et textures de la houe).
- Plateautem 0.4.3 déjà chargé depuis 07B : fonctionnement confirmé avec bois, pierre, houe et pioche. Mise à niveau réelle observée dans le log. Placer à la hauteur voulue, sélectionner carburant puis pierres via les numéros de barre rapide, maintenir E pour remplir, insérer pioche (creuser) et houe (remblayer) ; touche * du pavé numérique pour éjecter les pierres. Vérifier nivellement et récupération des outils après reconnexion.
- Dernier log : **83 plugins chargés, 0 échec, 138 avertissements, 1 erreur** à la fermeture (VariaChestFocus, identique au lot 08F). Aucun nouvel incident identifié pendant le terrassement ; Forge utilisé pour une pioche sans reproduire son erreur graphique. Continuer à surveiller VariaChestFocus à la fermeture et en coop.
- DarkWoodFurnitures 1.0.3 chargé par erreur. Fabien l'a retiré et installé FineWoodFurnitures à 11 h 44 ; prochain lancement à contrôler (version réelle, catégorie, pièces et recettes). Ne pas installer FineWoodPieces en parallèle.

## 22 décembre 2026 — Lots 07B à 08C

### Lot 07B — Construction
- Premier essai : 62 plugins chargés, 1 échec, 21 avertissements. KydlCore absent après nettoyage d'installations en double Hexium/Thunderstore ; ChestSnapping exige KydlCore >=1.2.3. RavenwoodVikingHouses : exceptions ReflectionTypeLoadException autour d'ElevatorSwitch et instanciations échouées.
- RavenwoodVikingHouses retiré définitivement : les avertissements ElevatorSwitch disparaissent. Sans ChestSnapping/KydlCore, 61 plugins, 0 échec/erreur, 37 avertissements (dont 25 de police). Réinstallation de ChestSnapping 2.1.3 et KydlCore 1.2.3 depuis Hexium uniquement ; 63 chargés, 0 échec/erreur, 26 avertissements. Accrochage testé en jeu OK. Garder le couple validé plutôt que mélanger les catalogues.
- Alfar, RavenwoodDwarvenKingdoms, Moonforged (4 modules), Plateautem chargés ; Fabien a essayé plusieurs pièces et apprécie Moonforged. Tester ensuite ponts, collisions, cloches, couleurs, stabilité et textures en coop. Pas d'ajout de Ravenwood Currency.

### Lot 08A — Stockage
- MultiUserChest 0.6.2, VariaChestFocus 0.1.23 et OdinsFoodBarrels 1.4.2 chargés : 66 plugins, 0 échec/erreur, 137 avertissements (police LiberationSans principalement). Six avertissements de slot occupé déjà observés avant ce lot, conflit non démontré.
- VariaChestFocus : tri solo confirmé. Coffre de dépôt non filtré, destinations filtrées par catégorie ou objets épinglés, priorité et surplus. Un coffre sans filtre peut recevoir les objets restants. Tri de zone sur demande Shift+H ; éviter le cumul avec AzuAutoStore. Vérifier à deux joueurs, avec coffre plein/ouvert, objet vanilla/moddé, exactitude des quantités et persistance après reconnexion ; finaliser le YAML AzuCraftyBoxes avec les conteneurs retenus.

### Lot 08B — Élevage et collecteurs
- OdinsHares 1.3.4, AutoFeedRedux 2.0.16, TarCollector/GuckCollector 1.1.9 chargés : 70 plugins, 0 échec/erreur, 155 avertissements (police, rigidbodies cinématiques et slot occupé). Lièvres observés ; fonction d'élevage/nourrissage et récolte des collecteurs à vérifier en coop.
- FeatherCollector retiré de la sélection pour garder le nid vanilla.

### Lot 08C — Portails et carte
- XPortalNetworks 2.0.18, ServerSideMap 1.3.14.0, TeleportCreatures 0.4.0 chargés : 73 plugins, 0 échec/erreur, 160 avertissements. Portails distants fonctionnels en solo ; fichier de carte créé et sauvegardé. Vérifier synchronisation de la carte et transfert d'un animal apprivoisé avec un pote ; ne pas ajouter TeleportEverything pour ce seul besoin.
- Le premier test métal était biaisé par le modificateur monde autorisant tous les objets. Test du 23/12 en mode normal : portail bois vanilla bloque correctement le métal ; le portail circulaire bleu Alfar (`alfar_portal_ring`) le permet, pas de réglage correspondant identifié dans son CFG. Fabien garde Alfar : règle collective d'interdiction minerais/métal/lingots pour préserver les expéditions maritimes, même lorsqu'un portail spécial le permet. Configurer TeleportCreatures pour montures/animaux apprivoisés uniquement, pas d'ennemis/donjons ; politique `odinplus.TeleportCreatures.server.yml`. Tester en coop avec XPortalNetworks.

### Préparation de la campagne
- Règles : progression normale, ressources découvertes, construction payante, AzuCraftyBoxes pour éviter les allers-retours aux coffres. Intervention administrative ponctuelle pour les très grands chantiers avec des ressources déjà découvertes, pas de spawn pour sauter un biome ou débloquer des recettes.
- Classement de seeds après comparaison d'environ 25 : 1. ZtgnXdEbzw ; 2. htEF4sU4LC ; 3. rPRFDQDA8Q ; 4. EQ3 ; 5. tSEBJQYhef (départ plus loin du rivage). Priorité grande île de départ, parcelle relativement plane et côte avec grande baie. Repérage à réaliser après gel du pack ; pas de mod de génération de continents supplémentaire.
- Hôte local (PC de jeu), groupe PC sans crossplay requis. Profils Classic/HD, mêmes mods gameplay. Aucune validation coop complète de ces lots encore acquise. Export/réimport Gale sur profil propre, réglages synchronisés et essais des deux profils avant lancement.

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
