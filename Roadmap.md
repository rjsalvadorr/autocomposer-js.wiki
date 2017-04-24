# Version 1
The first phase of the autocomposer.
## Features
* Generates a list of melodies that go well with a given chord progression.
* Shows some information about those melodies, including smoothness, range, and contour.
* Allows playback for each progression on the browser. Playback includes a simple accompaniment.
* Presentable to the public. Good font/colour styling.
* Mobile presentation is accounted for. (We could make it work, or ditch it. For the latter, just display a message for mobile users)

# Version 2
This version is all about **counterpoint**.
## Features
* Generates a simple contrapuntal piece from a given chord progression.
* Provides the option for two to four voices in the pieces.

## Implementation Notes
* For effiency, the algorithm for melody generation may have to be tweaked to veto/discard a melody *as soon as possible*. Basically, as soon as a melody disobeys a musical rule, that melody should be discarded immediately.