# Log Files

Location: C:\Users\YOURUSER\AppData\LocalLow\Wetzold Studios\traVRsal\Player.log

# Reset Settings

To reset the local editor settings to default values, delete the following key from the registry: 

`Computer\HKEY_CURRENT_USER\Software\Wetzold Studios\traVRsal`

# Potential Issues

* No write access (will result in /Base not being available due to download issues)
  * make sure it is not installed into a write-protected directory like `C:\Program Files`, rather select something like `C:\traVRsal`
  * check firewall
  * check virus scanner