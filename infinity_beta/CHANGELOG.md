# Changelog

## 14.0-beta39
Lyrics translations stay in the language you chose, network players show the album cover, and the app finds a Core that moved.

**Fixes**
- Now Playing › Lyrics › Translate: a line could come back in another language (a Korean translation with one line in Chinese). Such a line is now asked for again, and a song already translated that way is translated again the next time you open it.
- UPnP / DLNA network players (Eversolo and others) now show the album cover of what is playing.
- The app on a Mac or PC that uses an Infinity Core on another computer (Infinity CoreOS, a NAS): when that computer got a new address from your router, Settings › Infinity Core still tried the old one. It now goes where it finds it on your network.
