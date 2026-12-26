ARPEGIO 0.3 — Sculpting musical time
SaintMaur

Open index.html in a modern browser, then press Play. The 0.2 sound and gesture defaults remain intact.
Synth > Vintage sound preset: choose a patch above the three oscillator rows, separately for Primary and Harmony/Pad.
Set waveform, octave, fine tune and level on each oscillator. Global note gate, velocity, level and oscillator 1 unison detune are retained.
Filter: classic retains 0.2 behavior; Ladder is a nonlinear four-stage digital approximation, with resonance, drive and 12/24 dB slope on the primary bus. Both voice types have separately configured per-note cutoff and filter ADSR.
Analog Character: independent slow drift, saturation, white-noise contribution and random voice variation.
Two LFOs per voice: rate, depth, waveform, destination and optional tempo-linked rate. LFOs retrigger for each note.
Tremolo: stereo-linked amplitude modulation with rate, depth, waveform, dry/wet and BPM-sync options; off by default. Assign rate/depth/mix to left-hand gestures under Music.
Camera mode needs HTTPS or localhost, camera permission, and an internet connection for MediaPipe. No build step: deploy index.html to static hosting.
Code-level synth, DSP and FX checks passed; actual audio, visual layout, performance and webcam behavior are not yet validated on a physical device.
