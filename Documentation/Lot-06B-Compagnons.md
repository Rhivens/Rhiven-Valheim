# Lot 06B — Compagnons et villages indépendants

Décisions du 21 décembre 2026 · RhiValheim · Valheim 1.0.32

**Un seul compagnon recruté par joueur, quel que soit le nombre de boss vaincus.** Quatre joueurs potentiels au lancement, soit quatre compagnons au maximum. Le recrutement répond à une demande du groupe. Le plafond est une règle de campagne dont l’application technique reste à vérifier.

## Essais du 21 décembre — bilan au 22 décembre 2026

[VikingsForHire de Worobeyko](https://valheim.hexium.gg/mods/Worobeyko/VikingsForHire) 1.6.9 retenu en test. Apparitions spontanées et colonie Freeholders de deux maisons et trois habitants observées. Dialogue de recrutement dans les Prairies à 300 pièces. Escouade bloquée à 0/0 avant Eikthyr, même avec les fonds disponibles.

En mode Balanced, deux mesures courtes donnent environ 70 FPS avec six Vikings proches et 69 FPS avec deux. Les scènes diffèrent. La charge à quatre joueurs dispersés reste inconnue.

- Garder `ValheimNpc.dll`, `ValheimNpc.Companions.dll` et `ValheimNpc.Factions.dll` pour le recrutement, les villages indépendants et les camps hostiles.
- Laisser de côté Settlement, Traders et World. Réexaminer World après les mesures de performance. Sans aucun module optionnel, le noyau active tout selon l’auteur.
- Utiliser la même version et les mêmes modules sur le serveur et chaque client. Vérifier la sélection après mise à jour ou import Gale.

## Réglages retenus à comparer au prochain export CFG

- Salaire de 5 pièces, niveau maximal 40, 100 XP par niveau, multiplicateur 1. Vérifier si le salaire s’applique sans Settlement.
- Croissance par niveau visée de 1,5 % en santé et 1 % en dégâts. Plafond visé `MaxHiredPerPlayer = 1`.
- `AutoReviveSeconds = 120` pour les compagnons. Cible `PlayerDownedSeconds = 0` pour laisser Resurrection gérer les joueurs.

## Équilibrage visé

Premier recrutement après Eikthyr, contre paiement. Conserver la progression individuelle, l’équipement fourni par le joueur et la réanimation. Vérifier les possibilités de paiement différé et les interactions avec Resurrection.

## Reprise des tests

1. Vérifier que LivingFactions est désactivé. Conserver LivingVillages, More World Locations et ProceduralRoads. Sur le monde de test, vaincre Eikthyr puis tenter le premier recrutement.
2. Examiner le CFG généré et la synchronisation serveur. Distinguer effectif recruté et escouade active. Si le plafond individuel est impossible à imposer, le signaler au groupe avant validation.
3. Après le deuxième boss, vérifier que le joueur A ne peut pas recruter un second compagnon, même en laissant le premier en attente. Le joueur B doit pouvoir recruter le sien. Refaire le contrôle après reconnexion.
4. Tester les ordres, portails, bateaux, combats et réanimations. Mesurer la charge en mode Balanced près d’un village et en combat via `Measure load` dans `8 - Debug`. Contrôler ensuite `LogOutput.log`, notamment après un changement de zone.

## Motifs des choix précédents

- LivingFactions écarté du profil principal. Chute observée à 30 FPS et 6 384 exceptions dans `ZNetScene.RemoveObjects` pendant le test avec ProceduralRoads. La cause reste indéterminée.
- VikingSettlements écarté après reproduction des bâtiments incomplets. LivingVillages reste sous surveillance pour les avertissements de collision.
