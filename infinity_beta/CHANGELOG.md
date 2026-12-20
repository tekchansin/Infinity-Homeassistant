# Changelog

## 14.0-beta58
Network players go on to the right next song, and Qobuz and TIDAL on the phone can be searched from their own page.

**Improvements**
- Phone: the Qobuz and TIDAL pages have a search button of their own.
- My Qobuz or My TIDAL that did not load now says so, instead of looking empty.

**Fixes**
- A UPnP / DLNA player such as the iFi ZEN Stream stopped at the start of a song until you pressed Play again. It now plays on.
- Changing the queue quickly could leave a UPnP / DLNA player with the wrong next song.
- A media server that offers an MP3 copy next to the original file: Infinity Core now takes the original, with its own tags. Scan the server again to get them.
- Precision Upsampling › Test this computer could close Infinity Core when memory ran out. It now says that it could not finish.
- Docker and Infinity CoreOS: Add network share now says that shares cannot be opened there yet, and what to do instead. It blamed the password.
- Lyrics: a song no longer shows the words or the translation of the one before it.
