# Pack My Game:
### 
- Platform: On utilise une classe pour les chemins.
  * Normalement les roms, manuels, musics et vidéos ont une gestion à part et sont considérés comme répertoire spéciaux. 

### Todo:
 - [ ] (Vérifier pour la copie des thèmes vidéos)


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



# LaunchBox XML:
 * Sachant que les balises peuvent être parfois modifiées on va rester sur un système basé sur un switch car ça permet plus de souplesse, entre les anciennes sauvegardes et les nouvelles.
