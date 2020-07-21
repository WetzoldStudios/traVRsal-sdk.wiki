# Introduction

One typical way to show data in a UI is to have a reference to a UI element and set the content of this element programmatically (e.g. SetText("My Value")). This requires the data to know where it will be displayed or some logic in-between.

An alternative is data binding, where the flow is reversed. The UI only states, what data should be filled in and the system then fetches this data at the right point in time (e.g. once on start-up or continuously). This has the big advantage, that the whole UI can be created in a descriptive fashion without any coding. Since C# is not available in traVRsal this is the method of choice whenever data is to be shown.

# Named Elements

Not everything concerns pure data but also structure. In order for traVRsal to know where to load level cards into or which element the settings dialog is, these elements can be annotated. The `Named Identifier` component contains a number of elements that can be specified:

* GameOverDialog
* SettingsDialog
* LevelDetailsDialog
* LevelsRoot
* NoLevelSettingsHint
* LevelSettingsRoot

# Action, Value & Decision Bindings

## Actions

* DoOpenLevelDetailsDialog
* DoCloseLevelDetailsDialog
* DoOpenSettingsDialog
* DoCloseSettingsDialog
* DoPause
* DoReturnToMain
* DoStartLevel
* DoUnpause

## Values

* OriginalValue: Will perform variable replacement inside the referenced components, like the text of a text mesh, e.g. "Hello {PlayerName}"
* AppVersion
* LevelCategory
* LevelCover
* LevelLongDescription
* LevelName
* LevelShortDescription
* LevelTime
* PlayerDistance
* PlayerName
* SettingDebugMode
* SettingPadding
* SettingTileCount
* SettingTileSizeHint
* StatAccuracy
* StatDeaths
* StatDistanceWalked
* StatPlayerDamage
* StatPoints
* StatShotsFired
* StatShotsHit
* StatTargets
* StatTargetsDestroyed
* StatTargetsDestroyedRatio
* StatTimeOnCriticalPath

## Decisions

* ShowStatAccuracy
* ShowStatDeaths
* ShowStatDistanceWalked
* ShowStatPoints
* ShowStatTargets
* ShowStatTimeOnCriticalPath
* ShowDetailStatAccuracy
* ShowDetailStatDeaths
* ShowDetailStatDistanceWalked
* ShowDetailStatPlayerDamage
* ShowDetailStatPoints
* ShowDetailStatTargets
* ShowDetailStatTimeOnCriticalPath