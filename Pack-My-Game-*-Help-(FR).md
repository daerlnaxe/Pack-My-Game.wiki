## Déroulement d'un packaging.
 - Teste si les liens dans les données xml sont valides (musique, vidéo, manuel, application)
   * Si le chemin de l'application principale est cassé, on arrête.
 - Sauvegarde de TBGame, copie verbatim² des données du jeu.
 
 ²verbatim, ce sont des copies qui ne passent par aucune class, directement du contenu xml pour conserver le suivi de Launchbox.

## Utilisation de "Extraction des fichiers par défaut":
Cette fonctionnalité va extraire les fichiers par défaut écrits dans le fichier xml de la plateform pour pouvoir l'utiliser dans Unpack-My-Game (après la version Alpha2), mais il y a quelques obligations à respecter avant de l'utiliser:
 - TOUS vos liens doivent être vérifiés avant bien entendu.
 - Si la balise "Path" est vide, vérifiez si vos chemins sont bons.

## Fichiers générés:
 - NBGame.xml: sauvegarde ~verbatim des données pour un jeu avec le chemin des fichiers remplacé par le nom des fichiers (ne montre pas vos chemins personnels).
 - DPGame.json: utilisé avec unpack my game, c'est comme une photo de vos fichiers mais relatif au pack lui même(jeu par défaut, manuel par défaut, ...). 
 - TBGame.xml: sauvegarde verbatim des données pour un jeu (optionnel)
 - EBGame.xml: sauvegarde ~verbatim des données pour un jeu avec les chemins modifiés selon les fichiers retrouvés par l'algorithme (optionnel).
 - Infos.xml: sauvegarde des infos au sujet d'un jeu, telles que développeur, éditeur, titre, synopsis... (optionnel)
 - Struct.info: Arborescence visuelle de la structure, utile pour vérifier le contenu.

## J'ai l'erreur "7zip NATIVE dll Missing, put dll to ... at the root of PackMyGame"
7zip a besoin d'une dll native pour fonctionner. Il y en a une vieille ici dans le dossier "Additionnal Packages", ou vous pouvez en télécharger une [ici](https://www.7-zip.org/download.html). La 7z.dll que vous voyez à la racine de PackMyGame n'est pas une dll native, ne l'utilisez pas en la copiant dans le dossier requis, vous allez penser que c'est bon mais la compression va crasher.