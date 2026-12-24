# RhivenHeim 5.0 — Rhiven-Valheim

Full Overhaul coopératif de Valheim 1.0.32 avec Gale. Une nouvelle campagne pour quatre joueurs potentiels ayant déjà 2 000 à 3 000 heures de jeu : exploration, magie, construction XXL, progression, PNJ, artisanat et immersion. Magie précoce, spécialisations sans classes rigides, difficulté stimulante sans sacs à PV, francisation et versions maîtrisées. Stabilité et cohérence avant quantité. Ne pas modifier le monde vanilla distinct.

## Point de reprise · 24 décembre 2026

**Composition figée : 86 paquets Gale, 89 plugins BepInEx.** Profil RhivenHeim 5.0 créé par duplication du profil de référence. Les tests de génération puis de rechargement de RhivenBeta ont réussi ; la deuxième seed a également été générée sans nouvel incident bloquant. Les versions exactes des paquets se trouvent dans la [modlist](MODLIST.md). Le [journal](JOURNAL.md) distingue les essais effectués et les validations restantes.

**Prochaine étape :** terminer le nettoyage des résidus, examiner CFG/YAML/JSON par lots (génération, gameplay, coopération, stockage, interface et performances), tester la coopération sur un monde provisoire, puis générer le monde final et partager le profil Gale. Partie hébergée par le joueur hôte depuis le menu du jeu, sans serveur dédié. ValheimAdminForge reste sous surveillance. Aucune validation complète en coop n'est encore acquise.

**Règles de campagne :** recettes débloquées naturellement, constructions payantes, pas de transport de minerais/métaux/lingots à travers les portails (même ceux qui le permettent techniquement). Le groupe accepte ponctuellement des ressources déjà découvertes fournies par l'admin pour les grands chantiers collectifs, afin de limiter le farming redondant sans accélérer la progression. Pas de nouvelle monnaie.

**Monde :** seed définitive retenue `htEF4sU4LC` (RhivenBeta02), pour son emplacement de base proche du spawn et sa baie. Premier choix `ZtgnXdEbzw` écarté après comparaison sur le terrain. Figer les paramètres de génération avant la création définitive ; conserver les mondes/PJ de reconnaissance séparés afin de ne pas transmettre une carte dévoilée. Lancer la campagne après vérification, avec le code Gale exporté et contrôlé dans un profil propre.

**Visuels :** Cartur retenu pour l'interface nordique ; SouthsilArmor pour le choix d'armures ; Valkyr écarté afin de préserver une installation simple par code Gale. Profil Classic et HD : même contenu gameplay, après vérification des modules graphiques facultatifs et de la compatibilité réseau.

## Les cinq fichiers de référence

| Fichier | Ce qu’on y trouve |
|---|---|
| [README](README.md) | Tableau de bord, objectifs et prochaine étape |
| [MODLIST](MODLIST.md) | Mods réellement présents, versions, état de validation |
| [CANDIDATS](CANDIDATS.md) | Pistes à étudier, retenues pour test, en réserve ou écartées |
| [JOURNAL](JOURNAL.md) | Historiques des tests, résultats, incidents et contrôles |
| [CHANGELOG](CHANGELOG.md) | Ajouts effectifs, retraits et décisions retenues |

## Méthode

Comparer à la modlist avant de sélectionner un lot ; vérifier Hexium/Gale, les dépendances et la compatibilité. Tester par lots sur une copie du monde, analyser le log, exporter le profil, puis consigner les décisions. Ne pas mettre à jour globalement pendant une campagne. Chercher des nouveautés au lieu de reproduire mécaniquement RhivenLast 3.0 (75 paquets historiques). Classic et HD doivent partager les mêmes versions et le même contenu gameplay ; seuls les visuels restent facultatifs.

Les [fiches techniques](Documentation/) et [archives](Modlists/) restent disponibles depuis les documents correspondants. [Configuration et sauvegardes](Configurations/README.md). [État complet avant réorganisation du 22 décembre 2026](https://github.com/Rhivens/Rhiven-Valheim/tree/2a0e937fedbf820d8022b817a6213d8e82acc2c0).

Aucun binaire tiers, sauvegarde de monde, identifiant de joueur ou journal brut n’est distribué.
