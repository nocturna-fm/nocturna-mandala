# Release notes

## Nocturna Mandala 1.2 — first public release

The debut public release. Nocturna Mandala turns the M-VAVE FM-1 into a self-contained psytrance
groovebox — a whole track from an empty project, on the device alone.

**Highlights**

- **Ten dedicated engines** — synthesised kick, rolling FM bass, percussion, 4-operator FM, acid
  and pad — tuned for psytrance.
- **64-step sequencer** with per-step probability, micro-timing, ratchet, accent and slide,
  parameter locks and recorded automation.
- **Scenes, a 64-part arrangement and a song mode** for building and playing a full track.
- **Two LFOs and a modulation envelope per track**, four macros, onto any parameter.
- **Per-track EQ and filter, insert FX, a send delay and reverb, sidechain**, a master DJ filter
  and compressor, and a **per-channel mixer in dB**.
- **MIDI clock in and out** (USB and TRS); **USB audio in** to record straight into a DAW.
- **Four project slots**, exportable to a computer.
- Its own **Nocturna** visual identity and start-up animation.

**Compatibility**

- M-VAVE FM-1, flash chips `856014` and `B36014`.

**Safety**

- The app writes only to its own project area; loaded projects are validated field by field; a
  project that crashes on load is skipped and the device falls back to a safe mode on the next
  start. Back up before flashing — recovery is not guaranteed.

**Known limits**

- A very busy pattern can approach the FM-1's CPU limit; the firmware keeps playing by easing
  load rather than dropping out.
- Verified in the simulator and emulator; flashing is at your own risk.

---

**Checksum** — `nocturna-mandala-1.2.fwsc`
SHA-256: `cd3a9da46bb4ea8d65608647b3acb4f81e02689295b543673cd21b82e9fa7739`
