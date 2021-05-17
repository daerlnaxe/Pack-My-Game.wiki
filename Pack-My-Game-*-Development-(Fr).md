## Versions:
### 17/05/2021 PackMyGame: Beta 2.0.2.0
- Bugfix: PackMeRes rencontrait une erreur quanf un dossier de cheats n'était pas enregistré. Sécurité pour vérifier que le dossier existe avant.
- Bugfix: Plusieurs...
- Module de traduction implanté: basé en json.
- Anciens système de traduction enlevé.
- Bugfix: packmeres, dossier de démarrage était resté en lien relatif, si la plateforme donnait un lien relatif; conversion en hardlink maintenant.
- ArchiveName suit le nom du dossier, il y avait une erreur avant.
- Window signale si l'archive existe et donne le choix de jeter à la poubelle ou effacer, l'ancienne archive.
- Mise en place d'un système avec plusieurs possibilités de recherche de noms de fichier, mode strict.
- Modifications des algorithmes de recherche de fichier
- Sécurités pour la recherche sur les dossier d'images (sécurité sur le path, sécurité sur le répertoire)
- Sécurités pour predict (sécurité sur le path, sécurité pour le répertoire)
- Retrait de la méthode servant d'interface avec predict pour récupérer les cheats codes.
- Tout media dont le nom comporte la clé ID du jeu est récupéré
- Feature: Nouvelle fenêtre pour prévisualiser les fichiers avant la copie. Dispose d'une recherche intégrée (PackMePrev)
- Bugfix: PackMeRes, l'ouverture du dossier temporaire pouvait ne pas fonctionner si le chemain avait une virgule dans sa structure.
- Bugfix: PackMeRes, ouvrir les cheats codes avec l'éditeur intégré.
- Feature: PackMePrev support des images.
- Feature: 3 Gestures pour contrôler la recherche


### 11/05/2021 PackMyGame: Beta 2.0.1.1
- Nouveau system de liens relatifs.
- Bugfix: A la fin enlève les jeux packés de la liste de jeux disponibles.
- Bugfix: A la fin, vide les jeux sélectionnés.

### 11/05/2021 PackMyGame: Beta 2.0.1.0
 - Ajout une méthod pour extraire un NBGame (données xml modifiées avec seulement les noms de fichier).
 - BugFix: LaunchBox null.
 - Config: L'ancien système de paramètres est arrêté, au profit d'un nouveau système local basé sur json.
 - Bugfix: Sélection de la langue.
 - Les platformes sont ordonnées par nom.
 - Bugfix: Les platformes sont rafraichies après avoir soumis une nouvelle configuration (conserve en mémoire la plateforme sélectionnée)
 - Reload platformes (garde la plateforme sélectionnée en mémoire)
 - Icone
 - Paths pour LaunchBox et Working Folder sont stockés en relatif.
 - Reset pour les jeux games et la plateforme quand le chemin LaunchBox est modifié.
 - Bugfix: Chemin des cheat codes null, dans le core launchbox.
 - Bugfix : Max Level pour la compression zip était mauvais, mis à 9 au lieu de 10.
 - Bugfix : Max level pour la compression 7zip compression était mauvais, mis à 5 au lieu de 6.
 - Bugfix : Le niveau de compression est opérationnel pour les deux.


### 28/04/2021 PackMyGame: Alpha 2.0.0.5
 - Extraction des liens par défaut (musique, vidéos...) possible sans packer.
 - Vérification de l'état des liens d'un ou plusieurs jeux, sans packer.
 - L'ajout de fichiers jeux n'impacte pas DPGame.json, c'est juste pour rajouter des fichiers manquants à packer comme les fichiers additionnels précisés dans un fichier .cue.
 - Abandon de la sélection de la rom par défaut, pourrait induire un utilisateur en erreur s'il l'utilise sur des données différentes des roms.
 - Modification de la préparation des jeux pour tenir compte du changement de platform qui renvoie les liens exacts du xml
 - Modification de la préparation des jeux, fenêtre visuelle indiquant à l'utilisateur l'état de tous les chemins et prise en compte de sa décision.
 - Configuration: Les options de compression ont été ramenées au niveau de compression.
 - ~~Configuration: ajout du paramétrage possible pour conserver la structure pour chaque catégorie.~~
 - Configuration: ajout du paramétrage possible, pour conserver la structure pour les jeux/cheats/manuels/musiques
 - Configuration: Ajout des options pour régler la structure.
 - Correctif sur l'extracteur de DPGame, normalement fonctionnel, conserve la structure et respecte le clone copy.
 - Correctif sur un bug qui arrivait quand on passait sur la configuration et qu'on revenait sur la page avec un jeu sélectionné, puis qu'on lançait "process".

### 21/04/2021 
 * Common PMG (Alpha)1.0.0.1:
   - Library commune entre les programmes.
   - Work In Progress (quelques bugs à enlever) et quelques ajouts de pack et unpack.

 * Pack_My_Game (Alpha) 2.0.0.2:  
   - Beaucoup de changements autours d'un nouveau fichier qui sera utilisé entre pack et unpack: DPGame.json.
   - Possibilité de seulement écrire le DPGame.json depuis PackMyGame
   - Contrôle les liens avant de packer et signale s'ils sont cassés (évoluera pour être plus pratique)
   - Réécriture du programme pour être plus clair, préparation des fichiers/modif/copie
   - Le programme externalise la copie et le calcul md5
   - Nouvelles modifications sur copy/md5calc/zip/sevenzip, j'ai amalgamé certaines choses et réduit le signalement de la progression pour augmenter la vitesse des algorithmes (très efficace)
   - Copie une plateforme vers un fichier xml.

***

### 2.0.0.1
 - Grosse réécriture, séparation pour récupérer les fichiers puis les copier.
 - [Fonctionnalité] New file 'DPGame.json' to help to unpack after, help to know what the default files are for Launchbox.
 - [Fonctionnalité] Theme videos est supporté.
 - [Fonctionnalité] AlternateName tags sont supportés.
 - [Fonctionnalité] Verification des liens de fichiers sans avoir besoin de packer.
 - [Fonctionnalité] Extraction des fichiers par défaut sans avoir besoin de packer (Les liens relatifs sont faits en relation avec le répertoire de travail, peut être injecté dans un pack précédemment fait).
 - [Modifcation] Récupère les fichiers par défaut + les fichiers trouvés par l'algorithme au lieu de ne récupérer que les fichiers par défaut.
 - [Modification] La fenêtre de résultat n'autorise plus l'effacement des fichiers par défaut.
 - [BugFix] Correction pour le fichier md5 de hachage (conserve l'extension du fichier calculé)
 - [BugFix] Correction pour l'erreur après la compression 7zip (nouvalle version de DxTBoxCore à venir, work in progress également)
 - [BugFix] Un paquet ... 
