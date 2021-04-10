## Versions:
### 2.0.0.1 (Work in progress)
 - Big rewritting, split for select files and copy them.
 - [Feature] New file 'DPGame.json' to help to unpack after, help to know what the default files are for Launchbox.
 - [Feature] Theme videos are supported.
 - [Feature] AlternateName tags are supported.
 - [Feature] Verification of files link without pack.
 - [Feature] Extraction of default files without need a package (Relative links are made considerating the working directory, can be injected in a pack previously made).
 - [Modified] Get default files + files found by algorithm instead of use only default files.
 - [Modified] Result window stop allowing deletion of default files.
 - [BugFix] Correction for md5 hash file (keep extension of the calculated file)
 - [BugFix] Correction for error after 7zip compression (new DxTBoxCore version, work in progress too)
 - [BugFix] A lot ... 

### TODO:
 - [ ] L'annulation de la tâche n'arrête pas la compression zip.
 - [ ] Vérifier que l'annulation de la tâche arrête les copies
 - [ ] Améliorer l'affichage de la progression totale.
