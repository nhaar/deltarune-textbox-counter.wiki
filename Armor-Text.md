The `scr_armorinfo` function sets a series of temporary variables with text associated with an armor piece. These variables are:

* `[[armornametemp]]` - Name of the armor
* `armordesctemp` - Description
* `amessage2temp` - Susie equip message
* `amessage3temp` - Ralsei equip message
* `amessage4temp` - Noelle equip message
* `armorabilitytemp` - Armor ability

In this page, we shall try to link all the places these variables are used.

## `armornametemp`

1. `scr_armorinfo_all`

`armornametemp` >> `armorname` >> (`scr_armorinfo_mine`) `chararmor1name`, `chararmor2name`, (`scr_shopmenu`) `_itempname`, DRAW

2. `scr_fusion_queue`

`armornametemp` >> `fusionIngredientName1`, `fusionIngredientName2`, `fusionResultName`

`fusionIngredientName1` >> `optionCommentA` >> DRAW
`fusionIngredientName2` >> `optionCommentB` >> DRAW

`fusionResultName` >> `obj_fusionmenu.optionText` >> `obj_custommenu.optionText` >> DRAW
`fusionResultName` >> `obj_npc_hammerguy.fusionResultName` >> DRAW
