# Nocturna Mandala — Manual

A reference to every control and every menu of the Nocturna Mandala firmware for the M-VAVE FM-1.
The firmware is a psytrance groovebox: ten tracks, each a dedicated engine, driven by a 64-step
sequencer with scenes and an arrangement. There is also an on-screen guide on the device itself.

---

## 1. The idea

You build a whole track on the FM-1 alone. Each of the **ten tracks** is a sound engine (kick,
bass, percussion, FM, acid, pad). You program each track's **steps**, shape its **sound**, add
**modulation** and **effects**, group patterns into **scenes**, and lay scenes out into an
**arrangement**. Four **project slots** hold your work.

## 2. Controls

**Transport and editing**
- **PLAY** — start/stop. **SELECT + PLAY** — play from the top.
- **REC** — record live: notes and knob moves go into the pattern, quantised.
- **SAVE** — save the project to its slot. **Hold SAVE** — "save as" (choose a slot).
- **OCT− / OCT+** — move the keyboard an octave. In the **STEPS** view they turn the step page.

**Choosing and shaping**
- **SELECT** — choose the track to edit (the keys and the screen follow it).
- **ALGORITHM** — choose the track's **engine** (its kind of sound). **SELECT** confirms.
- **PRESETS** — browse the track's **patterns**. In **SOUND** it browses **presets**; in
  **PROJECT** it picks a **slot** to load.
- **K1–K4** — the four footer knobs; they control the four values shown at the bottom of the
  current page.

**The keyboard (the white and black keys)**
- The white keys **play the current track** in the project's scale.
- **Hold a black key + a white key:** **C#** mute that track, **D#** solo it (white key *n* =
  track *n*).
- **Tapped alone:** **F#** copy the current pattern, **G#** paste, **hold A#** clear it.

**The views** — one button each: **HOME** (TRACKS), **SEQ** (STEPS), **EDIT** (SOUND),
**FX** (EFFECTS), **GLO** (PROJECT), **LFO**, **ENV** (ENVELOPE), **ARP** (SCENES). Press a view's
button again to step through its pages.

---

## 3. The menus

Each view has one or more pages; its button cycles them. The page title shows at the top.

### HOME — TRACKS *(button HOME)*
- **TRACKS** — the ten tracks at a glance: level, mute/solo, which are playing.
- **MIXER** — per-channel levels in **dB**, pan and sends.
- **ARPEGGIATOR** — the track's arpeggiator: on/off, rate, octaves, gate.
- **KEY & MIDI** — the track's MIDI channel and note mapping.

### SEQ — STEPS *(button SEQ)*
- **STEPS** — the 64-step grid: enter notes, with per-step velocity, length, tie, probability,
  micro-timing, ratchet, accent and slide. **OCT± turns the page** of steps here. Hold a step to
  edit its parameter locks.
- **GENERATE** — fills and pattern tools to seed or vary a pattern.

### EDIT — SOUND *(button EDIT)*
- **SOUND 1 / 2 / 3** — the engine's main sound parameters, over three pages.
- **FILTER** — the track filter: type (low-/high-/band-pass), cutoff, resonance.
- **EQ CUTS** — the track EQ's high-pass and low-pass.
- **EQ BANDS** — the track EQ's low and mid bands.
- **INSERT** — the track's insert effect and its amount.

### FX — EFFECTS *(button FX)*
- **DELAY** — the send delay: time, feedback, tone, level.
- **DELAY: MODE** — delay mode, low-cut, ducking, freeze.
- **REVERB** — the send reverb: size, tone, level.
- **REVERB: ROOM** — reverb pre-delay, low-cut, modulation, ducking.
- **MASTER** — the master DJ filter and compressor.
- **SIDECHAIN** — the kick-driven sidechain: source, depth, release.
- **MASTER: EQ** — the master EQ (low/mid/high, width).
- **OUTPUT** — output level and limiter.
- **PUMP** — the global pump (sidechain-style movement): rate and curve.

### GLO — PROJECT *(button GLO)*
- **PROJECT** — tempo, scale, root, swing; the four slots (**PRESETS** picks one to load); CPU.
- **SYSTEM** — the clock settings (MIDI clock in/out) and device options.

### LFO *(button LFO)*
- **LFO 1 / LFO 2** — the track's two LFOs: shape, rate (synced or free), destination, depth.
- **MACROS** — the four macros' current values.
- **ROUTES** — where each macro is routed (up to four destinations each).

### ENV — ENVELOPE *(button ENV)*
- **ENVELOPE** — the track's modulation envelope: attack, decay, sustain, release.
- **DEST** — where the envelope is routed, and its depth.

### ARP — SCENES *(button ARP)*
- **SCENES** — the 16 scenes (patterns + mutes). A key jumps to its scene; **hold SELECT** to
  store the current state into that scene. Changes are quantised.
- **ARRANGE** — the 64-part arrangement: a sequence of scenes over bars; song mode plays it from
  the top and stops.
- **SECTION** — sections, fills and macro ramps within the arrangement.
- **PERFORM** — live performance effects held on the white keys.

---

## 4. A quick start

1. **PLAY** — the empty project is silent; pick a track with **SELECT**.
2. **ALGORITHM** to choose its engine; **PRESETS** to try a preset in **SOUND**.
3. **SEQ** → **STEPS**: enter a pattern (or **REC** and play it in live).
4. Shape it in **EDIT** (sound, filter, EQ) and add **FX**.
5. Repeat for other tracks; mute/solo with the black keys.
6. **ARP** → **SCENES**: store a scene; build an **ARRANGE** for a full track.
7. **SAVE** to a slot. Record the result over **USB audio** into your DAW.

## 5. Projects, slots and recording

- **Four slots** hold projects; **SAVE** writes the current slot, **hold SAVE** saves to another.
  Slots export to a computer as files (the companion), and a loaded project is validated so a
  shared file cannot crash the device.
- **Recording:** the FM-1 is a USB audio input and a MIDI device — arm a track in your DAW and
  record; no driver needed. MIDI clock keeps it in sync (in and out, USB or TRS).

---

*Nocturna · Nocturna Mandala for the M-VAVE FM-1.*
