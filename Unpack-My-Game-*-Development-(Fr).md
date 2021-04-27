### Versions
 * Unpack My Game (Alpha) 1.0.1.0:
   - Réécriture du programme pour utiliser DPGame.json (cela trace les fichiers par défaut + l'application par défaut et les applications additionnelles).
   - Depacking va extracter TOUS les jeux avent de commencer à copier et injecter, si vous utilisez le programme avec plusieurs jeux vous pouvez partir jusqu'à ce que cette partie soit terminée.
   - L'algorithme est séparé en modules pour permettre à l'utilisateur de continuer si quelque chose se passe mal.
   - Possibilité de créer le DPGame.Json si nécessaire, durant l'injection, mais également via une partie dédiée. Vous pouvez le faire avec zip/sevenzip/dossiers, j'ai fait celà car les gens qui ont utilisé Pack My Game n'auront pas le DPGame.Json. Vous pouvez faire un nouveau, vous pouvez en faire un basé sur la lecture de EBGame.xml ou TBGame.xml, il va chercher les fichiers par défaut. 
   - Nouveau Core pour Launchbox, utilise DPGame.Json pour injecter des jeux avec le nouveau chemin nécessaire, il utilisera les chemins de LaunchBox.
   - Sauvegarfe des fichiers platforms.xml + "machine".xml dans le dossier "Backup", vous avez 100 copies possibles avant qu'il ne bloque sur la version  00.xml  
   - Vous pouvez injecter une machine en utilisant un fichier xml (voir pack my game pour avoir ce fichier).
   - J'ai besoin de finir la partie faite pour signaler la progression à l'utilisateur + log.
