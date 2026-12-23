# Playlist Plunderer 2.0

Organize your iTunes library with Playlist Plunderer 2.0, a macOS application that automatically identifies and updates metadata for each track’s title, artist, album, year, and genre. Perfect for anyone dealing with incomplete or mismatched metadata from downloads or CD rips, it updates your library at home for you —no need for manual editing or costly monthly subscriptions!

© 2025 All rights reserved - Playlist Plunderer 2

[Website](https://playlistplunderer.com/) · [On SHY](https://s-h-y.com/#apps/playlist-plunderer) · [Instagram](https://www.instagram.com/playlistplunderer/) · [X](https://x.com/plundererapp) · [Email](mailto:playlistplunderer@s-h-y.com) · [SHY links](https://s-h-y.com/links)

## Desktop releases and development

[Release 2.5](https://github.com/shaneyvincent/Playlist-Plunderer-2.0/releases/tag/2.5) · [Early Python prototype](Prototype.md) · [Product page source](index.html)

The SHY catalog lists separate downloads for Apple Silicon, Intel Mac and Windows. The installation instructions below cover macOS.

The [PyQt interface](ShazamAutoGUI.py) and [recognition worker](shazam_automation.py) document an earlier approach to sampling a track, comparing matches and writing tags with AppleScript. The later desktop workflow gives the listener two independent choices. They can adjust the number of recognition attempts and limit which fields may change. For example, a DJ can look up a missing year while keeping an existing title and artist.

Use a backed-up test playlist to evaluate changes. The archived prototype can modify library records and differs from the packaged releases.

## Key Points

* **Two Scanning Modes**
  * Free Mode: Scans each track for 14 seconds per attempt.
  * Licensed Mode: Unlocks a 5-second scan, ideal for when you want quicker results.

* **Iteration Logic for Accuracy**
  You can set 1, 2, or 3 “listening attempts” for each song. More attempts increase the chance of consistent tags, helping avoid mismatches.

* **Metadata Field Selector**
  Click "Fields" to pick which tags update: Track, Artist, Album, Genre, Year.

* **One-Time Purchase**
  No recurring fees. Use the free mode indefinitely, or upgrade once for the faster 5-second mode.

* **Intel & Apple Silicon Builds**
  Runs on modern macOS systems, with separate installers to suit your hardware.

* **Playlist Plunderer does not guarantee a 100% accurate match for every song.** Matches depend on **metadata** database results. Requires internet connection to run recognition process. Scans ANY track format, NOT just mp3's!

* **Internal Listening Mode**
  Toggle "Audio" to scan internal system sound (e.g., via BlackHole, Soundflower) to scan for results without audio playing back from the speakers.

* **Hover Tips**
  Hover over buttons for 4-second tooltips with usage hints.

* **Serato & Rekordbox Users**
  Update/Export your updated iTunes library with clean, consistent metadata.

## Requirements

* macOS 13.0+ (Ventura)
* Intel or Apple Silicon Mac
* Itunes Music app installed
* Optional: License file for 5s mode

## Installation

1. **Pick the Correct macOS Build**
   * Download the appropriate build for your Mac:
     - [Apple Silicon Build (ARM)](https://github.com/shaneyvincent/Playlist-Plunderer-2.0/releases/download/2.5/PlaylistPlundererV2.5.zip)
     - [Intel Build](https://github.com/shaneyvincent/Playlist-Plunderer-2.0/releases/download/2.5/PlaylistPlundererIntelV2.5.zip)
   * Place the downloaded `.app` file in `/Applications` and right-click to open.

2. **(Optional) License File**
   First-time use: Right-click the app to open after downloading the license file.
   * To unlock 5-second scanning, place your license file (.lic) next to the .app. Without a license, the app defaults to 14-second intervals.

## Purchase License

To unlock the faster 5-second scanning mode, you can purchase a license file (.lic). Click the button below to proceed with the purchase:

[Buy License](https://checkout.stripe.com/c/pay/cs_live_a1BBmIhFpQcqmT9UOWj9iMMAOyIPYdZAqwOdvVxrtiVNYa1nhYXUoxeBfp#fidkdWxOYHwnPyd1blppbHNgWjA0VHFAXGRNbXVSXH1oZHEyMW5pcGtdSnY2MW8wSH9HTTNHSUliUD1Ubk9Hb0Z0RjViMjVAPUA8YVdKR3ZcNkI3bE1CYGQ8NDU1RnZSTmpkQWpEbjdgU05SNTVIYVU8SjR3MScpJ2hsYXYnP34naHBsYSc%2FJzxnNDczYWcxKDZmNzwoMWZkMig9PDUwKGBmYGRgNzE0YGM8MzY0ZDRgMCcpJ3ZsYSc%2FJ0tEJyknYnBsYSc%2FJ0tEJ3gpJ2dgcWR2Jz9eWCknaWR8anBxUXx1YCc%2FJ3Zsa2JpYFpscWBoJyknd2BjYHd3YHdKd2xibGsnPydtcXF1dj8qKnVpZHxpbHZxdWlwa2Fgd2B3K2ZqaCd4JSUl)

## User Guide
### Getting Started

#### Organizing a Playlist

First Create a playlist in iTunes Music and name it Playlist Plunderer, then drag your tracks here.

* Open iTunes (Music app) and create a playlist named “Playlist Plunderer.”
* Add Songs you want updated to this playlist.
* **Set Playlists to Sort By Number**
  This avoids updated songs reordering themselves during scanning. For best Results set to Sort By Number.

Upon finding a match the app will display each match on screen and progresses until complete. It will play a buzz alert and stop the playback when the playlist updates have been completed.

#### Set Iterations (1, 2, or 3)

* **1 Iteration:** The app listens once. If Plunderer returns consistent info, that field (e.g., artist, album) updates in iTunes.
* **2 Iterations:** The app listens at two different points in the song; consistent matches get updated fields.
* **3 Iterations:** Three listening points. If a field’s info matches in at least two attempts, it updates.

#### Metadata Field Selector

Click "Fields" to choose which metadata fields are updated or ignored: Track, Artist, Album, Genre, Year.

#### Click “Start”

* Press “Start.” The app briefly plays each song in your “Playlist Plunderer” playlist to retrieve metadata information.
* If Plunderer can’t find or confirm a match, it PRE-pends “Metadata not found” to that track’s Comments field in iTunes Music.

### Internal Listening Mode (OPTIONAL)

Click the Headphone Jack to turn ON "Internal Mode", then in your System Settings > Sound > switch BOTH your sound Output & sound Input to internal system sound (e.g., via BlackHole, Soundflower) to scan for results without audio playing back from your speakers.


### Check Updated Metadata

1. Review the newly updated track metadata — title, artist, album, year and genre.
2. If you’re a DJ, you can now export your improved iTunes library into Rekordbox or Serato or other software, with consistent metadata already in place.

## Match Not Found

For a match to be confirmed the app must consistently identify the song in the majority of iterations. Fields that don't match consistently won't be updated.

For a match to be confirmed it must consistently match for the majority of iterations or that field will not be updated. If a match is not found after multiple iterations, the Playlist Plunderer app will PREpend a "Metadata not found" comment in the comment section, keeping whatever comments you already have intact.

Each field; Track Title, Artist Name, Album, Genre and Year, must EACH match consistently for the majority of times (or iterations) the app was set to (two out of two, or both times, or if set to three iterations, it must match two out of three times). If any field does not populate consistently for the majority of iterations, that particular field will not be updated.

If Plunderer returns, "no match found" the majority of times, then the comments will be prepended with "Metadata not found" preserving any comments you already have currently written.

## Discrepancies

Discrepancies are handled by a majority rule determined by the number of iterations the app is set to. Each fields Metadata is updated in iTunes individually by the results populated by Playlist Plunderer.

Each field; Track Title, Artist Name, Album, Genre and Year, are subject to update independently, depending on how many times consistently they provide a result for that field. If a discrepancy occurs or the field does not populate in an iteration, then that particular field will not be updated.

Use this app and get your messy playlists under control!

## Serato

Updating your serato metadata with Playlist Plunderer is also simple when you have your iTunes library synced with Serato.

After running Playlist Plunderer in iTunes, simply close and exit iTunes and Serato. Re open Serato, and when it loads the iTunes library information, it will refresh the information automatically.

Now you have useful metadata information like Track Title, Artist Name, Album, Genre and the Year!

## Rekordbox

Rekordbox can also have its metadata refreshed.

If your Rekordbox is not synced with iTunes library playlists then after using Playlist Plunderer in iTunes, you have to reload the metadata for songs ALREADY existing in rekordbox crates, or playlists.

Once Rekordbox relocates the updated songs, select them, then right click and select RELOAD TAG. This will reload all the songs updated by Playlist Plunderer. Now you have useful metadata information like Track Title, Artist Name, Album, Genre and the Year!

With Playlist Plunderer 2.0, you’ll have an organized iTunes library, free of mislabeled or incomplete tags, and no monthly costs. Enjoy a simpler, more accurate music collection—without manual typing.


## CONTACT: PlaylistPlunderer@gmail.com

[Playlist Plunderer](https://playlistplunderer.com/) · [Get a license on SHY](https://s-h-y.com/#apps/playlist-plunderer) · [More from SHY](https://s-h-y.com/links)

