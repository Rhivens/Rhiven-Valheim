# Candidats — RhiValheim

Dernier point : 22 décembre 2026. **Cette liste n’est pas une modlist.** Vérifier [les mods réellement installés](MODLIST.md) avant chaque ajout.

- **Retenu pour test** : décision prise, installation encore non confirmée.
- **À étudier / en réserve** : proposition, pas une décision d’intégration.
- **Écarté / différé** : ne pas installer sans nouvelle décision.
- Pour chaque candidat retenu, utiliser Hexium/Gale, relever versions et dépendances, puis documenter les tests dans le [journal](JOURNAL.md). Une fois ajouté au profil, retirer son entrée de la file active, reporter la version dans la modlist et la décision dans le [changelog](CHANGELOG.md).

## Prochain lot 07B — construction et décoration

Aucune nouvelle sélection 07B arrêtée au 22 décembre. Partir de ces pistes ; ne pas réinstaller les mods du lot 07A.

- [FineWoodFurnitures](https://valheim.hexium.gg/mods/blacks7ar/FineWoodFurnitures) : mobilier pour les bases ; ne pas cumuler avec `FineWoodPieces`, signalé incompatible par Hexium.
- Autres pistes historiques à vérifier sur Hexium : OdinsKingdom, Ravenwood (Pieces, DwarvenKingdoms, Rome, BalrondPieces), PotteryBarn, RustyBuildPieces, MoreGatesExtended, Templeton Temples, HammerTime, AdvancedTerrainModifiers, Plateautem.
- SearsCatalog : option de menu concurrente de BetterBuildMenu, pas à cumuler sans vérification ; contrôler le keg hammer de ValheimCuisine.
- CoreWoodPieces et RefinedStonePieces : hors sélection actuelle.

## Retenus pour des prochains essais

### Collecte et potions
- Potions : [Fermenting](https://valheim.hexium.gg/mods/blacks7ar/Fermenting). Garder les potions vanilla ; régler le gain de vitesse et de rendement avec modération.
- Collecte : [FeatherCollector](https://valheim.hexium.gg/mods/blacks7ar/FeatherCollector), [TarCollector](https://valheim.hexium.gg/mods/blacks7ar/TarCollector) et [GuckCollector](https://valheim.hexium.gg/mods/blacks7ar/GuckCollector). Déjà utilisés avec succès dans un ancien modpack ; à revalider en un seul lot (pose et récolte de chacun, dans ses conditions d’usage).

### Confort coopératif
- [SleepSkip](https://valheim.hexium.gg/mods/Azumatt/SleepSkip) : vote de passage de la nuit. Installer côté client et serveur ; vérifier à deux joueurs, dont un qui ne vote pas.
- [Recycle N Reclaim](https://valheim.hexium.gg/mods/Azumatt/Recycle_N_Reclaim) : recycler le matériel avec un remboursement partiel ; tester un objet amélioré et l’intégration avec AzuExtendedPlayerInventory, annoncé compatible par l’auteur.
- [AzuAutoStore](https://valheim.hexium.gg/mods/Azumatt/AzuAutoStore) : dépose les objets dans les coffres ; AzuCraftyBoxes y prélève les ressources pour fabriquer ou construire. Pas de doublon fonctionnel. Vérifier sa présence dans l’export Gale avant de l’ajouter ; commencer par le dépôt à la touche, sans ramassage au sol.
- [XPortalNetworks](https://valheim.hexium.gg/mods/Vapok/XPortalNetworks) : destinations et réseaux de portails, côté client et serveur ; ne pas cumuler avec AnyPortal. XPortal a déjà fonctionné avant la 1.0 dans un précédent pack, mais confirmer qu’il s’agissait bien de Networks, distinct du XPortal d’origine.
- [ServerSideMap](https://valheim.hexium.gg/mods/Mydayyy/ServerSideMap) : exploration partagée et synchronisée à la connexion, déjà testée avec succès avant la 1.0. Client et serveur ; groupe PC uniquement, hébergement sans crossplay/PlayFab. Tester à deux : traversée de portails, exploration, puis synchronisation de la carte après reconnexion.
- [AzuExtendedPlayerInventory](Documentation/Lot-09A-Inventaire.md) : sélection arrêtée ; vérifier inventaire, mort et reconnexion.
- [ServerCharacters](Documentation/Serveur-ServerCharacters.md) : prioritaire avant la campagne, à valider avec les profils Classic et HD.

## À étudier / en réserve

### Artisanat, agriculture, navigation
- [OdinsHares](https://valheim.hexium.gg/mods/blacks7ar/OdinsHares) : élevage de lièvres des Mistlands annoncé ; vérifier aussi l’effet des nouvelles recettes sur la progression.
- [BoatAdditions](https://valheim.hexium.gg/mods/blacks7ar/BoatAdditions) : tester la navigation avec RtDOcean et la persistance de l’ancrage après reconnexion.
- [FoodDurationMultiplier](https://valheim.hexium.gg/mods/blacks7ar/FoodDurationMultiplier) : coup de pouce volontaire, avec un réglage modéré de la durée ; vérifier l’effet sur l’équilibre de ValheimCuisine.
- [HearthfirePizzeria](https://valheim.hexium.gg/mods/SmeagsMods/HearthfirePizzeria) : côté client et serveur, mêmes versions. Four distinct, sans modification de la liste de recettes du four vanilla. Aucun conflit avec ValheimCuisine identifié dans les fiches consultées, mais cohabitation et coop entre deux clients non validées. Sur une copie du monde, faire préparer et cuire une pizza par un joueur, la faire ramasser par l’autre, puis vérifier qu’une recette habituelle de ValheimCuisine fonctionne encore.
- [BaitMeBruh](Documentation/Lot-08-Peche.md) : pêche, chevauchements possibles avec RtDOcean et ValheimCuisine.

### Gameplay et interface
- [DualWielder](https://valheim.hexium.gg/mods/RustyMods/DualWielder) : remplaçant possible du DualWield de Smoothbrain, dont une version plus ancienne était signalée dépréciée sur Thunderstore ; vérifier la situation de la 1.0.12 effectivement installée. Autorise des armes de types différents et utilise sa propre compétence. Essayer à part, sans cumuler les deux ni présumer d’un transfert des niveaux, sur un personnage de test.
- [DestroyIt](https://valheim.hexium.gg/mods/MagicMike/DestroyIt) : retrait des bateaux et chariots au marteau. Garder la confirmation de démolition de zone ; tester hors de la base et avec un bateau de BoatAdditions si ce dernier est retenu.
- [Low Health Indicator](https://valheim.hexium.gg/mods/YouDied/Low_Health_Indicator) : option locale, non requise pour rejoindre la partie. Par défaut : alerte à 25 PV ou moins lorsque les trois emplacements de nourriture sont vides.
- [MyDirtyHoe](https://valheim.hexium.gg/mods/MagicMike/MyDirtyHoe) : terrassement et routes. Tester sur une copie du monde, sans les rivières expérimentales pour le premier essai.
- [AzuContainerSizes](https://valheim.hexium.gg/mods/Azumatt/AzuContainerSizes) : change la capacité des conteneurs, contrairement à AzuCraftyBoxes. En réserve si le stockage vanilla devient trop juste.
- [ReforgedPotential](https://valheim.hexium.gg/mods/Akuichi/ReforgedPotential) : en réserve ; le taux de réussite par défaut de 100 % à la Forge du potentiel modifie fortement l’équilibre.

### Autres pistes historiques non vérifiées dans le pack
- RtDQuestForge (0.3.5 identifié précédemment ; à revérifier) : quêtes JSON potentielles.
- Magie : Magic Supremacy, MagicPlugin, Wizardry, Rune Magic ; vérifier la complémentarité avec RtDMythics.
- Compétences : Smoothbrain Farming, Cooking, Building ; les autres compétences déjà présentes figurent dans la modlist. CreatureLevelAndLootControl et Valheim Legends à étudier.
- PNJ : RenegadeVikings et VillageNPCs ; contrôler les doublons avec LivingVillages et VikingsForHire.
- Visuels : ValheimVisualEnhanced, Custom Graphics, ValheimPerformanceOptimizations ; commencer par la réception Classic/HD.
- QoL : AdventureBackpacks et alternatives ; éviter les chevauchements.
- Underground Ruins et Forbidden Catacombs : anciennes pistes ; disponibilité Hexium non confirmée, éviter les doublons avec More World Locations AIO déjà présent.
- Warfare, Monstrum : différés jusqu’à évaluation du contenu RtD.

## Écartés / différés explicitement

- [SeedBed](https://valheim.hexium.gg/mods/blacks7ar/SeedBed) : conserver les contraintes de culture et de biome.
- [BetterStations](https://valheim.hexium.gg/mods/blacks7ar/BetterStations) : conserver AzuCraftyBoxes seul pour l’atelier ; pas de conflit technique établi.
- [Herbalist](https://valheim.hexium.gg/mods/blacks7ar/Herbalist) : garder les potions vanilla avec Fermenting, sans nouvelle filière.
- [TurretRevamped](https://valheim.hexium.gg/mods/blacks7ar/TurretRevamped) : CorewoodFortified apporte déjà sa propre baliste.
- Selective Free Build : désactivé après essai 07A. Pas de réactivation avant lecture du [diagnostic](JOURNAL.md). Réglages proposés à l’époque : `NeverPay`, `PaidTags`, `GrantFreeBuild`. Tester la gratuité et les remboursements si un nouvel essai est décidé.
- Epic Loot : incompatibilité déclarée avec RtD ; Jewelcrafting : préférence du groupe.
- RtDMonsters, RtDMonstrum, RtDDungeons : différés ; RtDAdditions et RtDGardening anciens signalés dépréciés.
- Expand World Data et M2 World Generation : différés pour éviter les superpositions de génération.
- WarfareFireAndIce et MonstrumDeepNorth : signalés dépréciés ; ne pas réinstaller sans nouvelle vérification.
- LivingFactions, VikingSettlements : écartés après tests ([journal](JOURNAL.md), [fiche 06B](Documentation/Lot-06B-Compagnons.md)).
- VikingsForHire : modules Settlement, Traders et World différés.
- Seasons de shudnal : écarté au profit de Seasonality de RustyMods.
- BetterEquipSlots et EquipmentAndQuickSlots : écartés au profit d’AzuEPI.

Les notes détaillées d’origine sont conservées dans l’[État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).
