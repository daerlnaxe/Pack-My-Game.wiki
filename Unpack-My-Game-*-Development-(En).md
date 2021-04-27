### Versions
 * Unpack My Game (Alpha) 1.0.1.0:
   - Rewriting program to use DPGame.json (it traces default files + default app and additionnal apps)
   - Depacking will depack ALL games before to begin copy and injection, if you use the program with several games you wan leave until it finished.
   - Algorithm is splitted to allow to the user to continue if something go wrong.
   - Possibility to create a DPGame.Json if needed during injection, but also with a dedicated part. You can do it with some zip/sevenzip/folders, i made this because people that used Pack My Game will not have the DPGame.Json. You can edit new, you can have an help because it will read EBGame.xml and TBGame.xml and try to find which one are the default files. 
   - New Core for Launchbox uses DPGame.Json to inject games with the new path needed, it will use the launchbox paths.
   - Backup platforms.xml + "machine".xml in "Backup" folder, you have 100 copies before it blocks on the 00.xml version. 
   - You can inject a machine by using an xml file (see pack my game to have this file).
   - Need to finish part made to signal progression to user + log.

### Todo:
 - [x] Method to verify if game is already in xml File
 - [x] Ask if you want to remove the previous game before to inject
 - [ ] Rewrite oldest backup file.
 - [ ] Rewrite injection of games to remove serialization for the launchboxadapt part
 - [ ] Window for launchboxadapt add column showing what comes from ebgame, and what is relative to Launchbox Xml File
 - [ ] See to support AlternateName

