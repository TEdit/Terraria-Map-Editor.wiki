[Back to Contents](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/)

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20top%20section.png]]

The terraria world is made up of background walls, tiles, liquids and sprites. Tiles and liquids can **not** share the same space. Tiles and sprites can **not** share the same space. Liquids and sprites **can** share the same space in the game, but not currently in the editor. Background walls can share space with everything.

## Background Walls
Background walls are the walls that are present in the background of a house, dungeon, or in the dirt layer. For a house to be considered a house (for npcs to move in, to stop mob spawns, and to set a bed) [certain background walls](http://wiki.terrariaonline.com/Wall) must be present. Background walls share space with everything.

In order to begin painting background walls the 'Enable Painting Walls' checkbox must be checked (enabled). This means it must have a tick in it. You can do this by clicking on the checkbox or the label itself to the right of the checkbox.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Enable%20Painting%20Walls.png]]

Once you have enabled wall painting you can then choose the type of background wall you want to paint. To do this click on the name of the currently chosen wall or the arrow next to it. This will bring up a list of walls that you can choose from by clicking on the wall type you want.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Wall%20Choice.png]]

## Tiles
Tiles are the solid blocks that make up the world. They can not share space with anything other than a background wall.

As with walls, you must enable painting in order to paint tiles and this is done in the exact same way i.e. by checking the checkbox. You can also choose the tile type, again the same as wall choosing. Tile painting overrides liquid painting.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Enable%20Painting%20Tiles.png]]

Note: For the moment, some sprites may exist in this list and not all tiles are currently implemented.

## Liquids
In the editor you can place liquids anywhere there is not a tile and they will stay there. However, once you load up the map in the game they will adhere to gravity and fall down if they can. If you want them to stay where you placed them in the editor you must contain them there.

Like before, liquids must be enabled to be painted. You can choose water or lava by clicking on the name of the liquid you want to paint or the radio button next to it. 

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Enable%20Painting%20Liquids.png]]

Liquids can only be painted where there are no tiles. Liquids will draw over other liquids. Note how in this picture the tiles have not been changed when painted over with liquids:

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Liquid%20Painting.png]]

If tile painting is enabled it will override the liquid painting, i.e. you will paint the tile and not the liquid. To paint the liquid you **must** uncheck the 'Enable Tile Painting' checkbox. 

## Sprites
A sprite is an object in the game that you can usually walk through, like tables and chairs. They can also share space with a liquid, commonly seen with underwater chests. Currently sprite painting has not been fully implemented. Check the TODO list for information on when this will occur. Some sprites may currently be in the tile list instead, but you will not be able to paint liquids with them as you would normally with a sprite.

If you download a schematic package you should be able to import and paste sprites from that. These packages should be available in the download section.