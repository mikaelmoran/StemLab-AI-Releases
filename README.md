# StemLab AI

![StemLab AI concept](docs/concept.png)

**StemLab AI** is a native macOS app for stems exported from AI music tools such as Suno. It analyzes, restores, mixes and masters the stems.

Your original files are never modified. Every change is previewed first and only applied when you approve it, and everything can be undone.

**[⬇ Download the latest version](../../releases/latest)** · macOS 15 or later · Apple Silicon and Intel

**Free to try:** save or export 3 times for free. **[Buy a license key](https://buy.polar.sh/polar_cl_ypNs5NNf7zraxna8TMfEuRqH7tcYaoVRcUdIA3ieW70)** for unlimited saving and exporting: **$9.99** (€9.99 · 99 kr), one-time, on up to 2 Macs.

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

## Free version and license key

- **Free version:** every feature works. You can save a project or export audio **3 times** in total.
- **License key:** unlocks unlimited saving and exporting. It costs **$9.99**, one-time, and works on up to **2 Macs**. Checkout shows the price in US dollars, euros or Swedish kronor, depending on where you are. [Buy it here](https://buy.polar.sh/polar_cl_ypNs5NNf7zraxna8TMfEuRqH7tcYaoVRcUdIA3ieW70); payment is handled by Polar.
- **Activate:** after the purchase, sign in to the [Polar customer portal](https://polar.sh/moran-software/portal) with your email (the order confirmation email links there) and copy the key (`STEMLAB-…`). In the app, choose **StemLab AI ▸ Unlock StemLab AI…** (or click the "Free" note in the status bar), paste the key and click **Activate**. This needs an internet connection once; after that the app also works offline.
- **Move to another Mac:** go to **Settings ▸ License ▸ Deactivate This Mac**, or free a Mac in the [Polar customer portal](https://polar.sh/moran-software/portal).

## Good to know

- **AI-generated music:** StemLab improves sound quality. It does **not** hide that music is AI-generated; declare AI use where a platform asks for it.
- **Plug-in formats:** only Audio Units; VST3 is not supported.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

© 2026 Mikael Moran. All rights reserved.
