# Introduction

One typical way to show data in a UI is to have a reference to a UI element and set the content of this element programmatically (e.g. SetText("My Value")). This requires the data to know where it will be displayed or some logic in-between.

An alternative is data binding, where the flow is reversed. The UI only states, what data should be filled in and the system then fetches this data at the right point in time (e.g. once on start-up or continuously). This has the big advantage, that the whole UI can be created in a descriptive fashion without any coding. Since C# is not available in traVRsal this is the method of choice whenever data is to be shown.

# Named Elements

Not everything concerns pure data but also structure. In order for traVRsal to know where to load world cards into or which element the settings dialog is, these elements can be annotated. The `Named Identifier` component contains a number of elements that can be specified:

* GameOverDialog
* SettingsDialog
* PlayerDialog
* InfoDialog
* InfoDialogText
* WorldDetailsDialog
* WorldDetailsDialogPosition
* WorldsListRoot
* FeaturedWorldsListRoot
* WorldPlacement
* WorldBrowserDialog
* WorldBrowserDialogPosition
* ChallengesDialog
* ChallengesListRoot
* HighscoreListRoot
* NoWorldSettingsHint
* NoChallengesHint
* WorldSettingsRoot
* InterstitialDialog
* IntroductionDialog
* CreateWorldsDialog
* Pivot

# Global Bindings

## Actions

* DoOpenWorldDetailsDialog
* DoCloseWorldDetailsDialog
* DoOpenSettingsDialog
* DoCloseSettingsDialog
* DoOpenPlayerDialog
* DoClosePlayerDialog
* DoCloseInfoDialog
* DoOpenChallengesDialog
* DoCloseChallengesDialog
* DoOpenCreateWorldsDialog
* DoCloseCreateWorldsDialog
* DoCloseWorldBrowserDialog
* DoPause
* DoUnpause
* DoReturnToMain
* DoReturnToMainInterstitial
* DoPostChallenge
* DoStartWorld
* DoStartWorldDownload
* DoStartRandomChallenge
* DoSetDebugMode
* DoSetMetricSystem
* DoLogout
* DoClearCache
* DoResetSettings
* DoChallengeFilterMine
* DoChallengeFilterOthers
* DoChallengeFilterPlayspace
* DoChallengeFilterNotBeaten
* DoChallengeFilterBeaten
* DoChallengeFilterBest

## Prompting a Keyboard

* EnterLogin
* EnterNickname
* EnterNicknameWithTerms
* EnterPassword

## Values

* OriginalValue: Will perform variable replacement inside the referenced components, like the text of a text mesh, e.g. "Hello {PlayerName}"
* AppVersion
* UnitLong
* UnitShort
* WorldCategory
* WorldCover
* WorldShortDescription
* WorldLongDescription
* WorldName
* WorldTime
* WorldUpdate
* WorldUpdateRelative
* WorldSize
* WorldOwner
* WorldCreators
* PlayerDistance
* PlayerDistanceNoUnit
* PlayerName
* PlayerNameWithAnonHint
* PlayerLogin
* AmmunitionRemaining
* Points
* TimeElapsed
* SlowMotionCooldownRemaining
* SettingPadding
* SettingTileCount
* SettingTileSizeHint
* StatAccuracy
* StatDeaths
* StatDistanceWalked
* StatDistanceWalkedNoUnit
* StatPlayerDamage
* StatPoints
* StatShotsFired
* StatShotsHit
* StatTargets
* StatTargetsDestroyed
* StatTargetsDestroyedRatio
* StatTimeOnCriticalPath
* ChallengePlayer
* ChallengeStatAccuracy
* ChallengeStatDeaths
* ChallengeStatDistanceWalked
* ChallengeStatPlayerDamage
* ChallengeStatPoints
* ChallengeStatShotsFired
* ChallengeStatShotsHit
* ChallengeStatTargets
* ChallengeStatTargetsDestroyed
* ChallengeStatTargetsDestroyedRatio
* ChallengeStatTimeOnCriticalPath
* ChallengesPosted
* ChallengesPostedBeaten
* ChallengesPostedBeatenPercentage
* ChallengesPostedTries
* ChallengesBeaten
* ChallengesBeatenBest
* ChallengesRemaining
* ChallengesBeatenRemainingPercentage

## Decisions

* ShowStatAccuracy
* ShowStatDeaths
* ShowStatDistanceWalked
* ShowStatPoints
* ShowStatTargets
* ShowStatTimeOnCriticalPath
* ShowPostChallenge
* ShowIfChallengeMode
* ShowIfChallengeWonNormal
* ShowIfChallengeWonBest
* ShowIfChallengeWon
* ShowIfBeta
* ShowIfOffline
* ShowPlayerLogin
* ShowPlayerLoggedIn
* ShowWorldDownload
* ShowWorldStart
* ShowWorldChallenges
* ShowWorldStatistics

# Source Bindings

Some elements provide additional data that can be retrieved, e.g. image meta data.

## Image Assignments

* ImageOrigin
* ImageName
* ImageDescription
* ImageDate
* ImageAuthor
* ImageAuthorLink
* ImageLink
* ImageRatingsCount