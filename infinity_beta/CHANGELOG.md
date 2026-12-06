# Changelog

## 14.0-beta47
Network players built on MPD can seek, a song a player gave up on starts by itself, and Infinity Link keeps the song's own quality after a short dropout.

**Fixes**
- Network players that run MPD (iFi ZEN Stream, Volumio, moOde and others) can seek: dragging the bar jumped to the next song.
- A network player that gives up on a song's first try gets it again by itself — no second press — and the message no longer blames a firewall when the player did ask for the file.
- A DAP or shared device that loses its sound for a moment (a USB DAC unplugged and back, the DAP's player restarting) plays on at the song's own sample rate — the rest of the session no longer switches to another rate.
- Now Playing › About the Artist uses the room it has on a big screen — the text no longer runs one or two words a line.
