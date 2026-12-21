# Changelog

## 14.0-beta59
Precision Upsampling to DSD plays 48 kHz songs cleanly on more USB DACs.

**Fixes**
- Precision Upsampling to DSD: a 48 kHz song could play as static on some USB DACs, behind an Infinity Zero or connected here. DSD now goes out at the 44.1 kHz rates most DACs expect, and at the 48 kHz ones only when the DAC has no other.
