# Candidats — RhiValheim

Dernier point : 23 décembre 2026. **Cette liste n’est pas une modlist.** Vérifier [les mods réellement installés](MODLIST.md) avant chaque ajout.

- **Retenu pour test** : décision prise, installation encore non confirmée.
- **À étudier / en réserve** : proposition, pas une décision d’intégration.
- **Écarté / différé** : ne pas installer sans nouvelle décision.
- Pour chaque candidat retenu, utiliser Gale (catalogues Hexium et Thunderstore), relever la source, les versions et les dépendances, puis documenter les tests dans le [journal](JOURNAL.md). Une fois ajouté au profil, retirer son entrée de la file active, reporter la version dans la modlist et la décision dans le [changelog](CHANGELOG.md).

## Prochains essais : inventaire, interface et coop

Les lots 07B–08G ne sont plus une file de candidats : consulter la [modlist](MODLIST.md) pour leur état et le [journal](JOURNAL.md) pour leurs contrôles complémentaires. FineWoodFurnitures est déclaré installé ; chargement à confirmer au prochain lancement.

Priorité : choisir l'interface et les slots (AzuEPI ou RuneheimUI, sans les cumuler), puis AdvancedArmorStand. Valider ServerCharacters avant toute campagne, ensuite les optimisations facultatives Classic/HD. Les candidats en réserve ne sont pas automatiquement approuvés.

### Réserve de construction
- SearsCatalog et Legacy Build Menu : alternatives uniquement si AAABuildMenu ne convient plus. Ne jamais cumuler les gestionnaires de menu.
- CoreWoodPieces et RefinedStonePieces : hors sélection actuelle.
- Pistes historiques non sélectionnées : OdinsKingdom, Ravenwood (Pieces, Rome), PotteryBarn, RustyBuildPieces, MoreGatesExtended, Templeton Temples, HammerTime, AdvancedTerrainModifiers.

## Retenus pour des prochains essais

### Coopération et inventaire
- [AzuExtendedPlayerInventory](Documentation/Lot-09A-Inventaire.md) : sélection arrêtée ; à comparer à RuneheimUI avant décision définitive ; vérifier inventaire, mort et reconnexion.
- [ServerCharacters](Documentation/Serveur-ServerCharacters.md) : prioritaire avant la campagne, à valider avec les profils Classic et HD.


## À étudier / en réserve

### Artisanat, agriculture, navigation
- [HearthfirePizzeria](https://valheim.hexium.gg/mods/SmeagsMods/HearthfirePizzeria) : côté client et serveur, mêmes versions. Four distinct, sans modification de la liste de recettes du four vanilla. Aucun conflit avec ValheimCuisine identifié dans les fiches consultées, mais cohabitation et coop entre deux clients non validées. Sur une copie du monde, faire préparer et cuire une pizza par un joueur, la faire ramasser par l’autre, puis vérifier qu’une recette habituelle de ValheimCuisine fonctionne encore.
- [BaitMeBruh](Documentation/Lot-08-Peche.md) : pêche, chevauchements possibles avec RtDOcean et ValheimCuisine.

### Performances locales (Classique / HD)
- [ValheimPerformanceOptimizations](https://valheim.hexium.gg/mods/ontrigger/ValheimPerformanceOptimizations) (2.5.2) : **candidat à tester** en option, notamment pour les joueurs i5 / RTX 3050 / 16 Go. L’auteur autorise installation client, serveur ou les deux. Comparer les FPS à réglages et scènes identiques dans une grande base et en forêt, puis tester la connexion d’un client avec VPO sur la partie de Fabien sans VPO. `F8` bascule uniquement le moteur de rendu indirect en jeu (modifier la touche si RuneheimUI est retenu) ; pour décharger complètement le mod, désactiver dans Gale et redémarrer Valheim. Laisser le réglage expérimental de collision de terrain désactivé au départ. Vérifier la cohabitation avec ValPerfPatcher 1.0.34, conservé dans le socle : Fabien rapporte un chargement sensiblement plus rapide que ses anciens packs comparables. Pas de remplacement ni de gain garanti.
- [WiresShadows](https://valheim.hexium.gg/mods/Wire/WiresShadows) (0.9.3) : **candidat facultatif** pour Classic et HD ; uniquement client Windows/DirectX 11. Ombres mises en cache, rendu indirect et effets de lumière ; pas de gain garanti sur RTX 3050. Tester à scène identique avec le benchmark intégré (FPS moyens et 1 % low) : sans VPO/WiresShadows, VPO seul, WiresShadows seul, puis les deux. Ancienne compatibilité VPO annoncée, cohabitation des versions actuelles non confirmée. Pour les configs modestes, commencer avec `Shadows = Limited`, Contact Shadows, Improved AO et Enhanced shading désactivés ; sur RTX 4070 HD, vérifier le rendu des textures/matériaux et effets de nombreuses sources lumineuses. Ne pas cumuler avec Badgers Shading Overhaul (incompatibilité déclarée).

### Gameplay et interface
- [RuneheimUI](https://valheim.hexium.gg/mods/Daytreee/RuneheimUI) (0.118.0) : candidat à tester dans un profil expérimental, seul comme solution de slots (sans AzuEPI), avec RuneheimCore. Pas de compatibilité AzuEPI confirmée. Vérifier équipements, mort/reconnexion, AAABuildMenu, MinimalStatusEffects et AAA Crafting. Ne pas ajouter Runeheim QOL, qui chevauche plusieurs mods existants. Décider ensuite si l’interface remplace AzuEPI ou reste écartée.
- [CDEV AdvancedArmorStand](https://valheim.hexium.gg/mods/CDEVx/CDEV_AdvancedArmorStand) : échange rapide des tenues ; client uniquement. À décider après le choix de l’interface/slots, compatibilité AzuEPI non documentée. Vérifier les pièces custom et l’absence de perte/duplication.
- [AzuAutoStore](https://valheim.hexium.gg/mods/Azumatt/AzuAutoStore) : dépose les objets dans les coffres ; AzuCraftyBoxes y prélève les ressources pour fabriquer ou construire. Pas de doublon fonctionnel avec CraftyBoxes, mais compatibilité avec MultiUserChest non documentée : en réserve derrière VariaChestFocus, éviter les doublons de tri. Vérifier sa présence dans l’export Gale avant de l’ajouter ; commencer par le dépôt à la touche, sans ramassage au sol.
- [DualWielder](https://valheim.hexium.gg/mods/RustyMods/DualWielder) : remplaçant possible du DualWield de Smoothbrain, dont une version plus ancienne était signalée dépréciée sur Thunderstore ; vérifier la situation de la 1.0.12 effectivement installée. Autorise des armes de types différents et utilise sa propre compétence. Essayer à part, sans cumuler les deux ni présumer d’un transfert des niveaux, sur un personnage de test.
- [AzuContainerSizes](https://valheim.hexium.gg/mods/Azumatt/AzuContainerSizes) : change la capacité des conteneurs, contrairement à AzuCraftyBoxes. En réserve si le stockage vanilla devient trop juste.
- [ReforgedPotential](https://valheim.hexium.gg/mods/Akuichi/ReforgedPotential) : en réserve ; le taux de réussite par défaut de 100 % à la Forge du potentiel modifie fortement l’équilibre.

### Autres pistes historiques non vérifiées dans le pack
- RtDQuestForge (0.3.5 identifié précédemment ; à revérifier) : quêtes JSON potentielles.
- Magie : Magic Supremacy, MagicPlugin, Wizardry, Rune Magic ; différés : conserver RtDMythics seul pour éviter de superposer les systèmes.
- Compétences : Smoothbrain Farming, Cooking, Building ; les autres compétences déjà présentes figurent dans la modlist. CreatureLevelAndLootControl et Valheim Legends à étudier.
- PNJ : RenegadeVikings et VillageNPCs ; contrôler les doublons avec LivingVillages et VikingsForHire.
- Visuels : ValheimVisualEnhanced, Custom Graphics ; commencer par la réception Classic/HD.
- QoL : AdventureBackpacks et alternatives ; éviter les chevauchements.
- Underground Ruins et Forbidden Catacombs : anciennes pistes ; disponibilité Hexium non confirmée, éviter les doublons avec More World Locations AIO déjà présent.
- Warfare, Monstrum : différés jusqu’à évaluation du contenu RtD.

## Écartés / différés explicitement

- Sailing 1.1.12 (Smoothbrain) : retiré le 23/12 après exceptions au menu dans le lot transport.
- BetterBuildMenu 1.1.10 (MagicMike) : retiré le 23/12 après classement erroné des pièces dans Crafty Carts ; remplacé par AAABuildMenu.
- RavenwoodVikingHouses : retiré après erreurs ElevatorSwitch.
- FeatherCollector : le groupe préfère le nid vanilla.
- Recycle N Reclaim : le groupe préfère l'Oblitérateur vanilla.
- BreatheEasy et EternalFires : remplacés par AutomaticFuel ; ne pas cumuler.
- DarkWoodFurnitures : désinstallé, sélection faite par erreur à la place de FineWoodFurnitures.

- Ravenwood Currency et les packs qui l'imposent : [RavenHeim](https://valheim.hexium.gg/mods/JamesJonesTV/RavenHeim), [Gallery](https://valheim.hexium.gg/mods/JamesJonesTV/Gallery), [Interiors](https://valheim.hexium.gg/mods/JamesJonesTV/Interiors), [Exteriors](https://valheim.hexium.gg/mods/JamesJonesTV/Exteriors) et RavenwoodBalrondPieces 2.0.0 ([changelog auteur](https://thunderstore.io/c/valheim/p/JamesJonesTV/RavenwoodBalrondPieces/)). Pas de nouvelle monnaie ni de filière d'échange pour construire ; ne pas contourner en installant une ancienne version.
- [ClassTrinkets](https://valheim.hexium.gg/mods/JamesJonesTV/ClassTrinkets) (2.0.0) : écarté ; 8 spécialisations × 6 rangs, bonus fixes non réglables par config et cumulables avec autres équipements/aliments. Recettes seules configurables. Conserver l'équilibre Smoothbrain, LivingVillages et RtDMythics sans nouvelle progression parallèle.
- [BodyValkyrReplacer](https://valheim.hexium.gg/mods/RIBE/BodyValkyrReplacer) : hors sélection du pack partagé pour l’instant, réupload tiers dont l’autorisation n’est pas établie ([auteur original](https://www.nexusmods.com/valheim/mods/4145)). Ajustement des armures custom RtD non confirmé.
- [SeedBed](https://valheim.hexium.gg/mods/blacks7ar/SeedBed) : conserver les contraintes de culture et de biome.
- [BetterStations](https://valheim.hexium.gg/mods/blacks7ar/BetterStations) : conserver AzuCraftyBoxes seul pour l’atelier ; pas de conflit technique établi.
- [Herbalist](https://valheim.hexium.gg/mods/blacks7ar/Herbalist) : garder les potions vanilla avec Fermenting, sans nouvelle filière.
- [TurretRevamped](https://valheim.hexium.gg/mods/blacks7ar/TurretRevamped) : CorewoodFortified apporte déjà sa propre baliste.
- Selective Free Build : désactivé ; constructions payantes retenues, pas de réactivation prévue.
- Epic Loot : incompatibilité déclarée avec RtD ; Jewelcrafting : préférence du groupe.
- RtDMonsters, RtDMonstrum, RtDDungeons : différés ; RtDAdditions et RtDGardening anciens signalés dépréciés.
- Expand World Data et M2 World Generation : différés pour éviter les superpositions de génération.
- WarfareFireAndIce et MonstrumDeepNorth : signalés dépréciés ; ne pas réinstaller sans nouvelle vérification.
- LivingFactions, VikingSettlements : écartés après tests ([journal](JOURNAL.md), [fiche 06B](Documentation/Lot-06B-Compagnons.md)).
- VikingsForHire : modules Settlement, Traders et World différés.
- Seasons de shudnal : écarté au profit de Seasonality de RustyMods.
- BetterEquipSlots et EquipmentAndQuickSlots : écartés au profit d’AzuEPI.

Les notes détaillées d’origine sont conservées dans l’[État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).

[Les candidats et leurs notes avant intégration (22 décembre)](https://github.com/Rhivens/Rhiven-Valheim/blob/5edc2a257b85305393c69510f06ba34c09010511/CANDIDATS.md).
