## Versions:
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

 * Unpack My Game (Alpha) 1.0.1.0:
   - Rewriting program to use DPGame.json (it traces default files + default app and additionnal apps)
   - Depacking will depack ALL games before to begin copy and injection, if you use the program with several games you wan leave until it finished.
   - Algorithm is splitted to allow to the user to continue if something go wrong.
   - Possibility to create a DPGame.Json if needed during injection, but also with a dedicated part. You can do it with some zip/sevenzip/folders, i made this because people that used Pack My Game will not have the DPGame.Json. You can edit new, you can have an help because it will read EBGame.xml and TBGame.xml and try to find which one are the default files. 
   - New Core for Launchbox uses DPGame.Json to inject games with the new path needed, it will use the launchbox paths.
   - Backup platforms.xml + "machine".xml in "Backup" folder, you have 100 copies before it blocks on the 00.xml version. 
   - You can inject a machine by using an xml file (see pack my game to have this file).
   - Need to finish part made to signal progression to user + log.
 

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


