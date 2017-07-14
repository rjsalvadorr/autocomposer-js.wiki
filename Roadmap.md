# Version 1.1
The first phase of the autocomposer.
## Features
* Generates a list of melodies that go well with a given chord progression.
    * Shows some information about those melodies, including smoothness and range
    * **BONUS**: Guitar tablature.
* Allows playback for each melody. Playback includes a simple accompaniment for the melody.
    * **BONUS**: Allow the user to save this data via MIDI.
* Presentable to the public. Good font/colour styling.
    * Mobile presentation is accounted for. (We could make it work, or ditch it. For the latter, just display a message for mobile users)

## Implementation Notes
* Melody playback will be done by MIDI.

# Version 1.2
This version is all about **creating themes**. In classical music, a **theme** can be seen as a basic building block for larger musical compositions.

## Features
* Generates musical themes from a given key and theme type.
* Generates chord progressions
* Expanded options.
    + Playback control: volume, tempo.
    + Add a way to adjust the range for each voice.
    + Add a way to change the instrument for each voice. (applies to MIDI playback and download)

## Implementation Notes
* We'll need a submodule for harmony.
* For effiency, the algorithm for melody generation may have to be tweaked to veto/discard a melody *as soon as possible*. Basically, as soon as a melody disobeys a musical rule, that melody should be discarded immediately.
* Create a class for handling the various voices/instruments in the app. Might make it easier to change those settings. Perhaps you can call it `AutoComposerOrchestra` or `AutoComposerBand`.