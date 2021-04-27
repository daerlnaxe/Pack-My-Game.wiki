TODO: Dégrossir toute cette partie pour la passer sur les pages du wiki et ne conserver que le travail en cours

# Pack My Game:
### Features

##
- Vérification dès le début de l'état des liens du jeu.
- EBGame et TBGame sont verbatim, EBGame modifie juste les balises nécessaires.
- GamePaths suit les fichiers par défaut
- GamePathsExt conserve en plus la liste des fichiers trouvés, avec leur lien réel.
- La copie vérifie toujours que le répertoire de travail est  bien dans le lien donné, renvoie une erreur managé hors du pack du jeu
- Treeview ... (A compléter)
- Platform: On utilise une classe pour les chemins.
  * Normalement les roms, manuels, musics et vidéos ont une gestion à part et sont considérés comme répertoire spéciaux.
  * Les répertoires spéciaux conservent la structure, on verra pour la suite, LaunchBox utilisant thème vidéo pour le moment on va faire ainsi.
  * Les répertoires spéciaux récupèrent ce qui est laissé en lien dans les balises + ce qui est trouvé en fouillant dans le répertoire plateforme (doublons levés)
- Structure: 
  * A part pour les fichiers roms conserve la structure si nécessaire. 

***

Nouvelle version
- Page principale: correction de l'extraction de plateforme
- Page principale: Launchbox Path & Working path remis avec clic pour ouvrir les dossiers etc...
- Ajout de l'extraction tbgame.xml

### Correctif
- Extraction des liens par défaut (musique, vidéos...) possible sans packer.
- Vérification de l'état des liens d'un ou plusieurs jeux, sans packer.
- L'ajout de fichiers jeux n'impacte pas DPGame.json, c'est juste pour rajouter des fichiers manquants à packer comme les fichiers additionnels précisés dans un fichier .cue.
- Abandon de la sélection de la rom par défaut, pourrait induire un utilisateur en erreur s'il l'utilise sur des données différentes des roms.
- Configuration: ajout du paramétrage possible pour conserver la structure pour chaque catégorie.
- Correctif sur l'extracteur de DPGame, normalement fonctionnel, conserve la structure et respecte le clone copy.
- Modification de la préparation des jeux pour tenir compte du changement de platform qui renvoie les liens exacts du xml
- Modification de la préparation des jeux, fenêtre visuelle indiquant à l'utilisateur l'état de tous les chemins et prise en compte de sa décision.


### TODO:
 - [x] L'annulation de la tâche n'arrête pas la compression zip.
 - [ ] Vérifier que l'annulation de la tâche arrête les copies
 - [ ] Améliorer l'affichage de la progression totale.
 - [ ] Il faut séparer le contrôle des links, null ne casse pas, lien cassé si.
 - [ ] Passer les cases pour la compression sur la page où l'on choisit le level de compression
 - [x] Crash, choisi plateforme + game => configuration => retour à la page => process (crash). Cause: la plateforme n'est plus sélectionnée alors que les jeux si. 
 - [ ] Voir pour la sauvegarde de la configuration pour conserver la machine et les jeux (ou tout lever)


# UnPack My Game:
## Reprise à zéro des Core:
 * Aucun rajout de roms possible, les noms des roms/jeux doivent être spécifiés dans EBGame, TBGame ou bien DPGame.json
 * Id = ID = unique.
 * Les Cores doivent vérifier que la plateforme du jeu et celle de destination sont les mêmes.
   - C'est le cas.
   - Injection via un fichier (fait)
   - Changement du nom de la plateforme pour le jeu
   - Brut ? (pas fan)

## Cores:
 * Les copies sont faites depuis les dossiers en fonction des dossiers désignés.

### Launchbox Core DPG:
 - Injection verbatim.
 - Testé avec une plateforme modifiée
 - [ ] Testé avec une plateforme de base (les données sont dans le dossier LaunchBox)


### Correctif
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

### Todo
 - [ ] General: DPGame maker: changer l'open file dialog par une fenêtre wpf de choix multiple
 - [ ] General: Nouvelle fenêtre de choix de fichier pour permettre une sélection multiple
    * Un menu à gauche
    * Une sélection à droite
    * Gauche agit sur droite.
    * Droite n'agit pas sur gauche, juste indiqué en survol où l'on est.
 - [ ] DPGMaker: Splitter pour faire un new/edit ?
 - [ ] Changement visuel entre les pages pour aider l'utilisateur
 - [ ] Réfléchir si on doit mettre une sécurité sur tous les dossiers à récupérer


récupéré
### Todo:
 - [x] Method to verify if game is already in xml File
 - [x] Ask if you want to remove the previous game before to inject
 - [ ] Rewrite oldest backup file.
 - [ ] Rewrite injection of games to remove serialization for the launchboxadapt part
 - [ ] Window for launchboxadapt add column showing what comes from ebgame, and what is relative to Launchbox Xml File
 - [ ] See to support AlternateName


# Common PMG:
 * Partie commune, dissociée du reste.
 * Divers containers de type Game selon les utilisations (système modulaire)
 * GamePaths sert pour stocker les liens par défaut d'un jeu dans LaunchBox (par exemple les vidéos, les manuels, les musiques... )
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.


### Correctif 
 - XML_Games: Correction sur l'injection de Custom fields.
 - ~~Modification de la collecte des dossiers de plateforme pour tenir compte de la localisation par défaut des fichiers utilisée par LaunchBox~~

***
Abandonné

 * LaunchboxAdapt: change les chemins dans les données des roms, et copie dans les répertoires définis dans les données de l'application LaunchBox installée.
 * LaunchBoxEB: Copie exactement comme c'est écrit dans les données du jeu sauvegardé, crée un fichier au nom de la plateforme si nécessaire. Pas de création d'une machine dans les données de LaunchBox qui normalement doit détecter et en créer une.

 * LauchBoxAdapt:  
   - Platform: on utilise une classe pour les chemins, peut poser problème mais peu de chances de trop évoluer.
   - Sachant qu'on va adapter le nom de la plateforme / les paths divers => EBGame sera utilisé.
   - Retrait du jeu si présence (avec demande, commun)
   - Injection des jeux réalisée par ~~sérialisation~~ (Methode par réflexion utilisant les attributs xml).
      * Les types int? sont passés si c'est null sinon LaunchBox plante.
   - Injection des applications additionnelles réalisée avec XElement.
   - Injection des custom field réalisée avec xelement.
   - On peut envoyer le jeu dans un dossier au nom du jeu (par exemple) lorsqu'on a la fenêtre indiquant les dossiers cibles.

 * LaunchBoxEB:
   - Méthode de dernier secours, LaunchBox recrée la plateforme, il faudra lui changer ses répértoires (utiliser le plugin Sapp-Pas-Root)
   - On passe par une class LBGame basée sur la lecture d'EBGame car il y a définition de tous les chemins dedans (en théorie).
   - Retrait du jeu si présence avec demande (commun avec LaunchBoxAdapt)
   - Injection des jeux utilisant la même méthode que pour LaunchBoxAdapt (reflexion + attributs xml) 
   - Injection des applications additionnelles réalisée avec XElement.
   - Injections des custom field réalisée avec xelement.
  

  - [ ] En profiter pour renommer et dissocier la méthode de sorte d'avoir un retrait de jeu/AdditionnalApp/CustomField
  - [ ] l'injection de plateforme doit inclure une fonction de vérification des paths avant !
 
 * LaunchBoxTB:
  - On va passer sans class avec des injections complètes directement le TB + directement la plateforme.
  - l'utilisateur doit il impérativement être sur de tous les paths ? 
  - Serait il intéressant de créer un système de concordance ? 
  - Une autre solution réside par dissocier l'ajout direct de la machine, en vérifiant qu'elle n'existe pas déjà, puis de laisser faire l'utilisateur qui aura donc le choix entre EB / TB / LaunchboxAdapt.
  - Réfléchir à tout cela car l'utilisation de true backup serait avantageuse pour garantir une copie verbatim.

