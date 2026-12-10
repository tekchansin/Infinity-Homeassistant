# Changelog

## 14.0-beta54
Covers reach every network player, albums by several artists show once, and the DSD rate reads right.

**Fixes**
- A Qobuz, TIDAL or Radio Paradise cover, a radio station's logo or a network library's artwork now shows on every UPnP / DLNA player: Infinity Core serves it itself, for players that could not load it before (Volumio Motivo and others).
- An album whose album artist holds several names shows as one album, whether it comes from this computer or from your DAP (it showed twice: "Burial, Four Tet" and "Burial;Four Tet").
- Device settings showed "DSD557" for a DAP that plays DSD512 (48 kHz family); it shows DSD512.
