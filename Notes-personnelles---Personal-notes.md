# Pack My Game:

## Notes
- Vérification dès le début de l'état des liens du jeu.
- EBGame et TBGame sont verbatim, EBGame modifie juste les balises nécessaires.
- GamePaths suit les fichiers par défaut
- GameDataCont conserve en plus la liste des fichiers trouvés, avec leur lien réel.
- Treeview représente la structure du dossier de travail
- Platform: On utilise une classe pour les chemins.
  * Les paths ne sont pas modifiés 
  * Normalement les roms, manuels, musics et vidéos ont une gestion à part et sont considérés comme répertoire spéciaux.
  * Les répertoires spéciaux conservent la structure, on verra pour la suite, LaunchBox utilisant thème vidéo pour le moment on va faire ainsi.
  * Les répertoires spéciaux récupèrent ce qui est laissé en lien dans les balises + ce qui est trouvé en fouillant dans le répertoire plateforme (doublons levés)
- Structure: 
  * A part pour les vidéos (rapport avec ThemeVideo) on peut configurer si on conserve la structure. 

### Work In Progress:
 - Ajout d'une fonction pour extraire un NPBackup.
 - BugFix: launchbox null;
 - Config: Abandon de l'ancien système pour un système local en json.
 - Bugfix: Language selection
 - The platforms are ordered by Name.
 - Bugfix: The platforms are refreshed after submit a new configuration (conserve en mémoire la plateforme sélectionnée)
 - Reload platforms (keep platform selected and games)
 - Icone
 - Liens relatifs
 - RAZ liste de jeux, jeux sélectionnés, plateforme quand on change sauvegarde en configuration
 - Bugfix: Cheat code path null for launchbox core.
 - Bugfix : Max Level of zip compression was wrong, set to 9 instead of 10.
 - Bugfix : Max level for 7zip compression was wrong
 - Bugfix : level compression scale works for both now.

### TODO:
 - [x] Passer la configuration en liens relatifs
 - [x] Générer un NPGame par le menu contextuel
 - [x] Arranger les plateformes par nom
 - [x] Prévoir un bouton reload du fichier des plateformes, utile quand on modifie sous LaunchBox le nom d'une plateforme, en même temps.
 - [x] Bug, quand on spécifie LaunchBox dans la partie configuration il n'y a pas de mise à jour de l'UI
 - [x] Garder la sauvegarde quand on bouge de répertoire, config local semble le mieux adapté. Voir selon pour conserver le lien vers LaunchBox en relative plutôt.
 - [x] L'annulation de la tâche n'arrête pas la compression zip.
 - [x] Vérifier que l'annulation de la tâche arrête les copies
 - [ ] Améliorer l'affichage de la progression totale.
 - [x] Passer les cases pour la compression sur la page où l'on choisit le level de compression
 - [x] Crash, choisi plateforme + game => configuration => retour à la page => process (crash). Cause: la plateforme n'est plus sélectionnée alors que les jeux si. 
 - [ ] Voir pour la sauvegarde de la configuration pour conserver la machine et les jeux (ou tout lever)

***

# UnPack My Game:
## Notes:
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
 - Testé avec une plateforme de base (les données sont dans le dossier LaunchBox)
 - Testé avec le dossier cheat code mauvais - Fonctionne

### Correctif
 - Mise en place de sécurités pour la copie, vérifie qu'un dossier existe avant de récupérer les fichiers (au cas où l'utilisateur décide de poursuivre en dépit des mises en garde) 
 - Copie, sur le core si la copie n'est pas possible arrête l'injection du jeu.
 - Regroupement des modes folder et files pour le core
 - Mise en place de l'extraction 7zip (à tester)
 - Mise en place de l'injection directe (sans copie de jeux)
 - Détachement de la fonction d'injection pour permettre d'injecter uniquement, la fonction inject ancienne est renommée en export pour mieux correspondre.
 - Le mode d'injection est possible en folder ou archive
 - Bugfix: Sécurité pour empêcher un bug quand on ne choisit pas de fichier platform à injecter.
 - Système de configuration changé pour un système local json.
 - Modification du répertoire du travail
 - Liens relatifs
 - Titre plus numéro de version
 - Platform follow the platform entered in DPGame.json
 - Bugfix: prepare gdc, default value with string.empty was taken as real file.

### Todo
 - [x] Afficher sur la page de garde le dossier temporaire
 - [x] Afficher sur la page de garde le dossier vers LaunchBox.
 - [x] Passer en liens relatifs
 - [x] Changer le système de configuration
 - [x] Bug quand on appuie sur escape pour sortir de l'injection de plateforme
 - [ ] Editer le fichier xml pour changer la plateforme ? 
 - [ ] Check des droits des dossiers
 - [ ] Signaler quand l'écriture échoue
    * ok pour depackage
 - [ ] Changer le dossier temporaire
 - [x] Permettre de n'injecter que les données sans copie des fichiers.
 - [ ] General: DPGame maker: changer l'open file dialog par une fenêtre wpf de choix multiple
 - [ ] General: Nouvelle fenêtre de choix de fichier pour permettre une sélection multiple
    * Un menu à gauche
    * Une sélection à droite
    * Gauche agit sur droite.
    * Droite n'agit pas sur gauche, juste indiqué en survol où l'on est.
 - [ ] DPGMaker: Splitter pour faire un new/edit ?
 - [ ] Changement visuel entre les pages pour aider l'utilisateur


# Common PMG:
 * Partie commune, dissociée du reste.
 * Divers containers de type Game selon les utilisations (système modulaire)
 * GamePaths sert pour stocker les liens par défaut d'un jeu dans LaunchBox (par exemple les vidéos, les manuels, les musiques... )
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.


### Correctif 
 - XML_Games: Correction sur l'injection de Custom fields.
 - ~~Modification de la collecte des dossiers de plateforme pour tenir compte de la localisation par défaut des fichiers utilisée par LaunchBox~~
 - Icone
 - Rajout de l'interface IConfiguration, socle commun pour les fichiers de configuration
***


