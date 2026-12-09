# Changelog

## 14.0-beta52
Balance L/R comes to Infinity DSP, Sync to DAP is faster, and Away from home gets a security update.

**New**
- Balance L/R: DSP › Balance moves the sound between your left and right ear, 0.1 dB a step, up to 15 dB. Only one side is turned down, so nothing can clip. It is kept for each output; on an Infinity DAP it sets the DAP's own balance.

**Improvements**
- Sync to DAP sends two files at a time and copies three at a time from the DAP, so a big sync with many covers and lyrics finishes much sooner.

**Security**
- Away from home: Tailscale 1.106.3 with Go 1.27.5 — the latest security fixes for the connection to your own tailnet.
