# First Installation

It's typically best to start with downloading Tiled, Unity and the traVRsal studio application. For the package you will also need Git (version control system). The app will guide you through the rest of the process.

* Git
  * Install `Git for Windows` from [the official site](https://git-scm.com/download/win)
  * No further settings are needed as the SDK repository is public
  * It's typically best to restart the PC once to have all paths register correctly
* Unity
  * If you have not installed Unity Hub already do so from the [download page](https://unity3d.com/get-unity/download)
  * Inside Unity Hub install `Unity 2021.1.28` (it needs to be this exact version)
  * Add the Android and the IL2CPP Windows modules
  * Create a new empty project from template `3D (URP)` to contain your worlds and save it
* Tilemap Editor
  * Install `Tiled` from [itch.io](https://thorbjorn.itch.io/tiled) (free, version 1.7 at time of writing, newer versions typically work just fine)
* traVRsal studio
  * Download the latest version from the [release page](https://github.com/WetzoldStudios/traVRsal-sdk/releases)
  * Expand the zip file into any directory with easy write access (e.g. C:\traVRsal, but not C:\Programs\....)
  * Start `traVRsal.exe`
  * Enter the path to your Unity project
  * Select to add the SDK automatically if not installed yet
  * All checks (potentially except for Tiled) should show check-marks now
* Unity Project
  * Switch back to your Unity project
  * A new menu entry `traVRsal` should be visible
  * If you have installed Tiled into a non-default location: Go to `Edit/Project Settings...`, then to `traVRsal SDK`, enter the path to where you installed Tiled to and close the dialog again
  * Go to `Edit/Project Settings/Player/Other Settings` and set `Active Input Handling` to `Both`
* Final Steps
  * Go back to the `traVRsal studio` and press the `Reload button`
  * You are all set and can proceed directly to `Load World`

# Optional Components

Since final packaging will build for both Android and PC and perform build target switches, it is strongly recommended to install the [Unity Accelerator](https://docs.unity3d.com/Manual/UnityAccelerator.html), which makes this many times faster after the initial build.

* Download Windows version
* Choose any host name and either self-signed or insecure when prompted
* In the Unity Cache Server preferences enter the IP and port, e.g. 192.168.178.17:10443 and check that the connection works

Some additional packages can enhance the development experience while creating worlds. Check the [Unity Components](Unity-Components) page for a full list.

If you are on Linux or want to build for Linux because you have a co-owner who wants to test on Linux, install also the Linux (IL2CPP and Mono) modules through the Unity hub.

# Updates

## traVRsal Studio

It is strongly recommended to always use the latest version of the traVRsal studio. It will inform you if a new version is available. To update, just download the new zip file and expand it. Deleting the old installation is recommendable to ensure there are no side-effects but should not really matter right now.

## SDK

The traVRsal studio will inform you if there are new versions of the SDK available and provide an option to automatically update it for you.