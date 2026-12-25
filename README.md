# RhivenHeim 5.0 — Rhiven-Valheim

Full Overhaul coopératif de Valheim 1.0.32 avec Gale. Une nouvelle campagne pour quatre joueurs potentiels ayant déjà 2 000 à 3 000 heures de jeu : exploration, magie, construction XXL, progression, PNJ, artisanat et immersion. Magie précoce, spécialisations sans classes rigides, difficulté stimulante sans sacs à PV, francisation et versions maîtrisées. Stabilité et cohérence avant quantité. Ne pas modifier le monde vanilla distinct.

## Point de reprise · 25 décembre 2026

**Composition figée : 87 paquets Gale dans le profil HD, 90 plugins BepInEx chargés sans échec.** Configurations finalisées ; monde définitif RhivenHeim5 généré et rechargé, exploration solo HD concluante. Les versions sont dans la [modlist](MODLIST.md), les validations dans le [journal](JOURNAL.md).

**Prochaine étape :** lancement coop avec les amis. Deux profils Gale, Classic et HD, et leurs codes ont été générés. Vérifier l'import propre, la connexion mixte, la synchronisation, les personnages et les permissions admin. Hébergement local depuis le menu du jeu, sans serveur dédié. Aucune validation complète en coop n'est encore acquise.

**Règles de campagne :** recettes débloquées naturellement, constructions payantes, pas de transport de minerais/métaux/lingots à travers les portails (même ceux qui le permettent techniquement). Le groupe accepte ponctuellement des ressources déjà découvertes fournies par l'admin pour les grands chantiers collectifs, afin de limiter le farming redondant sans accélérer la progression. Pas de nouvelle monnaie.

**Monde :** RhivenHeim5, seed `htEF4sU4LC` choisie pour la baie et la base proche du spawn. Le PTR (RhivenPTR, profil Gale distinct, seed différente) sert de laboratoire pour les futures modifications afin de préserver la production. Garder les personnages et sauvegardes séparés.

**Visuels :** Cartur retenu pour l'interface nordique ; SouthsilArmor pour les armures ; Valkyr écarté pour préserver le partage par code. Classic et HD partagent le gameplay ; seul le rendu diffère. Voir la [procédure d'export et d'installation HD](Documentation/Profils-graphiques.md).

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
