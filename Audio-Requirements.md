# Music During Sessions #

Issue Link: [[#5|https://github.com/MeditationEnthusiasts/MeditationLogger/issues/5]]

## Overview ##

Many meditators use music during their sessions.  They should be able to listen to music while meditating.  They should be able to loop for music over and over again, or play an audio file once and end the session.

## Looping ##

When "Looping" is selected, the audio file the user selected will start playing.  Once the audio file reaches the end, it will start from the beginning again.  This will continue until either:

  * The user presses the stop button.
  * The timer, if counting down, reaches zero.

## Single Play Through ##

A single play-through will be useful if a user wants to listen to an audio file of a guided meditation.  The timer will be set to the audio file's length + 2 seconds, and count down.  At the end of the audio file, the session will end, and it will act like the timer ran out.  If the stop button is pressed, the audio and the timer will stop.

## Implementation Notes ##

### Win32 ###

Use NAudio.  This will support .wav and .mp3 files.

### Windows Universal Platform ###

Use System.Windows.Media.MediaPlayer.
