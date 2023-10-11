This page is for the current plans and features of the text counter mod.

# Current plan

Most of the text in DELTARUNE has its own text identifier (often referred in the code as the localization string id). The goal of project as a whole goes bigger than this, but for a starter, it will be good to

* Make a mod that accurately tracks when the player has read all the text that has an identifier.

Here you will understand the methods and obstacles for accomplishing this.

NOTE: This page currently only covers chapter 2 related things. Chapter 1 will be covered in the future!

# Why track the id?

The ids have advantages and limitations. The advantage of them is that they give each textbox a UNIQUE representation, which is very useful for text strings that look the same in both languages, and for text strings that use text formatting, ie they merge different things together and interpolate variable. Without using the text id, it would be virtually impossible to keep track of all these things.

Their disadvantage is that they do not necessarily yield "unique" text. There will be cases where the same text actually shows up under two different labels, though one could argue whether they are different. This lead to an arbitrariness in terms of choosing what is an actual unique text. The other disadvantage is that not ALL text in the game is actually contained like this. This specially includes text stored as images. As a starter though, it has been decided that it is best to start with the text ids, and treat every other case independently.

# General strategy for obtaining the id of a displayed text

Every text string that has an id follows a similar "path" before it gets displayed in the screen. It starts at a source point where both the english string and the string id are passed as arguments of a function. From there, the string will eventually get passed from variable to variable until it will be stored somewhere that will draw the text when needed. In order for the mod to keep track of all text accurately, it needs to **know when each text is drawn and that the string id for the drawn text is**.

The starting point for a variable will have the form

```gml
some_variable = stringsetloc("Some text", "some_id")
```

Note that instead of `some_variable` we could have `some_variable[0]`. As a general nomenclature, we will name both those things under a "variable", and just make the distinction that a variable has both a name and sometimes brackets (indexes).

In order for the text to be read, it will eventually need to be drawn. Before that, it can be passed down to other variables. If we consider other variables, we'll always have something like this

```gml
passed_down = some_variable
```

and after an arbitrary number of such exchanges,

```gml
some_draw_function(passed_down)
```

The goal is to know the text id in the moment the draw function is called. To know that, the strategy we'll be using is what we'll call **parallel assigning**. We start by defining a variable `some_variable_id`, which we'll manually place near the `stringsetloc` call:

```gml
some_variable = stringsetloc("Some text", "some_id")
some_variable_id = "some_id"
```

Then, each time it is exchanged, we must define helper variables

```gml
passed_down = some_variable
passed_down_id = some_variable_id
```

And we can finally draw it, we append the text

```gml
some_draw_function(passed_down)
append_text_line(passed_down_id)
```

It may also be necessary to initiate these helper variables, which are written as 0 by default.

```gml
passed_down = "some initial value"
passed_down_id = 0
```

This defines the main four things we'll be doing in parallel assignment:

1. Function destructuring (getting the text id out of the `stringsetloc` call)
2. Variable exchange (passing down value from one to another)
3. Variable initializing (setting it to 0 near where the original variable is initialized)
4. Line appending (parallel to the drawing of the text, append the line as read)

# Parallel mapping

See: [[Parallel mapping]]

# Text from `obj_writer`

`obj_writer` is very useful for us because it is an object that handles MOST of the text in the game, so properly working on it will save most of the work.

The way the object works is by taking a look at the `global.msg`, an array that stores all the strings that are currently "ready to read". When it is created, it copies all of that into its own array called `nstring`, and assigns the message currently being read to `mystring`. It starts at index 0, and every time the player progresses, it fires the `scr_nextmsg` function to go to the next message.

As such, it is actually very easy to keep track of the messages that the object read. Every time it is created, you check what `global.msg[0]` is, and everytime `scr_nextmsg` fires, you check what `mystring` is. So there you go, you know when MOST of the text in the game is drawn. The problem left is to figure out the string ids.

The approach that is currently being worked for figuring it out is to create a parallel array callsed `global.msg_id`, which aims to keep track of the text ids for each index of `global.msg`. For example, make it so when `global.msg[0]` is a string, `global.msg_id[0]` is its string id.

There's another thing that makes `obj_timer` special and that saves most of the time. As it turns out, there are a small number of functions used to call the text, them being:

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

Except for two of them, (`stringsetloc` and `stringsetsubloc`) all of them assign the values of `global.msg`, and since they take as argument the text string, they can be easily changed to automatically update `global.msg_id` with the correct ids, by changing their arguments and drilling the the string id down to the final function that eventually sets `global.msg_id`.

Doing that doesn't take many lines of code, but takes care of most of the work. The rest of the work needs to be done manually:

* Figure out what draws a text
* Figure out how to get the string id when the text is drawn

# How to figure out the id for strings using `stringsetloc` and `stringsetsubloc`?

This is currently the important matter to work on. Here we list a general approach and all the specific cases worked out so far.

First, the general strategy for how the text is drawn. Usually, text will be drawn by either `obj_writer`, which has more advanced drawing options, but it can be simplified on the `global.msg` array as discussed previous, or by a direct call for a draw text function. Given we know the string id, all we need to do to properly count a textbox is to add it to the count when it is drawn.

Then, to figure out its string id. Different from the previous case where the string id could easily be accessed by modifying the functions, things aren't so simple with `stringsetloc` and `stringsetsubloc`. What they do is they take both the English string and text id, and give out the string for the correct language. However, this is all the information available, so even if we modify those functions we can't do anything with that information, we don't know if it was used in `global.msg` or something else. Unfortunately, the only solution known so far to mitigate this information loss would be to carry out a massive change of code; which thankfully can be done automatically by Undertale Mod Tool, though still requiring careful work to be carried out.

In general, the string will come from an endpoint that will look like

```gml
some_variable = stringsetloc("Some text", "some_text_id")
```
and it will get passed, sometimes through more than one variable, until it eventually gets to the being drawn, or until it gets passed to `global.msg`.

** THE SOLUTION **

To fix this, we will have to resort to a "parallel assignment". Just like how we create a parallel array for `global.msg`, which is `global.msg_id`, we can try doing something similar. Then, we add a parallel assignment to the variable

```gml
some_variable = stringsetloc("Some text", "some_text_id")
some_variable_id = "some_text_id"
```

And when the text is drawn, by some draw function, we can use a `append_text_line` function to save the progress

```gml
some_draw_function(some_variable)
append_text_line(some_variable_id)
```

This reasoning can be used for saving `global.msg_id`, as will be shown next.

## Simple `global.msg` assignment

* STATUS: SOLVED

In this case, the game will directly assign, eg

```gml
global.msg[0] = stringsetloc("I am a textbox", "i_am_the_text_id")
```

**ATTEMPTED SOLUTION**

Use the script to find every instance of an assignment, match to find the text id, and the index, and immediately below add an assignment
to `global.msg_id`.

REFERENCE: Use `^(?!.*global\.msg.*stringsetloc).*stringsetloc.*$` to search for all other use cases of `stringsetloc`

## Armor info related text

* STATUS: WIP

See: [[Armor Text]]

# Testing that needs to be done

* CHECK if there are any cases where `obj_writer` is created, but not actually used. If there are, it would lead to whathever message being on `global.msg[0]` to be incorrectly marked as read.