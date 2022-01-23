# Introduction

# Custom Loading Text

By default the description of the world will be spoken using the default voice-over. It is possible to replace that with a custom audio. To do so, replace the `Audio/Voice/LoadingWorld.wav` (created after first packaging) with a file of your own. Then create an empty file `LoadingWorld.wav.json` right next to it. This will tell the packaging script not to touch that file.

# Voice-Overs

## Replica Support (High-Quality AI)

### Setup

* Sign-up for 1h (instead of 30min) of free credits: [My special referral link](https://replicastudios.com/account/signup?referral_code=qaQwj5dn)
* Install their Unity plugin into your Unity project, you should see a "Connected" indicator in the replica studio

### Usage

* Create a replica project
* Create a scene, one single scene per world makes most sense due to way the export works later
* Select a character and enter all your lines you want spoken
* Click the download icon and export the scene as `wav`, you can repeat this process as often as you want, anytime
  * This will create a `Replica` folder under Assets the first time you do it
* Whereever you can use the `Speak` property you can now use the special syntax "replica-LINE" to speak that particular line, e.g. `replica-2`

## Default AI

tbd: 

* `audio`: path to a .wav file in the same or sub-directory
* `speak`: text to be spoken by TTS. The global `speakLanguage` and `speakVoice` will be used if not otherwise set. It is possible to specify language and voice per entry, by prefixing the text with language and or voice, examples:
  * en-US|Hello this is english text!
  * de-DE|ru-RU-DmitryNeural|Hi das ist Deutsch, gesprochen mit russischem Akzent!

Additional Properties:
* `speakNames` (bool): Will set `speak` property to the value of `name` if not set already
* `speakLanguage` (enum): Language to be used for TTS, see [full list](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support) (default: en-US)
* `speakVoice` (enum): Speaker to be used for TTS, see [full list](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support) (default: en-US-GuyNeural)