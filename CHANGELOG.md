# Changelog — mods intégrés et décisions retenues

Uniquement les modifications réellement effectuées ou retenues dans le profil de référence ; les essais, erreurs et diagnostics restent dans le [journal](JOURNAL.md). Les versions actives sont dans la [modlist](MODLIST.md). « Retenu en test » ne signifie pas validation multijoueur ou définitive.

## 25 décembre 2026 — RhivenHeim 5.0, référence de distribution

- **87 paquets Gale** : ajout final `Azumatt-AzuContainerSizes-1.1.8` le 24/12. Capacités réglées pour les grands entrepôts, test solo avec ChestSnapping réussi.
- Deux profils Gale finalisés : **RhivenHeim 5.0 Classic** (compléments HD désactivés, Seasonality Default) et **RhivenHeim 5.0 HD** (WillybachHD, patch RtD HD). Codes générés ; ne pas diffuser le CFG privé ServerCharacters ni les bundles dupliqués dans les exports.
- Paramétrage final retenu le 24/12 : stockage et fabrication 15 m, aliments durée ×2 avec dégradation, fermentation 20 min / 8 produits, torches nocturnes et feux permanents, progression des compétences et forge ajustées, alliés suiveurs téléportables, construction payante et transport maritime des métaux préservés. Voir [journal](JOURNAL.md).
- Production RhivenHeim5 générée sur `htEF4sU4LC` ; environnement RhivenPTR distinct créé pour les futurs essais. Pas de mise à jour générale en cours de campagne.

## 24 décembre 2026 — RhivenHeim 5.0, premier gel de la composition

- Nom définitif du profil Gale : **RhivenHeim 5.0**. 86 paquets avec versions exactes, 89 plugins chargés, 0 échec. La configuration et la validation coop restent à réaliser.
- **Seed définitive : `htEF4sU4LC`**, retenue après comparaison avec ZtgnXdEbzw pour le terrain de base et la baie proche du spawn.
- Versions confirmées : KydlCore **1.2.4**, ChestSnapping 2.1.3 ; More World Locations AIO **5.3.1** ; TeleportCreatures **0.4.1** (DLL 0.4.0) ; FineWoodFurnitures 1.1.3.
- Valkyr et son module Armor **écartés du pack commun** malgré les essais positifs : préserver le partage par code Gale. SouthsilArmor conservé. Pas de VPO pour le moment.

## 23 décembre 2026 — Lots 09–10 et derniers ajouts

| Ajout effectif | Décision |
|---|---|
| Cartur UI HUD 1.1.13 | Retenu pour l'interface nordique et les slots. |
| HearthfirePizzeria 0.1.2 | Four testé, retenu. |
| AzuAutoStore 3.1.7 | Retenu pour vidage rapide ; VariaChestFocus retiré. |
| Wire's Shadows 0.9.4 | Retenu, réglages locaux adaptés aux PC. |
| ServerCharacters 1.4.17 | Retenu, intro désactivée, coop à valider. |
| DualWielder 1.1.3 (RustyMods) | Remplace Smoothbrain DualWield. |
| ReforgedPotential 2.0.13 | Retenu pour réglage de la Forge du potentiel. |
| BaitMeBruh 1.0.8 | Retenu après essai pêche. |
| SouthsilArmor 3.2.3 | Retenu pour diversité des armures ; confirmé le 24/12. |

**Retraits et exclusions :** RuneheimUI et Core écartés au profit de Cartur ; AzuEPI non retenu ; AAA Crafting retiré (interface redondante), AAABuildMenu conservé. CDEV AdvancedArmorStand retiré (interaction CraftyCarts), support vanilla conservé. VariaChestFocus retiré, Smoothbrain DualWield remplacé. VPO différé pour éviter une installation native manuelle. Jewelcrafting et Epic Loot non retenus.

## 23 décembre 2026 — Lots 07B à 08G

**Ajouts effectifs et retenus en solo / installés pour test** (versions et précision de validation dans [MODLIST](MODLIST.md)) :

| Lot | Ajouts |
|---|---|
| 07B | AlfarBuildPieces 1.0.0, ChestSnapping 2.1.3 + KydlCore 1.2.3, RavenwoodDwarvenKingdoms (DLL 1.0.9), Moonforged Build Pieces 2.0.5, Lights and Decor 1.0.8, Gates and Fences 1.1.3, Bells 1.0.0, Plateautem 0.4.3 |
| 08A | MultiUserChest 0.6.2, VariaChestFocus 0.1.23, OdinsFoodBarrels 1.4.2 |
| 08B | OdinsHares 1.3.4, AutoFeedRedux 2.0.16, TarCollector 1.1.9, GuckCollector 1.1.9 |
| 08C | XPortalNetworks 2.0.18, ServerSideMap 1.3.14.0, TeleportCreatures 0.4.0 |
| 08D | AutomaticFuel 1.6.5, Fermenting 1.1.8, FoodDurationMultiplier 1.1.7, SleepSkip 1.3.2 |
| 08E | CraftyCartsRemake 3.2.4, BoatAdditions 1.4.5, DestroyIt 1.0.6 |
| 08F | AAABuildMenu 1.0.6, Low Health Indicator 1.3.0, ValheimAdminForge 0.5.0 |
| 08G | MyDirtyHoe 2.4.9 ; FineWoodFurnitures installé après dernier log, contrôle au prochain lancement |

**Mises à jour observées** : ValPerfPatcher 1.0.34 et WeatherOverhaul 1.5.2.

**Retraits et exclusions :**
- RavenwoodVikingHouses retiré (exceptions ElevatorSwitch) ; pas de packs imposant Ravenwood Currency ni ClassTrinkets.
- Sailing 1.1.12 retiré après essai comparatif ; BoatAdditions conservé.
- BetterBuildMenu 1.1.10 retiré, remplacé par AAABuildMenu qui corrige le classement observable avec CraftyCarts.
- DarkWoodFurnitures 1.0.3 désinstallé (sélection erronée), remplacé par FineWoodFurnitures, à contrôler.
- FeatherCollector écarté (nid vanilla préféré), Recycle N Reclaim écarté (Oblitérateur vanilla préféré).
- BreatheEasy/EternalFires écartés au profit d'AutomaticFuel. Selective Free Build reste désactivé.

**Décisions de jeu** : construction payante, progression naturelle par les recettes découvertes, conservation du transport maritime de minerais et métaux/lingots. Les portails spéciaux permettant le métal ne changent pas la règle de groupe. AdminForge réservé aux interventions et grands chantiers collectifs avec ressources déjà découvertes, jamais pour sauter les étapes de progression ; maintenir l'accès non-admin désactivé. Tri des coffres sur demande avec VariaChestFocus, pas de cumul d'autostorage sans besoin. Formation des profils Classic/HD en attente des essais coop.

## 22 décembre 2026 — Intégrations du 21 décembre

| Lot | Ajout observé (version) | Décision |
|---|---|---|
| 06B | VikingsForHire 1.6.9 | Noyau + Companions + Factions, un compagnon par joueur visé ; Settlement, Traders et World différés. |
| 06C | OreMines 1.2.1 | Mines retenues en test, vérifier donjons et répartition. |
| 06C | Content Ancient Cult 1.2.6 | Château retenu en test, intérieur à découvrir. |
| 07A | BetterBuildMenu 1.1.10 | Retenu en test, option client. |
| 07A | CorewoodFortified 1.2.10 | Retenu en test ; TurretRevamped non retenu. |
| 07A | OdinArchitect 1.9.6 | Retenu en test ; conserver les règles de culture. |
| 07A | PairedDrawbridges 0.2.1 | Retenu en test. |

**Désactivé :** Selective Free Build, hors inventaire actif. Conserver ce réglage pour l’instant ([journal](JOURNAL.md)).

## 21 décembre 2026 — Premier inventaire de 44 paquets

Les 15 paquets de la v0.2.0 sont conservés aux mêmes versions. Le relevé suivant ajoute 29 paquets (date exacte de chaque ajout non établie) :

- `ValheimModding-YamlDotNet-16.3.1`
- `RustyMods-Seasonality-3.8.7`
- `Willybach-Willybachs_HD_Seasonality-3.5.6`
- `BarryWhite-ValPerfPatcher-1.0.32`
- `Ivvty-WeatherOverhaul-1.5.0`
- `ValheimModding-JsonDotNET-13.0.4`
- `warpalicious-More_World_Locations_AIO-5.3.0`
- `warpalicious-Procedural_Roads-1.4.4`
- `Smoothbrain-DualWield-1.0.12`
- `Smoothbrain-Evasion-1.0.5`
- `Smoothbrain-Tenacity-1.0.5`
- `Smoothbrain-Lumberjacking-1.0.7`
- `Smoothbrain-Ranching-1.1.9`
- `Smoothbrain-Sailing-1.1.12`
- `Smoothbrain-PackHorse-1.0.5`
- `Smoothbrain-Mining-1.1.7`
- `Smoothbrain-Blacksmithing-1.3.6`
- `Xutz-ValheimCuisine-2.3.7`
- `Smoothbrain-Foraging-1.0.11`
- `Smoothbrain-Exploration-1.0.5`
- `Smoothbrain-Vitality-1.1.6`
- `Smoothbrain-SmartSkills-1.0.3`
- `Azumatt-Recipe_Description_Expansion-1.1.9`
- `Azumatt-AAA_Crafting-2.1.12`
- `Azumatt-AzuCraftyBoxes-1.8.28`
- `Smoothbrain-Resurrection-1.0.15`
- `Searica-DodgeShortcut-1.4.0`
- `OdinPlus-OdinCampsite-1.6.7`
- `BjornToGame-LivingVillages-0.35.26`

Décisions : Seasonality de RustyMods plutôt que Seasons ; RtD prioritaire (Epic Loot écarté et Jewelcrafting exclu par préférence du groupe). LivingVillages et ProceduralRoads conservés ; LivingFactions et VikingSettlements écartés après essais. Classic et HD partagent le même gameplay ; visuels HD facultatifs ([fiche](Documentation/Profils-graphiques.md)). AzuCraftyBoxes conservé pour la fabrication depuis les coffres.

## 0.2.0 — 16 décembre 2026

- Ajout de Jötunn 2.30.3, RtDBiomes 3.2.8, RtDLegends 1.4.5, RtDMythics 1.4.5, RtDOcean 2.3.5 et du patch HD RtDBiomes 1.2.0.
- ConfigurationManager officiel 19.0.0 remplacé par Azus UnOfficial ConfigManager 19.5.0.
- Configurations RtD par défaut conservées. [Inventaire archivé](Modlists/v0.2.0.md).

## 0.1.0 — 16 décembre 2026

Socle initial de neuf paquets et monde de test RhivenTest ; voir l’[inventaire v0.2.0](Modlists/v0.2.0.md) (lot 00).

## Règle de mise à jour

À chaque lot : ajouter uniquement les mods effectivement intégrés, noter versions, décisions et retraits/désactivations. Les candidats et tests ne sont pas des ajouts validés.
