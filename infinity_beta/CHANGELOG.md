# Changelog

## 14.0-beta43
Albums kept as one file with a .cue sheet are tracks now, and they play on network players.

**New**
- An album kept as one file plus its .cue sheet (FLAC, WAV and others) shows as its tracks, named from the sheet, in any language, older Cyrillic, Thai, Chinese and Japanese sheets included. They play gapless. Sync to DAP sends the file with its sheet.

**Fixes**
- Network players (UPnP / DLNA, Google Cast) play the tracks of a CUE album, and those of a DAP's CUE or SACD ISO album. Before, they were skipped with "it plays only on its DAP".
- Linux: a shared device whose network port another program already used never started. It moves to a free port by itself, and Link Anywhere still reaches it.
