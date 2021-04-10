## Versions:
### 2.0.0.1 (Work in progress)
 - Big rewritting, split for select files and copy them.
 - [Feature] New file 'DPGame.json' to help to unpack after, help to know what the default files are for Launchbox.
 - [Feature] Theme videos are supported.
 - [Feature] AlternateName tags are supported.
 - [Modified] Get default files + files found by algorithm instead of use only default files.
 - [Modified] Result window stop allowing deletion of default files.
 - [BugFix] Correction for md5 hash file (keep extension of the calculated file)
 - [BugFix] Correction for error after 7zip compression (new DxTBoxCore version, work in progress too)
 - [BugFix] A lot ... 

### TODO:
 - [x] (Vérifier pour la copie des thèmes vidéos)
 - [x] Il faudrait que la copie spécifique aille regarder le dossier pour voir s'il existe et s'il y a du contenu, PUIS voir dans le dossier de la plateforme. On peut récupérer ainsi beaucoup plus de fichiers au lieu de faire un ou.
 - [x] Stopping the 7zip compression is correctly managed.
 - [ ] L'annulation de la tâche n'arrête pas la compression
 - [ ] Vérifier que l'annulation de la tâche arrête les copies
 - [ ] Améliorer l'affichage de la progression totale.
