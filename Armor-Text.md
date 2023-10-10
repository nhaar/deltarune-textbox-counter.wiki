The `scr_armorinfo` function sets a series of temporary variables with text associated with an armor piece. The variables are all assigned with their string already, so extracting the id from them is not doable. To circumvent this, this script can be edited to create other temporary variables mirror to the original ones, but for their string ids.

These are all the places this function is called in chapter 2

# `scr_fusion_queue`
Here, a few of the elements of the arrays `fusionIngredientName1`, `fusionIngredientName2` and `fusionResultName` are set to `armornametemp`.

The elements of `fusionIngredientName1` are passed to `optionCommentA` and `fusionIngredientName2` to `optionCommentB`. Those are both then read and drawn in the screen with `draw_text_transformed`.

## Draw option comments

To detect the string id of a drawn option comment, what can be done is use parallel arrays to `fusionIngredientName1` and `fusionIngredientName2`, containing the string id instead. Then, parallel arrays to `optionCommentA` and `optionCommentB`, followed finally by placing an "append line" call after the text is drawn, supplying the string id via the parallel arrays.

# `scr_itemget_anytype_text`
# `obj_darkcontroller`
# All shops