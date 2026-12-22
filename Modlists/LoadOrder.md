# RhiValheim — Inventaire de référence (Load Order)

**22 décembre 2026 · Valheim 1.0.32 · 44 paquets de départ et 7 ajouts retenus en test**

Fabien a déclaré les 44 premiers paquets installés et testés en jeu, serveur démarré avec mot de passe depuis le jeu. La validation sur serveur dédié, la connexion simultanée de clients Classic et HD et la stabilité en campagne restent à vérifier.

Les numéros reprennent l’ordre de la liste fournie. Ils ne fixent aucune priorité de chargement. Pour connaître les plugins effectivement chargés et leur ordre d’initialisation, consulter les lignes `Loading` du `LogOutput.log` de la session. Un paquet peut contenir plusieurs DLL. Cette liste documentaire ne remplace pas un export Gale.

[Contrôles avant ajout](#contrôles-avant-ajout) · [Candidats](../Documentation/Architecture.md) · [Profils graphiques](../Documentation/Profils-graphiques.md) · [Archive v0.2.0](v0.2.0.md)

## Paquets installés

| N° | Identifiant complet Gale avec version | Fonction |
|---:|---|---|
| 01 | `denikson-BepInExPack_Valheim-5.4.2360` | Socle BepInEx |
| 02 | `Azumatt-Build_Camera_Custom_Hammers_Edition-1.3.4` | Caméra de construction |
| 03 | `blacks7ar-VikingsDoSwim-1.4.2` | Nage |
| 04 | `blacks7ar-WieldEquipmentWhileSwimming-1.1.4` | Équipement en nage |
| 05 | `Advize-PlantEasily-2.3.1` | Plantation |
| 06 | `RandyKnapp-MinimalStatusEffects-1.0.8` | Affichage des effets |
| 07 | `Azumatt-AzuAreaRepair-1.1.8` | Réparation de zone |
| 08 | `Azumatt-AzuHoverStats-1.1.11` | Informations au survol |
| 09 | `Azumatt-Azus_UnOfficial_ConfigManager-19.5.0` | Gestion des configurations |
| 10 | `ValheimModding-Jotunn-2.30.3` | Bibliothèque Jötunn |
| 11 | `Soloredis-RtDBiomes-3.2.8` | Biomes et végétation |
| 12 | `Soloredis-RtDLegends-1.4.5` | Donjons, boss et équipement |
| 13 | `Soloredis-RtDMythics-1.4.5` | Magie et progression |
| 14 | `Soloredis-RtDOcean-2.3.5` | Océan et cuisine |
| 15 | `home-RtDBiomes_HDValheim_Compatibility_Patch-1.2.0` | Correctif RtDBiomes et textures HD |
| 16 | `ValheimModding-YamlDotNet-16.3.1` | Bibliothèque YAML |
| 17 | `RustyMods-Seasonality-3.8.7` | Saisons et météo |
| 18 | `Willybach-Willybachs_HD_Seasonality-3.5.6` | Textures saisonnières HD |
| 19 | `BarryWhite-ValPerfPatcher-1.0.32` | Optimisations et cache |
| 20 | `Ivvty-WeatherOverhaul-1.5.0` | Rendu météo |
| 21 | `ValheimModding-JsonDotNET-13.0.4` | Bibliothèque JSON |
| 22 | `warpalicious-More_World_Locations_AIO-5.3.0` | Lieux, ports et marchands |
| 23 | `warpalicious-Procedural_Roads-1.4.4` | Réseau routier |
| 24 | `Smoothbrain-DualWield-1.0.12` | Combat à deux armes |
| 25 | `Smoothbrain-Evasion-1.0.5` | Esquive |
| 26 | `Smoothbrain-Tenacity-1.0.5` | Ténacité |
| 27 | `Smoothbrain-Lumberjacking-1.0.7` | Bûcheronnage |
| 28 | `Smoothbrain-Ranching-1.1.9` | Élevage |
| 29 | `Smoothbrain-Sailing-1.1.12` | Navigation |
| 30 | `Smoothbrain-PackHorse-1.0.5` | Capacité de transport |
| 31 | `Smoothbrain-Mining-1.1.7` | Minage |
| 32 | `Smoothbrain-Blacksmithing-1.3.6` | Forge |
| 33 | `Xutz-ValheimCuisine-2.3.7` | Cuisine et recettes |
| 34 | `Smoothbrain-Foraging-1.0.11` | Cueillette |
| 35 | `Smoothbrain-Exploration-1.0.5` | Exploration |
| 36 | `Smoothbrain-Vitality-1.1.6` | Vitalité |
| 37 | `Smoothbrain-SmartSkills-1.0.3` | Récupération des compétences |
| 38 | `Azumatt-Recipe_Description_Expansion-1.1.9` | Descriptions de recettes |
| 39 | `Azumatt-AAA_Crafting-2.1.12` | Fabrication en série |
| 40 | `Azumatt-AzuCraftyBoxes-1.8.28` | Fabrication depuis les coffres |
| 41 | `Smoothbrain-Resurrection-1.0.15` | Résurrection en coopération |
| 42 | `Searica-DodgeShortcut-1.4.0` | Raccourci d’esquive |
| 43 | `OdinPlus-OdinCampsite-1.6.7` | Campement et couchage |
| 44 | `BjornToGame-LivingVillages-0.35.26` | Villages, quêtes et attributs |

## Ajouts observés en jeu le 21 décembre

Les lignes 45 à 51 prolongent le relevé initial avec les noms et versions des journaux BepInEx. Un export Gale actualisé reste nécessaire pour confirmer le total actif et les identifiants de distribution. Les 54 plugins annoncés au dernier lancement ne correspondent pas à 54 paquets Gale.

| N° | Mod et version | Lot et état |
|---|---|---|
| 45 | Worobeyko · VikingsForHire 1.6.9 | [06B](../Documentation/Lot-06B-Compagnons.md) · noyau, Companions et Factions. Recrutement à confirmer après Eikthyr. |
| 46 | blacks7ar · OreMines 1.2.1 | 06C · mines testées. Accès à un donjon RtDLegends à vérifier. |
| 47 | Hypnogoogic · Content Ancient Cult 1.2.6 | [06C](../Documentation/Aventures-Ancient-Cult.md) · château observé, intérieur à découvrir. |
| 48 | MagicMike · BetterBuildMenu 1.1.10 | 07A · menu chargé, vérifier les marteaux spécialisés. |
| 49 | MagicMike · CorewoodFortified 1.2.10 | 07A · chargé, tester la baliste en coopération. |
| 50 | OdinPlus · OdinArchitect 1.9.6 | 07A · chargé, vérifier les jardinières. |
| 51 | SmeagsMods · PairedDrawbridges 0.2.1 | 07A · chargé, tester les deux rives avec deux joueurs. |

**Désactivé dans Gale, hors décompte** — Selective Free Build. Voir le [bilan des tests](../CHANGELOG.md) avant réactivation.

## Contrôles avant ajout

| Domaine | Points à comparer et essai ciblé |
|---|---|
| Dépendances | Comparer les versions requises de BepInEx, Jötunn, YamlDotNet et JsonDotNET. Vérifier les DLL facultatives et les exigences côté serveur et clients. |
| Monde et performances | Avec RtDBiomes, More World Locations, Procedural Roads et LivingVillages, vérifier le placement, les routes, les collisions et les FPS. Changer de zone et revenir. Surveiller les exceptions répétées dans `ZNetScene.RemoveObjects` observées lors d’un essai avec LivingFactions, sans cause établie. |
| Rendu | Tester Seasonality, le pack Willybach, le correctif RtDBiomes et WeatherOverhaul sur les deux profils. Vérifier le dossier de textures après synchronisation et au changement de saison. Comparer les performances à réglages constants avec ValPerfPatcher. |
| Combat et progression | Contrôler les attaques secondaires de RtDLegends avec DualWield, l’XP d’Evasion via DodgeShortcut, le cumul des attributs de LivingVillages et les touches F7, F8 et F9. |
| Inventaire et mort | Tester Resurrection et SmartSkills, la récupération d’une tombe avec inventaire plein, puis la reconnexion. Refaire le test lors de l’ajout d’AzuEPI. |
| Cuisine, fabrication et stockage | Comparer les recettes à ValheimCuisine et RtDOcean. Tester AAA Crafting et AzuCraftyBoxes à deux sur un même coffre. Finaliser le YAML après sélection des conteneurs. |

## Périmètre et suivi

- Les installations manuelles dans le répertoire Steam, notamment HDValheimTextures et ValheimHDTerrain signalées précédemment, sont hors décompte. Relever leurs versions séparément pour reproduire le rendu HD.
- Les décisions de test ne valent pas installation. Par exemple, [AzuEPI](../Documentation/Lot-09A-Inventaire.md) et [ServerCharacters](../Documentation/Serveur-ServerCharacters.md) ne figurent pas dans cette liste.
- Avant chaque lot, comparer l’export Gale à cette table par auteur, nom et version. Relever les ajouts, retraits, désactivations, changements de version et de configuration.
- Après chaque changement du profil de référence, mettre à jour ce fichier et le [journal](../CHANGELOG.md) dans Git. Noter la date, le périmètre du test, les anomalies et les vérifications restantes. Conserver les essais isolés dans la documentation jusqu’à leur intégration.
