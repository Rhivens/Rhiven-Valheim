# Architecture et registre des décisions

## Principes actés
Full Overhaul coopératif sur nouvelle partie, progression des Prairies au Grand Nord, découverte renouvelée, magie précoce et spécialisations sans classes rigides, construction majeure, difficulté stimulante sans sacs à PV, francisation et versions maîtrisées. Ne pas modifier le monde ou les personnages de la campagne vanilla actuelle. Rechercher des nouveautés à chaque lot, pas seulement mettre à jour RhivenLast 3.0 (75 packages historiques).

## Monde, progression et contenu
RtDBiomes, RtDLegends, RtDMythics, RtDOcean constituent le socle installé. RtDQuestForge (0.3.5 identifié) réservé pour un lot ultérieur ; quêtes JSON potentielles. RtDAdditions et RtDGardening anciens : dépréciés selon audit historique, décoration intégrée à RtDBiomes. RtDMonsters, RtDMonstrum, RtDDungeons : ne pas installer pour l'instant. Epic Loot écarté à ce stade pour incompatibilité déclarée avec RtD ; ne pas contourner artificiellement. Jewelcrafting exclu car peu apprécié du groupe. WarfareFireAndIce et MonstrumDeepNorth signalés dépréciés sur Thunderstore ; ne pas réinstaller sans nouvelle vérification. Expand World Data et M2 World Generation différés pour éviter les superpositions de génération. Magic Supremacy, Warfare et Monstrum différés jusqu'à évaluation du contenu RtD.

## Graphismes
Même monde et gameplay pour tous ; rendu personnel classique ou HD. Willybach HD, Badger HD Terrain et Willybach Terrain Tiles facultatifs, installés personnellement hors profil RhiValheim selon la conversation. Patch RtDBiomes HDValheim facultatif pour utilisateurs HD ; compatibilité sans HD à tester. Seasonality de RustyMods choisi, Seasons de shudnal écarté au profit de Rusty. Pack Willybach HD Seasonality facultatif, désactivable via Gale ; vérifier si ses modifications CFG persistent après désactivation. Ne pas présumer que le patch RtDBiomes HD est compatible avec Seasonality (sa description mentionnait ValheimSeasons de Morgnar).

## Décisions du 22 décembre 2026

L’[inventaire](../Modlists/LoadOrder.md) indique les versions retenues. Les listes du 21 décembre conservent les pistes et critères d’origine. Pour préparer le lot 07B, partir des sélections datées. CoreWoodPieces et RefinedStonePieces restent hors sélection.

- **06B** — [VikingsForHire](Lot-06B-Compagnons.md) avec Companions et Factions. Settlement, Traders et World différés.
- **06C** — OreMines et [Children of the Ancient Heart](Aventures-Ancient-Cult.md) retenus sur la carte de test.
- **07A** — BetterBuildMenu, CorewoodFortified, OdinArchitect et [PairedDrawbridges](https://valheim.hexium.gg/mods/SmeagsMods/PairedDrawbridges) retenus en test. Installer la même version de PairedDrawbridges sur serveur et clients. Essayer deux ponts identiques face à face, d’abord vanilla puis OdinArchitect. La prise en charge des ponts CorewoodFortified reste incertaine.
- **Selective Free Build** désactivé dans Gale. Les réglages proposés plus bas concernent un éventuel nouvel essai. Voir le [diagnostic](../CHANGELOG.md).

## Pistes et critères de sélection
- Exploration : Warpalicious More World Locations AIO, Underground Ruins, Forbidden Catacombs ; éviter doublons AIO et contrôler saturation des lieux avec RtD.
- Donjons : [OreMines 1.2.1 (Hexium)](https://valheim.hexium.gg/mods/blacks7ar/OreMines) — **mines testées en jeu**. Sur un monde jetable avec le socle actuel, compléter le test par l’accès à un donjon RtD, puis relire `LogOutput.log` pour les erreurs de génération ou d’entrée. L’alerte publiée vise RtDDungeons ; la coexistence avec RtDLegends reste à valider. Vérifier séparément l’effet du renouvellement du minerai sur la progression coopérative.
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

### Deuxième lot de candidats du 21 décembre 2026

Les onze candidats sont disponibles sur Hexium pour Gale. Leur présence ici ne vaut ni installation ni validation sur Valheim 1.0.32. Garder les mêmes mods et versions de gameplay dans les profils Classique et HD ; tester en coopération les fonctions partagées.

**Confort coopératif : à tester ensemble**
- [SleepSkip](https://valheim.hexium.gg/mods/Azumatt/SleepSkip) : vote de passage de la nuit. Installer côté client et serveur ; vérifier à deux joueurs, dont un qui ne vote pas.
- [Recycle N Reclaim](https://valheim.hexium.gg/mods/Azumatt/Recycle_N_Reclaim) : recycler le matériel avec un remboursement partiel ; tester un objet amélioré et l’intégration avec AzuExtendedPlayerInventory, annoncé compatible par l’auteur.
- [AzuAutoStore](https://valheim.hexium.gg/mods/Azumatt/AzuAutoStore) : dépose les objets dans les coffres ; AzuCraftyBoxes y prélève les ressources pour fabriquer ou construire. Pas de doublon fonctionnel. Vérifier sa présence dans l’export Gale avant de l’ajouter ; commencer par le dépôt à la touche, sans ramassage au sol.

**Portails et carte : à revalider ensemble**
- [XPortalNetworks](https://valheim.hexium.gg/mods/Vapok/XPortalNetworks) : destinations et réseaux de portails, côté client et serveur ; ne pas cumuler avec AnyPortal. XPortal a déjà fonctionné avant la 1.0 dans un précédent pack, mais confirmer qu’il s’agissait bien de Networks, distinct du XPortal d’origine.
- [ServerSideMap](https://valheim.hexium.gg/mods/Mydayyy/ServerSideMap) : exploration partagée et synchronisée à la connexion, déjà testée avec succès avant la 1.0. Client et serveur ; groupe PC uniquement, hébergement sans crossplay/PlayFab. Tester à deux : traversée de portails, exploration, puis synchronisation de la carte après reconnexion.

**Essais séparés ou options**
- [DualWielder](https://valheim.hexium.gg/mods/RustyMods/DualWielder) : remplaçant possible du DualWield de Smoothbrain, marqué obsolète sur Thunderstore. Autorise des armes de types différents et utilise sa propre compétence. Essayer à part, sans cumuler les deux ni présumer d’un transfert des niveaux, sur un personnage de test.
- [DestroyIt](https://valheim.hexium.gg/mods/MagicMike/DestroyIt) : retrait des bateaux et chariots au marteau. Garder la confirmation de démolition de zone ; tester hors de la base et avec un bateau de BoatAdditions si ce dernier est retenu.
- [Low Health Indicator](https://valheim.hexium.gg/mods/YouDied/Low_Health_Indicator) : option locale, non requise pour rejoindre la partie. Par défaut : alerte à 25 PV ou moins lorsque les trois emplacements de nourriture sont vides.
- [MyDirtyHoe](https://valheim.hexium.gg/mods/MagicMike/MyDirtyHoe) : terrassement et routes. Tester sur une copie du monde, sans les rivières expérimentales pour le premier essai.
- [AzuContainerSizes](https://valheim.hexium.gg/mods/Azumatt/AzuContainerSizes) : change la capacité des conteneurs, contrairement à AzuCraftyBoxes. En réserve si le stockage vanilla devient trop juste.
- [ReforgedPotential](https://valheim.hexium.gg/mods/Akuichi/ReforgedPotential) : en réserve ; le taux de réussite par défaut de 100 % à la Forge du potentiel modifie fortement l’équilibre.

### Troisième lot du 21 décembre 2026 : construction et cuisine

Quatre candidats disponibles sur Hexium pour Gale, non validés sur Valheim 1.0.32 avec RhiValheim. Ce lot ne modifie pas l’inventaire installé.

**Lot construction : essais sur un monde jetable**
- [BetterBuildMenu](https://valheim.hexium.gg/mods/MagicMike/BetterBuildMenu#fn-compat) : option côté client. Le changelog mentionne une mise à jour pour Valheim 1.0.32. Tester l’affichage des pièces d’Odin’s Hammer dans le marteau vanilla. Si SearsCatalog est présent, comparer les deux mods de menu séparément et vérifier que le menu du `keg hammer` de ValheimCuisine affiche toujours ses recettes ; ne pas supposer que BetterBuildMenu remplace ce rôle de SearsCatalog.
- [Selective Free Build](https://valheim.hexium.gg/mods/Dwarf_Haven_Games/Selective_Free_Build) : côté client et serveur. Cibler les pièces répétitives via `NeverPay` (par identifiant de pièce) et configurer `PaidTags` pour laisser les autres catégories payantes, plutôt que garder la gratuité large par défaut. Sur le monde jetable, suivre le réglage multijoueur conseillé par l’auteur : modificateur de monde de construction sans coût activé et `GrantFreeBuild` désactivé. À deux, vérifier qu’une pièce gratuite ne coûte rien et ne rend rien au démontage, et qu’un atelier et une baliste restent payants.
- [OdinArchitect](https://valheim.hexium.gg/mods/OdinPlus/OdinArchitect) : côté client et serveur. Tester ses pièces de construction avant intégration. Réactiver les règles de culture des jardinières pour garder la logique retenue avec SeedBed. Le nichoir et FeatherCollector couvrent tous deux la collecte de plumes ; aucun conflit technique établi.

**Cuisine : essai séparé**
- [HearthfirePizzeria](https://valheim.hexium.gg/mods/SmeagsMods/HearthfirePizzeria) : côté client et serveur, mêmes versions. Four distinct, sans modification de la liste de recettes du four vanilla. Aucun conflit avec ValheimCuisine identifié dans les fiches consultées, mais cohabitation et coop entre deux clients non validées. Sur une copie du monde, faire préparer et cuire une pizza par un joueur, la faire ramasser par l’autre, puis vérifier qu’une recette habituelle de ValheimCuisine fonctionne encore.
