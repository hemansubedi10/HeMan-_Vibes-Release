<div align="center">
  <h1>HeMan Vibes</h1>
  <p>
    Your music. Your mood. Everywhere.<br>
    A FOSS YouTube Music client for Android and Desktop with animated lyrics,<br>
    forgotten favourites and phone ↔ desktop library sync, built with Compose Multiplatform.
  </p>

  <img src="docs/assets/now-playing-equalizer.svg" width="180" height="36" alt="HeMan Vibes Equalizer">
  <br><br>

  <a href="https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases"><img src="https://img.shields.io/github/v/release/hemansubedi10/HeMan-_Vibes-Release" alt="Latest Release"></a>
  <a href="https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases"><img src="https://img.shields.io/github/downloads/hemansubedi10/HeMan-_Vibes-Release/total" alt="Total Downloads"></a>
  <br><br>

  <h4>Download</h4>
  <a href="https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases"><img src="https://raw.githubusercontent.com/NeoApplications/Neo-Backup/034b226cea5c1b30eb4f313e4dadcbb0ece4/badge_github.png" width="200" alt="Get it on GitHub"></a>
  <br>
  <sub>Get the Android APK and Desktop builds (Windows / macOS / Linux) from <a href="https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases">Releases</a>.</sub>
  <br><br>

  <img src="docs/assets/1_hero_banner_16x9.png" width="800" alt="HeMan Vibes — Hero Banner">
</div>

## Showcase

<div align="center">
  <img src="docs/assets/2_feature_showcase.png" width="800" alt="HeMan Vibes — Feature Showcase">
  <br><br>
  <img src="docs/assets/4_desktop_showcase.png" width="800" alt="HeMan Vibes — Desktop Showcase">
  <br><br>
  <img src="docs/assets/3_square_1x1.png" width="480" alt="HeMan Vibes — Square Showcase">
</div>

## 1-Click Downloads

| Device | 1-Click Download | Which one to pick |
| --- | --- | --- |
| **Android (64-bit)** | [**Download HeMan-Vibes-arm64-v8a.apk**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes-arm64-v8a.apk) | **Recommended** for almost all modern Android phones (Android 8.0+) |
| **Android (Universal)** | [**Download HeMan-Vibes-universal.apk**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes-universal.apk) | Works on any Android phone or tablet (larger file) |
| **Windows PC (Installer)** | [**Download HeMan-Vibes-Setup.msi**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes-Setup.msi) | Windows 10 & Windows 11 (64-bit installer) |
| **Windows PC (Portable `.exe`)** | [**Download HeMan-Vibes-Windows-Portable.zip**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes-Windows-Portable.zip) | Unzip and double-click `HeMan Vibes.exe` (no install needed) |
| **macOS** | [**Download HeMan-Vibes.dmg**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes.dmg) | Mac (Apple Silicon & Intel) |
| **Linux** | [**Download HeMan-Vibes.deb**](https://github.com/hemansubedi10/HeMan-_Vibes-Release/releases/latest/download/HeMan-Vibes.deb) | Ubuntu / Debian (64-bit) |

## Features ✨️
- Play music from YouTube Music or YouTube for free, without ads and in the background
- Library sync between your phone and your computer: likes, followed artists, saved albums and podcasts, playlists and listening history
- Forgotten favorites: the songs you used to love, resurfaced on your home screen
- Listen again: your recent favourites, one tap away, plus "This year in music"
- Mix for you: My Mix, Supermix, Sleep Mix and mood mixes built around how you listen
- Animated lyrics background that pulses to the beat, with the artwork flowing behind the words
- Word-by-word lyrics, romanisation for non-Latin scripts, and lyrics translation (BETA) (\*)
- Four Now Playing styles, including an Apple Music-style player (Android 12+)
- Send your sign-in from Android to Desktop by scanning a QR code
- Search songs, artists, albums and playlists, and browse Charts, Moods & Genre at high speed
- Downloads and cached songs for offline playback, plus a Library with Favourites, Most Played and Recently Added
- Ten-band equalizer with presets, crossfade and a sleep timer
- Make it yours: dark theme, theme colour, and a choice of app icons including Liquid Glass
- High quality up to 256kbps stream (Opus or AAC) for YouTube Music Premium users
- Supports SponsorBlock and Return YouTube Dislike
- Android Auto with online content, feature rich UI/UX
- Discord Rich Presence support
- And many more!

> (\*) Lyrics translation uses your own API key from an OpenAI-compatible AI service

> **Warning**
> HeMan Vibes is in active development, so bugs and crashes can happen. If you find one, please open an issue in this repo.
> Because it depends on YouTube Music, a player error now and then is normal — it is not a sign your install is broken.

## Data
- HeMan Vibes gets its catalogue and streams from YouTube Music.
- Lyrics come from multiple providers, including [LRCLIB](https://lrclib.net/).
- Charts and mood shelves are powered by YouTube Music data, refreshed as you browse.
- [SponsorBlock](https://sponsor.ajay.app/) is used to skip sponsor segments in videos.
- ReturnYouTubeDislike provides vote information.
- Thanks to [SimpMusic](https://github.com/maxrave-dev/SimpMusic) and [InnerTune](https://github.com/z-huang/InnerTune/) for inspiring this open-source work.

## Privacy
HeMan Vibes has no tracker and no server of its own collecting your data. Your likes, history and library live on your devices and in your own YouTube account.

## Desktop app

### Which file should I download?
- **Windows**: Download `HeMan-Vibes-Setup.msi` (installer) or `HeMan-Vibes-Windows-Portable.zip` (unzip & run `HeMan Vibes.exe`).
- **macOS (macOS 15 or newer)**: Download `HeMan-Vibes.dmg`.
- **Linux**: Download `HeMan-Vibes.deb` (`sudo apt install ./HeMan-Vibes.deb`).

### Log in guide:
Open HeMan Vibes on your phone, go to **Library sync / Send sign-ins to desktop**, and scan the QR code shown by the Desktop app. Your likes, artists, albums, playlists and history follow you to the computer.

## FAQ
#### 1. Wrong Lyrics?
Lyrics are matched from several providers by title and duration, so a song occasionally gets the wrong set. Long-press the lyrics to report it, or pick another provider in Settings.

#### 2. Why the name "HeMan Vibes"?
Because that is exactly what it gives you — your songs, your mood, your vibe, on every screen you own.

#### 3. Is HeMan Vibes free?
Yes — free, open-source, no ads and no subscription of its own.

#### More questions? Open a [discussion](https://github.com/hemansubedi10/HeMan-_Vibes-Release/discussions) in this repo.

## Legal Disclaimer & Terms of Use

### 1. 100% Free, Open-Source & Strictly Non-Commercial
HeMan Vibes is a free, open-source project made for personal use and learning. **It is not sold, and it is not monetised in any way** — no ads, no premium tier, no subscriptions, no hidden fees.

### 2. A Custom Browser with Content Filtering
HeMan Vibes works as a specialised third-party client: it reads publicly available content and APIs from YouTube and YouTube Music and presents them in its own interface.

### 3. Support Content Creators
Artists and creators earn from the platforms their work lives on. **The best way to support them is a [YouTube Premium](https://www.youtube.com/premium) subscription.**

### 4. No Hosting of Copyrighted Material
HeMan Vibes does not host, upload or store any audio, video or other copyrighted media on its own servers. Everything you play stays on Google's/YouTube's servers and belongs to its respective owners.

### 5. User Responsibility & Legal Contact
The software is provided "AS IS", without warranty of any kind. You are responsible for using this app in line with your local copyright law and the Terms of Service of the platforms you access.

## Support & Donations
#### Special thanks to all supporters ❤️
<div align="left">
  <a href="https://github.com/hemansubedi10/HeMan-_Vibes-Release"><img alt="GitHub" height="50" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/social/github-plural_vector.svg"></a>
</div>

*HeMan Vibes — your music, your mood, everywhere.*
