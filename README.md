# DownMite: free video downloader and song finder

DownMite saves videos and audio from YouTube, Instagram, TikTok, X (Twitter), Facebook and LinkedIn, and tells you which song is playing in them. It is free, has no ads, and never asks you to sign up.

| Version | Get it |
| --- | --- |
| **Website** | [downmite.vercel.app](https://downmite.vercel.app) |
| **Windows app** | [DownMite.zip](https://github.com/stymite/DownMite/raw/main/DownMite.zip) (password `123`) |
| **Android app** | [DownMite.apk](https://github.com/stymite/DownMite/raw/main/DownMite.apk) (Android 7 or later, 64-bit phones) |

---

## What it does

| | Website | Windows | Android |
| --- | :---: | :---: | :---: |
| Download video in the quality you pick | ✓ | ✓ | ✓ |
| Save as MP3 | ✓ | ✓ | ✓ |
| Trim and crop | ✓ | ✓ | ✓ |
| Find the song in a video | ✓ | ✓ | ✓ |
| Downloads run on your own device | | ✓ | ✓ |
| Download history | ✓ | ✓ | ✓ |
| Built-in video and music player | | | ✓ |
| Folders, sorting and file management | | | ✓ |
| Share a link straight from another app | | | ✓ |

The apps are the best choice for YouTube. YouTube limits how much a website's server may download, and the apps use your own connection instead.

---

## Install on Windows

1. Download [DownMite.zip](https://github.com/stymite/DownMite/raw/main/DownMite.zip).
2. Double-click it to open it.
3. Run `DownMite_Setup.exe` and enter the password **`123`**.
4. If Windows shows a warning, click **More info**, then **Run anyway**. The app is not signed with a paid certificate, so Windows does not know it yet.

## Install on Android

1. Open this page on your phone and download [DownMite.apk](https://github.com/stymite/DownMite/raw/main/DownMite.apk).
2. Open the downloaded file.
3. If Android asks, choose **Allow from this source**, then **Install**.

To download a video, tap **Share** in YouTube, TikTok or any other app and pick DownMite.

---

## Privacy

The Windows and Android apps download straight from the video's site to your device. Your videos do not pass through a DownMite server. To name a song, the apps send a short sample or fingerprint of the sound to a music recognition service. The website and apps collect basic usage statistics; see the [privacy page](https://downmite.vercel.app/privacy).

## Built with

- **Website:** Next.js, React, Tailwind CSS, Node.js
- **Windows app:** Tauri, Rust
- **Android app:** Capacitor, Kotlin, Python
- **Downloads:** [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org)

Please download only videos you own or have permission to save.
