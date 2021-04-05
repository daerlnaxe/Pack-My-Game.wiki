# Pack My Game:
### 
- Platform: On utilise une classe pour les chemins.
  * Normalement les roms, manuels, musics et vidéos ont une gestion à part et sont considérés comme répertoire spéciaux.
  * Les répertoires spéciaux conservent la structure, on verra pour la suite, LaunchBox utilisant thème vidéo pour le moment on va faire ainsi.
  * Les répertoires spéciaux récupèrent ce qui est laissé en lien dans les balises + ce qui est trouvé en fouillant dans le répertoire plateforme (doublons levés)
 

### Todo:
 - [x] (Vérifier pour la copie des thèmes vidéos)
 - [x] Il faudrait que la copie spécifique aille regarder le dossier pour voir s'il existe et s'il y a du contenu, PUIS voir dans le dossier de la plateforme. On peut récupérer ainsi beaucoup plus de fichiers au lieu de faire un ou.
 - [x] Il faut mettre un tail pour la liste des fichiers trouvés à la toute fin.
 - [x] Doublon anormal au niveau des clones.

# UnPack My Game:
### Cores:
 * Les copies sont faites depuis les dossiers en fonction des dossiers désignés.

 * LauchBoxAdapt: 
   - Platform: on utilise une classe pour les chemins, peut poser problème mais peu de chances de trop évoluer.
   - Sachant qu'on va adapter le nom de la plateforme / les paths divers => EBGame sera utilisé.
   - Retrait du jeu si présence
   - Injection des jeux réalisée par sérialisation.
   - Injection des applications additionnelles réalisée avec XElement.
   - Injection des custom field réalisée avec xelement.

 - [ ] Réfléchir pour LaunchBoxAdapt si on continue de copier à la racine ou bien si on met les jeux dans un dossier portant le nom du jeu (plutôt séduit par l'option 2) 

# LaunchBox XML:
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.
