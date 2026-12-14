# Nocturna Mandala

**A psytrance groovebox for the M-VAVE FM-1 — a whole track from an empty project, on the device alone.**

Nocturna Mandala turns the FM-1 into a self-contained psytrance machine: a synthesised kick, a
rolling FM bass, percussion and four-operator FM voices across ten tracks, a 64-step sequencer
with scenes and an arrangement, per-track modulation, a send delay and reverb, and four project
slots. No computer, no samples to load — press PLAY on an empty project and build the track from
there.

> **Independent and unofficial.** Nocturna is not affiliated with, endorsed by or sponsored by
> M-VAVE. "M-VAVE" and "FM-1" are trademarks of their respective owners, used here only to name
> the hardware this firmware runs on.

---

## Get it

- **[Try it in the browser](https://nocturna-fm.github.io/nocturna-mandala/emu/)** — it runs the same code as the FM-1, with sound, so you can play it without one.
- **[Install it online](https://nocturna-fm.github.io/nocturna-mandala/install/)** — a web installer from Chrome or Edge, FM-1 plugged in, in a few minutes (also [INSTALL.md](INSTALL.md) for a desktop flasher).
- **Download** the firmware: the [Releases](https://github.com/nocturna-fm/nocturna-mandala/releases) page (`nocturna-mandala-<version>.fwsc`).
- **[Project site](https://nocturna-fm.github.io/nocturna-mandala/)** and the **[manual](https://nocturna-fm.github.io/nocturna-mandala/manual/)** — every menu and control (there is also an on-screen guide on the device).
- **Record** your track over USB audio into any DAW; no driver needed.

> **Flashing replaces the firmware on your FM-1 and erases its projects and samples. Back up
> first.** It is hard to get permanently stuck — the FM-1 starts in a safe mode after a bad
> project, and community rescue tools can restore the stock firmware — but you flash at your own
> risk. See [Safety](#safety) and [FAQ.md](FAQ.md).

## Compatibility

- **Device:** M-VAVE FM-1.
- **Flash chips:** `856014` and `B36014`. Projects and samples are saved on both. If your unit
  has a different chip, do not flash it — the save area may not match.
- **Recording:** USB audio in (the FM-1 appears as an audio input and a MIDI device).

## What's inside

- **Ten tracks**, each a dedicated engine: a synthesised **kick**, a rolling **FM bass**,
  **percussion** (closed and open hats, clap, snare, ride, zaps), a **4-operator FM** voice, an
  **acid** line and a **pad**.
- **Sequencer:** 64 steps with per-step note, velocity, length, tie, probability, micro-timing,
  ratchet, accent and slide; parameter locks; recorded automation.
- **Arrangement:** 16 scenes (patterns + mutes) with quantised changes, a 64-part arrangement and
  a song mode that plays from the top and stops.
- **Modulation:** two LFOs and a modulation envelope per track, onto any sound parameter, volume,
  pan or send; four macros.
- **Mix and FX:** per-track EQ (high- and low-pass), filter, insert FX, send delay and reverb,
  sidechain, a master DJ filter and compressor, and a per-channel mixer in dB.
- **Sync:** MIDI clock in and out (USB and TRS), notes on channel *n* play track *n*.
- **Four project slots**, exportable to a computer as files.

A built-in guide (the on-screen help) explains the controls on the device.

## Safety

Installing firmware carries risk. Nocturna Mandala is built to make it hard to get stuck:

- The app only ever writes to its own project area, checked when the firmware is built.
- Every loaded project is validated field by field, so a corrupted or shared project cannot crash
  the device.
- If a project crashes the FM-1 as it loads, the next start opens an empty project instead, and
  the device falls back to a safe mode rather than looping on the fault.

Even so: **back up your FM-1 before flashing, keep the stock firmware, and do not interrupt a
flash.** No recovery is guaranteed. Community rescue tools (FM-1 Transporter, MvaveFM1Unbricker,
jl-uboot-tool) can read and restore the flash if an install fails.

## License

Nocturna Mandala is proprietary; see [LICENSE.txt](LICENSE.txt) (end-user license). It is built on
open-source components under their own terms — see [NOTICE.txt](NOTICE.txt) and
[MPL-2.0.txt](MPL-2.0.txt). The source is not published.

## Credits

Built on **fm1-base** and **felucca-bsp** by Charles Vestal (Felucca by Leo Kuroshita, Hügelton
Instruments). All synthesis and sound design is the project's own.

---

*Nocturna · a psytrance groovebox for the FM-1*
