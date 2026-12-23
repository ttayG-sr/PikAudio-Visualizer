# Pikachu Audio Visualizer

This is a browser-based HTML audio visualizer that allows audio files like MP3s to be seen according to frequencies, all themed around Pikachu :)

<img width="3420" height="1962" alt="image" src="https://github.com/user-attachments/assets/02efa6f5-2b4e-4513-9a6a-3a24fab9c007" />


[LIVE DEMO](https://ttayg-sr.github.io/PikAudio-Visualizer/)

# How it Works 
1. The website itself and the ability to upload audio files are built with HTML.
2. JavaScript is then used to allow playback and conversion to an element for later analysis.
3. The browser's built-in audio API(library of code) is then used to split the audio up into a list of frequencies using complex math(Fourier transform) :)
4. Earlier, JavaScript was used to make a canvas, then used loops around the song data and drew waveforms around Pikachu according to the data.

# Features and Decisions
- Multiple positioning and styling of the text, title, player, and images are done with CSS to make it look a bit more appealing than the standard HTML site
- The for loop responsible for drawing around the canvas uses the array created by the Web Audio API. It uses sin and cos functions to move periodically around a circle and adjust the wave height to create a waveform that aligns with the music.
- Earlier, I used frequency data and noticed that most songs don't fill the entire circle since they didn't use the highest frequencies, so I implemented a method to go through that array and use fewer bars, but sadly I discovered waveforms didn't have this problem and switched to them instead :(

Made for **Advent** by Hack Club!
