Welcome to the deltarune-textbox-counter wiki! Here you will learn how to contribute and look at the development goals.

# Getting started

The mod is being developed using a `.csx` (C# script) for Undertale Mod Tool. Only basic C# and GML (GameMaker Language) knowledge is required to contribute.

There are two scripts available currently.

The first one is a helper script that exports all the language strings as a JSON. If you take a look at your `lang` folder in your DELTARUNE Demo game, you will see there is only a Japanese language file available for chapter 2. This script (`ExportEnLang.csx`) gets the equivalent of that but in English, which is helpful in knowing all the possible textboxes.

The second one is where the mod is being currently worked on, the `DeltaruneTextboxesCounter.csx`.

# Running the scripts

To run the scripts, you should get [Undertale Mod Tool](https://github.com/krzys-h/UndertaleModTool/releases) if you haven't done so already. To apply the scripts you only need to open the `data.win` for DELTARUNE and then go to `Scripts` -> `Run other script...` and select the script. To run the game just save the file and open it.

TIP: To quickly test the scripts, I recommend having your DELTARUNE folder inside the `src` folder so the `data.win` and scripts are in the same directory. Also, you should have a clean backup `data.win` since you'll need to open it each time.

It's also possible to use the CLI to quickly restart and run. You can do so using the command

`load "PATH TO CLEAN DATA.WIN" -s "PATH TO THE SCRIPT" -o "PATH TO SAVE DATA.WIN"`

and you can join it also with the command to run the DELTARUNE runner.

# Contributing

Next, you should consider looking at the next pages

* [[Goals]] - General goals
* [[Text Counting]] - Information about how the text counting is being done