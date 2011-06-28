[Back to Contents](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/TEdit-Wiki-Contents)

# Painting
The terraria world is made up of background walls, tiles, liquids and sprites. Tiles and liquids can **not** share the same space. Tiles and sprites can **not** share the same space. Liquids and sprites **can** share the same space in the game, but not currently in the editor. Background walls can share space with everything.

## Background Walls
In order to begin painting background walls the 'Enable Painting Walls' checkbox must be checked (enabled). This means it must have a tick in it. You can do this by clicking on the checkbox or the label itself to the right of the checkbox.

Once you have enabled wall painting you can then choose the type of background wall you want to paint. To do this click on the name of the currently chosen wall or the arrow next to it. This will bring up a list of walls that you can choose from by clicking on the wall type you want.

## Tiles
As with walls, you must enable painting in order to paint tiles and this is done in the exact same way i.e. by checking the checkbox. You can also choose the tile type, again the same as wall choosing. Tile painting overrides liquid painting.

Note: For the moment, some sprites may exist in this list and not all tiles are currently implemented.

## Liquids
Like before, liquids must be enabled to be painted. You can choose water or lava by clicking on the name of the liquid you want to paint or the radio button next to it. Liquids can only be painted where there are no tiles. If tile painting is enabled it will override the liquid painting, i.e. you will paint the tile and not the liquid. To paint the liquid you must uncheck the 'Enable Tile Painting' checkbox. 

## Sprites
A sprite is an object in the game that you can usually walk through, like tables and chairs. They can also share space with a liquid, commonly seen with underwater chests. Currently sprite painting has not been implemented. Check the TODO list for information on when this will occur. Some sprites may currently be in the tile list instead, but you will not be able to paint liquids with them as you would normally with a sprite.