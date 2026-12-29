<div align="center">
  <img src="https://raw.githubusercontent.com/srnz-audio/.github/main/profile/srnz_logo.png" width="720" alt="SRNZ Audio" />
  <h1>SRNZ Audio</h1>
  <p><strong>VST3 &amp; Standalone Audio Instruments, Effects, and Studio Tools</strong></p>
</div>

---

## About

**SRNZ Audio** builds modern audio synthesizers, samplers, spectral processors, dynamic mix tools, and DAW utilities. Our plugin suite is developed in C++17/C++20 with **JUCE 8** and designed around a unified dark-glassmorphism interface language, paired with specialized REAPER workflow tools.

---

## VST3 & Standalone Plugin Suite

| Plugin | Category | Overview |
| :--- | :--- | :--- |
| **AtomSmasher** | Sampler & Modular FX | Multi-layer sample synthesizer with YIN pitch tracking, `ZSNAP` loop snap, loop crossfading, visual ADSR, and 21-processor modular FX chain. |
| **BoomBox** | Drum & Sub-Bass Synth | 808/909 kick and snare synthesis with unified release gating (`1 ms` min), sample-accurate MIDI, multi-range keyboard mapping, and real-time waveform visualizer. |
| **ChanRack** | Modular Channel Strip & FX Rack | Dynamic multi-instance FX rack pulling all 21 shared processors with 4 external sidechain buses, 8-Scene `A–H` strip, and A/B compare. |
| **ChopShop** | Sample Chopper & Overlay Sequencer | Piano-roll sample chopper with BPM Sync/Fit Bars WSOLA Keep-Pitch, aligned `PAN`/`FILTER`/`GATE`/`KINETIC` overlays, Merge/Unmerge groups, and MIDI-mode-only `C2`/`D2+` triggers. |
| **FilTerse** | Dynamic Resonant Filter & FX | 6-model resonant filter core (SVF, 303, Moog, MS-20, Formant, Comb), 2D/3D XY pad, 5-tile serial FX rack, 8-Scene `A–H` strip, and 12 LFOs. |
| **Fuze** | Granular Texture Synth & Resonator | 32-voice granular engine, 8 procedural models, 8-voice tuned comb bank, 8-Scene `A–H` strip, and sidechain beat sync. |
| **GateKeepr** | Rhythmic Gater & Step Filter/Pan | Interactive Gate Grid (`STEP 1/1`–`1/128`), Sidechain/MIDI gating, aligned `FilterStep` & `PanStep` lanes, 8-Scene `A–H` strip, and dockable Pre/Post FX chains. |
| **Nexus8** | Guitar Widener, Sub Bass & Harmonizer | 4/6/8-voice stereo replica generator, YIN pitch-tracked sub bass, and polyphonic WSOLA MIDI harmonizer. |
| **OranjCrush** | FM Drum Synth & Glitch FX | Audio-rate Cross-FM & Ring Mod synth, MS-20 ESP, 8x8 pin matrix, 43-target XY Chaos Pad, Aphex drill ratcheting, 8-Scene `A–H` strip, and breakbeat slicer. |
| **Phlat** | Monitor / EQ Calibration | Headphone & speaker calibration engine with Spinorama catalog, split Response/Reverse EQ graph, 3D/TOP/SIDE `PLACEMENT` tab, audio-reactive density waves, and linked room profiles. |
| **ProFlyer** | Spectral Match & Profiling EQ | Dual-engine (zero-latency biquad & 2048-tap linear-phase FIR) spectral matching equalizer with live capture and 8-Scene `A–H` strip. |
| **PulseDrift** | Generative Beat & Rhythm Engine | 6-lane hybrid rhythm matrix (`[A]` Anchor / `[~]` Drifter), 4-way Linkwitz-Riley crossover, WAV loop slicer, 4-tab Signal FX rack, 10 Kinetic modes, and Perlin organic drift LFOs. |
| **QBaller** | Quantum Sample Quantizer & Synth | Transient & YIN harmonic tracking, Relocate/TimeWarp/PitchWarp sculpting, slip-wave loop editing, and 88-key playback. |
| **StanzaLab** | Speech-to-Music Mini-DAW | Transforms spoken poetry/prose into evolving electronic music with `AUTO` key detection, 5-engine synth suite, per-track FX chains, piano roll, and stem export. |
| **SubTrakt** | Dynamic Multiband Unmasker | Sidechain unmasker and dynamic EQ / multiband splitter with 8-band sculpting EQ, `20 Hz–20 kHz` Butterworth HPF/LPF, and 3-mode real-time spectrum visualizer. |
| **TapOut** | Multi-Tap Delay & Sequencer | Rhythmic multi-tap delay with interactive pattern sequencer, `StereoSpreadBar`, `CUSTOM` per-step pan routing, tap-synced radar, and warp/pitch sweep. |

---

## REAPER & Studio Tools

- **DM-Beatdown** — Floating **ReaImGui** metal drum beat palette for REAPER alongside a browser-based Web Studio step sequencer and MIDI exporter.

---

## Ecosystem & Architecture

- **`srnz-suite`** — Umbrella workspace, shared build automation, and submodule integration for all 16 VST3/Standalone plugins.
- **`srnz-shared`** — Shared header-only JUCE 8 UI, header, preset, scene, undo, window-focus, wave-editor, metronome, and kinetic gesture modules plus the 21-processor modular `Effects` DSP library.
- **`srnz-brand`** — Master vector/raster emblems, application badges, taskbar icons, and visual design specifications.
- **`srnz-tools`** — Internal QA & authoring utilities (`EffectsTester`, `KitBuilder`, `PresetExplorer`, `WaveEditor`).

> *Note: Source repositories are currently private while in active development.*
