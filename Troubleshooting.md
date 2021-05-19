# Log Files

Location: `C:\Users\YOURUSER\AppData\LocalLow\Wetzold Studios\traVRsal\Player.log`

# Reset Settings

To reset the local traVRsal studio settings to default values, delete the following key from the registry: 

`Computer\HKEY_CURRENT_USER\Software\Wetzold Studios\traVRsal`

# Potential Issues

* No write access (will result in /Base not being available due to download issues)
  * make sure it is not installed into a write-protected directory like `C:\Program Files`, rather select something like `C:\traVRsal`
  * check firewall
  * check virus scanner

# My Worlds Are Very Big in Size

Currently Unity does not offer a native utility to detail files inside an Addressable. You can use a tool provided by a Unity employee which is also used to optimize the core traVRsal levels and is therefore known to work. It just needs a bit of setup first:

https://github.com/faelenor/asset-bundle-analyzer

Example Call: 

`python analyzer.py "C:\Program Files\Unity\Hub\Editor\2020.1.17f1\Editor\Data\Tools" "C:\Unity\SpacePirate\ServerData\Worlds\SpacePirate\Android"`

Inside DB Browser, start most likely with the `texture_view` table and sort by size descending. This will most likely highlight textures that are too big, either because they are in `4K` or using `High Quality` compression which could be switched to `2K` and `Normal Compression` in many cases.

# My World Does Not Show a Start Button

This most likely hints to a packaging error with the world. In Unity open `Window/Asset Management/Addressables/Groups` and delete all groups except `Built In Data`. Repackage (which will recreate the groups) and check if the error is gone.

# Multiple Errors After Adding SDK ala "GUID... conflicts with..."

There is a bug in the Unity package manager which can cause corrupted imports. This will lead to a `_World.json` folder being created in the `Library\PackageCache\com.wetzold.travrsal.com\Editor` folder. 

Solution 1: Manually remove the line containing `com.wetzold.travrsal.com` from the `Packages\manifest.json` file, switch to Unity and let it finish the import and then re-add the line. This should solve the issue.

Solution 2: Delete the folder `Library\PackageCache\com.wetzold.travrsal.com\Editor\_World.json`

# Consulting

In more difficult cases it makes sense to share the world for investigation. The best way to do so right now is to create a ZIP file out of the `Assets` folder and send it (e.g. with [GoFile](https://gofile.io/uploadFiles)) via (private) message in Discord together with an explanation of expected vs. actual behavior.