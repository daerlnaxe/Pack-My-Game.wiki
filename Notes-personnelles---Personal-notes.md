# Pack My Game:

## Protocole de tests (17/05/2021)
- Test with a rooted game: perfect
- Test with a game using relative links with the structure like (x:\Main Folder\[categ]\[System Name]): perfect
- Test sur collection personnelle (en cours)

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
- Bugfix: PackMeRes encountered an error when cheat folder was not set. Security to check if folder exists before.
- Bugfix: several
- Translation core implanted.
- Old translation system removed
- Bugfix: packmeres, starting folder stayed in relative link if provider gave a relative link; conversion in hardlink now.
- ArchiveName follow directory name, there was an error before.
- Window signal if archive exists and give choice to trash or delete, destination
- Mise en place d'un système avec plusieurs possibilités de recherche de noms de fichier, mode strict.
- Modifications des algorithmes de recherche de fichier
- Sécurités pour la recherche sur les dossier d'images (sécurité sur le path, sécurité sur le répertoire)
- Sécurités pour predict (sécurité sur le path, sécurité pour le répertoire)
- Retrait de la méthode servant d'interface avec predict pour récupérer les cheats codes.
- Tout media dont le nom comporte la clé ID du jeu est récupéré
- Feature: New window to preview files before to copy with research
- Bugfix: PackMeRes, open tmp folder could not open the directory because of a comma in the path.
- Bugfix: PackMeRes, open cheat code with the embedded editor.
- Feature: PackMePrev support windows
- Feature: 3 Gestures to control research.


### TODO:

 - [ ] Améliorer l'affichage de la progression totale.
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

### Correctif & Features
- Nouveau module de traduction (json)
- Bugfixes: several removed, injection available

### Todo
 - [ ] Vérifier que les librairies sont toutes disponibles sur github.
 - [ ] Check des droits des dossiers
 - [ ] Signaler quand l'écriture échoue
    * ok pour depackage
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


