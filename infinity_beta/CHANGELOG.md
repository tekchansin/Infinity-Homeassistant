# Changelog

## 14.0-beta45
Crash and stall fixes from your log reports, and a Quality check that reads DSD right.

**Fixes**
- Quality check reads DSD files right. Before, every DSD file said "Hi-Res, music up to 140 kHz": the noise every DSD file carries above 20 kHz was read as music. Now it shows how high the music really goes, shades DSD's own noise, and says when a DSD was most likely made from a CD. The dot in your library follows — DSD files are checked again by Background work.
- A DSF file whose tags were cut short at its end is in your library again, with its title, artist and album.
- Pressing Stop while paused on a network player, or with no output, no longer closes Infinity Core.
- Older processors (without SSE4.2): Infinity Core no longer closes at start when a DSP stage is on. The DSP stays off there; DSD still plays.
- A music folder that shows nothing for a moment (a disk not mounted yet, a share not up) no longer empties your library.
- Names saved as "??" by a ripper show the file's and folder's names instead.
- Infinity Link: a DAP stuck between 0:00 and 0:01 starts playing by itself — no more Stop and Play.
- Network players (UPnP / DLNA): a song no longer starts at its end. A player that never fetches the file says so.
- Fewer false "dropout" messages when a song ends or the rate changes.
- Radio: a station that keeps hanging up is given up after 20 tries.
- Crash reports say which system they came from and carry what is needed to find the cause.
