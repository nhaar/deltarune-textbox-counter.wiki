In order to supply accurate information, the mod must know a lot of very specific game information. On this page all of that will be explained!

# Classes of text

In this project, we will classify the text in the following different ways:

* DEPRECATED - This is text that exists, but the game code doesn't reference it. In short: We don't need to worry about it, the scripts have this covered.
* UNUSED - Text that exists, is in the game code, but is never actually used, either because it's an unused feature, or perhaps a bug rendered the text impossible. Regardless of the case, we must manually keep track of these!
* EMPTY - Text that doesn't actually contain any text, only control stuff read by the code. We don't need to worry about doing it manually, with an asterisk, which will be explained later.
* PLATFORM EXCLUSIVE - Text that can be only accessed in a specific platform
* CONTROL EXCLUSIVE - Text that is only available for a specific control type, in DELTARUNE only two types exist: Gamepad or Keyboard
* LANGUAGE EXCLUSIVE - Text that is only available on a specific language.
* EQUIVALENT TEXT - Text that are effectively the same as another one. For this, the text must not only look the exact same, but also play on pretty much similar situations. We will actually consider two types of equivalent text:
1. Chapter equivalent - The exact same text, but it can be accessed in both chapters. Since the chapters have different codebases, their ID will be different, but it's still the same text in principle
2. Gameplay equivalent - Text from the same chapter that plays out very similarly.

# What needs doing and how to do it
The mod requires a list of the text above to be compiled, and this must be done manually for the most part. Everything that requires manual work can be found inside [this folder](https://github.com/nhaar/deltarune-textbox-counter/tree/main/src/LangList), a list of `.txt` files where the data will be saved.

# How to edit the files

If you are not familiar with GitHub, editting the files is simple. You will need to:
1. Create an account, of course
2. Create a FORK of the project (which is just meaning you will clone the project under your name)
3. In your fork, edit what you want to
4. Commit your changes
5. In your fork, create a pull request to merge with the base

# How to get the file text ids
To get them, you will need to open the JSON files for the language. In Chapter 1, that file can be found in your lang folder of the DELTARUNE game, in the file `lang_en_ch1.json`. For Chapter 2, you will unfortunately need to use the `ExportEnLang.csx` script, or ask for someone for the JSON file for that (or, read the Japanese file).

# File convention

To better organize the files, we will follow a simple convention. There will be two types of text list:
1. Lists for the text alone
2. Lists for blocks of text

This is how the list in 1. would look like:

```
scr_text_slash_scr_text_gml_1173_0
scr_text_slash_scr_text_gml_1174_0
scr_text_slash_scr_text_gml_1175_0
```

Each line is a specific text id. For example, if it was the unused list, the file indicates those 3 text ids are unused.

And this is how the list in 2. would look like:

```
[
scr_text_slash_scr_text_gml_1175_0,
scr_text_slash_scr_text_gml_1174_0
]
[
scr_text_slash_scr_text_gml_1175_0,
scr_text_slash_scr_text_gml_1177_0
]
```

You need to keep like textboxes in the same brackets with comma separation.  For example, if this was the lsit of equivalent files, it means that `scr_text_slash_scr_text_gml_1175_0` and `scr_text_slash_scr_text_gml_1174_0` represent the same text.

Finally, we will be using comment with backslash. They are ignored and only meant for organization:

```
// this is the code for some text somewhere
scr_text_slash_scr_text_gml_1175_0
```

# Classes in-depth

More in-depth explanations for classes go here.

## Deprecated

There is no much to say about these. They can be done completely automatically and as such they do not appear in the `LangList` folder

## Unused

Unused textboxes are very interesting from a casual perspective, but they can also be a bit hard to pin down. That is because a lot of unused textbox looks like completely normal textboxes, and it can be a bit hard to convince yourself that something goes unused without properly looking at the game code.

As it currently is, there's no distinction between textboxes that can only be obtained with glitches and textbox that is unused. Perhaps in the future they could be split into "possible" and "impossible" unused textboxes.

If you find an unused textbox that has not been added yet, add it to either `unused-ch1.txt` or `unused-ch2.txt`.

If a textbox is only partially used, eg. it can only be accessed in a specific Language, or etc. it will still be counted as used. There are different files to keep track of those changes.

In particular, there is a lot of unused text in the Chapter 2 files that correspond to the Chapter 1 ones. They should also be added as unused. Not to be confused with the ones that do exist in Chapter 1 and 2 simultaneously. These here are the most annoying ones to properly classify, as a lot of text in the light world will often seem as if it could be in both, but sometimes it is only in Chapter 1.

## Empty

For the most part, just like deprecated, these are not important for us. But, there is one specific case where that is not the case!

In a more technical level, it turns out that `%` is used as a control character for `obj_writer`, delimitating the end of strings. Thus, an empty string with a % would normally be just an empty string. There is actually an exception to this (and there may be more!), which is the % for the tension bar. So, because of the ambiguity of control characters not always being control characters, they should be approached with caution. All the specific information and exceptions are handled inside the `GetEmptyText.csx` script.

## Platform exclusive

Very straightforwardly, some text is only available in specific platforms. The DELTARUNE platforms include: PC, Mac, Nintendo Switch, PS4, and possibly more in the future.

If a text is available in all platforms, it will not belong to any of the platform exclusive files. If it is not available in all of them, then the file for the platforms that contain it must be populated with them:

* `pc-exclusive.txt`
* `mac-exclusive.txt`
* `switch-exclusive.txt`
* `ps4-exclusive.txt`

But don't let the "exclusive" name confuse you, if a text is in PC and Mac, but not in the others, it will be in both `pc-exclusive.txt` and `max-exclusive.txt`.

## Control exclusive

Similarly to above, the text is divided in two files for text that can only be accessed with a keyboard or only accessed with a gamepad:

* `keyboard-exclusive.txt`
* `gamepad-exclusive.txt`

## Language exclusive

Same as above, but for languages:

* `english-exclusive.txt`
* `japanese-exclusive.txt`

## Chapter equivalent text

Chapter exclusive text is meant to have only groups of TWO text, which each correspond to the exact same implementation. They will be the exact same if they are "copy pastes" of the Chapter 1 object, with the Chapter 2 features worked on. Place them in `chapter-equivalent.txt`

## Gameplay equivalent text

Text that looks the same, and plays out the same, in very similar spots. This is the most arbitrary of the classes, and as such each text group should have a good explanation on why it should be considered equivalent. Place them in `equivalent-ch1.txt` and `equivalent-ch2.txt`.