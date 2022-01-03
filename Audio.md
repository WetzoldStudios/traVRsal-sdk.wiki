# Introduction

# Voice-Overs

## Replica Support (High-Quality AI)

Sign-up for 1h of free credits: [My special referral link](https://replicastudios.com/account/signup?referral_code=qaQwj5dn)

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