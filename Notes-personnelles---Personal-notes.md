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
   - Retrait du jeu si présence (avec demande, commun)
   - Injection des jeux réalisée par ~~sérialisation~~ (Methode par réflexion utilisant les contrats xml).
      * Les types int? sont passés si c'est null sinon LaunchBox plante.
   - Injection des applications additionnelles réalisée avec XElement.
   - Injection des custom field réalisée avec xelement.
   - On peut envoyer le jeu dans un dossier au nom du jeu (par exemple) lorsqu'on a la fenêtre indiquant les dossiers cibles.

 * LaunchBoxEB:
   - On passe par une class LBGame basée sur la lecture d'EBGame car il y a définition de tous les chemins dedans (en théorie).
   - Retrait du jeu si présence avec demande (commun avec LaunchBoxAdapt)
    

  - [ ] En profiter pour renommer et dissocier la méthode de sorte d'avoir un retrait de jeu/AdditionnalApp/CustomField
  - [ ] Très probable que depuis les dernières modifications de l'xml il faille lire en plusieurs fois les addapp et les custom field.
  - [ ] Très probable que depuis les dernières modifications de l'xml il faille injecter en plusieurs fois pour les addapp et les custom field.
  - [ ] Vérifier si le fichier de platform cible n'est pas déjà présent et selon le sauvegarder.
 
 * LaunchBoxTB:
  - On va passer sans class avec des injections complètes directement le TB + directement la plateforme.
  - l'utilisateur doit il impérativement être sur de tous les paths ? 
  - Serait il intéressant de créer un système de concordance ? 
  - Une autre solution réside par dissocier l'ajout direct de la machine, en vérifiant qu'elle n'existe pas déjà, puis de laisser faire l'utilisateur qui aura donc le choix entre EB / TB / LaunchboxAdapt.
  - Réfléchir à tout cela car l'utilisation de true backup serait avantageuse pour garantir une copie verbatim.


# LaunchBox XML:
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.
