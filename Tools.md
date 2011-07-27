[Back to Contents](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/)

The tool section is located on the left, underneath the top section.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Tools.png]]

Tools are used to change the map in specific ways. To use the tools you must select them by clicking on their individual icons. When they are selected they will have a gold background.

Remember though, the tools will not be able to do anything if none of the 'Enable Painting...' checkboxes are checked.

## Tools Contents
[Eraser Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Eraser)  
[Arrow Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Arrow)  
[Selection Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Selection)  
[Paste Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Paste)  
[Pencil Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Pencil)  
[Brush Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Brush)  
[Fill Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Fill)  
[Spawn Point Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Spawn)  
[Dungeon Point Tool](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/Tools#Dungeon)  
[Sprite Placer Tool](/Tools#Sprite)  

## Eraser Tool
<a name="Eraser"></a>  
Shortcut: {None}

This tool is located at the top middle and looks like a white and pink eraser.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Eraser.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Eraser_Selected.png]]

It removes tiles, walls, and liquids but only if the 'Enable Painting' checkboxes are checked (like any other tool). Another way to think of it, you are 'painting' empty space. This tool can be toggled on or off and is used in conjunction with the other tools.

Because this tool is used in conjunction with the pencil and brush tool the mouse buttons will work the same; left-click free-form erasing, right-click horizontal erasing, left+right vertical erasing.

## Arrow Tool
<a name="Arrow"></a>  
Shortcut: A

The arrow tool looks like an arrow cursor, the same as the one your used to using when using your computer.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Arrow_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Arrow_Tool_Selected.png]]

With the arrow tool selected it is impossible to make any accidental changes to the map. The arrow cursor which is displayed when using this tool can be easier to point at tiles with. This tool should also display no painting template. These properties make the arrow tool useful for getting information on individual tiles, which is displayed in the bottom left corner.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Info_Bar.png]]

With the arrow tool selected you can also right-click on chests to find out what is inside them.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Chest_Contents.png]]

You can also right-click on signs to not only show them, but to edit them too!

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Sign_Editor.png]]

## Selection Tool
<a name="Selection"></a>  
Shortcut: S

The selection tool looks like a blue square. 

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Selection_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Selection_Tool_Selected.png]]

When using this tool you can select a section of the map (as a rectangle) by holding down left-click. If you want to clear the rectangle you can do so by right-clicking somewhere on the map while the selection tool is selected. Here is a selection rectangle drawn in some empty space/air:

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Selection_Area.png]]

While there is a selection rectangle present painting can only be done inside that area including fill; if you want to paint elsewhere you must first remove the rectangle with the right-click. Note that right-clicking when you have another tool selected, like the pencil or brush, will not remove the rectangle.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Selection_Drawing.png]]

This tool is also used to copy part of the map! To do this press Ctrl+C to copy anything within the selection area.

## Paste Tool
<a name="Paste"></a>  
Shortcut: Ctrl+Z

The paste tool looks like a clipboard with a piece of paper stuck to it.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Paste_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Paste_Tool_Selected.png]]

If you have copied something with selection tool you can paste it using the paste tool. To do this first select the paste tool by clicking or using the shortcut. Then, when you move your cursor over the map you will see a slightly faded template of the exact thing you copied. To place the template simply left click.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Pasting.png]]

Note that you copy everything you can see inside the selection area, including empty space. If your pasting template goes over tiles that already exist those tiles will become ghostly to show they will be replaced. You can see this in the picture.

While you copy everything you see (and don't see in the case of air), you do not copy chest contents and so you will paste empty chests. This is because item duplication (weapons, ammo, armor, potions, ect) would be too easy to do, and is not what the map editor is about. This is one of the conditions of the game's developers for TEdit to be accepted by them. If you want to move items from one chest to another (perhaps you are moving world?) you will have to do this manually unless a solution is worked out in the future.

Lastly, you wont be able to select the paste tool if you haven't copied anything! Check out the [Clipboard](Clipboard) section for pasting history and imports.

## Pencil Tool
<a name="Pencil"></a>  
Shortcut: E

The pencil tool looks like a pencil.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Pencil_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Pencil_Tool_Selected.png]]

The pencil tool paints only one tile at a time. This makes it exceptionally useful for painting fine details or irregular shapes. 

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Pencil_Drawing.png]]

If you hold down left-click you will have free drawing - i.e. you can draw in any way you like. If you hold down right-click you can draw a straight horizontal line, perfect for bridges and tunnels. If you hold down left **and** right-click at the same time you can draw vertical straight lines, useful for making vertical tunnels.

## Brush Tool
<a name="Brush"></a>  
Shortcut: B

The brush tool looks like a brush.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Brush_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Brush_Tool_Selected.png]]

The brush tool can paint a wide area of blocks.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Brush_Drawing.png]]

You can change the width and height to suit the size you wish to paint (located top left). The width and height can be changed individually if the square-locking button to the right is not highlighted (click on this to change it).

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Size.png]]

The shape list currently allows you to choose round or square styles of painting. An anchor list allows you to set where the template draws in relation to where the cursor is - for most people this should be fine to just leave at 'Center'.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Shape.png]]

The brush tool also allows you to paint shapes that have a border, useful for painting rooms and liquid containers. To do this click the black rectangle with a yellow border. It is located underneath the square-locking button, on the 'Wall' row.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Border.png]]

Once this is enabled a border will be created on the inner edge of your template, while the center tiles will be erased. The thickness of the border can be changed via the text box or slider, both located on the 'Wall' row. Note that this 'wall' is **not** the same as a background wall and the labels may change in the future to show this.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Border_Drawing.png]]

Like the pencil tool, straight lines can be drawn horizontally (right-click) and vertically (left-click + right-click).


## Fill Tool
<a name="Fill"></a>
Shortcut: {None}

The fill tool looks like tipped bucket with paint coming out.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Fill_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Fill_Tool_Selected.png]]

The fill tool replaces tiles/walls/air with other tiles/walls. Currently you can do a contiguous fill. This means that any tile/wall of the type you have clicked on will be replaced as long as there is a connection to the original.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Fill_Contiguous_Before.png]]

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Fill_Contiguous_After.png]]

You can also use the selection tool to contain a fill action.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Fill_Selection.png]]

Tip: If you want to replace ALL the tiles in an area with one type of tile one way you can do this is to use the selection tool to select that area, press Delete to get rid of any tiles, then use the fill tool to fill that area in.

## Spawn Point Tool
<a name="Spawn"></a>  
Shortcut: {None}

This tool looks like a black square with an 'S' in the middle.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Spawn_Point_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Spawn_Point_Tool_Selected.png]]

This simply places the spawn point (where people first load up) to wherever you place it via left-click. Note that if you set your individual spawn point to a bed ingame that is where you will appear instead, as you would normally expect.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Spawn_Point_Drawing.png]]

This tool is useful if your town is not near the default spawn point, or you are doing a custom map and want them to start in a particular place. Make sure it is not placed on any tiles you wish to keep however, since the game destroys any tiles (but not sprites) that are located at the spawn point when someone enters the game there.

## Dungeon Point Tool
<a name="Dungeon"></a>  
Shortcut: {None}

The dungeon point tool looks like a black square with a 'D' in the middle.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Dungeon_Point_Tool.png]] & [[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Dungeon_Point_Tool_Selected.png]]

This places the position that the 'Old Man' will patrol around. You may need to wait a day or night ingame for the Old Man to appear there. Note that the Old Man will not spawn there (or anywhere) if Skeletron has already been defeated.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Dungeon_Point_Drawing.png]]

This tool is useful if you want him to spawn near an arena you have built especially to fight him, or have relocated your dungeon. He could even have his own room in your base if you so choose, but I wouldn't recommend talking to him at night!

## Sprite Placer Tool
<a name="Sprite"></a>  
Shortcut: {None}

The sprite placer tool doesn't really do anything at the moment. You can create chests with it but its more for testing purposes I believe. The icon will eventually be changed and everything about it will probably be changed so for now you might as well just ignore it!