## Versions:
### 21/04/2021
 * Common PMG:
  - Common library between programs.
  - Work In Progess (some little bugs to remove) and some add from pack & unpack .
 * Pack_My_Game:  
  - A lot of changes around a new file that will be used between pack and unpack: DPGame.json.
  - Possibility to just write the DPGame.json from PackMyGame
  - Control links before to pack and signal if they are broken (will evolute to be more useful)
  - Rewriting program to be more clear prepare files/modif files/ copy files
  - Program externalize copy and md5 calculat?ing?
  - New changes with copy/md5calc/zip/sevenzip, i merged some things and reduced signal progression to increase speed for this algorithms (very efficient)
  - Coming soon some new features and some old from the Form version of Pack My Game.
  - Backup a machine to xml file.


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


