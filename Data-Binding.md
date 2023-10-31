# Introduction

One typical way to show data in a UI is to have a reference to a UI element and set the content of this element programmatically (e.g. SetText("My Value")). This requires the data to know where it will be displayed or some logic in-between.

An alternative is data binding, where the flow is reversed. The UI only states, what data should be filled in and the system then fetches this data at the right point in time (e.g. once on start-up or continuously). This has the big advantage, that the whole UI can be created in a descriptive fashion without any coding. Since C# is not available in traVRsal this is the method of choice whenever data is to be shown.

# Named Elements

Not everything concerns pure data but also structure. In order for traVRsal to know where to load world cards into or which element the settings dialog is, these elements can be annotated. The `Named Identifier` component contains a number of elements that can be specified:

* Pivot
* InventoryItem
* HeightAffector
* GameOverDialog
* SettingsDialog
* PlayerDialog
* MultiplayerDialog
* MultiplayerInfoDialog
* AvatarDialog
* InterstitialDialog
* IntroductionDialog
* SupportDialog
* CreateWorldsDialog
* FailedEntitlementCheckDialog
* TopDownPath
* InfoDialog
* InfoDialogText
* InfoDialogMainAction
* InfoDialogAlternativeAction,
* WorldDetailsDialog
* WorldDetailsDialogPosition
* WorldsListRoot
* WorldPlacement
* WorldBrowserDialog
* WorldBrowserDialogPosition
* WorldStartButton
* WorldTestimonials
* ChaptersDialog
* ChaptersListRoot
* ChapterCover
* ChapterPrice
* FeaturedWorldsRoot
* FeaturedWorldsListRoot
* ChallengesDialog
* ChallengesListRoot
* GlobalLeaderBoardRoot
* GlobalLeaderListRoot
* WorldOverallLeaderListRoot
* WorldSpeedLeaderListRoot
* WorldAccuracyLeaderListRoot
* WorldSettingsRoot
* NoWorldSettingsHint
* NoChallengesHint
* MainMenuRoot
* MainMenuModalCanvasRoot
* AvatarName
* AudioType
* TheaterRoot
* AutoParent
* Object

# Global Binding

Using the `DataBinding` component values and actions can be wired to the world or the game UI. A typical example is a text that should be shown, like a zone timer. The process to create that would be:

* Create a `TextMeshPro` object
* Add the `DataBinding` component and drag the TMP component into the `Target` field
* Select the appropriate binding from the `Reference` list

Supported target elements are: 
* The current game object (leave target component empty), e.g. for "Show..." bindings
* TextMeshPro & TextMeshProUGUI text
* Unity UI slider, button
* Unity renderer
* Unity behaviours
* Michsky Shift UI: SwitchManager
* Michsky Dark UI: SwitchManager
* Michsky Modern UI Pack: ProgressBar
* travRsal TriggerReactor

It is possible to use multiple data bindings in one text through placeholders. To activate that mode use `Reference` `Original Value`. 

Example: `You have {WorldTimer} seconds left to escape {WorldName}.`

## Actions

* DoOpenWorldDetailsDialog
* DoCloseWorldDetailsDialog
* DoOpenSettingsDialog
* DoCloseSettingsDialog
* DoOpenPlayerDialog
* DoClosePlayerDialog
* DoCloseInfoDialog
* DoAlternativeInfoDialogAction
* DoOpenChallengesDialog
* DoCloseChallengesDialog
* DoOpenCreateWorldsDialog
* DoCloseCreateWorldsDialog
* DoCloseWorldBrowserDialog
* DoOpenMultiplayerDialog
* DoCloseMultiplayerDialog
* DoCreateRandomRoom
* DoQuit
* DoPause
* DoUnpause
* DoReturnToMain
* DoReturnToMainInterstitial
* DoPostChallenge
* DoStartWorld
* DoStartWorldDownload
* DoStartRandomChallenge
* DoReplayWorld
* DoPlayWorldTrailer
* DoSetDebugMode
* DoSetMetricSystem
* DoSetHaptics
* DoSetHQShaders
* DoSetPassthrough
* DoSetChallengeGhosts
* DoSendReport
* DoSendDelayedReport
* DoLogout
* DoClearCache
* DoResetSettings
* DoResetHints
* DoChallengeFilterMine
* DoChallengeFilterOthers
* DoChallengeFilterPlayspace
* DoChallengeFilterNotBeaten
* DoChallengeFilterBeaten
* DoChallengeFilterBest
* DoOpenSDKWebsite
* DoLeaveParty
* DoSwitchToControllers
* DoSwitchToWalking
* DoIncStickModeX
* DoDecStickModeX
* DoIncStickModeY
* DoDecStickModeY

## Prompting a Keyboard

* EnterLogin
* EnterNickname
* EnterNicknameWithTerms
* EnterPassword
* EnterRPMCode
* EnterRoomCode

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
* WorldPrice
* WorldTime
* WorldUpdate
* WorldUpdateRelative
* WorldSize
* WorldOwner
* WorldCreators
* WorldLives
* ZoneTime
* ZoneTimer
* PlayerDistance
* PlayerDistanceNoUnit
* PlayerName
* PlayerNameWithAnonHint
* PlayerLogin
* PlayerAvatarUrl
* PlayerImage
* PlayerLives
* SupportPackageCount
* MPPlayerCount
* MPPlayerNames
* MPPlayerNamesWithDetails
* MPRoomName
* MPHostName
* MPWorldName
* MPMaxPlayArea 
* AmmunitionRemaining
* Item
* Points
* AllTargets
* RemainingTargets
* FirstRemainingTarget
* Health
* ObjectHealth
* TimeElapsed
* SlowMotionCooldownRemaining
* DistanceWalked
* SettingPadding
* SettingTileCount
* SettingTileSizeHint
* SettingRenderScale
* SettingLocomotionMethod
* SettingStickModeX
* SettingStickModeY
* StatAccuracy
* StatDeaths
* StatDistanceWalked
* StatDistanceWalkedNoUnit
* StatPlayerDamage
* StatPoints
* StatRuns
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
* ShowIfMPPossible
* ShowIfMPHost
* ShowIfInMPSession
* ShowIfNotPassthrough
* ShowPlayerLogin
* ShowPlayerLoggedIn
* ShowCustomPlayerImage
* ShowIfPlatformPlayer
* ShowIfCommunityWorld
* ShowIfRecordingAvailable
* ShowIfHaptics
* ShowIfControllerMovement
* ShowIfInMainMenu
* ShowWorldDownload
* ShowWorldStart
* ShowWorldPurchase
* ShowWorldPurchaseChapterAlternative
* ShowWorldChallenges
* ShowWorldStatistics
* ShowWorldLeaderboards
* ShowWorldTrailer
* ShowWorldTestimonials

# Source Bindings

Some elements provide additional data that can be retrieved, e.g. image meta data.

## Image Assignments

* ImageOrigin
* ImageOriginLogo
* ImageName
* ImageDescription
* ImageDescriptionOrName
* ImageDate
* ImageAuthor
* ImageAuthorLink
* ImageLink
* ImageAudio
* ImageSpeech
* ImageSpeechOrDescription
* ImageRatingsCount