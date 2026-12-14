# Installing Nocturna Mandala

This guide installs the Nocturna Mandala firmware onto an M-VAVE FM-1. Read it fully before you
start, especially [Before you begin](#before-you-begin).

## Before you begin

1. **Check your flash chip.** Nocturna Mandala is built for the `856014` and `B36014` flash chips.
   A web installer will tell you your chip and refuse an incompatible firmware; if you flash by
   hand, make sure your unit matches. If it does not, **stop** — the save area may not line up.
2. **Back up your FM-1.** Flashing erases the projects and samples on the device. If you have the
   stock M-VAVE firmware saved, keep it so you can go back. Community tools (below) can also read
   the whole flash to a file first.
3. **Use a data USB cable** (not a charge-only cable) and a direct port, not a hub.
4. **Close other apps** that might grab the FM-1's MIDI port (DAWs, other installers).

## Method A — Web installer (recommended)

The easiest way, from a computer, with nothing to install:

1. Open the **[web installer](https://nocturna-fm.github.io/nocturna-mandala/install/)** in
   **Google Chrome or Microsoft Edge** — these support the Web MIDI the installer uses. Safari and
   Firefox do not.
2. Plug the FM-1 in over USB and turn it on.
3. Click **Connect** and pick the FM-1 when the browser asks.
4. Confirm the firmware matches your flash chip, then click **Install** and wait. **Do not unplug
   or power off until it finishes.**
5. When it is done, the FM-1 restarts into Nocturna Mandala.

## Method B — Flashing tool (.fwsc)

If you prefer a desktop flasher, or already use one for the FM-1:

1. Download `nocturna-mandala-<version>.fwsc` from the Releases page.
2. Put the FM-1 into its firmware-update mode as your flashing tool expects (for M-Flasher, use
   its MIDI update flow).
3. Select the `.fwsc` file and flash it. **Do not interrupt it.**
4. Power-cycle the FM-1 when the tool reports success.

## After installing

- The FM-1 boots into Nocturna Mandala with an empty project. Press **PLAY** to start.
- To **record**, connect the FM-1's USB audio input to your DAW and arm a track; no driver needed.
- The on-screen guide explains the controls.

## Going back to the stock firmware

Re-flash the official M-VAVE firmware the same way you installed this one (the web installer can
restore M-VAVE's firmware, or use your backup with a flashing tool). Your Nocturna Mandala
projects are erased when you do.

## If something goes wrong

- **The FM-1 keeps crashing on start:** it falls back to a safe mode with an empty project. Save
  or clear the slot that was loading, or re-flash.
- **A flash was interrupted / the device seems stuck:** the community rescue tools can read and
  restore the flash over USB:
  - **FM-1 Transporter** (an RP2040-based dumper/restorer)
  - **MvaveFM1Unbricker**
  - **jl-uboot-tool**
- **Saves are lost at power-off / "save error":** your flash chip may not be one of the supported
  IDs. Restore the stock firmware.

You install and flash at your own risk; see [LICENSE.txt](LICENSE.txt).
