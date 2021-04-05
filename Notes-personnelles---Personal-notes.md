# Pack My Game:
### 
- Platform: On utilise une classe pour les chemins.
  * Normalement les roms, manuels, musics et vidéos ont une gestion à part et sont considérés comme répertoire spéciaux.
  * Les répertoires spéciaux conservent la structure, on verra pour la suite, LaunchBox utilisant thème vidéo pour le moment on va faire ainsi.
  * Les répertoires spéciaux récupèrent ce qui est laissé en lien dans les balises + ce qui est trouvé en fouillant dans le répertoire plateforme (doublons levés)
- Structure: 
  * A part pour les fichiers roms conserve la structure si nécessaire. 


# UnPack My Game:
### Cores:
 * Les copies sont faites depuis les dossiers en fonction des dossiers désignés.
 * LaunchboxAdapt: change les chemins dans les données des roms, et copie dans les répertoires définis dans les données de l'application LaunchBox installée.
 * LaunchBoxEB: Copie exactement comme c'est écrit dans les données du jeu sauvegardé, crée un fichier au nom de la plateforme si nécessaire. Pas de création d'une machine dans les données de LaunchBox qui normalement doit détecter et en créer une.

 * LauchBoxAdapt:  
   - Platform: on utilise une classe pour les chemins, peut poser problème mais peu de chances de trop évoluer.
   - Sachant qu'on va adapter le nom de la plateforme / les paths divers => EBGame sera utilisé.
   - Retrait du jeu si présence
   - Injection des jeux réalisée par sérialisation.
   - Injection des applications additionnelles réalisée avec XElement.
   - Injection des custom field réalisée avec xelement.
 * LaunchBoxEB:

 - [ ] Réfléchir pour LaunchBoxAdapt si on continue de copier à la racine ou bien si on met les jeux dans un dossier portant le nom du jeu (plutôt séduit par l'option 2) 


# LaunchBox XML:
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.
