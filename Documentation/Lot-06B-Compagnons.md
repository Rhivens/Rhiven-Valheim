# Lot 06B — Compagnons et villages indépendants

Décisions du 21 décembre 2026 · RhiValheim · Valheim 1.0.32

**Un seul compagnon recruté par joueur, quel que soit le nombre de boss vaincus.** À quatre ou cinq joueurs, cela représente au maximum quatre ou cinq compagnons. Le recrutement répond à une demande du groupe. Le plafond est une règle de campagne dont l’application technique reste à vérifier.

## Choix pour le prochain essai

Tester [VikingsForHire de Worobeyko](https://valheim.hexium.gg/mods/Worobeyko/VikingsForHire) sur un profil de test. Installation et validation en jeu encore à faire. Relever la version réellement proposée dans Gale.

- Garder `ValheimNpc.dll`, `ValheimNpc.Companions.dll` et `ValheimNpc.Factions.dll` pour le recrutement, les villages indépendants et les camps hostiles.
- Laisser de côté Settlement, Traders et World. Réexaminer World après les mesures de performance. Sans aucun module optionnel, le noyau active tout selon l’auteur.
- Utiliser la même version et les mêmes modules sur le serveur et chaque client. Vérifier la sélection après mise à jour ou import Gale.

## Équilibrage visé

Premier recrutement après Eikthyr, contre paiement. Conserver la progression individuelle, l’équipement fourni par le joueur et la réanimation. Vérifier les possibilités de paiement différé et les interactions avec Resurrection.

## Reprise des tests

1. Vérifier que LivingFactions est désactivé. Conserver LivingVillages, More World Locations et ProceduralRoads. Sur un monde de test distinct, relever les FPS et les erreurs avant d’ajouter VikingsForHire.
2. Examiner le CFG généré et la synchronisation serveur. Distinguer effectif recruté et escouade active. Si le plafond individuel est impossible à imposer, le signaler au groupe avant validation.
3. Après le deuxième boss, vérifier que le joueur A ne peut pas recruter un second compagnon, même en laissant le premier en attente. Le joueur B doit pouvoir recruter le sien. Refaire le contrôle après reconnexion.
4. Tester les ordres, portails, bateaux, combats et réanimations. Mesurer la charge en mode Balanced près d’un village et en combat via `Measure load` dans `8 - Debug`. Contrôler ensuite `LogOutput.log`, notamment après un changement de zone.

## Motifs des choix précédents

- LivingFactions écarté du profil principal. Chute observée à 30 FPS et 6 384 exceptions dans `ZNetScene.RemoveObjects` pendant le test avec ProceduralRoads. La cause reste indéterminée.
- VikingSettlements écarté après reproduction des bâtiments incomplets. LivingVillages reste sous surveillance pour les avertissements de collision.
