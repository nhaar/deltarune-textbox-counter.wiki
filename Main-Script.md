This is the script that creates the mod itself.

# How the mod tracks the textboxes

Since we are using text ids to track the textboxes, we need to be able to save them whenever their associated string is drawn. The approach the mod has done on this is by using the following technique:

1. Burn the string inside the text
2. Make sure nothing breaks until the text is read
3. Read and filter the burned information with the use of the draw functions.

In short, consider that everytime the text id is used, it is passed as the argument of a function. All the functions that take a text id also take the text string as an argument. Depending on the function exactly, it may call other functions, but in the end, there is a function that reads the id and chooses whether to keep the English text or use the Japanese text. (In the case of Chapter 1, only the text id is supplied, since it uses that to read both Japanese and English). After the text id is used, it is basically abandoned, and it becomes difficult to know the origins of the text, once it is actually drawn.

Because not all text is drawn after the text id is used, and because it doesn't happen at the same time either, we can't track the text when the function is called. We have to wait, and there's a large number of cases on how the string is handled after that - including more complicated cases such as strings being put together and etc.

Thus, to circumvent this issue, the approach is to "redefined" the data structure and merge both the text string and the text id. That can't be done any better than just using an actual string for that, which is why the solution was to "burn in" that is, just explicitly write the text id in the text string.

That is step 1. That way, once step 3 eventually happens, we will have the string to read and then we can discard the text id part, and then mark the text as read.

In order to burn in, the code uses a simple delimiter, for example `TEXT_DELIMITER`, which must only be unique and never used by the game in any string, so that whenever we see that, we know we must remove it.

As may be obvious, modifying the string means that everything that uses it must also be modified accordingly, otherwise the game will break. That's step 2.

The ways the text strings are used can be summed up in 3 blocks:

1. The actual drawing, which is what we want to target in the end. All draw functions of the game will be taking care of a string
2. String manipulation functions like `string_length`.
(3. will be discussed in a bit)

These two both fall into the same group that all we need to do is basically redefine their functions that use it. The drawing functions are the last thing the text goes through. So, we modify all draw functions such that their string argument will be CLEANED before drawn, and if any text id is found, it is counted as saved.

String manipulation functions don't actually need to know anything about the text id. We just need to redefine them to ignore that completely, CLEAN it without saving any progress.

So one of the parts of the script is just that: It takes a series of function names, and it searches them in the code, creates a new version of them where everything is the same except the target string argument, and then search all the code for all mentions of the old function and replace with the new one.

Unfortunately, there are more subtle cases than just function calls. Sometimes the string will be used for an operation like comparison, or the string is used for something else, and not for actual reading, but they still use the text id. For such cases, we treat those exceptions cases by cases - that's what the exception case part of the code is. You list the code entries that you have a text id call that you want to ignore.

# Text functions

There is a specific group of functions used in Chapter 2, some of them interacting with each other, like `msgsetloc`. They all need to be changed, but they are changed very slightly.

# `obj_writer`

This object is a bit of an exception on how the draw functions are handled. This object is the one time in the game where the message is actually broken into pieces, and each char is drawn individually. Because of that, the drawing approach does not work very well. Thankfully, it is a very simple fix and this object covers the majority of the textboxes too. The object accesses the messages from `global.msg`, an array. To properly read it, we can just check whenever the object is created, and see what text id is in `global.msg[0]`. Then, there is a script `scr_nextmsg` which skips to the next message. All needed is to clean the textbox that is assigned by this script, and count any text ids in there as well. And that's it!