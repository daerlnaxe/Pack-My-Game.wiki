## Main process
 - 

## Use "Extract Default Files":
This feature will extract all default files written in the platform xml to be used into Unpack-My-Game (beyond Alpha2), but there is some obligations to respect before to use it:
 - ~~You MUST use folders used by the platform (you can use my plugin SappPasRoot if you don't like default folders);~~
 - All your links must be verified before use it of course;
 - If the tag "Path" is empty, check if the paths are good.

## Generated files:
 - NBGame.xml: ~verbatim backup of datas for a game with path set to file name (don't show your personnal path).
 - DPGame.json: used by unpack my game, it's such a screenshot of your files but relative to the pack itself (default game, default manual, ...). 
 - TBGame.xml: verbatim backup of datas for a game (optional)
 - EBGame.xml: ~verbatim backup of datas for a game with path modified according to files found by algorithm (optional).
 - Infos.xml: backup of infos about the game, like developer, publisher, title, synopsis... (optional)
 - Struct.info: Visual tree of the structure, helpful to know the content.

## I get the error "7zip NATIVE dll Missing, put dll to ... at the root of PackMyGame"
 - 7zip needs a native dll to work. There is an old one here in the folder "Additionnal Packages", or you can download it [here](https://www.7-zip.fr/download.html). The 7z.dll you see at the root of PackMyGame is not a native dll, don't use it, you will think it's ok but compression will crash.
