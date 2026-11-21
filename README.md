<div align="center">

<img src="assets/u2b-plus-icon.png" width="112" height="112" alt="U2B+">

# U2B+

**Your YouTube subscriptions, newest first.**

A desktop app for Windows, Linux and macOS that shows the channels you follow as a plain,
time-ordered list. No ads, no recommendations, no Google account. Your subscriptions, lists and
history stay in a file on your own computer.

[**Download the latest version**](../../releases/latest)

</div>

## Screenshots

| Your subscription feed |
| --- |
| ![The subscription feed](assets/screenshot-feed.png) |

| A channel page |
| --- |
| ![A channel page](assets/screenshot-channel.png) |

The screenshots show the German interface. U2B+ also speaks English, Spanish, French and Italian.

## What it does

U2B+ shows the channels you subscribe to and leaves out the rest. There is no home page full of
suggestions and no autoplay into the next thing. You pick who you follow, and you get their videos
in the order they were posted.

- A single feed of your subscriptions, newest first, with filters for time range, channel and seen or unseen. Every channel you follow shows up, including the ones that post rarely
- Shorts in the feed, in a row of their own or hidden, as you prefer
- A short setup on first start to choose the channels you want to follow
- Channel pages with their own search, plus a search across everything
- Its own player with theater mode, quality, audio track and speed, and a preview picture while you seek
- Sponsor segments marked in the seek bar, with a button to skip them (data from SponsorBlock)
- Watch Later and your own lists
- A watch history you can search, including by what was said in a video, with a jump straight to that spot
- An evening queue: line up a few videos and click through them with the mouse
- Profiles, each with its own subscriptions, lists, history, start page and language
- Five languages: German, English, Spanish, French and Italian, switched in the settings without a restart
- It resumes where you stopped

## Install

Open the [latest release](../../releases/latest) and take the file for your system.

### Windows

Run `U2B-Plus-<version>-setup.exe`. You do not need administrator rights.

The installer is not code-signed, so Windows SmartScreen may warn you. Click "More info", then
"Run anyway". After that, U2B+ keeps itself up to date.

### Linux

`U2B-Plus-<version>.AppImage` runs on 64-bit PCs (x86_64) without installation. Make it
executable and start it:

```
chmod +x U2B-Plus-<version>.AppImage
./U2B-Plus-<version>.AppImage
```

AppImages need FUSE 2. On Ubuntu 24.04 that is `sudo apt install libfuse2t64`. Without FUSE, add
`--appimage-extract-and-run` when you start it. U2B+ keeps itself up to date and replaces the file
in place, so put it somewhere it can stay.

### macOS

`U2B-Plus-<version>-arm64.dmg` is for Macs with Apple silicon (M1 and newer). Open it and drag
U2B+ into Applications.

U2B+ is not notarized by Apple, so macOS blocks the first start of every new version with a
message that it could not check the app. Click "Done", open System Settings, go to
Privacy & Security and click "Open Anyway" next to the note about U2B+.

On the Mac, U2B+ cannot update itself. It tells you when a new version is out and opens this
page; download the new dmg and drag U2B+ into Applications again. Your subscriptions, lists and
settings stay.

## Notice

U2B+ is not affiliated with YouTube or Google. If you hold rights to content or trademarks and
have a concern about this repository, open an issue and it will be taken down promptly.

<div align="center">
<sub>Installers and update files only. The source code is not published here.</sub>
</div>
