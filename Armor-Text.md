# `scr_armorinfo`

Sets a series of temporary variables with text associated with an armor piece.
`>> armornametemp`

`>> armordesctemp`

`>> amessage2temp`

`>> amessage3temp`

`>> amessage4temp`

`>> armorabilitytemp`

# `(scr_armorinfo)armornametemp`

`>> (scr_armorinfo_mine) chararmor1name, chararmor2name, (scr_shopmenu) _itempname, DRAW`

# `scr_armorinfo_all`

`armornametemp` >> `armorname` >> (`scr_armorinfo_mine`) `chararmor1name`, `chararmor2name`, (`scr_shopmenu`) `_itempname`, DRAW

# `scr_fusion_queue`

(`scr_armorinfo`) `armornametemp` >> `fusionIngredientName1`, `fusionIngredientName2`, `fusionResultName`

`fusionIngredientName1` >> `optionCommentA` >> DRAW
`fusionIngredientName2` >> `optionCommentB` >> DRAW

`fusionResultName` >> `obj_fusionmenu.optionText` >> `obj_custommenu.optionText` >> DRAW
`fusionResultName` >> `obj_npc_hammerguy.fusionResultName` >> DRAW
