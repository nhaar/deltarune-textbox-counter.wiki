# Intro
The mod is being developed using `.csx` scripts (C# scripts) for Undertale Mod Tool. Only basic C# and GML (GameMaker Language) knowledge is required to contribute.

There is one main script, `DeltaruneTextboxesCounter.csx`, which creates the mod itself, and the others are helpers to help with the text documenting.

# Running the scripts

To run the scripts, you should get [Undertale Mod Tool](https://github.com/krzys-h/UndertaleModTool/releases) if you haven't done so already. To apply the scripts you only need to open the `data.win` for DELTARUNE and then go to `Scripts` -> `Run other script...` and select the script. To run the game just save the file and open it.

TIP: To quickly test the scripts, I recommend having your DELTARUNE folder inside the `src` folder so the `data.win` and scripts are in the same directory. Also, you should have a clean backup `data.win` since you'll need to open it each time.

It's also possible to use the CLI to quickly restart and run. You can do so using the command

`load "PATH TO CLEAN DATA.WIN" -s "PATH TO THE SCRIPT" -o "PATH TO SAVE DATA.WIN"`

and you can join it also with the command to run the DELTARUNE runner.

# Mod overview

To keep track of the texboxes, the mod looks explicitly for all the text has a "localized string id", which is a string that looks something like `scr_text_slash_scr_text_gml_1176_0`. Those strings are used to store all the text in a single JSON file for the Japanese localization and to aid the developers since the EN and JP strings can have a 1-1 to map with this. There are both advantages and disadvantages with this approach:

* Advantages:
1. The text can be uniquely identified, as there exist text that looks the same as other text, but show up in completely different places, or text that isn't always the same (formatted text).
2. Reduces arbitrariness by using a standard.
3. Much easier to work with since they're all easy to find in the language files.

* Disadvantages:
1. Not all effective text is actually used in a string like this. Some of the text is plainly hardcoded into the game, mostly text only in English, with a few exceptions where Japanese and English are both hard-coded. And a lot of text is embedded into images.
2. Not all text ids represent truly unique text; there are some cases where what seems to be the same text will end up having two text ids.
3. Not all text that has a string id is a real text (some are just empty control strings), and not all of them are actually used.

Though it has disadvantages, they are more of the style that need to be worked around, possibly. Though, currently, the mod has no plans on actually covering all the text from the first disadvantage, there are plans on how to handle the points 2 and 3 adressed.

To properly count the textbox, a system was created to be able to track when a text id is accessed by the player (see Main script below), and to counter the disadvantages, a through manual work of documenting the textboxes accurately must be done. That job is more so "game lore" documenting than programming, but the other scripts in the project will be a tool to auxiliate on that manual task.

# Main script

The `DeltaruneTextboxesCounter.csx` is the main script that creates the actual mod, all other scripts don't directly change the mod. Its main task is to keep track of the text read, and present that to the player. 

See: [[Main Script]] for detailed information on the mod's code.

# Secondary scripts

See: [[Text Correctness System]] for more.

As commented above, these scripts are aimed to focus auxiliating in the manual work of the text documenting, and most don't have to be changed. The current scripts are listed below

* `ExportEnLang.csx`

This script exports a JSON file for the English language file for Chapter 2, since the official one for that doesn't exist (the English text strings are hardcoded). It does that by reverse engineering it from the Japanese language JSON. It also outputs the "deprecated" strings for Chapter 2 (deprecated strings are those that are not mentioned in the code anywhere).

* `ExportCh1Deprecated.csx`

This script exports the deprecated strings for Chapter 1 (deprecated strings are those that are not mentioned in the code anywhere).

* `GetEmptyTest.csx`

This script exports the empty strings (apart from control characters).

* `GenerateValidList.csx`

This script subtracts all the deprecated, unused and empty strings from all the strings to get the valid strings