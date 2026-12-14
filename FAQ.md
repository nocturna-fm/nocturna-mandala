# FAQ

**What is Nocturna Mandala?**
A custom firmware for the M-VAVE FM-1 that turns it into a psytrance groovebox — ten tracks of
synthesised kick, bass, percussion and FM, a 64-step sequencer, scenes and an arrangement, with
everything running on the device. You build and play a whole track without a computer.

**Is it official / is it affiliated with M-VAVE?**
No. Nocturna is an independent project and is not affiliated with, endorsed by or sponsored by
M-VAVE. "M-VAVE" and "FM-1" are trademarks of their respective owners.

**Which devices does it run on?**
The M-VAVE FM-1, with flash chip `856014` or `B36014`. If your unit has a different chip, do not
flash it — the save area may not match, and projects could fail to save.

**Can flashing damage my FM-1?**
Flashing always carries some risk. Nocturna Mandala is built to make it hard to get stuck: it
writes only to its own project area, validates every loaded project, and falls back to a safe mode
with an empty project if a project crashes on start. No recovery is ever guaranteed, so back up
first, keep the stock firmware, and never interrupt a flash. If an install fails, community rescue
tools (FM-1 Transporter, MvaveFM1Unbricker, jl-uboot-tool) can read and restore the flash.

**How do I install it?**
See [INSTALL.md](INSTALL.md). The simplest way is a web installer in Chrome or Edge with the FM-1
plugged in; a desktop flashing tool and a `.fwsc` file also work.

**Which browsers work for the web installer?**
Google Chrome and Microsoft Edge, which support Web MIDI. Safari and Firefox do not.

**Can I go back to the stock firmware?**
Yes — re-flash the official M-VAVE firmware the same way you installed this. Your Nocturna Mandala
projects are erased when you do, so export anything you want to keep.

**Can I record my track?**
Yes. The FM-1 appears as a USB audio input and a MIDI device, so you can record straight into a
DAW with no driver.

**Can I share my projects?**
Yes — the four project slots export to your computer as files. A shared project is validated when
it loads, so an unexpected file will not crash the device.

**Is the source code available?**
No. Nocturna Mandala is proprietary and distributed as a binary under an end-user license
([LICENSE.txt](LICENSE.txt)). It is built on open-source components (fm1-base, felucca-bsp) whose
terms are in [NOTICE.txt](NOTICE.txt).

**How much does it cost / what is the license?**
See [LICENSE.txt](LICENSE.txt) for the terms it is distributed under.

**Where do I report a problem or ask for help?**
Open an issue on the project's GitHub page.
