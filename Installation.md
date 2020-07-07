# First Installation

It's typically best to start with downloading Tiled, Unity and the PC editor app. For the package you will also need Git (version control system). The app will guide you through the rest of the process.

* Git
  * Install `Git for Windows` from [the official site](https://git-scm.com/download/win)
  * Most likely you will need to restart your PC once to have everything register correctly in the paths
* Unity
  * Install the latest `Unity 2019.4` version from the [Unity download page](https://unity3d.com/get-unity/download/archive)
  * Create a new empty project from template `Universal Render Pipeline` to contain your levels and save it
* Tilemap Editor
  * Install `Tiled ` from [itch.io](https://thorbjorn.itch.io/tiled) (free, version 1.4.1 at time of writing, newer versions typically work just fine)
* PC Editor
  * Download the latest version from the [release page](https://github.com/WetzoldStudios/traVRsal-sdk/releases)
  * Expand the zip file into any directory
  * Start `traVRsal.exe`
  * Enter the path to your Unity project
  * Select to add the SDK automatically if not installed yet
  * All checks except for Tiled should show check-marks now
* SDK (only if the automatic installation through the editor did not work)
  * Go to your Unity project directory and navigate into the `Packages` folder
  * Open the `manifest.json` file in a text editor
  * Add the following line at the beginning of the `dependencies` list: `"com.wetzold.travrsal.sdk": "https://github.com/WetzoldStudios/traVRsal-sdk",`
* Unity Project
  * Switch back to your Unity project
  * A new `menu entry traVRsal` should be visible, otherwise something went wrong
  * Go to `Edit/Project Settings...`, then to `traVRsal SDK`
  * Enter the path to where you installed Tiled and close the dialog again
  * Open `traVRsal/Setup` and press the `Setup Tags` button
* Final Steps
  * Go back to the `traVRsal editor` and press the `Reload button`
  * Tiled should now also have a check-mark and the `Load` buttons should be visible
  * You are all set and can proceed directly to `Load Level`

# Optional Components

Some packages can enhance the development experience while creating levels.

* [Odin](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041): the SDK contains an Odin processor file, which enhances many inspectors with additional logic. Not crucial but nice.
* [Flow Canvas](https://assetstore.unity.com/packages/tools/visual-scripting/flowcanvas-33903): creating logic with Flow Canvas will allow you to use many additional nodes and arbitrary C# functionality not available in the simplified XNode version

# Updates

## traVRsal Editor 

It is strongly recommended to always use the latest version of the traVRsal editor. It will inform you if a new version is available. To update, just download the new zip file and expand it. Deleting the old editor installation is recommendable to ensure there are no side-effects but should not really matter right now.

## SDK

The traVRsal editor will inform you if there are new versions of the SDK available and provide an option to automatically update it for you. Alternatively you can delete the `Lock section` inside the `manifest.json` for traVRsal which will trigger Unity to download the latest master version.