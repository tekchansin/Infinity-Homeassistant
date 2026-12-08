# Changelog

## 14.0-beta49
Artists show your own pictures, Infinity Core asks before it lowers the rate for a network player, and Settings stays tidy on a wide screen.

**New**
- Your own artist pictures: an artist.jpg (or a picture named after the artist) in the artist's folder becomes that artist's picture, ahead of any picture from the internet. A folder named after the artist, or Artists/<name>.jpg, works too.
- A network player that does not start a track no longer gets a lower sample rate without asking. Infinity Core asks first: Lower sample rate or Not now. The signal path shows any saved limit, with Remove limit.
- On a wide screen, Settings, Infinity DSP and Sync stay one block in the middle instead of stretching across it.

**Fixes**
- Settings › Link Anywhere no longer shows an empty window when two phones have the same name.
- An app that uses Infinity Core on another computer now says which one to update, and About names that computer. If a new version does not start there, About says so at once instead of waiting on "Restarting".
- A software network player (upmpdcli, shown as "JF Light Industries UpMPD") no longer takes part in the shared player list: one owner's setup no longer sets limits for another's.
