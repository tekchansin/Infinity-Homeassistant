# Changelog

## 14.0-beta40
Library Health is new: missing tags found online, a Quality check of every file, and everything in tabs. Settings gets a menu you can fold away.

**New**
- Library Health › Find missing tags online: albums with an empty genre, date, album artist or track number are looked up on MusicBrainz, iTunes, Kugou, and Qobuz / TIDAL when you are signed in. Every change shows where it came from; nothing is written until you tick it and press Apply, and Undo is in Recent saves. It can also look up new albums every night with Background work — off until you say yes.
- Quality check for the whole library: Background work reads each new file once for its dynamic range and its quality, and lists the files that may not be what they claim — made from an MP3 or AAC, raised from 44.1 / 48 kHz, 16 bits in a 24-bit file. Mark one as fine and it leaves the list.
- Now Playing › Quality check: the verdict first, with a spectrogram and the reason behind it.
- Library Health in tabs — Overview, Tags, Covers, Quality check, Duplicates, Recent saves — using the whole window. Back returns to the tab you were on.
- Settings: fold the menu away with the button beside Search settings; the page title then opens every section, grouped. The Overview map spreads across a wide window.
- Burn-in and test discs are never suggested (Home, For you, Up next, Autoplay, AI playlists). They stay in your library and play when you pick them.
- Settings › Audio & Devices › Link Devices explains the light on an Infinity Zero.

**Fixes**
- Precision Upsampling on a slower computer: the step down to a shorter filter came late or never. It now steps down after 8 slow seconds in 30, and the music no longer runs dry for a moment after you change a setting.
- A group of players (Link, AirPlay): changing the volume or pressing Stop could freeze the output.
- UPnP / DLNA players: quick changes to the queue could leave the player with the wrong next track.
- A USB DAC unplugged while in use can now be switched to No output.
- Removing a profile while it plays stops its music.
- Remote access and DAC Check: two crashes fixed.
- Safer: only the Owner adds music folders; network covers come only from media servers found on your network; pairing without a code works only from your home network; a backup no longer carries this Core's AirPlay 2 identity (after a restore, AirPlay 2 receivers ask for their PIN once).
- Settings › Audio: the summary panel at the top is gone.
