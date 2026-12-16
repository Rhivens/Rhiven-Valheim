# Profil Server Hosted — distinct du Full Overhaul

Objectif : permettre à des amis entièrement vanilla de rejoindre une partie hébergée directement dans le jeu (listen server, non dédié). Ne pas appliquer ces exclusions au futur RhiValheim où tous les joueurs auront le pack commun.

| Mod | Décision pour Server |
|---|---|
| AzuAreaRepair 1.1.8 | Désactiver : contrôle indépendant VerifyClient/RPC_PeerInfo et validation version/SHA256 ; rejette les pairs non validés. |
| BuildCameraCHE 1.3.4 | Réactiver selon analyse décompilée : ModRequired=false et ancien VersionHandshake non retrouvé ; test réel nécessaire. Version 1.3.3 était différente. |
| WieldEquipmentWhileSwimming 1.1.4 | Conserver selon analyse ServerSync ; test host nécessaire. |
| VikingsDoSwim 1.4.2 | Conserver provisoirement ; Lock Configuration=Off, Atlantean Crown Recipe=False. Ne pas utiliser la couronne ; les prefabs restent enregistrés. Test host nécessaire. |
| AzuHoverStats 1.1.11 | Conserver, client-side selon documentation. |
| MinimalStatusEffects 1.0.8 | Conserver, patches HUD selon analyse code. |
| PlantEasily 2.3.1 | Conserver, client-side selon documentation. |
| BepInEx / ConfigurationManager | Conserver. |
| Willybach HD / Badger HD Terrain | Validés en partie hébergée avec clients vanilla selon expérience et log. |
| AzuExtendedPlayerInventory | Exclure si envisagé : présence obligatoire, vider les slots additionnels avant désactivation. |

Lock Configuration=Off ne désactive pas ServerSync ni les contrôles indépendants. ModRequired=false ne suffit pas à garantir la compatibilité. Tester avec monde/personnage jetables. Le log récupéré de la corbeille correspondait à la session réussie après désactivation des DLL : quatre plugins graphiques et deux connexions réussies. Il ne prouve pas quel mod avait provoqué le rejet initial ; AzuAreaRepair est un suspect solide par analyse code. Ne pas publier les noms de joueurs ni les logs bruts.

Les conclusions de décompilation sont celles rapportées dans les échanges précédents ; les sources complètes ne sont pas reproduites ici.
