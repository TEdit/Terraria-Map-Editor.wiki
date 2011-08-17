[Back to Homepage](https://github.com/BinaryConstruct/Terraria-Map-Editor/wiki/)

These are the first steps you should take towards beginning your epic map editing journey.

## Downloading TEdit
You can download the editor from [[https://github.com/BinaryConstruct/Terraria-Map-Editor]] and selecting Downloads (near the top, on the right), or from [[https://github.com/BinaryConstruct/Terraria-Map-Editor/downloads]]. Please choose the latest package available, which should be located at the top of the list.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Download_Package.png]]

The download is a .zip file, so you need to be able to open .zip files. You also need .Net Framework 4.0 installed on your computer. Check out Microsoft if you do not have this: http://www.microsoft.com/download/en/details.aspx?id=17851.

Once you have downloaded the TEdit zipfile, open it up and extract the contents to somewhere you will be able to easily find.

Note to developers, you can download the source file by clicking on one of the buttons instead:

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Download_Source.png]]

## Loading up the Editor
To load up the editor, navigate to where you extracted it and double-click on the TEdit application (it should have a custom icon which looks different from the rest).

The editor currently looks like this (firefox users: ctrl+mousewheel to zoom in/out, ctrl+0 to reset view, other internet browsers can probably do this too but may use different key combinations):

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit2.7.1_RC3.png]]

## Open and Save Worlds
To start using the editor you must first select a world to edit. This can be done by clicking the Load World button in the top left corner. 

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Load.png]]

**Warning: Back-up your files before you edit anything!**

The location terraria saves the worlds to might be different for different operating systems, but for Windows 7 it should be C:\Users\YOURNAME\Documents\My Games\Terraria\Worlds. The editor is currently able to open .wld files.

Once you have edited your world click the Save World button to save the changes, located next to the Load World button.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Save.png]]

Alternatively you can click the Save World As button and specify what you want the world to be saved as. This is useful for saving the world as a backup version, but remember to switch back to the original afterwards by reloading the original world (or resaving as the original).

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Save_World_As.png]]

To make choosing the right world easier, you can rename any .wld file to the name of your world (or to anything else you so choose as long as it uses standard lettering and numbers). Remember to keep the file extension as a .wld file though.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Worlds.png]]

When using TEdit to save there should always be some version of your world available that has not been touched by TEdit (since you last played the map in Terraria). This means that if for some reason TEdit corrupted the map so it wont load in Terraria you should still have a usable backup. The .bak files are Terraria's backups and the .bak.TEdit files are TEdit's backups - therefore if you think TEdit has done something so your map will not start try replacing your .wld file with you .bak file (delete the .wld, copy the .bak, paste the .bak, rename copy to .wld).

_Binary explains:_

When you save from TEdit, instead of overwriting any files, it copies the existing file to worldname.bak.TEdit, then it saves the world as a new file (with the original file name or name chosen using save-as).

The game backup files, worldname.bak, are not modified in any way by TEdit unless you explicitly open it or use save-as to replace it. In this case, the original worldname.wld file will not be modified.

Of course, even with these backup procedures it is possible to lose your original world, however there should always be at least one valid world file at any given step. Here are some steps showing the process.

Key:
**Bold indicates changed by TEdit saving**, _italic indicates original file_, _**bold and italic indicates a new Terraria save**_.

* Before Editing  
_.wld_, _.bak_ (all files should be valid)  
* Open in TEdit  
_.wld_, _.bak_ (all files should be valid)  
* Save in TEdit  
**.wld**, _.bak_, _.bak.TEdit_ (.wld saved from Terraria and .bak.TEdit should be valid)  
* Save a second time, or more, in TEdit, (.wld is copied to .bak.TEdit instead of being overwritten)  
**.wld**, _.bak_, **.bak.TEdit** (.bak saved from Terraria should be valid)  
* Open in Terraria  
**.wld**, _.bak_, **.bak.TEdit** (.bak saved from Terraria should be valid)  
* Save in Terraria (Terraria will overwrite the .bak with the existing wld file)  
_**.wld**_, **.bak**, **.bak.TEdit** (.wld saved from Terraria should be valid)  

The new .wld file made when Terraria saves indicates that the "original" form of the world is gone, but you are left with a valid edited version of your world (unless Terraria itself screwed up). If you want to restore the world to the original for before you made any edits, I recommend saving the .bak or first .TEdit file to a separate directory.

Notes: If the world fails to open, the .bak should not be overwritten and should still be valid. The above assumes that all saves written by Terraria (game) are valid saves. To restore a backup, simply rename the file extension to .wld. 

## Using the Editor
To pan (move around) the view of your world use the scrollbars located at the bottom and side or hold down the middle-mouse button and move your mouse around. Alternatively, you can click on the minimap/navigator in the bottom right corner.

To zoom in or out of the map roll you mouse wheel. The zooming will occur at the position of your cursor and wont occur at all if the cursor is not within the bounds of the map display. You can also set the zoom level in the box located in the bottom left corner of the editor.

To undo or redo an action use the common shortcuts, Ctrl+Z and Ctrl+Y respectively, or click the buttons at the top of the editor.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Undo_Redo.png]]

You must have undo enabled if you want to be able to undo an action. By default this is enabled, however if you want to disable it you must uncheck the box. You may want to disable it if you are going to paint a really large area at one time because this can quickly fill up available memory and give you an area.

[[http://www.binaryconstruct.com/teditwiki/Wiki_Pictures/TEdit_Enable_Undo.png]]