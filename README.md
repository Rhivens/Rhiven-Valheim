# RhiValheim — Rhiven-Valheim

Full Overhaul coopératif de Valheim 1.0.32 avec Gale. Une nouvelle campagne pour quatre joueurs potentiels ayant déjà 2 000 à 3 000 heures de jeu : exploration, magie, construction XXL, progression, PNJ, artisanat et immersion. Magie précoce, spécialisations sans classes rigides, difficulté stimulante sans sacs à PV, francisation et versions maîtrisées. Stabilité et cohérence avant quantité. Ne pas modifier le monde vanilla actuel (Mistlands).

## Point de reprise · 23 décembre 2026 (11 h 44)

**Lots 07B à 08G parcourus.** Dernier journal : 83 plugins BepInEx chargés, aucun échec de chargement, une exception VariaChestFocus à la fermeture. FineWoodFurnitures vient de remplacer DarkWoodFurnitures par correction de sélection ; prochain lancement à vérifier. Sailing et BetterBuildMenu retirés, AAABuildMenu retenu. [Inventaire actuel](MODLIST.md) et [journal des tests](JOURNAL.md).

**Prochain lot : inventaire et interface**, puis contrôles des candidats restants, performances, configuration et tests coop Classic/HD. Partie hébergée par le joueur hôte depuis le menu du jeu, sans serveur dédié. ValheimAdminForge reste sous surveillance.

**Règles de campagne :** recettes débloquées naturellement, constructions payantes, pas de transport de minerais/métaux/lingots à travers les portails (même ceux qui le permettent techniquement). Le groupe accepte ponctuellement des ressources déjà découvertes fournies par l'admin pour les grands chantiers collectifs, afin de limiter le farming redondant sans accélérer la progression. Pas de nouvelle monnaie.

**Monde :** figer mods et configurations après validation, prévisualiser les seeds, générer un monde jetable pour inspection en GodMode, puis recréer le monde définitif avec la même seed avant distribution du profil Gale. Seeds retenues pour repérage : `ZtgnXdEbzw`, `htEF4sU4LC`, `rPRFDQDA8Q`, `EQ3`, `tSEBJQYhef` (ordre de préférence provisoire). Grande île de départ, terrain relativement plat et baie assez vaste pour un port.

## Les cinq fichiers de référence

| Fichier | Ce qu’on y trouve |
|---|---|
| [README](README.md) | Tableau de bord, objectifs et prochaine étape |
| [MODLIST](MODLIST.md) | Mods réellement présents, versions, état de validation |
| [CANDIDATS](CANDIDATS.md) | Pistes à étudier, retenues pour test, en réserve ou écartées |
| [JOURNAL](JOURNAL.md) | Historiques des tests, résultats, incidents et contrôles |
| [CHANGELOG](CHANGELOG.md) | Ajouts effectifs, retraits et décisions retenues |

## Méthode

Comparer à la modlist avant de sélectionner un lot ; vérifier Hexium/Gale, les dépendances et la compatibilité. Tester par lots sur une copie du monde, analyser le log, exporter le profil, puis consigner les décisions. Ne pas mettre à jour globalement pendant une campagne. Chercher des nouveautés au lieu de reproduire mécaniquement RhivenLast 3.0 (75 paquets historiques). Classic et HD ont les mêmes versions et le même contenu ; seuls les visuels restent facultatifs.

Les [fiches techniques](Documentation/) et [archives](Modlists/) restent disponibles depuis les documents correspondants. [Configuration et sauvegardes](Configurations/README.md). [État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).

Aucun binaire tiers, sauvegarde de monde, identifiant de joueur ou journal brut n’est distribué.
