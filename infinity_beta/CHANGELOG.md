# Changelog

## 14.0-beta55
UPnP players that jump ahead stay on the song, and Infinity CoreOS gets Remote login and a one-step install.

**New**
- Infinity CoreOS: System › Power & Maintenance › Remote login (ssh). Switch it on, set a password (at least 8 characters) and log in to the box as root from your computer. Switched off, the password is erased. Needs Infinity CoreOS 14.0-beta55 (System › Updates).

**Improvements**
- Infinity CoreOS: installing to the computer's own disk shows one progress bar for the whole job. Take the USB stick out at the end and the box restarts from its own disk by itself.
- Infinity CoreOS: "Start over" is now Reset, and says what it erases on this box (your music disks are not touched).
- Infinity CoreOS 14.0-beta55: steadier timing for the music and a USB DAC on AMD processors.

**Fixes**
- A UPnP / DLNA player that names the next song too early (Shanling Q2 and others) no longer skips songs or loops one: Infinity Core stays on the song until it ends.
