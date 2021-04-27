## Fonctions:
 - 3 manières de sauvegarder des infos sur vos jeux:
    * DPGame: (new) vous pouvez l'utiliser avec Unpack-My-Game pour réinjecter votre jeu par l'interface.
    * TBGame: True backup fait une copie du contenu xml relatif à vos jeux (vous pouvez copier ensuite dans votre fichier xml plus tard si besoin)
    * EBGame: Enhanced backup fait une copie du contenu xml relatif à vos jeux, completé par les fichiers trouvés par l'algorithm (vous pouvez copier ensuite dans votre fichier xml plus tard si besoin)
 - Menu contextuel:
    * Vérifie la validité des chemins pour les jeux sélectionnés.
    * Extracte TBgame.
    * Extracte DPGame.json (Si vous avez utilisé Pack My Game avant, vous n'avez pas ce fichier qui est utilisé par Unpack-My-Game)²

² DPGame.json peut être recréé avec  Unpack-My-Game grâce à un TBGame.xml ou EBGame.xml mais c'est mieux de le faire avec Pack-My-Game