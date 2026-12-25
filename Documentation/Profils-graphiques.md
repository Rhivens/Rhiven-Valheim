# RhivenHeim 5.0 — Deux profils graphiques pour la coopération

Finalisés les 24–25 décembre 2026 ; les deux codes Gale ont été générés. Connexion mixte et réimport propre restant à confirmer.

## Profils

- **RhivenHeim 5.0 Classic** : même socle gameplay que HD, les paquets Willybachs_HD_Seasonality 3.5.6 et RtDBiomes_HDValheim_Compatibility_Patch 1.2.0 sont désactivés. Seasonality conserve `Texture folder = Default`, sans bundle HD. Utiliser une installation Steam sans textures HD manuelles.
- **RhivenHeim 5.0 HD** : les 87 paquets de la [modlist](../MODLIST.md), les compléments HD activés et `Texture folder = WillybachHD`. Willybach HD de base (et les composants graphiques associés utilisés par l'hôte) est à installer séparément dans Valheim Steam par les joueurs qui souhaitent ce rendu. Vérifier les versions et les ressources au démarrage.
- Les mods gameplay et leurs versions restent communs ; WeatherOverhaul et Seasonality sont conservés. Wire's Shadows peut être adapté aux capacités du PC. VPO est différé.
- Vérifier les fichiers présents directement dans Steam : changer de profil Gale ne garantit pas leur isolation. Le réglage Texture folder doit rester adapté au client ; vérifier ce point après connexion, notamment si ServerSync intervient.

## Export Gale : éviter le 502

Incident confirmé le 25/12 : un export ZIP de 1,16 Go, dont 1,15 Go pour `BepInEx/config/Seasonality/willybachhd.bundle`, faisait échouer l'export du code.

1. Classic : mettre hors du profil (ou archiver) `willybachhd.bundle` et `willybachhd.manifest` résiduels. Garder Default et Tweaks, régler Texture folder sur Default.
2. HD : garder ces fichiers installés et Texture folder sur WillybachHD. Dans les paramètres du profil Gale, **Exported config files → Configure**, décocher les fichiers `willybachhd.bundle` et `willybachhd.manifest` ; valider avec **Done**. Le paquet HD devrait les fournir lors de son installation (vérifier dans un profil vierge).
3. Dans les deux profils, exclure de l'export le CFG privé de ServerCharacters tout en conservant le mod lui-même. Ne partager aucune clé, sauvegarde, donnée de joueur ou log. Vérifier les fichiers inclus et la taille.
4. Exporter un code pour chaque profil. En cas de panne réseau réelle, l'export de profil en fichier reste possible. Ne pas modifier la modlist pour un 502.

Les deux codes ont été obtenus après correction ; ils restent transmis aux joueurs en privé. [Documentation Willybach](https://thunderstore.io/c/valheim/p/Willybach/Willybachs_HD_Seasonality/v/3.5.6/) · [Changelog Gale (export sélectif)](https://github.com/Kesomannen/gale/blob/master/CHANGELOG.md).

## Contrôles lors du lancement

1. Importer les codes dans des profils propres ; contrôler les versions, les paramètres, les textures et la présence du bundle HD.
2. Connecter les joueurs Classic et HD au même monde ; comparer journaux et paramètres effectifs. Vérifier que ServerCharacters, la carte partagée et l'accès admin fonctionnent.
3. Visiter ensemble un village et une forêt RtDBiomes, tester saison, combat, portail, coffres et reconnexion.
4. Si un écart survient, reproduire sur RhivenPTR avant toute modification en production. Conserver les vérifications de version serveur.
