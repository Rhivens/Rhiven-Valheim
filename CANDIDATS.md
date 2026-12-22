# Candidats — RhiValheim

Dernier point : 22 décembre 2026. **Cette liste n’est pas une modlist.** Vérifier [les mods réellement installés](MODLIST.md) avant chaque ajout.

- **Retenu pour test** : décision prise, installation encore non confirmée.
- **À étudier / en réserve** : proposition, pas une décision d’intégration.
- **Écarté / différé** : ne pas installer sans nouvelle décision.
- Pour chaque candidat retenu, utiliser Gale (catalogues Hexium et Thunderstore), relever la source, les versions et les dépendances, puis documenter les tests dans le [journal](JOURNAL.md). Une fois ajouté au profil, retirer son entrée de la file active, reporter la version dans la modlist et la décision dans le [changelog](CHANGELOG.md).

## Prochain lot 07B — construction et décoration

**Sélection validée pour test le 22 décembre 2026**, non encore installée. Garder OdinArchitect, CorewoodFortified, BetterBuildMenu et PairedDrawbridges du lot 07A ; ne pas les réinstaller. Aucune nouvelle monnaie. Les pièces nouvelles doivent être disponibles à tous les joueurs, quels que soient leurs réglages graphiques.

### Construction et rangement
- [AlfarBuildPieces](https://valheim.hexium.gg/mods/MonkeyMagicMan/AlfarBuildPieces) (1.0.0) : 159 pièces d'inspiration elfique, matériaux de fabrication vanilla, portail circulaire et pont-levis. Tester l'accrochage, la stabilité et les coûts, puis le portail avec le futur lot XPortalNetworks et le pont avec les autres mods. Matériaux vanilla ne signifie pas textures vanilla.
- [ChestSnapping](https://valheim.hexium.gg/mods/KydlDev/ChestSnapping) (2.1.3, client facultatif) : 14 points d'accrochage, coffres alignés. KydlCore 1.2.3 requis. Tester les coffres vanilla et moddés, notamment ceux de CorewoodFortified ; vérifier l'empilement et la persistance chez un joueur sans le mod.
- [Plateautem](https://thunderstore.io/c/valheim/p/Erkle64/Plateautem) (Erkle64, 0.4.3, Thunderstore) : **retenu pour test**. Le fameux totem de terrassement à la boule bleue utilisé dans les anciens packs. Alimentation en bois/résine/charbon, pierre pour relever, houe et pioche pour niveler à la hauteur du totem. La 0.4.0 a été adaptée à Valheim 1.0. Son [code 0.4.3](https://github.com/erkle64/ValheimMods/blob/HEAD/Plateautem/Plugin.cs) exige le mod chez tous les joueurs : intégrer via Gale, même version chez l'hôte et les amis, pas de DLL placée à part dans Steam. Essayer sur un terrain jetable, hors de la base, et confirmer la persistance du nivellement en coop. Gale prend en charge les deux catalogues ([changelog officiel](https://github.com/Kesomannen/gale/blob/master/CHANGELOG.md)) ; vérifier l'export et la réimportation du profil mixte avant diffusion.
- [RavenwoodDwarvenKingdoms](https://valheim.hexium.gg/mods/JamesJonesTV/RavenwoodDwarvenKingdoms) (1.1.0) : ponts, tours, piliers, passerelles et montagne visitable. Certaines pièces dérogent aux règles de stabilité ; vérifier le comportement et les performances d'un grand pont. Version actuelle sans Ravenwood Currency annoncé ; ne pas accepter une mise à jour qui imposerait cette monnaie.
- [RavenwoodVikingHouses](https://valheim.hexium.gg/mods/JamesJonesTV/RavenwoodVikingHouses) (7.7.8) : maisons vikings, remparts, portes, ponts. Alternative autonome à RavenwoodPieces ; **ne pas cumuler**.

Les deux Ravenwood recommandent Legacy Build Menu ou AAA Build Menu en 1.0 : tester d'abord tous leurs onglets et pièces avec BetterBuildMenu déjà en place, sans installer deux gestionnaires de menu concurrents.

### Collection Moonforged — même lot d’essais
Les quatre fiches Hexium indiquent Jötunn comme seule dépendance supplémentaire, compatible avec la version 2.30.3 présente. Contenu commun aux profils Classique/HD, pas de monnaie supplémentaire.
- [MoonforgedBuildPieces](https://valheim.hexium.gg/mods/Caenos/MoonforgedBuildPieces) (2.0.5) : bois sculpté, runes, vitraux, arches et pièces structurelles. Vérifier onglets, accrochage et textures.
- [MoonforgedLightsAndDecor](https://valheim.hexium.gg/mods/Caenos/MoonforgedLightsAndDecor) (1.0.8) : décoration, meubles, lumières et couleurs persistantes synchronisées. Vérifier couleurs après reconnexion, foyers avec BreatheEasy et performances/ombres avec WiresShadows.
- [MoonforgedGatesAndFences](https://valheim.hexium.gg/mods/Caenos/MoonforgedGatesAndFences) (1.1.3) : portes, portails décoratifs, clôtures et portes-fenêtres assortis aux arches de BuildPieces. Vérifier ouverture, collisions et accrochage.
- [MoonforgedBells](https://valheim.hexium.gg/mods/Caenos/MoonforgedBells) (1.0.0) : cinq cloches animées, recettes avec ressources vanilla, contrôleur sonore. Commencer sans sonnerie automatique (`PlayerDetection = false`) ; vérifier le son et les animations à deux joueurs.

Essai 07B : sur monde jetable, poser quelques pièces représentatives de chaque pack, examiner le menu, les recettes, les collisions et la console. Comparer les pièces adjacentes aux textures Willybach dans les deux profils ; aucun ajustement automatique des textures personnalisées n'est garanti. Si le lot est satisfaisant, le chantier construction peut être clôturé.

### Réserve de construction (pas de nouveaux ajouts prévus sauf besoin)
- [FineWoodFurnitures](https://valheim.hexium.gg/mods/blacks7ar/FineWoodFurnitures) : ancien candidat, mobilier ; ne pas cumuler avec `FineWoodPieces`, signalé incompatible par Hexium.
- Pistes historiques non sélectionnées : OdinsKingdom, Ravenwood (Pieces, Rome), PotteryBarn, RustyBuildPieces, MoreGatesExtended, Templeton Temples, HammerTime, AdvancedTerrainModifiers, Plateautem.
- SearsCatalog : concurrent de BetterBuildMenu ; vérifier le keg hammer de ValheimCuisine.
- CoreWoodPieces et RefinedStonePieces : hors sélection actuelle.

## Retenus pour des prochains essais

### Collecte et potions
- Potions : [Fermenting](https://valheim.hexium.gg/mods/blacks7ar/Fermenting). Garder les potions vanilla ; régler le gain de vitesse et de rendement avec modération.
- Collecte : [FeatherCollector](https://valheim.hexium.gg/mods/blacks7ar/FeatherCollector), [TarCollector](https://valheim.hexium.gg/mods/blacks7ar/TarCollector) et [GuckCollector](https://valheim.hexium.gg/mods/blacks7ar/GuckCollector). Déjà utilisés avec succès dans un ancien modpack ; à revalider en un seul lot (pose et récolte de chacun, dans ses conditions d’usage).

### Confort coopératif
- [CraftyCartsRemake](https://valheim.hexium.gg/mods/OdinPlus/CraftyCartsRemake) (3.2.4) : ateliers mobiles, sans doublon avec AzuCraftyBoxes. Test en groupe : fabrication/réparation sur un chariot, utilisation de ses conteneurs, déplacement et reconnexion.
- [OdinsFoodBarrels](https://valheim.hexium.gg/mods/OdinPlus/OdinsFoodBarrels) (1.4.2) : stockage spécialisé des récoltes et ingrédients ; tester les restrictions des conteneurs et prévoir leurs identifiants dans le futur YAML AzuCraftyBoxes.
- [AutoFeedRedux](https://valheim.hexium.gg/mods/Vapok/AutoFeedRedux) (2.0.16) : nourrissage via conteneurs, client et serveur. Conserver le déplacement physique vers la nourriture ; réduire la portée si nécessaire pour éviter la consommation des stocks de cuisine. L’auteur annonce le support des créatures personnalisées et de MultiUserChest. Vérifier les lièvres si OdinsHares est retenu.
- [MultiUserChest](https://valheim.hexium.gg/mods/MSchmoecker/MultiUserChest) (0.6.2) : candidat prioritaire pour l’accès simultané à quatre joueurs. Même version serveur/clients. Avec AzuCraftyBoxes, vérifier d’abord les mouvements simultanés et les quantités avant/après fabrication ; conserver AzuAutoStore en réserve en attendant une compatibilité documentée ou vérifiée. Ne pas cumuler avec QuickStore, QuickStack ou SimpleSort, déclarés incompatibles.
- [VariaChestFocus](https://valheim.hexium.gg/mods/Varia/VariaChestFocus) : **retenu pour test** à la demande du groupe. Objectif : coffre de dépôt commun à chaque retour d’expédition, redistribution vers les coffres assignés par filtre et priorité. Utiliser `Left Shift + H` (Area sort), tri entre coffres à la demande et non auto à la fermeture ; coffre de dépôt non filtré, destinations filtrées, surplus conservé. Ancien SmartContainers jugé pratique mais générateur de lag par Fabien et non retrouvé sur Hexium. Limiter portée, nombre de coffres et transferts par activation. Compatibilité annoncée avec AzuCraftyBoxes, AzuContainerSizes et AzuEPI ; MultiUserChest non confirmé. Tester d’abord sans AzuAutoStore, à deux, avec un objet vanilla et un moddé, un coffre plein et un ouvert ; contrôler les quantités avant/après, reconnexion, console et fluidité. Pas de cumul de mécanismes de tri sans nécessité.
- [BreatheEasy](https://valheim.hexium.gg/mods/RandomSteve/BreatheEasy) (1.0.5) : candidat retenu pour supprimer la corvée du ravitaillement des torches, braseros, feux et foyers, mais conserver les coûts de production. Client et serveur, ServerSync annoncé pour Stay Lit. Réglages visés : `Stay Lit = On`, `Fireplaces Use Fuel = Off`, `Smelters Use Fuel = On`, `Cooking Stations Use Fuel = On` ; fumée facultative, effets visuels secondaires à régler selon les préférences. Version de juillet 2026, compatibilité 1.0.32 non confirmée. Tester une torche, un brasero, un feu et une fonderie avec deux joueurs et après reconnexion. Ne pas cumuler avec EternalFires.
- [SleepSkip](https://valheim.hexium.gg/mods/Azumatt/SleepSkip) : vote de passage de la nuit. Installer côté client et serveur ; vérifier à deux joueurs, dont un qui ne vote pas.
- [Recycle N Reclaim](https://valheim.hexium.gg/mods/Azumatt/Recycle_N_Reclaim) : recycler le matériel avec un remboursement partiel ; tester un objet amélioré et l’intégration avec AzuExtendedPlayerInventory, annoncé compatible par l’auteur.
- [XPortalNetworks](https://valheim.hexium.gg/mods/Vapok/XPortalNetworks) : destinations et réseaux de portails, côté client et serveur ; ne pas cumuler avec AnyPortal. XPortal a déjà fonctionné avant la 1.0 dans un précédent pack, mais confirmer qu’il s’agissait bien de Networks, distinct du XPortal d’origine.
- [TeleportCreatures](https://valheim.hexium.gg/mods/OdinPlus/TeleportCreatures) (OdinPlus, 0.4.0) : **retenu pour test** le 22 décembre 2026. Module autonome, installer chez l’hôte et tous les joueurs via Gale ; TeleportEverything 3.x est une interface facultative, inutile ici (ne pas installer TeleportCarts, TeleportBoats ou QuickTeleport pour ce besoin). Autoriser les animaux apprivoisés et montures dans les portails, désactiver les ennemis et les transitions de donjons/sous-sols. Politique hôte `BepInEx/config/odinplus.TeleportCreatures.server.yml`, préférences locales `odinplus.TeleportCreatures.yml` ; commencer avec `OnlyNamed` ou `OnlyFollow` pour éviter d’emporter accidentellement tout un élevage. Maintenir les restrictions de transport des minerais, métaux et lingots, conformément au choix de Fabien de préserver les expéditions maritimes. Compatibilité XPortalNetworks non annoncée : tester ensemble à deux joueurs, animal nommé et monture, destination sélectionnée, puis tenter une traversée avec minerai/lingot (doit rester bloquée). Vérifier que la restriction est effective aussi pour les portails de pierre ; ne pas supposer que le module change les règles vanilla des objets. Contrôler absence de perte ou duplication, puis reconnexion.
- [ServerSideMap](https://valheim.hexium.gg/mods/Mydayyy/ServerSideMap) : exploration partagée et synchronisée à la connexion, déjà testée avec succès avant la 1.0. Client et serveur ; groupe PC uniquement, hébergement sans crossplay/PlayFab. Tester à deux : traversée de portails, exploration, puis synchronisation de la carte après reconnexion.
- [AzuExtendedPlayerInventory](Documentation/Lot-09A-Inventaire.md) : sélection arrêtée ; vérifier inventaire, mort et reconnexion.
- [ServerCharacters](Documentation/Serveur-ServerCharacters.md) : prioritaire avant la campagne, à valider avec les profils Classic et HD.

### Administration de la partie coop
- [ValheimAdminForge](https://valheim.hexium.gg/mods/Skitale/ValheimAdminForge) (0.5.0) : **retenu pour test**. Menu admin via `Insert` (modifiable), catalogue dynamique vanilla/moddé d’objets et créatures, spawn par nom/prefab, quantité/qualité/étoiles, téléportation et gestion du monde. Objectif : interventions exceptionnelles de l’hôte, pas de triche de progression. RhiValheim sera hébergé par Fabien depuis son PC de jeu (« Démarrer le serveur » / listen server), sans serveur dédié. Installer via le profil Gale, pas dans Steam ; l’hôte doit charger le mod côté serveur. Conserver `General/AllowNonAdminWindow = false` et les limites serveur, notamment `Server/AllowBossSpawn = false` par défaut. Essayer sur le monde de test : spawn d’un objet RtD, vérification que le joueur non-admin n’a pas accès aux actions, puis reconnexion. Vérifier si une installation chez les autres clients est nécessaire. Le journal d’audit dédié du mod n’est disponible que sur serveur dédié. Compatibilité 1.0.32 à confirmer.

## À étudier / en réserve

### Artisanat, agriculture, navigation
- [OdinsHares](https://valheim.hexium.gg/mods/blacks7ar/OdinsHares) : élevage de lièvres des Mistlands annoncé ; vérifier aussi l’effet des nouvelles recettes sur la progression.
- [BoatAdditions](https://valheim.hexium.gg/mods/blacks7ar/BoatAdditions) : tester la navigation avec RtDOcean et la persistance de l’ancrage après reconnexion.
- [FoodDurationMultiplier](https://valheim.hexium.gg/mods/blacks7ar/FoodDurationMultiplier) : coup de pouce volontaire, avec un réglage modéré de la durée ; vérifier l’effet sur l’équilibre de ValheimCuisine.
- [HearthfirePizzeria](https://valheim.hexium.gg/mods/SmeagsMods/HearthfirePizzeria) : côté client et serveur, mêmes versions. Four distinct, sans modification de la liste de recettes du four vanilla. Aucun conflit avec ValheimCuisine identifié dans les fiches consultées, mais cohabitation et coop entre deux clients non validées. Sur une copie du monde, faire préparer et cuire une pizza par un joueur, la faire ramasser par l’autre, puis vérifier qu’une recette habituelle de ValheimCuisine fonctionne encore.
- [BaitMeBruh](Documentation/Lot-08-Peche.md) : pêche, chevauchements possibles avec RtDOcean et ValheimCuisine.

### Performances locales (Classique / HD)
- [ValheimPerformanceOptimizations](https://valheim.hexium.gg/mods/ontrigger/ValheimPerformanceOptimizations) (2.5.2) : **candidat à tester** en option, notamment pour les joueurs i5 / RTX 3050 / 16 Go. L’auteur autorise installation client, serveur ou les deux. Comparer les FPS à réglages et scènes identiques dans une grande base et en forêt, puis tester la connexion d’un client avec VPO sur la partie de Fabien sans VPO. `F8` bascule uniquement le moteur de rendu indirect en jeu (modifier la touche si RuneheimUI est retenu) ; pour décharger complètement le mod, désactiver dans Gale et redémarrer Valheim. Laisser le réglage expérimental de collision de terrain désactivé au départ. Vérifier la cohabitation avec ValPerfPatcher 1.0.32, conservé dans le socle : Fabien rapporte un chargement sensiblement plus rapide que ses anciens packs comparables. Pas de remplacement ni de gain garanti.
- [WiresShadows](https://valheim.hexium.gg/mods/Wire/WiresShadows) (0.9.3) : **candidat facultatif** pour Classic et HD ; uniquement client Windows/DirectX 11. Ombres mises en cache, rendu indirect et effets de lumière ; pas de gain garanti sur RTX 3050. Tester à scène identique avec le benchmark intégré (FPS moyens et 1 % low) : sans VPO/WiresShadows, VPO seul, WiresShadows seul, puis les deux. Ancienne compatibilité VPO annoncée, cohabitation des versions actuelles non confirmée. Pour les configs modestes, commencer avec `Shadows = Limited`, Contact Shadows, Improved AO et Enhanced shading désactivés ; sur RTX 4070 HD, vérifier le rendu des textures/matériaux et effets de nombreuses sources lumineuses. Ne pas cumuler avec Badgers Shading Overhaul (incompatibilité déclarée).

### Gameplay et interface
- [RuneheimUI](https://valheim.hexium.gg/mods/Daytreee/RuneheimUI) (0.118.0) : candidat à tester dans un profil expérimental, seul comme solution de slots (sans AzuEPI), avec RuneheimCore. Pas de compatibilité AzuEPI confirmée. Vérifier équipements, mort/reconnexion, BetterBuildMenu, MinimalStatusEffects et AAA Crafting. Ne pas ajouter Runeheim QOL, qui chevauche plusieurs mods existants. Décider ensuite si l’interface remplace AzuEPI ou reste écartée.
- [CDEV AdvancedArmorStand](https://valheim.hexium.gg/mods/CDEVx/CDEV_AdvancedArmorStand) : échange rapide des tenues ; client uniquement. À décider après le choix de l’interface/slots, compatibilité AzuEPI non documentée. Vérifier les pièces custom et l’absence de perte/duplication.
- [EternalFires](https://valheim.hexium.gg/mods/Invau/EternalFires) (1.0.0) : repli si BreatheEasy ne fonctionne pas. `Fireplaces = true`, `Smelters = false` dans `com.bouns.eternalfires.cfg`, distribué à chaque client via Gale (aucun ServerSync annoncé ; propriétaire local des objets). Ne pas installer les deux.
- [AzuAutoStore](https://valheim.hexium.gg/mods/Azumatt/AzuAutoStore) : dépose les objets dans les coffres ; AzuCraftyBoxes y prélève les ressources pour fabriquer ou construire. Pas de doublon fonctionnel avec CraftyBoxes, mais compatibilité avec MultiUserChest non documentée : en réserve jusqu’à décision sur les coffres partagés. Vérifier sa présence dans l’export Gale avant de l’ajouter ; commencer par le dépôt à la touche, sans ramassage au sol.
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
- Visuels : ValheimVisualEnhanced, Custom Graphics ; commencer par la réception Classic/HD.
- QoL : AdventureBackpacks et alternatives ; éviter les chevauchements.
- Underground Ruins et Forbidden Catacombs : anciennes pistes ; disponibilité Hexium non confirmée, éviter les doublons avec More World Locations AIO déjà présent.
- Warfare, Monstrum : différés jusqu’à évaluation du contenu RtD.

## Écartés / différés explicitement

- Ravenwood Currency et les packs qui l'imposent : [RavenHeim](https://valheim.hexium.gg/mods/JamesJonesTV/RavenHeim), [Gallery](https://valheim.hexium.gg/mods/JamesJonesTV/Gallery), [Interiors](https://valheim.hexium.gg/mods/JamesJonesTV/Interiors), [Exteriors](https://valheim.hexium.gg/mods/JamesJonesTV/Exteriors) et RavenwoodBalrondPieces 2.0.0 ([changelog auteur](https://thunderstore.io/c/valheim/p/JamesJonesTV/RavenwoodBalrondPieces/)). Pas de nouvelle monnaie ni de filière d'échange pour construire ; ne pas contourner en installant une ancienne version.
- [ClassTrinkets](https://valheim.hexium.gg/mods/JamesJonesTV/ClassTrinkets) (2.0.0) : écarté ; 8 spécialisations × 6 rangs, bonus fixes non réglables par config et cumulables avec autres équipements/aliments. Recettes seules configurables. Conserver l'équilibre Smoothbrain, LivingVillages et RtDMythics sans nouvelle progression parallèle.
- [BodyValkyrReplacer](https://valheim.hexium.gg/mods/RIBE/BodyValkyrReplacer) : hors sélection du pack partagé pour l’instant, réupload tiers dont l’autorisation n’est pas établie ([auteur original](https://www.nexusmods.com/valheim/mods/4145)). Ajustement des armures custom RtD non confirmé.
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
