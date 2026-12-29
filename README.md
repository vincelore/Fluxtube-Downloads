# FluxTube for Windows

A lightweight YouTube desktop app built with Rust and Microsoft WebView2.

## Download

[Download FluxTube for Windows](https://github.com/vincelore/Fluxtube-Downloads/releases/latest/download/FluxTube-Setup.exe)

Open the installer and follow the instructions. Microsoft WebView2 will be installed if needed.

**Requirements:** Windows 10 version 1809 or later, or Windows 11, with support for x64 applications and an internet connection.

## Features

- Search YouTube or paste a video link.
- Save videos, channels and playlists to your favorites.
- Watch in fullscreen or focus mode.
- Check for updates automatically at startup.
- Download and install available updates from inside the app.

## Updates

Open **Updates** in the sidebar to check manually. When a new version is available, choose **Download and install**.

FluxTube verifies update files before installation. The app closes briefly and reopens afterward. Your favorites are preserved.

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| F11 | Toggle fullscreen |
| Ctrl + Shift + F | Enter focus mode |
| Esc | Exit focus or fullscreen |
| Ctrl + L | Focus the search field |

## Playback and downloads

Video quality and availability are controlled by YouTube. Select an available resolution using the settings button in YouTube’s player.

FluxTube does not block advertisements, force maximum resolution or provide unrestricted video downloads. The Offline section explains YouTube’s own options.

Some sign-in features or videos may be restricted in an embedded browser. Use **Open in browser** when needed.

## Privacy

Favorites and your YouTube session are stored locally on your PC. FluxTube has no separate account system or its own tracking.

Update checks connect to GitHub. YouTube and Microsoft WebView2 operate under their respective privacy policies.

## About this repository

This repository distributes FluxTube installers and update files. FluxTube is closed source; its application source code is not published here.

The installer currently has no Windows publisher certificate, so Windows may display an unknown-publisher warning.

FluxTube is an independent application and is not affiliated with Google or YouTube.
