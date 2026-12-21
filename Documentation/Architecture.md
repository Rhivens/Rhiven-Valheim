# Architecture et registre des décisions

## Principes actés
Full Overhaul coopératif sur nouvelle partie, progression des Prairies au Grand Nord, découverte renouvelée, magie précoce et spécialisations sans classes rigides, construction majeure, difficulté stimulante sans sacs à PV, francisation et versions maîtrisées. Ne pas modifier le monde ou les personnages de la campagne vanilla actuelle. Rechercher des nouveautés à chaque lot, pas seulement mettre à jour RhivenLast 3.0 (75 packages historiques).

## Monde, progression et contenu
RtDBiomes, RtDLegends, RtDMythics, RtDOcean constituent le socle installé. RtDQuestForge (0.3.5 identifié) réservé pour un lot ultérieur ; quêtes JSON potentielles. RtDAdditions et RtDGardening anciens : dépréciés selon audit historique, décoration intégrée à RtDBiomes. RtDMonsters, RtDMonstrum, RtDDungeons : ne pas installer pour l'instant. Epic Loot écarté à ce stade pour incompatibilité déclarée avec RtD ; ne pas contourner artificiellement. Jewelcrafting exclu car peu apprécié du groupe. WarfareFireAndIce et MonstrumDeepNorth signalés dépréciés sur Thunderstore ; ne pas réinstaller sans nouvelle vérification. Expand World Data et M2 World Generation différés pour éviter les superpositions de génération. Magic Supremacy, Warfare et Monstrum différés jusqu'à évaluation du contenu RtD.

## Graphismes
Même monde et gameplay pour tous ; rendu personnel classique ou HD. Willybach HD, Badger HD Terrain et Willybach Terrain Tiles facultatifs, installés personnellement hors profil RhiValheim selon la conversation. Patch RtDBiomes HDValheim facultatif pour utilisateurs HD ; compatibilité sans HD à tester. Seasonality de RustyMods choisi, Seasons de shudnal écarté au profit de Rusty. Pack Willybach HD Seasonality facultatif, désactivable via Gale ; vérifier si ses modifications CFG persistent après désactivation. Ne pas présumer que le patch RtDBiomes HD est compatible avec Seasonality (sa description mentionnait ValheimSeasons de Morgnar).

## Candidats non installés / non validés
- Exploration : Warpalicious More World Locations AIO, Underground Ruins, Forbidden Catacombs ; éviter doublons AIO et contrôler saturation des lieux avec RtD.
- Donjons : [OreMines 1.2.1 (Hexium)](https://valheim.hexium.gg/mods/blacks7ar/OreMines) — **candidat à tester, non intégré**. Sur un monde jetable avec le socle actuel, tester en GodMode l’accès à une mine OreMines et à un donjon RtD, puis relire `LogOutput.log` pour les erreurs de génération ou d’entrée. L’alerte publiée vise RtDDungeons ; la coexistence avec RtDLegends reste à valider. Vérifier séparément l’effet du renouvellement du minerai sur la progression coopérative.
- Magie : Magic Supremacy, MagicPlugin, Wizardry, Rune Magic ; évaluer complémentarité avec RtDMythics avant installation.
- Combat/compétences : Smoothbrain (Mining, Lumberjacking, Farming, Ranching, Cooking, Sailing, Foraging, Building, Vitality, Evasion, selon disponibilité), DualWield, Resurrection ; CreatureLevelAndLootControl et Valheim Legends à étudier.
- PNJ : RenegadeVikings (hostiles, compagnons et marchands selon audit), VillageNPCs ; vérifier coexistence et réseau.
- Construction : OdinArchitect, OdinsKingdom, Ravenwood (Pieces, DwarvenKingdoms, Rome, BalrondPieces), CoreWoodPieces, RefinedStonePieces, FineWoodFurnitures, PotteryBarn, RustyBuildPieces, MoreGatesExtended, Templeton Temples, HammerTime, SearsCatalog, AdvancedTerrainModifiers, Plateautem. Rechercher aussi de nouveaux packs et optimiser les grandes bases.
- Visuels : ValheimVisualEnhanced, Custom Graphics et alternatives modernes à rechercher.
- QoL : AdventureBackpacks et autres alternatives modernes ; éviter doublons.

Ces noms sont des pistes issues des échanges, non des recommandations vérifiées aujourd'hui. Les versions et compatibilités documentaires devront être revérifiées avant installation.

### Lot de candidats du 21 décembre 2026

Périmètre : mods disponibles sur Hexium pour le partage dans Gale. Les statuts ci-dessous ne décrivent pas une installation ; les essais restent à faire sur Valheim 1.0.32 avec RhiValheim. Les ajouts de gameplay retenus iront dans le socle commun Classique/HD, pas dans les options graphiques.

**Retenus pour test**
- Potions : [Fermenting](https://valheim.hexium.gg/mods/blacks7ar/Fermenting). Garder les potions vanilla ; régler le gain de vitesse et de rendement avec modération.
- Fortifications : [CorewoodFortified](https://valheim.hexium.gg/mods/MagicMike/CorewoodFortified). Tester sa propre baliste et le rechargement en coopération, sans TurretRevamped.
- Collecte : [FeatherCollector](https://valheim.hexium.gg/mods/blacks7ar/FeatherCollector), [TarCollector](https://valheim.hexium.gg/mods/blacks7ar/TarCollector) et [GuckCollector](https://valheim.hexium.gg/mods/blacks7ar/GuckCollector). Déjà utilisés avec succès dans un ancien modpack ; à revalider en un seul lot (pose et récolte de chacun, dans ses conditions d’usage).

**Candidats à trancher**
- [OdinsHares](https://valheim.hexium.gg/mods/blacks7ar/OdinsHares) : élevage de lièvres des Mistlands annoncé ; vérifier aussi l’effet des nouvelles recettes sur la progression.
- [FineWoodFurnitures](https://valheim.hexium.gg/mods/blacks7ar/FineWoodFurnitures) : mobilier pour les bases ; ne pas cumuler avec `FineWoodPieces`, signalé incompatible par Hexium.
- [BoatAdditions](https://valheim.hexium.gg/mods/blacks7ar/BoatAdditions) : tester la navigation avec RtDOcean et la persistance de l’ancrage après reconnexion.
- [FoodDurationMultiplier](https://valheim.hexium.gg/mods/blacks7ar/FoodDurationMultiplier) : coup de pouce volontaire, avec un réglage modéré de la durée ; vérifier l’effet sur l’équilibre de ValheimCuisine.

**Écartés pour ce lot**
- [SeedBed](https://valheim.hexium.gg/mods/blacks7ar/SeedBed) : conserver les contraintes de culture et de biome.
- [BetterStations](https://valheim.hexium.gg/mods/blacks7ar/BetterStations) : conserver AzuCraftyBoxes seul pour l’atelier ; pas de conflit technique établi.
- [Herbalist](https://valheim.hexium.gg/mods/blacks7ar/Herbalist) : garder les potions vanilla avec Fermenting, sans nouvelle filière.
- [TurretRevamped](https://valheim.hexium.gg/mods/blacks7ar/TurretRevamped) : CorewoodFortified apporte déjà sa propre baliste.

OreMines reste suivi dans l’entrée « Donjons » ci-dessus.
