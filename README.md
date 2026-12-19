# StemLab AI

![StemLab AI concept](docs/concept.png)

**StemLab AI** is a native macOS app for stems exported from AI music tools such as Suno. It analyzes, restores, mixes and masters the stems. It can also rebuild the whole song as editable MIDI, played by the instruments on your Mac that sound most like the original.

Your original files are never modified. Every change is previewed first and only applied when you approve it, and everything can be undone.

**[⬇ Download the latest version](../../releases/latest)** · macOS 15 or later · Apple Silicon and Intel

> This repository hosts the app downloads, screenshots and documentation. The source code is private.

## What it does

### Restore, mix and master
- **Cleanup Studio:**
  - Natural Vocals tames metallic resonances and harsh sibilance.
  - Humanize restores attack and micro-dynamics.
  - Clean Stems removes rumble and bleed.
  - Professional Mix balances the tracks, and Mastering finishes the song.
- **Make Song Studio-Ready:**
  - Choose a target: Streaming −14, Apple −16, Dynamic −18 or Loud −10 LUFS, always with true peak ≤ −1 dBTP.
  - StemLab cleans every stem, balances the mix and masters it.
  - It then renders and measures the result, and calibrates until the target is met.
- **Built-in effects:** resonance suppressor, EQ, de-esser, expander, compressor, transient shaper, saturation, stereo width and a look-ahead limiter.
- **Your own effects:** your installed **Audio Unit** effects can be used on tracks and on the master. Each one is tested with a signal first.
- **Analysis:** loudness (LUFS, LRA, true peak), stereo, spectrum, resonances and sibilance over time, a **spectrogram** and an **intervention map** that shows what the processing changed.
- **A/B comparison** between the original and the processed sound.
- **Export:** WAV (16/24/32-bit), of the full mix or of individual stems.

### AI assistant as your audio engineer (optional)
- **What it does:** the built-in AI assistant analyzes the song and proposes concrete settings. It can also choose and set up your installed plug-ins.
- **Safety:** it only changes known parameters within safe ranges. Nothing happens until you approve, and everything can be undone.
- **Privacy:** your audio is never sent. Only measurements are sent, plus spectrogram images when the assistant asks for them.
- **Requirements:** an account with the AI provider. Sign in or enter an API key under **StemLab AI ▸ Settings**. The key is stored in the macOS Keychain.

### Rebuild the song as MIDI
- **Reconstruct Instrument:**
  - Turns a stem into MIDI notes.
  - Renders those notes through each instrument installed on your Mac.
  - Compares every rendering with the original: timbre, tonal balance, attack and decay, brightness, noise, attack sharpness and dynamics.
  - Picks the closest match automatically and fine-tunes it.
  - You see the score, can listen to the original and the reconstruction, and can choose a runner-up instead.
- **Reconstruct Song:** does this for every stem at once. Drums become General MIDI drum notes (kick, snare, hi-hats, crash) and get the closest drum kit.
- **MIDI Arrangement window (⇧⌘M):**
  - all MIDI tracks;
  - listen to the MIDI, the originals or both;
  - change sounds;
  - transpose;
  - edit notes in a piano roll;
  - export the whole song as a multi-track `.mid` file for Logic, FL Studio, Ableton and other apps.

## Screenshots

![MIDI Arrangement](docs/images/midi-arrangement.png)
*Reconstruct Song turned five stems into MIDI. In this demo, the stems were made with Apple's built-in instruments, and StemLab picked the correct sound for every one.*

![Reconstruct Instrument](docs/images/reconstruct-instrument.png)
*Reconstruct Instrument: every candidate sound is rendered and compared with the original.*

![Spectrogram and Cleanup Studio](docs/images/spectrogram-cleanup-studio.png)
*Spectrogram view and the Cleanup Studio.*

![Main window](docs/images/main-window.png)
*Stems, mixer and the per-track effect chain.*

![Reconstruct Song](docs/images/reconstruct-song.png)
![MIDI tracks next to the original stems](docs/images/main-window-midi-tracks.png)

## Install

1. Download `StemLab-AI-<version>-macOS.zip` from [Releases](../../releases/latest) and unzip it.
2. Move **StemLab AI.app** to your Applications folder.
3. The app is not notarized by Apple yet, so the first time:
   - Right-click (or Control-click) the app, choose **Open**, then **Open** again.
   - On recent macOS versions, you may instead have to go to **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**.
4. Drag your stems (WAV, AIFF, FLAC, MP3, M4A) into the window, or use **Import**.

## Good to know

- **AI-generated music:** StemLab improves sound quality. It does **not** hide that music is AI-generated; declare AI use where a platform asks for it.
- **Sound matching** can only be as good as the instruments you have installed. Apple's built-in General MIDI sounds give a usable sketch; third-party instruments give better matches.
- **Transcription:**
  - Clean single-line parts (bass, lead, melody) transcribe well.
  - Chords are approximate.
  - Drum transcription covers kick, snare, hi-hats and crash.
- **MIDI timing:** MIDI files use exact timing at 120 BPM; they do not follow the song's bar grid.
- **Plug-in formats:** only Audio Units; VST3 is not supported.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

© 2026 Mikael Moran. All rights reserved.
