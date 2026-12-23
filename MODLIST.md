# RhiValheim — Modlist réelle

**23 décembre 2026 · Valheim 1.0.32 · relevé actualisé des lots 07B à 08G**

Dernier log : 83 plugins chargés, 0 échec, 1 erreur à la fermeture. Le relevé recoupe les 44 paquets historiques, les logs du 22–23 décembre et les confirmations de Fabien. Un export Gale actualisé reste nécessaire pour confirmer le total exact des paquets, leurs identifiants et les sources ; aucun total de paquets n'est déduit des DLL. Validation solo distincte de la validation coop (hôte local, non serveur dédié).

Les numéros reprennent l’ordre de la liste fournie. Ils ne fixent aucune priorité de chargement. Pour connaître les plugins effectivement chargés et leur ordre d’initialisation, consulter les lignes `Loading` du `LogOutput.log` de la session. Un paquet peut contenir plusieurs DLL. Cette liste documentaire ne remplace pas un export Gale.

[Journal et contrôles](JOURNAL.md) · [Candidats](CANDIDATS.md) · [Profils graphiques](Documentation/Profils-graphiques.md) · [Archive v0.2.0](Modlists/v0.2.0.md)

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
| 19 | `BarryWhite-ValPerfPatcher-1.0.34` | Optimisations et cache |
| 20 | `Ivvty-WeatherOverhaul-1.5.2` | Rendu météo |
| 21 | `ValheimModding-JsonDotNET-13.0.4` | Bibliothèque JSON |
| 22 | `warpalicious-More_World_Locations_AIO-5.3.0` | Lieux, ports et marchands |
| 23 | `warpalicious-Procedural_Roads-1.4.4` | Réseau routier |
| 24 | `Smoothbrain-DualWield-1.0.12` | Combat à deux armes |
| 25 | `Smoothbrain-Evasion-1.0.5` | Esquive |
| 26 | `Smoothbrain-Tenacity-1.0.5` | Ténacité |
| 27 | `Smoothbrain-Lumberjacking-1.0.7` | Bûcheronnage |
| 28 | `Smoothbrain-Ranching-1.1.9` | Élevage |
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

Les lignes ci-dessous prolongent le relevé initial avec les noms et versions des journaux BepInEx. Un export Gale actualisé reste nécessaire pour confirmer le total actif et les identifiants de distribution. Les numéros historiques sont conservés (29 et 48 retirés). Les 83 plugins du dernier log ne correspondent pas à 83 paquets Gale.

| N° | Mod et version | Lot et état |
|---|---|---|
| 45 | Worobeyko · VikingsForHire 1.6.9 | [06B](Documentation/Lot-06B-Compagnons.md) · noyau, Companions et Factions. Recrutement à confirmer après Eikthyr. |
| 46 | blacks7ar · OreMines 1.2.1 | 06C · mines testées. Accès à un donjon RtDLegends à vérifier. |
| 47 | Hypnogoogic · Content Ancient Cult 1.2.6 | [06C](Documentation/Aventures-Ancient-Cult.md) · château observé, intérieur à découvrir. |
| 49 | MagicMike · CorewoodFortified 1.2.10 | 07A · chargé, tester la baliste en coopération. |
| 50 | OdinPlus · OdinArchitect 1.9.6 | 07A · chargé, vérifier les jardinières. |
| 51 | SmeagsMods · PairedDrawbridges 0.2.1 | 07A · chargé, tester les deux rives avec deux joueurs. |

## Ajouts des lots 07B à 08G (22–23 décembre)

Noms des paquets usuels ou noms des plugins vus au lancement ; versions DLL lorsqu'elles diffèrent du paquet. Voir le [journal](JOURNAL.md) pour les tests détaillés.

| Lot | Mod | Version | État |
|---|---|---|---|
| 07B | AlfarBuildPieces | 1.0.0 | Chargé ; portail circulaire autorise métal, règle de groupe maintenue. |
| 07B | ChestSnapping / KydlCore | 2.1.3 / 1.2.3 | Solo OK ; versions Hexium, éviter doublons de catalogues. |
| 07B | RavenwoodDwarvenKingdoms | 1.1.0 (DLL 1.0.9) | Chargé ; ponts à tester. |
| 07B | MoonforgedBuildPieces | 2.0.5 | Chargé ; essais de pièces Moonforged appréciés. |
| 07B | MoonforgedLightsAndDecor | 1.0.8 | Chargé ; couleurs, feux et persistance à vérifier. |
| 07B | MoonforgedGatesAndFences | 1.1.3 | Chargé ; portes et collisions à vérifier. |
| 07B | MoonforgedBells | 1.0.0 | Chargé ; son et animations coop à vérifier. |
| 07B/08G | Plateautem | 0.4.3 | Thunderstore ; terrassement solo OK, persistance coop à vérifier. |
| 08A | MultiUserChest | 0.6.2 | Chargé ; accès simultané à tester. |
| 08A | VariaChestFocus | 0.1.23 | Tri solo OK ; exception à la fermeture à surveiller. |
| 08A | OdinsFoodBarrels | 1.4.2 | Chargé ; restrictions et YAML CraftyBoxes à contrôler. |
| 08B | OdinsHares | 1.3.4 | Lièvres observés ; apprivoisement/élevage à tester. |
| 08B | AutoFeedRedux | 2.0.16 | Chargé ; nourrissage coop à vérifier. |
| 08B | TarCollector | 1.1.9 | Chargé ; récolte à confirmer. |
| 08B | GuckCollector | 1.1.9 | Chargé ; récolte à confirmer. |
| 08C | XPortalNetworks | 2.0.18 | Portails distants solo OK. |
| 08C | ServerSideMap | 1.3.14.0 | Chargé, fichier de carte créé ; partage coop à vérifier. |
| 08C | TeleportCreatures | 0.4.0 | Chargé ; animaux apprivoisés/montures en coop à tester. |
| 08D | AutomaticFuel | 1.6.5 | Thunderstore ; remplace BreatheEasy et EternalFires, configuration à finaliser. |
| 08D | Fermenting | 1.1.8 | Chargé ; config modérée à régler. |
| 08D | FoodDurationMultiplier | 1.1.7 | Chargé ; durée modérée à régler. |
| 08D | SleepSkip | 1.3.2 | Chargé ; vote coop à tester. |
| 08E | CraftyCartsRemake | 3.2.4 | Solo OK, prélève les ressources en coffres avec AzuCraftyBoxes. |
| 08E | BoatAdditions | 1.4.5 | Bateaux testés en solo, retenus. |
| 08E | DestroyIt | 1.0.6 | Chargé ; démolition ciblée à vérifier. |
| 08F | AAABuildMenu | 1.0.6 | Catégories solo OK ; remplace BetterBuildMenu. |
| 08F | Low Health Indicator | 1.3.0 | Solo OK, alerte sonore confirmée ; client facultatif. |
| 08F | ValheimAdminForge | 0.5.0 | Spawn solo OK ; GUI sous surveillance, admin seul en coop à confirmer. |
| 08G | MyDirtyHoe | 2.4.9 | Rampes et nivellement solo OK. |
| 08G | FineWoodFurnitures | 1.1.3 proposée | Installation déclarée après dernier log ; version, chargement et pièces à confirmer. |

**Hors inventaire actif :** Sailing et BetterBuildMenu (supprimés le 23/12), RavenwoodVikingHouses (supprimé le 22/12), DarkWoodFurnitures (installé par erreur puis désinstallé au profit de FineWoodFurnitures), Selective Free Build (désactivé). FeatherCollector et Recycle N Reclaim écartés. 

## Périmètre et suivi

- Les installations manuelles dans le répertoire Steam sont hors décompte ; le log confirme HDValheimTextures 1.26.0 et ValheimHDTerrain 2.3.0. Relever leurs versions séparément pour reproduire le rendu HD.
- Les décisions de test ne valent pas installation. Par exemple, [AzuEPI](Documentation/Lot-09A-Inventaire.md) et [ServerCharacters](Documentation/Serveur-ServerCharacters.md) ne figurent pas dans cette liste.
- Avant chaque lot, comparer l’export Gale à cette table par auteur, nom et version. Relever les ajouts, retraits, désactivations, changements de version et de configuration.
- Après chaque changement du profil de référence, mettre à jour ce fichier le [changelog](CHANGELOG.md) et le [journal](JOURNAL.md) dans Git. Noter la date, le périmètre du test, les anomalies et les vérifications restantes. Conserver les essais isolés dans la documentation jusqu’à leur intégration.
