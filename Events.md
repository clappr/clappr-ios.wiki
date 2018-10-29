## Playback events
You can find public events on `Events` enum.

Name |  Description | iOS | tvOS |
-----|--------------|-----|------|
bufferUpdate|Media buffer percentage updated.|✔|✔
positionUpdate|Media position updated.|✔|✔
ready|Player is ready for playback.|✔|✔
stalled|Changed to STALLED state.|✔|✔
audioAvailable |Audio source is available and ready.|✔|✔
subtitleAvailable |Subtitle source is available and ready.|✔|✔
audioSelected |Audio source was selected.|✔|✔
subtitleSelected |Subtitle source was selected.|✔|✔
disableMediaControl|Media control exhibition was disabled.|✔|✔
enableMediaControl|Media control exhibition was enabled.|✔|✔
didComplete|Media playback was completed.|✔|✔
willPlay|Will change to PLAYING state.|✔|✔
playing|Did change to PLAYING state.|✔|✔
willPause|Will change to PAUSE state.|✔|✔
didPause|Did change to PAUSE state.|✔|✔
willStop|Will change to STOP state.|✔|✔
didStop|Did change to STOP state.|✔|✔
willSeek|Player will start a seek to a part of the video.|✔|✔
didSeek|Player did seek to a part of the video.|✔|✔
airPlayStatusUpdate|Did update Air Play external playback.|✔|✔
requestFullscreen|Player is requesting to enter fullscreen.|✔|
exitFullscreen|Player is requesting to exit fullscreen.|✔|
willUpdatePoster|Will update poster image.|✔|
didUpdatePoster|Did update poster image.|✔|
error|Player or media error detected. `userInfo` can contain the error that caused the event.|✔|✔
seek|This event has been deprecated. Instead, use willSeek and didSeek.|✔|✔
supportDVR|The current live media being played supports DVR |✔|✔
usingDVR| The current live media being played is using the DVR |✔|✔
didUpdateOptions| The options has changed |✔|
## How to use

Below there is an example that shows how to listen the player events

```swift
player.on(Event.playing) { userInfo in
    print("on Play")
}
```

## Core events
Name |  Description | iOS | tvOS |
-----|--------------|-----|------|
willHideMediaControl|Media control will be hide.|✔|
didHideMediaControl|Media control is hidden.|✔|
willShowMediaControl|Media control will be show.|✔|
didShowMediaControl|Media control is visible.|✔|

Below there is an example that shows how to listen to core events

```swift
core.on(Event.didShowMediaControl.rawValue) { userInfo in
    print("didShowMediaControl")
}
```