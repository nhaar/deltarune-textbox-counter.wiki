# Intro
The mod is being developed using `.csx` scripts (C# scripts) for Undertale Mod Tool. Only basic C# and GML (GameMaker Language) knowledge is required to contribute.

# Organization

The program is organized into three folders:

1. `Lib` contains code used for both UNDERTALE and DELTARUNE
2. `Deltarune` and
3. `Undertale`, contain game-specific code

Currently, each game contains the following scripts:

1. `SetupLang` - Use this script once if it's the first time contributing, as it will set up the language files
2. `UpdateLang` - Currently for testing and will be properly developed after BETA. Can use it by leaving a `test.txt` or (`test-ch1.txt`, `test-ch2.txt` for DELTARUNE), and then running the script to see all the remaining text ids
3. `TextboxMod` - Use this script to set up the mod in the game.

# Running the scripts

To run the scripts, you should get Undertale Mod Tool. The scripts can only be ran on [this specific version of Undertale Mod Tool](https://github.com/nhaar/UndertaleModTool). For now, you will need to download the code and build the program to contribute (build guide is available in [here](https://github.com/krzys-h/UndertaleModTool/wiki/Beginners-guide-to-setting-up-UndertaleModTool-using-Visual-Studio).

To apply the scripts you only need to open the `data.win` for DELTARUNE and then go to `Scripts` -> `Run other script...` and select the script. To run the game just save the file and open it.

TIP: To quickly test the scripts, I recommend having your DELTARUNE folder inside the `Deltarune` folder and your UNDERTALE folder inside the `Undertale` folder so the `data.win` and scripts are in the same directory. Also, you should have a clean backup `data.win` since you'll need to open it each time.

It's also possible to use the CLI to quickly restart and run. You can do so using the command

`load "PATH TO CLEAN DATA.WIN" -s "PATH TO THE SCRIPT" -o "PATH TO SAVE DATA.WIN"`

and you can join it also with the command to run the runner.

# Text Counting Overview

To keep track of the texboxes, the mod looks explicitly for all the text has a "localized string id", which is a string that looks something like `scr_text_slash_scr_text_gml_1176_0`. Those strings are used to store all the text in a single file for the Japanese localization and to aid the developers since the EN and JP strings can have a 1-1 to map with this. There are both advantages and disadvantages with this approach:

* Advantages:
1. The text can be uniquely identified, as there exist text that looks the same as other text, but show up in completely different places, or text that isn't always the same (formatted text).
2. Reduces arbitrariness by using a standard.
3. Much easier to work with since they're all easy to find in the language files.

* Disadvantages:
1. Not all effective text is actually used in a string like this. Some of the text is plainly hardcoded into the game, mostly text only in English, with a few exceptions where Japanese and English are both hard-coded. And a lot of text is embedded into images.
2. Not all text ids represent truly unique text; there are some cases where what seems to be the same text will end up having two text ids.
3. Not all text that has a string id is a real text (some are just empty control strings), and not all of them are actually used.
4. String IDs were only added in version 1.05 of UNDERTALE, rendering this approach non functioning with older versions

Though it has disadvantages, they are more of the style that need to be worked around, as we will cover below.

# Text documenting and verification process

Even though the text ID system is nice, it is far from being a complete document of all text. Regardless of the text counting approach a through manual work of documenting the textboxes accurately must be done. That job is more so "game lore" documenting than programming, but the other scripts in the project were developed to be a tool to auxiliate on that manual task.

The goal of text documenting is, in short, to manually count all the textboxes and verify that all of them were possible.

For more, see [[Text documenting]]

# Text Expanding

This is a planned and not yet implemented feature. For textboxes that are not tracked by any ID, the goal is to manually give them text IDs, using an extension system. How it will be done exactly is still up to be discussed.

As well as these, adding custom tracking for image embedded text is also planned.