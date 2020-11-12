## Actively starting playback at the end of playback
_Implemented before v1.1.3_

Known issues:
- Playback of the next episode may infer delays (up to a few seconds) causing Kodi to return to the menu before the new playback starts
- Skipping to the end (in order to mark the current episode as watched) caused issues with timing

## Adding the next item to the playlist early
_Implemented in v1.1.3_

Known issues:
- Since the next episode is added to the playlist, a default action to stop playback no longer works

## Adding the next item to the playlist just-in-time
This may become the implementation for the future release.

- When the user selects to play the next episode, start it right away (since the current episode is still running, there is no gap)
- When playback nears the end of the episode _and_ default action is to play next, only then add next episode to the playlist
