# StemLab AI

![StemLab AI concept](docs/concept.png)

**StemLab AI** is a native macOS app for stems exported from AI music tools such as Suno. It analyzes, restores, mixes and masters the stems.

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

## Screenshots

![Spectrogram and Cleanup Studio](docs/images/spectrogram-cleanup-studio.png)
*Spectrogram view and the Cleanup Studio with Make Song Studio-Ready.*

![Main window](docs/images/main-window.png)
*Stems, mixer and the per-track effect chain.*

## Install

1. Download `StemLab-AI-<version>-macOS.zip` from [Releases](../../releases/latest) and unzip it.
2. Move **StemLab AI.app** to your Applications folder.
3. The app is not notarized by Apple yet, so the first time:
   - Right-click (or Control-click) the app, choose **Open**, then **Open** again.
   - On recent macOS versions, you may instead have to go to **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**.
4. Drag your stems (WAV, AIFF, FLAC, MP3, M4A) into the window, or use **Import**.

## Good to know

- **AI-generated music:** StemLab improves sound quality. It does **not** hide that music is AI-generated; declare AI use where a platform asks for it.
- **Plug-in formats:** only Audio Units; VST3 is not supported.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

© 2026 Mikael Moran. All rights reserved.
