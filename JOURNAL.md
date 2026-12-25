# Journal — essais, historiques et incidents

Ce fichier centralise les observations, anomalies et tests à poursuivre, positifs comme négatifs. Pour les ajouts effectivement retenus, consulter le [changelog](CHANGELOG.md). Les fiches techniques liées restent les références détaillées.

## 25 décembre 2026 — PTR et distribution Gale

- RhivenPTR est créé sur un profil distinct, pour tester les évolutions futures sans modifier RhivenHeim5. Première génération par erreur sur la seed de production : mêmes quatre villages aux mêmes coordonnées et 38 mines de fer BOM_IronMine02. Génération recommencée sur une seed différente : quatre villages à des coordonnées différentes, 36/36 zones préparées et 36 mines de ce type. 90 plugins, aucun échec, 1 erreur de shader déjà connue, 1 357 avertissements ; 26 489 objets sauvegardés et arrêt normal. Le personnage de test est distinct. Rechargement PTR et tests multijoueurs à confirmer.
- Export de code Gale : échec HTTP 502, export fichier de 1,16 Go. Cause identifiée : `BepInEx/config/Seasonality/willybachhd.bundle` (1,15 Go), resté dans Classic après désactivation du mod HD. Dans Classic, retirer le bundle et son manifest après sauvegarde, et remettre `Texture folder = Default`. Dans HD, conserver les fichiers localement mais les décocher dans les fichiers à exporter, puis valider avec **Done**. Les deux codes ont ensuite été générés avec succès. Voir [procédure](Documentation/Profils-graphiques.md).
- Liste finale exacte reçue : 87 paquets (86 précédemment, plus AzuContainerSizes 1.1.8). Aucun autre changement de version signalé.

## 24 décembre 2026 — Finalisation des réglages et monde de production

- AzuContainerSizes 1.1.8 ajouté avant le gel définitif ; ChestSnapping retesté, redimensionnement à la volée et petits transferts d'objets réussis. 90 plugins chargés, aucun échec. Toujours sauvegarder et vider les conteneurs concernés avant une éventuelle réduction.
- CFG/YAML audités, quatre YAML valides ; derniers ajustements confirmés par le joueur. Mémo des raccourcis distribué au joueur. Les choix détaillés ci-dessous résument les valeurs retenues, pas une copie brute des fichiers.
- Avant la génération finale, cache de bundles ValPerfPatcher nettoyé, sans supprimer le cache de téléchargement Gale ; cache recréé au chargement.
- Monde final **RhivenHeim5** : seed `htEF4sU4LC` ; génération, sauvegarde puis rechargement réussis en mode serveur (hôte seul). Session d'exploration solo HD avec personnage temporaire ensuite.

| Contrôle | Génération | Rechargement | Exploration HD (~1 h) |
|---|---:|---:|---:|
| Plugins chargés | 90 | 90 | 90 |
| Échecs / ignorés | 0 / 0 | 0 / 0 | 0 / 0 |
| Erreurs | 1 | 1 | 1 |
| Avertissements | 1 154 | 332 | 1 662 |
| Villages | 4/6, 36/36 zones | 4 plans rechargés | 4 plans persistants |
| Sauvegarde et arrêt | OK | OK | OK |

- Même erreur de shader Unity dans toutes les sessions. Avertissements surtout liés aux colliders, textures, routes et locations. Pour la production, 38 mines de fer BOM_IronMine02 ; certaines variantes de mines et locations ne se placent pas. Suivre si un contenu essentiel manque pendant la campagne, pas de régénération automatique.
- À la fin de l'exploration : trois avertissements Wire's Shadows de RenderTexture manquante, sans nouvelle exception observée ; surveiller si problème visuel réel. La durée et les zones visitées influencent le volume de warnings.
- Première véritable connexion coop reste à effectuer : profils Classic et HD, ServerCharacters (persistance et accès), ServerSideMap (partage de carte), permissions AdminForge, XPortalNetworks et TeleportCreatures, stockage concurrent (conteneurs, favoris, tri, fabrication depuis coffres). Vérifier que les joueurs Classic gardent leur apparence non-HD. Aucune conclusion de validation réseau complète.

### Réglages de référence (résumé)

| Domaine | Paramètres retenus |
|---|---|
| LivingVillages | 6 villages visés ; recherche 60 s / maisons 20 s ; fallback désactivé ; régénération endurance par rang 0,3. |
| OreMines | Chance de veines 60 ; distance 300 m fer/cuivre/charbon, 400 m étain/silex. |
| VikingsForHire | Marchand selon boss, colonies NPC 10 %, KeepLoadedMax 0, troupeau 8, niveau max 40, salaire 5, réanimation 120 s. |
| More World Locations | Téléportation aux ports désactivée. |
| ReforgedPotential | Notifications globales, amélioration complète requise, coût croissant dès 5 par intervalle de 2 ; boss 8 : rang max 5, boucliers 4. |
| Cuisine | Durée aliments ×2, dégradation conservée ; Fermenting 1 200 s (20 min), rendement 8. |
| AutomaticFuel | Torches 17 h–8 h ; feux et braseros permanents ; générateur de bouclier exception permanente ; coûts de production conservés. |
| AzuContainerSizes | Bois 36, fer 48, métal noir 63, grausten 72, personnel 48, armoire 108, karve 24, drakkar 60, charrette 48 cases. |
| AzuAutoStore/AzuCraftyBoxes | Rayon 15 m ; tri vers stocks existants, pas de collecte au sol, protection des favoris et coffres privés ; laisser un exemplaire pour la fabrication. |
| AutoFeedRedux | Rayon 10 m ; déplacement requis. |
| TeleportCreatures | Alliés suiveurs, rayon 10 m et hauteur 3 m ; portails et donjons/basements autorisés pour alliés, donjons interdits pour montures ; aucun ennemi. Restrictions de métal du groupe conservées. |
| SleepSkip / ServerCharacters | Sommeil 50 %, vote 30 s ; sauvegarde personnages 15 min et intro désactivée. CFG hôte privé hors export. |
| Compétences | Pertes et bonus modulés par compétence ; Blacksmithing rang 80 pour amélioration extra, perte 2 ; Exploration multiplication trésor niveau 30 / chance 15 ; Vitality perte 4. |
| AdminForge | Non-admin interdit, spawn créatures max 5 ; usage ponctuel. |
| Seasonality | Quatre saisons, chacune 5 jours ; Texture folder distinct entre Classic et HD. |

## 24 décembre 2026 — RhivenHeim 5.0 : premier gel de la composition

- Profil définitif du modpack créé par duplication, nommé RhivenHeim 5.0. Export texte : 86 paquets Gale, 89 plugins BepInEx. KydlCore 1.2.4 sans doublon et ChestSnapping 2.1.3 chargés. Mise à jour KydlCore : corrections de localisation en français, vérifier menu F6 et empilement en jeu. More World Locations AIO 5.3.1, TeleportCreatures 0.4.1 (DLL 0.4.0), SouthsilArmor 3.2.3 confirmés.
- Valkyr volontairement exclu du profil partagé (voir essai du 23/12). Pas d'installation manuelle imposée aux joueurs.
- Audit de l'arborescence BepInEx : aucune DLL des mods retirés identifiée ; trois CFG orphelins à archiver (`dev.ontrigger.vpo.cfg`, `org.bepinex.plugins.dualwield.cfg`, `revel.lokivalkyr.cfg`), dossier `cache/LokiValkyr` et ancien rapport RuneheimSupport. Ne pas supprimer les configurations/ressources HD actives ni le cache global Gale. Nettoyage du cache ValPerfPatcher prévu avant création définitive, puis reconstruction au premier lancement. Distinguer les données des mondes d'essai et celles du futur monde.
- Préparation de CFG/YAML/JSON par lots : génération du monde en premier, puis équilibre, coopération et synchronisation, stockage, raccourcis/interface, performances par profil. Ne pas figer le monde avant ces réglages.

### Génération, sauvegarde et comparaison des seeds

| Contrôle | RhivenBeta — ZtgnXdEbzw | RhivenBeta (rechargement) | RhivenBeta02 — htEF4sU4LC |
|---|---:|---:|---:|
| Plugins chargés | 89 | 89 | 89 |
| Échecs | 0 | 0 | 0 |
| Erreurs | 1 | 1 | 1 |
| Avertissements | 2 222 | 94 | 1 936 |
| Villages automatiques | 4/6 | 4 rechargés | 4/6 |
| Placement incomplet de locations (messages) | 78 | non applicable | 86 |
| Avertissements de routes | 168 | 0 | 193 |
| Mines d'étain, variantes 01+02 | 100 | — | 63 |
| Mines de fer, variantes 01+02 | 10 | — | 4 |
| Mines de charbon, variantes 01+02 | 57 | — | 64 |

- Seule erreur rouge dans les trois logs : `Desired shader compiler platform 4 is not available in shader blob`, déjà vue avant Valkyr ; origine précise non établie. Pas d'exception relevée. Rechargement de RhivenBeta valide sauvegarde et quatre plans des villages ; rechargement de RhivenBeta02 non encore effectué dans ce relevé.
- Avertissements de génération : colliders à échelle négative (1 470 puis 1 327), copie de textures (422 puis 261), contraintes de routes et de placement ; ces volumes varient selon le parcours et la génération, ne sont pas un benchmark FPS. Plusieurs variantes OreMines (charbon 01, fer 01, blackmetal 01, flametal 02) à zéro dans les deux seeds, d'autres variantes se placent. Fortress Mountain absent sur les deux ; COAH utilise un sommet de repli ; vérifier l'accès au château, aux mines et aux donjons. Sur RhivenBeta un mock de PNJ de MWL_Port1 non résolu, non reproduit sur les logs suivants (peut dépendre de l'exploration). XPortalNetworks ignore 13 entrées de noms invalides dans son JSON ; vérifier lors du paramétrage. Pas de conclusion de conflit global.
- **Seed retenue : `htEF4sU4LC`**. La baie et la zone de construction proche du point de spawn l'emportent sur les quantités de mines. Les deux mondes sont provisoires. Après finalisation des réglages de génération, contrôler les locations et préserver le brouillard de guerre du monde définitif ; ne pas réutiliser les données de carte du monde de reconnaissance. La génération vanilla est normalement déterministe à seed/version identiques, les réglages et l'ordre de génération des mods peuvent modifier les placements.

## 23 décembre 2026 — Lots 09–10 et derniers essais

### Interface, fabrication et inventaire (09A–09B)
- RuneheimUI 0.118.0 + Core 1.8.0 testés (traduction FR chargée) ; interface moderne jugée trop sombre. Cartur UI HUD 1.1.13 retenu pour son esthétique bois/bronze et ses slots. AAA Crafting faisait apparaître des contrôles en double ; désactivation d'AAA résout le problème, Cartur permet la fabrication par groupes de cinq avec Shift. Conserver AAABuildMenu (autre mod) et AzuCraftyBoxes. Les PNG de Cartur peuvent être surchargés dans `config/CarturUI`, mais pas de modification décidée ; demander l'avis du groupe.
- Après redimensionnement de la fenêtre des coffres, certains slots d'inventaire ne répondaient plus lors de l'ouverture d'un coffre. Plusieurs ajustements puis réinitialisation de la disposition Cartur ont résolu le problème. Garder la disposition de base pour le partage, tester en coop l'inventaire, les slots, coffres ouverts et récupération après mort.
- CDEV AdvancedArmorStand 0.1.4 : exception reproduite `CraftyCartsRemake.CCR_ChangeContainerInventorySize.Postfix → Container.Awake → CDEV StandSession.Create` ; retiré au profit du support vanilla. HearthfirePizzeria 0.1.2 : four testé positivement en solo, recette complète et transfert de pizza avec ValheimCuisine à vérifier.
- VariaChestFocus retiré après erreurs à la fermeture ; des coffres de l'ancien monde étaient inaccessibles après désactivation, cause exacte non établie. Nouveau monde RhivenTest08 créé pour tester AzuAutoStore 3.1.7 : dépôt direct depuis l'inventaire confirmé ; favori par Alt+clic droit fonctionne, Alt+clic gauche non confirmé. Touche de vidage à harmoniser AZERTY ; contrôler protection des favoris, slots d'équipement, barre rapide, conteneurs pleins, accès simultané à deux et YAML. AzuCraftyBoxes conservé. Ne pas cumuler deux moteurs de tri.

### Performances et personnage (10)
- ValheimPerformanceOptimizations 2.5.2 différé : DLL native GfxPluginMDI.dll manquante, manipulation manuelle dans le dossier du jeu nécessaire ; inutile avant retour des joueurs sur configs modestes.
- Wire's Shadows 0.9.4 retenu : sur le même emplacement de test, FPS précédents 70–85 puis gain annoncé de 5–10 FPS (RTX 4070, pas un benchmark exhaustif). Réglages client à individualiser ; sur RTX 3050, commencer avec ombres limitées, Enhanced shading / Improved AO / Contact shadows désactivés et tester rendu/fps réels. ValPerfPatcher 1.0.34 conservé.
- ServerCharacters 1.4.17 chargé sans erreur et sauvegardes hôte confirmées ; intro Valkyr du jeu désactivée (sans rapport avec le body replacer). Tester avec un client distant : persistance d'objets/compétences, rejoin, mort et restrictions d'import. Configuration Hardcore et Backup Only à vérifier.

### Combat, forge, pêche et armures
- RustyMods DualWielder 1.1.3 remplace Smoothbrain DualWield 1.0.12. Deux armes identiques, deux différentes, arme+bouclier et changement d'arme+bouclier testés positivement ; animations appréciées. En coop, vérifier mort/reconnexion et compétences.
- ReforgedPotential 2.0.13 installé, taux de succès à augmenter par choix du groupe ; config et test de forge à finaliser sans imposer de nouvelle filière de loot. Jewelcrafting et Epic Loot écartés.
- BaitMeBruh 1.0.8 : essai de pêche réussi, effet observé avec canne vanilla ; vérifier filets, appâts, recettes et poissons RtDOcean/ValheimCuisine en coop.
- SouthsilArmor 3.2.3 essayé sans Valkyr, armures appréciées. Vérifier recettes, équilibre et progression ; pas de validation exhaustive de tous les sets.
- LokiValkyr 1.4.2 et Valkyr Armor 0.4.0 testés séparément du profil final : armures vanilla/RtD essayées sans clipping relevé ; certains pantalons noirs corrigés avec `ToonShading = true`. Les armures Valkyr sont des remplacements visuels, pas de nouveaux objets. Aucun problème rouge directement attribué aux mods lors des essais ; messages de casque à surveiller. **Décision du 24/12 : écartés du modpack final** pour conserver le partage Gale par code, sans manipulation manuelle. Ne pas redistribuer les ressources de l'auteur.
- FineWoodFurnitures 1.1.3 effectivement chargé après correction de la sélection. ValheimAdminForge reste sous surveillance : erreurs GUILayout/GUIClips déjà vues et avertissement protocole réseau 42 vs 40 ; vérifier qu'un joueur non-admin n'a pas accès à ses commandes.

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
| Combat et progression | Contrôler les attaques secondaires de RtDLegends avec DualWielder, l’XP d’Evasion via DodgeShortcut, le cumul des attributs de LivingVillages et les touches F7, F8 et F9. |
| Inventaire et mort | Tester Resurrection et SmartSkills, la récupération d’une tombe avec inventaire plein, puis la reconnexion. Vérifier la disposition Cartur et les favoris AzuAutoStore. |
| Cuisine, fabrication et stockage | Comparer les recettes à ValheimCuisine et RtDOcean. Tester Cartur, AzuAutoStore et AzuCraftyBoxes à deux sur un même coffre. Finaliser le YAML après sélection des conteneurs. |

## Fiches et archives

- [Compagnons et factions](Documentation/Lot-06B-Compagnons.md) ; [Ancient Cult](Documentation/Aventures-Ancient-Cult.md) ; [recette Classic/HD](Documentation/Profils-graphiques.md).
- [Profil d’hébergement vanilla distinct](Documentation/Server-Hosted.md) ; [configuration et sauvegardes](Configurations/README.md).
- [Ancienne feuille de route](Documentation/Archives/ROADMAP-2026-12-22.md) ; [inventaire historique v0.2.0](Modlists/v0.2.0.md) ; [recette du 16 décembre](Tests/2026-12-16.md).
- [État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).
