This page is for the current plans and features of the text counter mod.

# Current plan

Most of the text in DELTARUNE has its own text identifier (often referred in the code as the localization string id). The goal of project as a whole goes bigger than this, but for a starter, it will be good to

* Make a mod that accurately tracks when the player has read all the text that has an identifier.

Here you will understand the methods and obstacles for accomplishing this.

# Why track the id?

The ids have advantages and limitations. The advantage of them is that they give each textbox a UNIQUE representation, which is very useful for text strings that look the same in both languages, and for text strings that use text formatting, ie they merge different things together and interpolate variable. Without using the text id, it would be virtually impossible to keep track of all these things.

Their disadvantage is that they do not necessarily yield "unique" text. There will be cases where the same text actually shows up under two different labels, though one could argue whether they are different. This lead to an arbitrariness in terms of choosing what is an actual unique text. The other disadvantage is that not ALL text in the game is actually contained like this. This specially includes text stored as images. As a starter though, it has been decided that it is best to start with the text ids, and treat every other case independently.

# Text from `obj_writer`

`obj_writer` is very useful for us because it is an object that handles MOST of the text in the game, so properly working on it will save most of the work.

The way the object works is by taking a look at the `global.msg`, an array that stores all the strings that are currently "ready to read". When it is created, it copies all of that into its own array called `nstring`, and assigns the message currently being read to `mystring`. It starts at index 0, and every time the player progresses, it fires the `scr_nextmsg` function to go to the next message.

As such, it is actually very easy to keep track of the messages that the object read. Every time it is created, you check what `global.msg[0]` is, and everytime `scr_nextmsg` fires, you check what `mystring` is. The problem is that `global.msg` keeps the actual strings, and not the text ids. In order to figure out what the text id was for each message, we will need to look a bit further.

The approach that is currently being worked for solving this, is to create a parallel array callsed `global.msg_id`, which aims to keep track of the text ids for each index of `global.msg`. For example, make it so when `global.msg[0]` is a string, `global.msg_id[0]` is its string id. This approach (as will be discussed shortly) has worked out for a few cases already, but needs to be fully implemented still.

As it turns out, all the text occurence that uses `global.msg` can be summed up in two cases:

1. The text that calls for the string id EXPLICITLY

2. And the text that calls for it IMPLICITLY

**At the moment, the mod has already succesfully covered up the first case. The current goal is to work on the second case.**

Basically, every time a string id is used, it is done so using one of a few functions that find the localized string if the language is set to Japanese. These functions are:

```
msgnextloc
stringsetsubloc
stringsetloc
msgsetloc
c_msgnextloc
c_msgsetloc
msgnextsubloc
msgsetsubloc
```

(which are, by the way, the functions also needed for the `ExportEnLang.csx` script)

What they do exactly isn't important, except that most of these functions already automatically set the values of `global.msg`, which is very helpful, and these are the functions that fall under case one. Since they set it automatically, it is very easy to modify the functions to not only set `global.msg`, but also set `global.msg_id`. All that is needed is to modify the function arguments and "drill" the string id down to the final function that eventually sets `global.msg_id`.

However, a set of these functions actually don't set `global.msg`, and instead just return back the value of the string, acting as a sort of final converter of the strings, only being demanded to ensure the string is either English or Japanese text. In these cases, `global.msg` is set MANUALLY, and there is (as far as is known) no specific way to easily assign `global.msg_id` the id of the `global.msg` elements. Thus, each use case of `global.msg` must be handled separately, and these cases encompass the "second case" enumerated above.

## How to figure out the id from the second case?

This is currently the important question to solve. For reference, the functions that are relevant here are:

```
stringsetsubloc
stringsetloc
```

that is, all occurences of this case will call those functions. Here we will list the cases that need solving

### Simple `global.msg` assignment

* STATUS: SOLVED

In this case, the game will directly assign, eg

```gml
global.msg[0] = stringsetloc("I am a textbox", "i_am_the_text_id")
```

**ATTEMPTED SOLUTION**

Use the script to find every instance of an assignment, match to find the text id, and the index, and immediately below add an assignment
to `global.msg_id`.

REFERENCE: Use `^(?!.*global\.msg.*stringsetloc).*stringsetloc.*$` to search for all other use cases of `stringsetloc`

### Armor info related text

See: [[Armor Text]]

# Testing that needs to be done

* CHECK if there are any cases where `obj_writer` is created, but not actually used. If there are, it would lead to whathever message being on `global.msg[0]` to be incorrectly marked as read.