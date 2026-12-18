# Web Audio API Mashup, BPM/Key Detection & Spatial Studio Guide

Reference architecture for **100% browser-local audio mixing and analysis** using `AudioContext`, `BiquadFilterNode`, `StereoPannerNode`, `ConvolverNode`, and `OfflineAudioContext`—supporting lossless 16-bit 44.1 kHz stereo WAV export with zero server uploads.

**Live Browser-Local Studio:** [Song Mashup Maker Online](https://songmashupmaker.app/)

---

## Key Browser-Local Audio DSP Techniques

| Capability | Web Audio / DSP Method | Live Tool |
| --- | --- | --- |
| **Dual-Deck Mashup Mixing** | Equal-power crossfade + `OfflineAudioContext` stereo WAV rendering | [Song Mashup Maker](https://songmashupmaker.app/) |
| **BPM Detection & Tap Tempo** | RMS energy flux onset autocorrelation (65–185 BPM) + manual tap averaging | [Online BPM Finder](https://songmashupmaker.app/bpm-finder) |
| **Musical Key & Camelot Wheel** | Goertzel 12-bin chroma extraction + Krumhansl-Schmuckler key correlation | [Song Key Finder](https://songmashupmaker.app/key-finder) |
| **5-Band Mastering EQ** | Chained `BiquadFilterNode` (60 Hz / 230 Hz / 910 Hz / 3.6 kHz / 14 kHz) | [5-Band Audio Equalizer](https://songmashupmaker.app/audio-equalizer) |
| **360° 8D Spatial Audio** | Sine LFO modulated `StereoPannerNode` + stereo impulse `ConvolverNode` | [8D Audio Converter](https://songmashupmaker.app/8d-audio) |

---

## Complete Local Web Audio Toolkit

- **Mixing & Tempo:** [Song Mashup Maker](https://songmashupmaker.app/) · [Slowed and Reverb Maker](https://songmashupmaker.app/slowed-and-reverb) · [Audio Speed Changer](https://songmashupmaker.app/audio-speed-changer) · [Audio Pitch Shifter](https://songmashupmaker.app/pitch-shifter)
- **Editing & Mastering:** [Audio Trimmer](https://songmashupmaker.app/audio-trimmer) · [Audio Joiner](https://songmashupmaker.app/audio-joiner) · [Audio Looper](https://songmashupmaker.app/audio-looper) · [Audio Fade In/Out](https://songmashupmaker.app/audio-fade-in-out) · [Bass Booster](https://songmashupmaker.app/bass-booster) · [Volume Booster](https://songmashupmaker.app/volume-booster) · [Audio Reverser](https://songmashupmaker.app/audio-reverser)
