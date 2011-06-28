# Basic Usage
This page will explain how to download and use the editor.

## Downloading TEdit
You can download the editor from [[https://github.com/BinaryConstruct/Terraria-Map-Editor]] and selecting Downloads (near the top, on the right), or from [[https://github.com/BinaryConstruct/Terraria-Map-Editor/downloads]]. Please choose the latest package available, which should be located at the top of the list.

The download is a .zip file, so you need to be able to open .zip files.

Once you have downloaded the file, open it up and extract the contents to somewhere you will be able to easily find.

## Loading up the Editor
To load up the editor, navigate to where you extracted it and double-click on the TEdit application (it may appear as TEdit.exe if you have file extensions shown). 

## Open and Save Worlds
To start using the editor you must first select a world to edit. This can be done by clicking the Load World button in the top left corner. The editor is currently able to open .wld files.

To save the world you have edited click the Save World button, located next to the Load World button.

To make choosing the right world easier, you can rename any .wld file to the name of your world (or to anything else you so choose as long as it uses standard lettering and numbers).

## Navigating the Editor
* Roll the middle mouse to zoom in/out. The zoom will occur at the position of your cursor and wont occur at all if the cursor is not within the bounds of the map display.
* Use scrollbars or click and drag the middle mouse to pan the view, or use the navigator in the bottom right corner.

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

## Sprite
A sprite is an object in the game that you can usually walk through, like tables and chairs. They can also share space with a liquid, commonly seen with underwater chests. Currently sprite painting has not been implemented. Check the TODO list for information on when this will occur. Some sprites may currently be in the tile list instead, but you will not be able to paint liquids with them as you would normally with a sprite.

# Masks
Masks allow you to paint only over whatever the mask type chosen is. An example would be a stone tile mask; you could paint dirt, or mud, or copper, or gold, or whatever, **only** where there is stone tiles.

## Wall Mask
To enable wall masking you must check the 'Enable Wall Mask' checkbox or the label itself to the right of the checkbox. Enabling this option will make wall painting (but not currently tile painting) only able to paint on walls of the chosen mask type. To paint walls, painting walls must still be enabled (see Background Walls) whether the wall mask (or any mask) is enabled or not.

## Tile Mask
To enable tile masking you must check the checkbox. Enabling this option makes tile painting (but not currently wall painting) only paint on tiles of the chosen type. As with wall painting and wall masks, painting tiles must still be enabled if you want to paint tiles, regardless of whether the mask is enabled or not.

# Tools
Tools are used to change the map. To use the tools you must click on their individual icons. The tools will not do anything if there is none of the 'Enable Painting' checkboxes are checked.

## Arrow
With the arrow tool selected it is impossible to make any accidental changes to the map. The arrow cursor which is displayed when using this tool is easier to point at tiles with. This tool should also display no painting template. These properties make the arrow tool useful for getting information on individual tiles, which is displayed in the bottom left corner. 

## Pencil
The pencil tool paints only one tile at a time. This makes it exceptionally useful for painting fine details or irregular shapes.

## Brush
The brush tool can paint a wide area of blocks. Change the width and height to suit the size you wish to paint. The width and height can be changed individually if the square-locking button to the right is clicked. The shape list currently allows you to choose round or square styles of painting. 

This tool also allows you to paint shapes that have a border, useful for painting rooms and liquid containers. To do this click the black rectangle with a yellow border located underneath the square-locking button on the row called 'Wall

## Selection
## Fill
## Fill Pattern
## Copy/Paste
## Import/Export

## World Settings Editor
