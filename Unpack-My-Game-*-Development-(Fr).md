
### Versions
## Unpack My Game: Alpha 1.0.1.1 (28/04/2021)
 - General: Debug activé sur le mode numéro 2.
 - General: Log mis en place.
 - General: "Enlever un dossier" sur la page dpgmaker de LaunchBox.
 - DPGCore: backup du fichier concernant la machine
 - GamePaths : Utilise un xelement plutôt que LBGame;
 - Test pour vérifier si le chemin de launchbox est valable.
 - Bug sur les CheatCodes lors de l'examen du dossier 
 - Correctif fenêtre de configuration au sujet de la sauvegarde des paramètres.
 - Ajout dans la fenêtre de configuration d'un bouton pour réinitialiser les sous-dossiers en fonction de la sauvegarde.
 - Mise en place d'un système de vérification de la structure avant le travail.
     * Possibilité de récupérer le bon dossier sur la partie jeux
     * Sauvegarde dans les dossiers par défaut
     * Sécurité pour ne pas sortir du dossier de travail
     * Affichage d'une fenêtre récapitulant l'état de la structure
     * Via TBGame ou EBgame, les applications sont traitées différemment des manuels, videos... si le chemin indiqué ne correspond pas on remplace par le fichier trouvé localement qui a le même nom. J'aurais aimé différemment mais ça passe par calculer les sommes des fichiers, vérifier, c'est trop long sachant que de toute façon une fois injecté l'utilisateur peut modifier.
 - Quelques correctifs sur la bibliothèque de fenêtre externe.
 - Bug fix sur la lecture DPGame, écriture à faire.
 - Correctif du modèle d'injection de dossiers, mise en place des fonctions remove.
 - Retrait de la fonction permettant la selection de la rom par défaut, la structure XML de Launchbox pourrait amener des problèmes.
 - Retrait du ".\" pour les chemins à la racine de LaunchBox
 - Modification de l'assign target pour tenir compte du fait que la plateforme n'est plus renvoyée avec des dossiers modifiés, mais avec les dossiers relatifs.
 - Prise en compte de l'option pour ne pas injecter les custom fields.

## Unpack My Game (Alpha) 1.0.1.0:
   - Réécriture du programme pour utiliser DPGame.json (cela trace les fichiers par défaut + l'application par défaut et les applications additionnelles).
   - Depacking va extracter TOUS les jeux avent de commencer à copier et injecter, si vous utilisez le programme avec plusieurs jeux vous pouvez partir jusqu'à ce que cette partie soit terminée.
   - L'algorithme est séparé en modules pour permettre à l'utilisateur de continuer si quelque chose se passe mal.
   - Possibilité de créer le DPGame.Json si nécessaire, durant l'injection, mais également via une partie dédiée. Vous pouvez le faire avec zip/sevenzip/dossiers, j'ai fait celà car les gens qui ont utilisé Pack My Game n'auront pas le DPGame.Json. Vous pouvez faire un nouveau, vous pouvez en faire un basé sur la lecture de EBGame.xml ou TBGame.xml, il va chercher les fichiers par défaut. 
   - Nouveau Core pour Launchbox, utilise DPGame.Json pour injecter des jeux avec le nouveau chemin nécessaire, il utilisera les chemins de LaunchBox.
   - Sauvegarfe des fichiers platforms.xml + "machine".xml dans le dossier "Backup", vous avez 100 copies possibles avant qu'il ne bloque sur la version  00.xml  
   - Vous pouvez injecter une machine en utilisant un fichier xml (voir pack my game pour avoir ce fichier).
   - J'ai besoin de finir la partie faite pour signaler la progression à l'utilisateur + log.
