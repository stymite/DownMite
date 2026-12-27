# DownMite: universal video and audio downloader

DownMite saves videos and audio from YouTube, Instagram, TikTok, X (Twitter), Facebook, LinkedIn, Vimeo, SoundCloud, Twitch and [over 700 more sites](https://www.downmite.xyz/supported-sites), and tells you which song is playing in them. It is free and never asks you to sign up.

| Version | Get it |
| --- | --- |
| **Website** | [www.downmite.xyz](https://www.downmite.xyz) |
| **Windows app** | [DownMite.zip](https://github.com/stymite/DownMite/raw/main/DownMite.zip) (Windows 10 or 11, 28 MB, ZIP password **`123`**) |
| **Android app** | [DownMite.apk](https://github.com/stymite/DownMite/raw/main/DownMite.apk) (Android 7 or later, 64-bit phones) |

---

## What it does

| | Website | Windows | Android |
| --- | :---: | :---: | :---: |
| Download video in the quality you pick | ✓ | ✓ | ✓ |
| Save as MP3, M4A, FLAC, WAV or OGG | ✓ | ✓ | ✓ |
| Choose the video type (MP4, MKV, MOV and more) | ✓ | ✓ | ✓ |
| Trim and crop | ✓ | ✓ | ✓ |
| Posts and playlists with many videos | ✓ | ✓ | ✓ |
| Pause a download and go on later | | ✓ | ✓ |
| Several downloads at the same time | ✓ | ✓ | ✓ |
| Find the song in a video | ✓ | ✓ | ✓ |
| Downloads run on your own device | | ✓ | ✓ |
| Download history | ✓ | ✓ | ✓ |
| Built-in video and music player | | | ✓ |
| Folders, sorting and file management | | | ✓ |
| Save WhatsApp statuses you have watched | | | ✓ |
| Share a link straight from another app | | | ✓ |
| List of the most downloaded videos | | | ✓ |

The apps are the best choice for YouTube. YouTube limits how much a website's server may download, and the apps use your own connection instead.

---

## Install on Windows

1. Download [DownMite.zip](https://github.com/stymite/DownMite/raw/main/DownMite.zip) and open it.
2. Start **DownMite_Setup.exe** inside. The password is **`123`**.
3. If Windows shows a warning, click **More info**, then **Run anyway**. The app is not signed with a paid certificate, so Windows does not know it yet.

## Install on Android

1. Open this page on your phone and download [DownMite.apk](https://github.com/stymite/DownMite/raw/main/DownMite.apk).
2. Open the downloaded file.
3. If Android asks, choose **Allow from this source**, then **Install**.
4. Coming from version 2.11 or older? The new one installs beside it and offers to remove the old one. Saved files stay on the phone.

To download a video, tap **Share** in YouTube, TikTok or any other app and pick DownMite.

---

## Privacy

The Windows and Android apps download straight from the video's site to your device. Your videos do not pass through a DownMite server. To name a song, the apps send a short sample or fingerprint of the sound to a music recognition service. The website and the Windows app collect basic usage statistics. When a download from a public link finishes, only the link is counted for the list of most downloaded videos. The apps also report how a download ended: the site's name, the kind and size of the file and the app's version, never the title or a file name. One switch in the apps' Settings turns both off. See the [privacy page](https://www.downmite.xyz/privacy).

## Built with

- **Website:** Next.js, React, Tailwind CSS, Node.js
- **Windows app:** Tauri, Rust
- **Android app:** Capacitor, Kotlin, Python
- **Downloads:** [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org)

Please download only videos you own or have permission to save.
