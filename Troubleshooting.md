# Log Files

Location: C:\Users\YOURUSER\AppData\LocalLow\Wetzold Studios\traVRsal\Player.log

# Reset Settings

To reset the local editor settings to default values, delete the following key from the registry: 

`Computer\HKEY_CURRENT_USER\Software\Wetzold Studios\traVRsal`

# Consulting

In more difficult cases it makes sense to share the world for investigation. The best way to do so right now is to create a ZIP file out of the `Assets` folder and send it (e.g. with [GoFile](https://gofile.io/uploadFiles)) via (private) message in Discord together with an explanation of expected vs. actual behavior.

# Potential Issues

* No write access (will result in /Base not being available due to download issues)
  * make sure it is not installed into a write-protected directory like `C:\Program Files`, rather select something like `C:\traVRsal`
  * check firewall
  * check virus scanner