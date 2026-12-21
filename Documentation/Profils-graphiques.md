# RhiValheim — Deux profils graphiques pour un serveur

Décision du 21 décembre 2026. La connexion simultanée reste à valider en jeu.

## Distribution proposée

- **Classique** constitue le profil de référence à partager dans Gale. Garder les textures et le ciel d’origine, sans Willybach HD, ValheimHDTerrain, correctif HD RtDBiomes, Willybachs HD Seasonality ni WeatherOverhaul. Les contenus communs comme RtDBiomes ajoutent toujours leurs propres modèles.
- **HD** dérive de Classique. Ajouter les textures et le terrain HD, le correctif RtDBiomes et WeatherOverhaul côté client, en vérifiant chaque ajout. Tester les textures HD saisonnières séparément.
- Conserver les mêmes versions des mods de contenu et de leurs dépendances sur les deux profils. Respecter les exigences de chaque mod sur le serveur et reproduire les mêmes modules réseau, notamment pour VikingsForHire si retenu.
- Garder Seasonality commun. Le réglage Texture Folder apparaissait synchronisé avec le serveur dans la configuration testée. Commencer avec Default et vérifier le rendu des deux clients avant de tester WillybachHD. Écarter le complément saisonnier HD si son absence chez un joueur compromet son rendu ou sa connexion.
- Vérifier les fichiers installés directement dans le répertoire Steam de Valheim. Un changement de profil Gale ne garantit pas leur isolation. Tester l’import Classique sur une installation sans fichiers HD manuels.
- Évaluer ValheimPerformanceOptimizations séparément, après validation des deux profils.

## Test de réception

1. Sur un monde de test, connecter deux clients Classique, puis remplacer un seul client par HD. Garder le serveur et le monde inchangés.
2. Comparer les versions et les journaux côté serveur et clients. Vérifier les réglages effectifs après connexion.
3. Visiter ensemble un village et une forêt RtDBiomes, tester le changement de saison, le combat, le portail et la reconnexion. Vérifier la visibilité réciproque, les textures et les inventaires.
4. Si un écart apparaît, réintroduire les ajouts HD un par un depuis la base Classique. Conserver les contrôles de version du serveur.
