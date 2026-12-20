
All credit for SkyBuild goes to Sokco.
This tool is an unofficial add-on and is published with his permission.
Please give SkyBuild the love it deserves: [url=[https://www.nexusmods.com/skyrimspecialedition/mods/196275?tab=description]SkyBuild on Nexus Mods[/url]

What is this?
This is not a Skyrim Mod. This is not a Fomod installer. This is not something you install with Mod Managers.
Pack Forge is a bat file made to work on py.

SkyBuild lets you use objects from other mods as placeable building pieces, but adding them in the Pack Editor takes a very long time, one object at a time.

This little tool does it for you. Drag a plugin (.esp / .esm / .esl) onto it and a few seconds later you have a ready-to-use SkyBuild pack with all the objects of that plugin in it.

It also:
attempts to sort the objects into SkyBuild's categories (Floors, Walls, Roofs, Furniture, Lights...)
guesses grid snapping for floors, walls, roofs, stairs, doors and beams
cleans up the names, so "aa1ModNameCodeExtWallHigh" becomes High Exterior Wall

It does not change SkyBuild or any plugin. It only reads a plugin and writes a normal pack file (.json) in a new mod folder.


One-time setup
Install Python (version 3.8 or newer). If the installer asks, tick "Add python.exe to PATH". You can answer "No" to the optional Windows long-path question.
Download this tool and unzip it anywhere you like. 
!!!!It does not go into your game or mods folder!!!!

Every time you want to import a mod's objects
Close Skyrim.
Find the plugin file (.esp / .esm / .esl) of the mod whose objects you want. In Mod Organizer 2: right-click the mod > "Open in Explorer".
Drag that plugin file onto Drag your plugin here.bat.
Next to the .bat you now get two things:

a folder named <plugin name> - SkyBuild Pack (this is the mod to install)
a text file named <plugin name> - report.txt (a list of everything the tool decided)
Drag the folder directly on Mod Organizer 2, wait till it loads (might take some time) and then activate the new mod. NO NEW PLUGIN IS GONNA APPEAR. (Vortex users: zip the pack folder and install the zip as a mod. I did not test this one myself.)
Keep the original plugin enabled too. The pack only tells SkyBuild where to find the objects, they still live in that plugin.
Start the game. The objects should appear in SkyBuild under the categories of the pack.

Uninstall
Just disable and delete the pack mod. Nothing else was changed.


MAIN FEATURES
Import a whole plugin at once: statics, activators, furniture, containers, doors, lights and more. No more adding objects one by one.
Automatic categories: objects are sorted into SkyBuild's own categories using words in their names (wall, roof, chair, chest, torch...) and the type of the object.
Automatic snapping: floors, walls, doorways, roofs, stairs, doors and beams get the matching snapping type when both the name and the size fit SkyBuild's grid. When it is not clear, the object stays free placement. A wrong snap is worse than none.
Readable names: junk prefixes and numbers are removed, abbreviations are written out and words like High/Low/Large are moved to the front.
Report file: a text list of every object with its category, snapping and new name, so you can check the result before you play.
Simple: drag and drop, no programming needed.
Editable: the word lists are at the top of the script (make_skybuild_pack.py). Open it with Notepad and add your own words.
Note that this tool could be used to make your own packs very easily, if U decide to make a pack and upload it on the nexus for others to download I am not responsible for fuck ups. THIS IS A WIP. Also, if U wanna do it anyway, GET SOCKO`s PERMISSION.

Good to know (please read)
This is an early version and has only been tested on a few plugins. Keep a backup of your save when you try a new pack.
The tool guesses using word lists and object sizes. It is right most of the time, not always. Wrong categories, names or snapping can be fixed in SkyBuild's Pack Editor.
Objects are imported with no material cost. The tool does not work out costs. If you want a cost, you can set it in the Pack Editor.
Only objects that the plugin itself adds are imported, not changes to vanilla objects.
Importing a very large plugin makes a very large pack. A huge list can be slow to browse.
DO NOT USE THIS TO IMPORT SKYRIM.ESM OR ANY OF THE EXPACs
Trust me, it will probably fuck up your game, and I will not take responsibility if U decide to try. I did not test it myself, it will be tested in the future, probably when I manage to add a function that excludes all the useless clutter and junk.

Requirements
[url=[https://www.nexusmods.com/skyrimspecialedition/mods/196275?tab=description]]SkyBuild[/url] by Sokco
Python 3.8 or newer (free, one-time install)
The plugin (mod) whose objects you want to import. It must stay enabled in your load order.
Windows. The drag and drop file is a .bat file.

Thanks
Sokco for creating SkyBuild and for allowing me to publish this tool.
Claude helped me with the code and figure out how SkyBuild works in details.
Everyone who tests this tool and reports what it gets wrong. Please tell me in the comments or the bug section!
