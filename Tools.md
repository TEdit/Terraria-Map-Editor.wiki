[Back to Contents](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/)

The tool section is located on the left, underneath the top section:

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20top%20section%20and%20tool.png]]

Tools are used to change the map. To use the tools you must click on their individual icons. The tools will not do anything if there is none of the 'Enable Painting' checkboxes are checked.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20tools.png]]

## Eraser
This tool is located at the top middle and looks like a white and pink eraser. 

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Eraser.png]]

It removes tiles, walls, and liquids but only if the 'Enable Painting' checkboxes are checked (like any other tool). Another way to think of it, you are 'painting' empty space. This tool can be toggled on or off and is used in conjunction with the other tools.

Because this tool is used in conjunction with the pencil and brush tool the mouse buttons will work the same; left-click free-form erasing, right-click horizontal erasing, left+right vertical erasing.

## Arrow
The Arrow tool looks like an arrow cursor, the same as the one your used to using when using your computer.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Arrow%20Tool.png]]

With the arrow tool selected it is impossible to make any accidental changes to the map. The arrow cursor which is displayed when using this tool can be easier to point at tiles with. This tool should also display no painting template. These properties make the arrow tool useful for getting information on individual tiles, which is displayed in the bottom left corner.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Info%20Bar.png]]

With the arrow tool selected you can also click on chests to find out what is inside them.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Chest%20Contents.png]]

You can also click on signs to not only show them, but to edit them too!

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Sign%20Editor.png]]

## Selection
The selection tool looks like a blue square. 

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Selection%20Tool.png]]

When using this tool you can select a section of the map (as a rectangle) by holding down left-click. If you want to clear the rectangle you can do so by right-clicking somewhere on the map while the selection tool is selected. Here is a selection rectangle drawn in some empty space/air:

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Selection%20Area.png]]

While there is a selection rectangle present painting can only be done inside that area including fill; if you want to paint elsewhere you must first remove the rectangle with the right-click. Note that right-clicking when you have another tool selected, like the pencil or brush, will not remove the rectangle.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Selection%20Drawing.png]]

This tool is also used to copy part of the map! To do this press ctrl+c to copy anything within the selection area.

## Paste
If you have copied something with selection tool you can paste it using the paste tool. To do this first select the paste tool. Then, when you move your cursor over the map you will see a slightly faded template of the exact thing you copied. To place the template simply left click.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Pasting.png]]

Note that you copy **everything** inside the selection area, including empty space. Also, if your pasting template goes over tiles that already exist those tiles will become ghostly to show they will be replaced. You can see this in the picture.

Also, you wont be able to select the paste tool if you haven't copied anything! Check out the schematic section of the world properties for pasting history and imports.

## Pencil
The pencil tool looks like a pencil.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Pencil%20Tool.png]]

The pencil tool paints only one tile at a time. This makes it exceptionally useful for painting fine details or irregular shapes. 

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Pencil%20Drawing.png]]

If you hold down left-click you will have free drawing - i.e. you can draw in any way you like. If you hold down right-click you can draw a straight horizontal line, perfect for bridges and tunnels. If you hold down left **and** right-click at the same time you can draw vertical straight lines, useful for making vertical tunnels.

## Brush
The brush tool looks like a brush.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Brush%20Tool.png]]

The brush tool can paint a wide area of blocks.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Brush%20Drawing.png]]

You can change the width and height to suit the size you wish to paint (located top left). The width and height can be changed individually if the square-locking button to the right is not highlighted (click on this to change it).

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Size.png]]

The shape list currently allows you to choose round or square styles of painting. An anchor list allows you to set where the template draws in relation to where the cursor is - for most people this should be fine to just leave at 'Center'.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Shape.png]]

The brush tool also allows you to paint shapes that have a border, useful for painting rooms and liquid containers. To do this click the black rectangle with a yellow border. It is located underneath the square-locking button, on the 'Wall' row.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Border.png]]

Once this is enabled a border will be created on the inner edge of your template, while the center tiles will be erased. The thickness of the border can be changed via the text box or slider, both located on the 'Wall' row. Note that this 'wall' is **not** the same as a background wall and the labels may change in the future to show this.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Border%20Drawing.png]]

Like the pencil tool, straight lines can be drawn horizontally (right-click) and vertically (left-click + right-click).

## Fill
The fill tool looks like tipped bucket with paint coming out.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Fill%20Tool.png]]

The fill tool replaces tiles/walls with other tiles/walls. There are currently two different types of fill: contiguous, and whole. You can also apply either of these to a selection.

Left-click does a contiguous fill of the area. This means that any block of the type you have clicked on will be replaced as long as there is a connection to the original tile.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Fill%20Contiguous%20Before.png]]

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Fill%20Contiguous%20After.png]]

You can also use the selection tool to contain a fill action.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Fill%20Selection.png]]

Whole fill means replacing ALL tiles. Currently I am not sure how to do this, if it has been implemented. I'll update when I know (or someone else update this!).

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Fill%20Whole.png]]

## Spawn Point tool
This tool looks like a black square with an 's' in the middle.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Spawn%20Point%20Tool.png]]

This simply places the spawn point (where people first load up) to wherever you place it via left-click. Note that if you set your individual spawn point to a bed ingame that is where you will appear instead, as you would normally expect.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Spawn%20Point%20Drawing.png]]

This tool is useful if your town is not near the default spawn point, or you are doing a custom map and want them to start in a particular place. Make sure it is not placed on any tiles you wish to keep however, since the game destroys any tiles (but not sprites) that are located at the spawn point when someone enters the game there.

## Dungeon Point tool
The dungeon point tool looks like a black square with a 'd' in the middle.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Dungeon%20Point%20Tool.png]]

This places the position that the 'Old Man' will patrol around. You may need to wait a day or night ingame for the Old Man to appear there. Note that the Old Man will not spawn there (or anywhere) if Skeletron has already been defeated.

[[http://www.binaryconstruct.com/teditwiki/Wiki%20Pictures/TEdit%20Dungeon%20Point%20Drawing.png]]

This tool is useful if you want him to spawn near an arena you have built especially to fight him, or have relocated your dungeon. He could even have his own room in your base if you so choose, but I wouldn't recommend talking to him at night!


## Fill Pattern
## Import/Export