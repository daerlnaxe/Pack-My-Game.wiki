## Versions:
### 17/05/2021 PackMyGame: Beta 2.0.2.0
- Bugfix: PackMeRes encountered an error when cheat folder was not set. Security to check if folder exists before.
- Bugfix: several
- Translation core implanted.
- Old translation system removed
- Bugfix: packmeres, starting folder stayed in relative link if provider gave a relative link; conversion in hardlink now.
- ArchiveName follow directory name, there was an error before.
- Window signal if archive exists and give choice to trash or delete, destination
- Modifications of the files search algorithms
    * Setting up securities for the research on images directory
    * Setting up securities for "predict" files research
    * All medias with the id key is accepted, instead of have title-key.extension structure
- Setting up a new window to preview files that will be copy
    * Setting up system to find more files
    * Images are now supported with a visual list to see thumbnails
    * Two list are availables for each category, the files already found by previous algorithms and files found by your keywords.
    * Research can be controled by 3 gestures, ctrl+f to reset textbos and give focus, ctrl+g to launch research, ctrl+R to reset keywords, With enter you add keywords.
    * Little core on research removes useless word on title to keep only the most important words (like of, in, the, le, la, les, no for japan)
- Bugfix: PackMeRes, open tmp folder could not open the directory because of a comma in the path.
- Bugfix: PackMeRes, open cheat code with the embedded editor.
- Feature: 3 Gestures to control research.

![PackMe-Prev](https://github.com/daerlnaxe/Pack-My-Game/blob/master/Screenshots/PackMyGame/PackeMePrev.png)

### 11/05/2021 PackMyGame: Beta 2.0.1.1
- New relative link system.
- Bugfix at the end to remove games packed from the available list
- Bugfix at the end, clear selected games.

### 11/05/2021 PackMyGame: Beta 2.0.1.0
 - Added a method to extract a NBGame (xml datas with paths modified to just have the filenames).
 - BugFix: LaunchBox null.
 - Config: Old settings system stopped, for a new local system base on json.
 - Bugfix: Language selection.
 - The platforms are ordered by Name.
 - Bugfix: The platforms are refreshed after submit a new configuration (conserve en mémoire la plateforme sélectionnée)
 - Reload platforms (keep platform selected and games)
 - Icon
 - Paths for LaunchBox and Working Folder are stocked in relative.
 - Reset for games and platform when LaunchBox path is modified.
 - Bugfix: Cheat code path null for launchbox core.
 - Bugfix : Max Level of zip compression was wrong, set to 9 instead of 10.
 - Bugfix : Max level for 7zip compression was wrong
 - Bugfix : level compression scale works for both now.

### 28/04/2021 PackMyGame: Alpha 2.0.0.5
 - Extracting default links (musics, videos...) possible without packing.
 - Vérifiy state of links for one or several game(s), without packing.
 - Adding games files doesn't affect DPGame.json, it's just to add missing files without packing (like with additionnal files of a .cue file).
 - Aborting the possibility to modify the default rom selection.
 - Modification of the games preparation to considerate the modification about scraping a platform.
 - Modification of the games preparation, window showing to the user the state of all paths and possibility to modify some default files.
 - Configuration: Options for compression moved to the tab where you can modify level compression.
 - Configuration: Added options to keep structure for games/cheats/manuals/musics
 - Bugfix on DPGame extractor.
 - Bugfix on a bug that happen when selecting a game but going to configuration then back and launch process.

### 21/04/2021 
 * Common PMG (Alpha)1.0.0.1:
   - Common library between programs.
   - Work In Progess (some little bugs to remove) and some add from pack & unpack .

 * Pack_My_Game (Alpha) 2.0.0.2:  
   - A lot of changes around a new file that will be used between pack and unpack: DPGame.json.
   - Possibility to just write the DPGame.json from PackMyGame
   - Control links before to pack and signal if they are broken (will evolute to be more useful)
   - Rewriting program to be more clear prepare files/modif files/ copy files
   - Program externalize copy and md5 calculat?ing?
   - New changes with copy/md5calc/zip/sevenzip, i merged some things and reduced signal progression to increase speed for this algorithms (very efficient)
   - Coming soon some new features and some old from the Form version of Pack My Game.
   - Backup a machine to xml file.


 

Some new modifications will come next days but i made the most important. It was a lot of work, really. I need to clean files, try to reproduce some conditions to test if there is no more bugs. I need to translate some part missing. Perhaps i will add a "report bug" part to help people to inform me (with a warning before to inform user) and a "confidential option" to erase path in EBGame and TBGame.


***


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


