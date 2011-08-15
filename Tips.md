[Back to Homepage](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/)

The Tips page can be used to share any general tips with others on how to use the editor in particular ways.

## <a name="Contents"></a> Contents

[Troubleshooting](#Troubleshooting)  
[Replacing All Tiles Of One Type](#Replace)  
[Using Schematics To Build](#Schematics)  
[Using Chests](#Chests)  

## <a name="Troubleshooting"></a> Troubleshooting

* Check the file you downloaded is from http://github.com/BinaryConstruct/Terraria-Map-Editor/downloads
* Be sure you extracted all the contents of the zip to a folder (it won't work unless you extract everything)
* Be sure you have .Net 4.0 http://www.microsoft.com/download/en/details.aspx?id=17851
* If it still doesn't work, copy the contents of "log.txt" (in the folder you extracted to) to one of these sites:  
     http://gist.github.com/  
     http://pastebin.com/  
* Finally, create a ticket with a link to your error log here http://github.com/BinaryConstruct/Terraria-Map-Editor/issues

[Back to Contents](#Contents)

## <a name="Replace"></a> Replacing All Tiles Of One Type

You can use masks to easily replace all tiles of one type in your world. 

1. Use the [brush tool](Tools#wiki-Brush)
1. Unlock the ratio
1. Set Height to maximum
1. Set Width to minimum
1. Zoom out
1. Swipe the brush across the map a few times and all tiles of the mask type will be replaced with the brush type.

You may want to disable the undo function if you find the editor starts to slow down or you get an out of memory error.

[Back to Contents](#Contents)

## <a name="Schematics"></a> Using Schematics To Build

You can use a [schematic pack](https://github.com/BinaryConstruct/Terraria-Map-Editor/downloads) to load in many pieces of furniture facing different ways. You can then paste them from the Clipboard to quickly build rooms and bases how you want them.

Other uses include artwork that can be re-pasted as seen fit to give an area a certain theme.

Kyphis's Readme:

_Items placed in impossible locations with revert to their pick-up form when the map is loaded (ie trees flying in the air convert to wood)._
_Large items, such as tables and beds, will revert to their pickup form when the map is loaded if a piece of their structure is missing/out of place (eg a table has 6 squares. If you only have 5 or fewer squares through accidental erasure or placing tiles over the top, when you load the map the table with be in position in pickup form)._

_Mushrooms and Jungle plants will not grow in pots. If you attempt to place them in pots, the game reads it as an impossible locations and behaves accordingly._
_Corals all require the squares directly left, right, and above to be absent on the tile layer (walls and fluids are okay, but nothing else). If there is anything in those squares other than walls or fluids, the game reads it as an impossible locations and behaves accordingly._

_Vegetation is arranged by biome, Grass refers to the "forest" and "floating island" biomes. _
_The Schematics for Trees growing in grass is identical to that for trees growing in corruption and jungle, so these files are interchangable. However, mushroom trees require the correct files for their biome._
_Further notes can be found in the vegetation folder._

_Smashable Pots are created by combining 4 corner pieces with 3 variations to each. The "Smashable Pots" folder contains an Excel Spread sheet (.exl and .exls formats) with a graphical representation of each of the 69 different possible pots. The Row number corresponds to the Schematic File number in that folder._
_The folder "Sub Assembly" contains all 12 different pieces of pot, as well. Letter corresponds to Corner, reading Left to Right, and Number corresponds to Variation based on width (higher number indicates a wider pot piece, ie all 1's creates narrowest pot and all 3's creates widest pot)_

_Grasses and Vines are absent in this Schematics Pack, and will not likely be included in any later releases. The Natures Gift rose is marked as Immature A because that is the corresponding Rose/Flower graphic it has, no other forms of the Natures Gift rose have been observed._

_Mana and Healing potions work to create Alchemy Stations just like normal bottles do. All three bottles can be found in the Crafting subfolder of the Furniture folder._

_All items are provided without a wall behind them, or any liquids. Keep this in mind when building structures and the like (ie place wall after placing these schematics; lava on Fireblossoms to make them bloom, etc)_

Check out the [Clipboard](Clipboard) page for precise information on how to load and paste schematics.

[Back to Contents](#Contents)

## <a name="Chests"></a> Using Chests

Chests can be used to control progress in adventure maps. You can put down chests along a player's journey with better gear in as a reward for passing a trap/puzzle/maze. To edit a chest right-click on it while the [arrow tool](Tools#wiki-Arrow) is selected.

If the map requires that the pickaxe (and/or other tools) are thrown away you could use chests at puzzles with limited amount of blocks stored inside, requiring that the player must figure out how to use the blocks to beat the puzzle. Sand can be particularly useful in this case because of how it is affected by gravity. However, since the player would effectively only have one shot at trying to beat the puzzle it would probably be best if this puzzle was not required to be beaten to carry on with the adventure but would give a good reward if the succeeded in doing so.

In the recent 1.0.6 Terraria patch there are now locked chests! One way to use these in particular is to limit the selection of gear players start out with (or carry on with at certain "checkpoints"). You can do this by putting a golden key(s) in an unlocked chest. Then you can put gear setups in locked golden chests, forcing the player to choose which chest(s) to open. Make sure you signpost what each chest is for though, unless they are meant to be a mystery!

[Back to Contents](#Contents)