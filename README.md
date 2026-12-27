<p align="center">
  <img src="logo.png" alt="DMCA-Helper: a shield with a music note" width="420">
</p>

# DMCA Helper

An OBS plugin that sends your Spotify music to the live stream, but keeps it out of your recordings and your Twitch VODs.

```mermaid
flowchart LR
    S[Spotify] --> C[Virtual audio cable]
    C --> T1[Track 1: everything]
    G[Game and mic] --> T1
    G --> T2[Track 2: no music]
    T1 --> L[Live stream]
    T2 --> V[Recording and Twitch VOD]
```

That is the whole trick: two audio tracks, and the music is only on one of them. You can build this by hand in OBS. The plugin does it for you and warns you when something leaks.

## Read this first

DMCA Helper keeps music out of the **saved** video. It does not give you the right to play that music **live**. Spotify's terms are for personal listening, and rights holders can also act on live streams. If you want to be on the safe side, use music that is licensed for streaming; the plugin is an audio router, not a lawyer.

## You need

- Windows 10 or 11, 64-bit
- OBS Studio 28 or newer
- The Spotify desktop app, free or Premium

## Install

1. Download `dmca-helper-<version>-windows-installer.exe` from the [latest release](https://github.com/Korivash/dmca-helper-releases/releases/latest) and run it. It installs the plugin and [VB-Audio Cable](https://vb-audio.com/Cable/), a virtual sound device made by another company, and sets Spotify to use it.
2. Start OBS, open the **DMCA Helper** dock and click **Configure OBS Automatically**.
3. Click **Connect to Spotify** and log in once in your browser. You do not need a Spotify developer account.

Prefer to do it by hand? The release also has a `windows-x64.zip`.

To check a download, compare its hash with `checksums.txt` from the same release:

```powershell
Get-FileHash .\dmca-helper-1.0.19-windows-installer.exe -Algorithm SHA256
```

## Test it before you trust it

Two minutes now are better than a muted VOD later.

1. Play a song and make a short recording in OBS while you talk.
2. Listen to the recording. You should hear yourself and the game, but no music.
3. Do a short test stream, then check the live sound on your phone and the VOD afterwards.

## When something is off

**The recording has music in it.** An old "Desktop Audio" source probably picks up the same speakers your music plays on. The dock warns about this since 1.0.18. Mute that source, or set OBS to monitor on another device (**Settings > Audio > Monitoring Device**), such as your headphones.

**I cannot hear the music myself.** Update to 1.0.17 or newer. Older versions did not turn on monitoring for a source that already existed.

**Viewers cannot hear the music.** Check in the Windows volume mixer that Spotify plays to **CABLE Input**, and that the **CABLE Output** source in OBS is not muted.

**The leak warning shows although my setup is right.** Fixed in 1.0.19.

## About this repo

It holds the downloads and this page. The source code is not public. What changed in each version is on the [releases page](https://github.com/Korivash/dmca-helper-releases/releases).
