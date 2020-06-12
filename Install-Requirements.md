## REQUIRED - You MUST do these, if you are having issues please uninstall/reinstall the following.

* Latest DotNet Framework https://www.microsoft.com/net
* DirectX 11: https://support.microsoft.com/en-us/kb/179113
* Update your Graphics Driver to latests release (not beta) version
* Only Windows 10 has been tested, previous versions (XP, 7, 8) are NOT guaranteed to work and support will be limited.

## For Sprite Viewing

* Terraria must be installed using Steam. If not, the data files must be in your steam folder, normally
  * 64bit: `Program Files (x86)\Steam\steamapps\common\Terraria\content`
  * 32bit: `Program Files\Steam\steamapps\common\Terraria\content`
* Non-steam versions of Terraria will not be supported (however, you might be able to get them to work with the steps below)
* If you don't have Terraria installed on the PC you are using there will be no sprite visualization, but the application should still work if you meet the other requirements.
  * If you don't have Terraria installed but have a copy of Terraria/Content e.g. shared network drive, virtual machine, USB drive, etc., you can uncomment and edit `<AltC>` in settings.xml to point to your custom Terraria/Content location.

## Note

* Some older integrated graphics chipsets, old netbooks/laptops, may not work! TEdit may or may not work with these older integrated graphics chipsets.
* nVidia 770 are known to have issues with certain driver versions, please update and reinstall DirectX/.Net
* If you have the option of using Integrated Graphics or GPU (nVidia/ATI) and are having issues, try switching this setting.
