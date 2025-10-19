# Introduction

Audio is classified into three categories: music, effects and voice. There are corresponding folders in the `Audio` folder. Audio must be referenced by the full file name (without the folder), e.g. dialog1.mp3.

# Audio Groups

All audio is routed through a central mixer. This allows the player to easily adjust the volume for specific categories. This works for all audio played through the engine or the Unity `Audio Source` component. The following groups are available:

* Music
* Ambience
* Speech
* FX

All unassigned audio will be assigned to the FX group automatically. Using the `Named Identifier` component with type `Audio Group` you can specify which group should be used in the `Optional Data` field.

Whenever audio in the speech group is playing, music volume will be lowered automatically for the duration of the speech (ducking).

## Music

It is possible to play two types of music: normal background music and ambient, which is played in addition to the music (e.g. voices in the background of the gallery while music plays for the overall mood). Use the corresponding `Music`, `RandomMusic` and `RandomAmbience` properties.

## Effects

One-off effects, gun sounds etc are triggered through the `Audio` property.

## Voice

There is powerful support for text-to-speech (TTS) backends from Google, Microsoft and Replica. In order to create dialogs and chain audio together, the `SpeechPlayer` component can be used. This way the length of the audio file will be considered automatically. For more elaborate dialogs the `story` concept exists, which makes it really easy to write dialogs like a director would, without the need to create all the necessary Unity components manually.

## Custom Loading Text

By default the description of the world will be spoken using the default voice-over. It is possible to replace that with a custom audio. To do so, replace the `Audio/Voice/LoadingWorld.wav` (created after first packaging) with a file of your own.

If a custom text should be spoken per chapter, place an audio file into the `Audio/Voice` folder following the naming convention `Audio/Voice/CHAPTERKEY-LoadingChapter.wav`.

## Stories

There can be any number of stories in a project. Each story will point to a `.txt` file containing the text and is triggered either automatically or by a custom condition. Each line in the file is a separate statement. Text will be spoken by `voices` defined in the `world.json`. You can use the Constructor  UI to select, preview and add voices. Each voice has a key, which can be freely set, e.g. also to a one letter. This might be handy later since each text line in the story needs to be prefixed by the voice it should be spoken with. 

During packaging, all voice files will be downloaded and all components created on a child node of the story component. You can edit a story at any time and during the next packaging the changes will be incorporated.

There are special commands which can be used to trigger behavior or wait on certain conditions. With these it is possible to create one single story file for the complete world and put it as an additional independant layer on top. Possible commands:

* `[pause:X]`: Pause for X seconds, e.g. [pause:2.5]
* `[waitforzone:X]`: Wait until player reaches specified zone, e.g. [waitforzone:ServiceElevator]
* `[waitforvariable:X]`: Wait until specified variable becomes true, e.g. [waitforvariable:StartElevator]
* `[setvariable:X:value]`: Sets a (bool only for now) variable to a new value, e.g. [setvariable:StartElevator]
* `[incvariable:X]`: Increases a numeric variable by 1, e.g. [incvariable:ElevatorFloor]
* `[decvariable:X]`: Decreases a numeric variable by 1, e.g. [decvariable:ElevatorFloor]
* `//`: Comment line, will be ignored

Example world.json segment:

```
"voices": [
  {
    "backend": "Replica",
    "key": "P",
    "speaker": "Claus (Beta) - Neutral",
    "voice": "5e7636d9-dc61-4ad0-8ea1-468ee2cec723"
  },
  {
    "backend": "Replica",
    "key": "O",
    "speaker": "Alex - Serious",
    "voice": "9e1f66e7-daad-402d-8a87-bc459bbadfc4"
  }
]
```

Example story fragment:

```
P: Operator, I'm in.
[pause:2]
O: Did you make sure nobody followed you?
P: Of course. What's this all about? 
O: The situation is extremely volatile.

[waitforzone:ServiceElevator]
O: Perfect. Get in.

[waitforvariable:StartElevator]
P: So what's going on?
```

## Replica Support (High-Quality AI)

### Setup

* Sign-up for 1h (instead of 30min) of free credits: [My special referral link](https://replicastudios.com/account/signup?referral_code=qaQwj5dn)
* If you want to use the studio (not necessary for stories), install their Unity plugin into your Unity project, you should see a "Connected" indicator in the Replica studio

### Studio Usage

* Create a replica project
* Create a scene, one single scene per world makes most sense due to way the export works later
* Select a character and enter all your lines you want spoken
* Click the download icon and export the scene as `wav`, you can repeat this process as often as you want, anytime
  * This will create a `Replica` folder under Assets the first time you do it
* Whereever you can use the `Speak` property you can now use the special syntax "replica-LINE" to speak that particular line, e.g. `replica-2`

## Misc

tbd: 

* `audio`: path to a .wav file in the same or sub-directory
* `speak`: text to be spoken by TTS. The global `speakLanguage` and `speakVoice` will be used if not otherwise set. It is possible to specify language and voice per entry, by prefixing the text with language and or voice, examples:
  * en-US|Hello this is english text!
  * de-DE|ru-RU-DmitryNeural|Hi das ist Deutsch, gesprochen mit russischem Akzent!

Additional Properties:
* `speakNames` (bool): Will set `speak` property to the value of `name` if not set already
* `speakLanguage` (enum): Language to be used for TTS, see [full list](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support) (default: en-US)
* `speakVoice` (enum): Speaker to be used for TTS, see [full list](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support) (default: en-US-GuyNeural)