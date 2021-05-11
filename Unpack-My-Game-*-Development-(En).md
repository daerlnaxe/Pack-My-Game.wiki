### Versions
## UnpackMyGame: Beta 1.0.2.1 (11/05/2021)
- New system for relatives links (Write json in relative, read in hardlink)
- Bugfix: bad relative link if link was not at the root of the drive.
- Bugfix: extraction crashed before, because it used relative links.
- Bugfix: Backup folder creation
- Bugfix: LastPath doesn't exist (put security on other tmp path too)

## UnpackMyGame Beta 1.0.2.0 (11/05/2021)
 - Put securities for copie, check a folder exists before to get files
 - Copy, on core if copy is not possible, stop injection of the game.
 - Grouped folders and file mode, about full infection (copy & injection)
 - Setting up 7zip extraction.
 - Setting up direct injection (without copy game, manuals, videos...)
 - Detachment of the injection method.
 - Injection mode is possible in folder or archive.
 - Bugfix: Security to remove a bug when no platform file is selected to inject.
 - Configuration System changed for a local json file.
 - Modification of working folder.
 - Relative links.
 - Title + version number.
 - Platform follows the platform entered in DPGame.json
 - Bugfix: prepare gdc, default value with string.empty was taken as real file.

## Unpack My Game: Alpha 1.0.1.1 (28/04/2021)
 - General: Debug enabled on mode 2.
 - General: Log enabled.
 - General: "Remove a folder" enabled on page dpgmaker for LaunchBox.
 - DPGCore: backup of platform file.
 - GamePaths : Uses Xelement rather than LBGame;
 - Test to verify if the path for launchbox is valid.
 - Bugfix on CheatCodes when examinating a folder.
 - Bugfix on configuration window about save parameters.
 - Added into the configuration window of a button to reinitialize subfolders by saved parameters (in addition of reset factory).
 - Added a verification system on the working structure.
     * Possibility to get the right folder on game part.
     * Security to refuse exit of working folder.
     * Show a window that give a state of structure.
     * Via TBGame or EBgame, applications are managed differently in compareason of manuals, videos... If the path doesn't match, it replaced by the file found locally that have the same name. I would have liked it differently but it involves calculating the sums of the files, checking, it is too long knowing that anyway once injected the user can modify.
 - Some bugfixes on library for the external window.
 - Bugfix on DPGame reading.
 - Bugfix on model to inject folders, remove methods added.
 - Removed method that allow to select default rom, XML structure of Launchbox could bears problem, it's better to use LaunchBox.
 - Removed limit of ".\" for paths on the root of LaunchBox
 - Modification of target assign to taking that the platform is not given with modified paths, but with relative paths.
 - Taking of the option to not inject custom fields.


## Unpack My Game (Alpha) 1.0.1.0:
   - Rewriting program to use DPGame.json (it traces default files + default app and additionnal apps)
   - Depacking will depack ALL games before to begin copy and injection, if you use the program with several games you wan leave until it finished.
   - Algorithm is splitted to allow to the user to continue if something go wrong.
   - Possibility to create a DPGame.Json if needed during injection, but also with a dedicated part. You can do it with some zip/sevenzip/folders, i made this because people that used Pack My Game will not have the DPGame.Json. You can edit new, you can have an help because it will read EBGame.xml and TBGame.xml and try to find which one are the default files. 
   - New Core for Launchbox uses DPGame.Json to inject games with the new path needed, it will use the launchbox paths.
   - Backup platforms.xml + "machine".xml in "Backup" folder, you have 100 copies before it blocks on the 00.xml version. 
   - You can inject a machine by using an xml file (see pack my game to have this file).
   - Need to finish part made to signal progression to user + log.

