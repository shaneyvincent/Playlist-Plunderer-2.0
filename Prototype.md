# Playlist Plunderer · Early Mac prototype

Identify tracks with incomplete metadata and update a Mac music library.

![Playlist Plunderer](prototype-preview.jpg)

[Product page](https://s-h-y.com/#apps/playlist-plunderer)

This early Python prototype pairs a PyQt5 interface with Selenium and AppleScript. The worker samples tracks, compares recognition results and writes metadata. Review the matching logic before use. Test only with a backed-up disposable playlist because the worker changes library records. The prototype expects macOS Music, Chrome, chromedriver on PATH and automation access. The custom font is omitted. Current service compatibility is unverified.

[Python interface](ShazamAutoGUI.py) · [Music recognition worker](shazam_automation.py)
