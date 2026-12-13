# 🎛️ Soundboard with Voice Changer for Linux

A small, lightweight soundboard that lets your friends hear your sounds and your
changed voice in Discord, Vesktop or in-game chat. Built with Python and tested
on Ubuntu 26.04.

## Features
- **Soundboard:** every audio file (MP3, WAV, OGG, FLAC, M4A, Opus) becomes a button
- **Virtual microphone:** `SoundboardMic` mixes your real voice with the sounds
- **Live voice changer:** Normal, Deep, Chipmunk, Robot, Echo and Commander
- **Custom voices:** create a preset from an MP3 or MP4 sample by matching its
  pitch and tone balance
- **Fine-tuning:** make your own voices lower or higher with one click
- **Easy cleanup:** right-click to remove sounds or custom voices
- **Stop all:** silence every sound with one button or the Esc key

## Installation
    sudo apt install python3-tk python3-numpy ffmpeg pulseaudio-utils
    git clone https://github.com/YOUR-USERNAME/soundboard.git
    cd soundboard
    python3 soundboard.py

Then select **SoundboardMic** as the input device in your chat app. Turn off noise
suppression and echo cancellation so your sounds aren't filtered out.

## Good to know
- Custom voices are **not** AI voice cloning. They won't sound exactly like the sample.
- For best results, use a clean recording of one speaker without music.
- Effects may add a slight delay.
- Please only use audio you're allowed to use, and don't impersonate people.

## License
MIT
