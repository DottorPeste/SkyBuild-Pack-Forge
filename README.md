Honestly, since Nexusmods support isnt giving me ANY RESPONSE AT ALL, and I wrote A FUCKING MONTH AGO, here: https://drive.google.com/file/d/1I2Sm-lCjG9W-pIIMYfpAsTQsajOUKKzg/view?usp=drive_link
[center][color=#D4D4D8][size=6][b]Made for SkyBuild by Sokco[/b][/size]

[size=4]All credit for SkyBuild goes to [b]Sokco[/b].
This tool is an [b]unofficial add-on[/b] and is published with his permission.
Please give SkyBuild the love it deserves: [url=[https://www.nexusmods.com/skyrimspecialedition/mods/196275?tab=description]SkyBuild on Nexus Mods[/url][/size][/color][/center]


[line]
[color=#D4D4D8]
[size=5][b]What is this?
[/b][/size][/color]

[center][color=#D4D4D8][b]This is not a Skyrim Mod. This is not a Fomod installer. This is not something you install with Mod Managers.[/b][/color][/center]
[center][/center]
[center][color=#D4D4D8][b][b]Pack Forge is a bat file made to work on py.[/b][/b][/color][/center]
[color=#D4D4D8]
SkyBuild lets you use objects from other mods as placeable building pieces, but adding them in the Pack Editor takes a very long time, one object at a time.

This little tool does it for you. Drag a plugin (.esp / .esm / .esl) onto it and a few seconds later you have a ready-to-use SkyBuild pack with [b]all[/b] the objects of that plugin in it.

It also:[/color]

[list]
[*][color=#D4D4D8]attempts to sort the objects into SkyBuild's categories (Floors, Walls, Roofs, Furniture, Lights...)[/color][/*]
[*][color=#D4D4D8]guesses grid snapping for floors, walls, roofs, stairs, doors and beams[/color][/*]
[*][color=#D4D4D8]cleans up the names, so "[i]aa1ModNameCodeExtWallHigh"[/i] becomes [b]High Exterior Wall[/b][/color][/*]
[/list]
[color=#D4D4D8]
It does not change SkyBuild or any plugin. It only reads a plugin and writes a normal pack file (.json) in a new mod folder.


[size=4][b]One-time setup[/b][/size][/color]

[list=1]
[*][color=#D4D4D8]Install Python (version 3.8 or newer). If the installer asks, tick "Add python.exe to PATH". You can answer "No" to the optional Windows long-path question.[/color][/*]
[*][color=#D4D4D8]Download this tool and unzip it anywhere you like. [/color]
!!!!It does not go into your game or mods folder!!!![/*]
[/list]
[color=#D4D4D8]
[size=4][b]Every time you want to import a mod's objects[/b][/size][/color]

[list=1]
[*][color=#D4D4D8]Close Skyrim.[/color][/*]
[*][color=#D4D4D8]Find the plugin file (.esp / .esm / .esl) of the mod whose objects you want. In Mod Organizer 2: right-click the mod > "Open in Explorer".[/color][/*]
[*][color=#D4D4D8]Drag that plugin file onto [b]Drag your plugin here.bat[/b].[/color][/*]
[*][color=#D4D4D8]Next to the .bat you now get two things:[/color]

[list]
[*][color=#D4D4D8]a folder named [b]<plugin name> - SkyBuild Pack[/b] (this is the mod to install)[/color][/*]
[*][color=#D4D4D8]a text file named [b]<plugin name> - report.txt[/b] (a list of everything the tool decided)[/color][/*]
[/list]
[/*]
[*][color=#D4D4D8]Drag the folder directly on Mod Organizer 2, wait till it loads (might take some time) and then activate the new mod. NO NEW PLUGIN IS GONNA APPEAR. (Vortex users: zip the pack folder and install the zip as a mod. I did not test this one myself.)[/color][/*]
[*][color=#D4D4D8]Keep the [b]original plugin enabled too[/b]. The pack only tells SkyBuild where to find the objects, they still live in that plugin.[/color][/*]
[*][color=#D4D4D8]Start the game. The objects should appear in SkyBuild under the categories of the pack.[/color][/*]
[/list]
[color=#D4D4D8]
[size=4][b]Uninstall[/b][/size]
Just disable and delete the pack mod. Nothing else was changed.[/color]

[color=#D4D4D8]

[size=6]MAIN FEATURES[/size][/color]



[list]
[*][color=#D4D4D8][b]Import a whole plugin at once[/b]: statics, activators, furniture, containers, doors, lights and more. No more adding objects one by one.[/color][/*]
[*][color=#D4D4D8][b]Automatic categories[/b]: objects are sorted into SkyBuild's own categories using words in their names (wall, roof, chair, chest, torch...) and the type of the object.[/color][/*]
[*][color=#D4D4D8][b]Automatic snapping[/b]: floors, walls, doorways, roofs, stairs, doors and beams get the matching snapping type when both the name and the size fit SkyBuild's grid. When it is not clear, the object stays free placement. A wrong snap is worse than none.[/color][/*]
[*][color=#D4D4D8][b]Readable names[/b]: junk prefixes and numbers are removed, abbreviations are written out and words like High/Low/Large are moved to the front.[/color][/*]
[*][color=#D4D4D8][b]Report file[/b]: a text list of every object with its category, snapping and new name, so you can check the result before you play.[/color][/*]
[*][color=#D4D4D8][b]Simple[/b]: drag and drop, no programming needed.[/color][/*]
[*][color=#D4D4D8][b]Editable[/b]: the word lists are at the top of the script (make_skybuild_pack.py). Open it with Notepad and add your own words.[/color][/*]
[*][color=#D4D4D8]Note that this tool could be used to make your own packs very easily, if U decide to make a pack and upload it on the nexus for others to download I am not responsible for fuck ups. [size=6]THIS IS A WIP. [/size][size=3]Also, if U wanna do it anyway, [/size][size=6]GET SOCKO`s PERMISSION.[/size][/color][/*]
[/list]

[color=#D4D4D8]
[b][size=4]Good to know ([/size][size=6]please read[/size][size=4])[/size][/b][/color]

[list]
[*][color=#D4D4D8]This is an early version and has only been tested on a few plugins. [b]Keep a backup of your save[/b] when you try a new pack.[/color][/*]
[*][color=#D4D4D8]The tool guesses using word lists and object sizes. It is right most of the time, not always. Wrong categories, names or snapping can be fixed in SkyBuild's Pack Editor.[/color][/*]
[*][color=#D4D4D8]Objects are imported with[size=4] [b]no material cost[/b].[/size] The tool does not work out costs. If you want a cost, you can set it in the Pack Editor.[/color][/*]
[*][color=#D4D4D8]Only objects that the plugin itself adds are imported, not changes to vanilla objects.[/color][/*]
[*][color=#D4D4D8]Importing a very large plugin makes a very large pack. A huge list can be slow to browse.[/color][/*]
[*][color=#D4D4D8][size=6]DO NOT USE THIS TO IMPORT SKYRIM.ESM OR ANY OF THE EXPACs[/size]
[size=3]Trust me, it will probably fuck up your game, and I will not take responsibility if U decide to try. I did not test it myself, it will be tested in the future, probably when I manage to add a function that excludes all the useless clutter and junk.[/size][/color][/*]
[/list]
[color=#D4D4D8]
[size=6]Requirements[/size][/color]


[list]
[*][color=#D4D4D8][b][url=[https://www.nexusmods.com/skyrimspecialedition/mods/196275?tab=description]]SkyBuild[/url][/b] by Sokco[/color][/*]
[*][color=#D4D4D8][b][url=https://www.python.org/downloads/]Python[/url][/b] 3.8 or newer (free, one-time install)[/color][/*]
[*][color=#D4D4D8]The plugin (mod) whose objects you want to import. It must stay enabled in your load order.[/color][/*]
[*][color=#D4D4D8]Windows. The drag and drop file is a .bat file.[/color][/*]
[/list]
[color=#D4D4D8]
[size=6]Thanks[/size][/color]


[list]
[*][color=#D4D4D8][b][size=6]Sokco[/size][/b] for creating SkyBuild and for allowing me to publish this tool.[/color][/*]
[*][color=#D4D4D8][b][size=6]Claude[/size] [/b]helped me with the code and figure out how SkyBuild works in details.[/color][/*]
[*][color=#D4D4D8][size=6]Everyone[/size] who tests this tool and reports what it gets wrong. [i]Please tell me in the comments or the bug section![/i][/color][/*]
[/list]
