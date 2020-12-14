# Introduction

While creating a world is starting from scratch, modding is altering something that already exists and where one cannot change the original. The mod is then placed next to the installed app.

# Location

Modding always happens inside a `modding.json` file. This can either be placed into the root or one level deeper in a sub-directory. Multiple files will be combined into one automatically.

# Features

The following modding capabilities exist right now (for more please request these in the Discord).

## Image Data

The `imageLink` attribute identifies the image to override. It is possible to override the following image data attributes: 

* `name`
* `description`
* `author`
* `authorLink`
* `ratingCount`
* `audio`: path to a .wav file in the same or sub-directory
* `speak`: text to be spoken by TTS

Additional Properties:
* `imageFilter` (enum): None, List (will only show images contained in imageData)
* `imageOrder` (enum): Native (Default), List (will sort images like they are listed in imageData, unlisted ones at the end), Random, NameAsc, NameDesc, DateAsc, DateDesc

```
{
    "imageFilter": "None",
    "imageOrder": "List",
    "imageData": [
        {
            "imageLink": "dcim83214123.jpg",
            "author": "taken by me",
            "name": "My own custom very fancy description",
            "speak": "This is a really nice painting!",
            "audio": "Guide/picture1.wav"
        }
    ]
}
```