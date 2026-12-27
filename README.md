<p align="center"><img src=".github/icon.png" width="160" alt="Sound File Stats icon"></p>

# Sound File Stats

A small window that shows the waveform of an audiofile, its stats, and plays it. Made for listening through folders of sounds quickly.

<p align="center"><img src=".github/screenshot.png" width="720" alt="Sound File Stats window"></p>

## Download

- **[Sound-File-Stats-Mac.zip](https://github.com/sarcman/sound-file-stats/raw/main/downloads/Sound-File-Stats-Mac.zip)**: Apple Silicon and Intel, macOS 13 or later. 
Nothing else to install.

## Install

1. Unzip it and drag **Sound File Stats** to your Applications folder.
2. Double-click it. The first time, macOS blocks it because it isn't signed by Apple: click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
4. When it asks to control Finder, click **Allow**. This is how it sees the file you select.

A small <img src=".github/menubar.png" width="20" align="center" alt="waveform"> icon appears in the menu bar, at the top of the screen. The app is ready.

## Use

1. Click a sound file in Finder.
2. Press **Control + Option + 1**. The window opens.
3. Press **Space** to play or stop, and the **arrow keys** to go to the next file.

Press **Control + Option + 1** again to close it.

The two buttons at the top right of the window:

- <img src=".github/pin.png" width="20" align="center" alt="Pin icon"> **Pin** keeps the window open while you click around.
- <img src=".github/speaker.png" width="20" align="center" alt="Speaker icon"> **Speaker** plays every file you select by itself.

**To save a piece of a sound**, drag across the waveform to select it, then drag the selected part to Finder or into your DAW. You get a new WAV, and your original file is not changed.

**The menu bar icon** shows the window, lets you choose whether the app starts with your Mac, and quits it.

## What it shows

- Sample rate, channels, duration, size
- Bit depth, or bit rate for compressed files
- True Peak (dBTP) and integrated loudness (LUFS)
- Possible clipping, marked in red on the waveform

It reads WAV, AIFF, FLAC, MP3, M4A, Opus, and the sound of MP4 and MOV videos.

## License

<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-nc-sa.svg" alt="CC BY-NC-SA 4.0" width="88"></a>

<sub><a href=".github/LICENSE">CC BY-NC-SA 4.0</a>: free to use, share and modify with credit, not for sale or commercial use. Modified versions must keep the same license.</sub>

<sub>℗ 2026 Orestis Karamanlis</sub>
