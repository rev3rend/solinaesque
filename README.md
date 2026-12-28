# Solinaesque

![Overview Page](./docs/images/overview.png)

A paraphonic divide-down string machine with 16'/8'/4' registers, a shared filter and envelope, ensemble chorus, flanger, delay, arpeggiator and chord memory.

Custom firmware for the **M-VAVE FM-1** pocket synthesizer, version 1.3 ([release](https://github.com/rev3rend/solinaesque/releases/latest)). Every feature of the spec is built,
tested on the host and in the browser emulator, and running on a real FM-1 (peak audio load ~45 % with chord
memory, the arp and every effect). The full description: [docs/SPEC.md](docs/SPEC.md).

**Try it in your browser:** [the Solinaesque emulator](https://rev3rend.github.io/solinaesque/webapp/emu/): press
*Switch on*, then play the keys (or your computer keyboard: <kbd>Z</kbd>–<kbd>/</kbd> and <kbd>Q</kbd>–<kbd>P</kbd>).

**Install it on your FM-1:** [the web installer](https://rev3rend.github.io/solinaesque/webapp/installer/) (Chrome or
Edge, the FM-1 on a USB data cable) puts the latest release on it, and can return it to M-VAVE's official firmware.

## What it does

- **Divide-down strings:** 12 phase-locked top oscillators divided down to every note, so any number of keys sound;
  band-limited saws, SHAPE morphs to square and a narrowing pulse; 16', 8' and 4' registers per note.
- **Paraphonic:** one resonant 12 dB low-pass (cutoff, resonance, envelope amount, key tracking) and one ADSR
  (retrigger or legato) for all notes; an LFO for vibrato, PWM and a delayed fade-in.
- **Effects:** the three-phase string ensemble (I, II, III), a flanger and a 1 s stereo tape-like delay.
- **Playing:** HOLD, chord memory, an arpeggiator (five modes, internal tempo or MIDI clock), octave shift.
- **Sounds:** 16 factory sounds, 32 named user slots; settings and chords kept over power-off.
- **MIDI:** notes, pedal, bend, mod wheel, velocity and (poly) aftertouch, a CC for every control and Program Change
  in over USB and TRS; the keys, the arp, every knob's CC and preset changes out over USB; presets as SysEx
  (`tools/solinaesque_presets.py backup presets.json` saves the 32 user slots, `restore` puts them back).
- **USB audio:** the FM-1 is also a 4-channel USB audio input. Channels 1–2 are the sound, taken before MASTER;
  GLOBAL 2's OUTPUT sends it to the speaker, USB or both. With GLOBAL 3's SCREEN OUT on, channels 3–4 carry the screen
  ([docs/SCREEN_STREAM.md](docs/SCREEN_STREAM.md)): [fm1screen](https://github.com/rev3rend/fm1screen)'s
  `fm1.screen~` shows it in Max. Holding HOME in the first 3 s after power-on makes it a plain MIDI device for that
  session (MIDI ONLY).
- **MIDItoSpeech:** `docs/synthaccess/Solinaesque.json` lets IDM NYU's
  [synthaccess MIDItoSpeech](https://github.com/IDMNYU/synthaccess/tree/main/MIDItoSpeech) speak what the FM-1 sends
  (see `docs/synthaccess/README.md`).
- **Accessible:** speaks through the [fm1-reader](https://github.com/charlesvestal/fm1-reader) screen reader: connect
  the FM-1 by USB, open <https://charlesvestal.github.io/fm1-reader/> in Chrome or Edge, and every page, knob,
  preset and message is spoken in full words. The FM-1 stays silent on USB until a reader asks.

## Playing it

| Control | |
| --- | --- |
| Keys, OCT− / OCT+ | Notes, ±2 octaves |
| EDIT · SCL · ENV · LFO · FX (twice: FX 2) · GLO | Strings · Filter · Envelope · LFO · Ensemble/Flanger · Delay · Global pages; KNOB 1..4 edit the page |
| SELECT · HOME | Step through the pages · back home (hold HOME: revert the sound) |
| PRESETS · ALGORITHM | Browse F1..F16, U01..U32 · the ensemble type |
| SEQ · ARP · PLAY · REC | HOLD · arp on/off (hold: its page; + PRESETS: tempo) · arp start/stop · chord memory (hold: clear) |
| SAVE | Tap: name and store a sound (ALGORITHM picks what: the sound, a factory sound, INIT); hold: a plain INIT sound |

Every control in detail, the CC map and the stored data: [docs/SPEC.md](docs/SPEC.md).

Built on the **FM-1 Firmware Kit**: the platform of [Felucca](https://github.com/hugelton/Felucca) (Leo Kuroshita,
Hügelton Instruments) as [M-Vave-OP1](https://github.com/janschulten/m-vave-op1) runs it.

```
firmware/
  hal/        header-only HAL: every register access lives here          (platform, from Felucca)
  loader/     the update loader that writes a new app                     (platform, from Felucca; do not touch)
  src/        boot, main loop, audio ISR, USB-MIDI, update entry, flash,  (platform)
              display and drawing, panel map, MIDI helpers, record store
  app/        app.h: the contract; app.c and its files: this firmware
docs/         SPEC.md (what the firmware does), PROJECT.json (how the repository was set up)
tests/        host tests: the platform's update path, input, USB, store; the app on a simulated FM-1
web/          the web installer (with "Return to official V15") and the browser emulator
tools/        build, package, install, font generators
.claude/      Claude Code skills: fm1-platform (rules, budgets, tests, safety), graphify (code graph)
```

## Screens

Simulated screenshots, drawn by the host tests from the firmware's own drawing code (`tests/run_tests.sh`, at 2x the display's 240 x 240).

![HOME: the three registers and the cutoff, STRINGS: 16', 8', 4' and the shape, FILTER with resonance, ENVELOPE, FX 1: ensemble and flanger, The arpeggiator playing](docs/images/overview.png)

<p>
<img src="docs/images/lfo.png" width="240" alt="LFO" title="LFO">
<img src="docs/images/fx2.png" width="240" alt="FX 2: delay" title="FX 2: delay">
<img src="docs/images/fx3.png" width="240" alt="FX 3: delay mode, reverb" title="FX 3: delay mode, reverb">
<img src="docs/images/arp_page.png" width="240" alt="ARP" title="ARP">
<img src="docs/images/global.png" width="240" alt="GLOBAL" title="GLOBAL">
<img src="docs/images/global2.png" width="240" alt="GLOBAL 2: velocity, aftertouch, OUTPUT" title="GLOBAL 2: velocity, aftertouch, OUTPUT">
<img src="docs/images/global3.png" width="240" alt="GLOBAL 3: SCREEN OUT" title="GLOBAL 3: SCREEN OUT">
<img src="docs/images/saved.png" width="240" alt="A sound saved" title="A sound saved">
</p>

## Build, test, try

```sh
sh .claude/skills/fm1-platform/scripts/setup_env.sh --emsdk   # once: toolchain, SDK files, Emscripten
./build.sh                                                     # build/firmware.fwsc
tests/run_tests.sh                                             # host tests, screenshots in build/shots/
sh web/emu/build.sh && python3 -m http.server -d build/emu 8000   # the emulator: http://localhost:8000/
```

Details: [BUILDING.md](BUILDING.md). With Claude Code, the `fm1-platform` skill holds the rules for every change.

On **macOS**: Docker Desktop must run for `./build.sh` (the JieLi compiler is Linux-only); the build's Python needs
a Pillow with libraqm (e.g. a venv: `PYTHON=~/venv/bin/python3 ./build.sh`); `tests/run_tests.sh` expects a Linux
compiler, so run it in a container (`docker run --rm -v "$PWD":/w -w /w node:22-bookworm sh -c 'apt-get update &&
apt-get install -y python3-pil python3-fonttools && tests/run_tests.sh'`) and the emulator test on macOS with
Emscripten. Running this firmware, macOS may list the FM-1's MIDI port under another device's cached name (the
shared USB id 1209:0001): pass it to the installer with `--port`.

## Safety

The FM-1 has **one firmware bank and no recovery button**. A firmware that does not start needs extra hardware to
recover. So the working order is always **host tests → browser emulator → careful install**, never the reverse.

- The platform keeps the ways back: the boot guard sends the unit to the chip's boot mode (`WL80UBOOT`) after two
  failed boots; OCT− and OCT+ held 5 s does the same on purpose; the update entry accepts a new package over USB
  while the firmware runs. Do not remove or bypass them, and do not change `firmware/loader/`, the boot guard, the
  package identity (`FM-1_900`) or the update path.
- This firmware has run on a real FM-1, but every new build is a new image: test it first, and keep the recovery
  hardware at hand when you can:
  [FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter) (a Seeed XIAO RP2040 on the FM-1's USB lines,
  which reads and writes the flash from the boot mode). Back up the flash first.
- Way back while a firmware still starts: `python3 tools/fm1_install.py --stock`, the web installer's "Return to
  official V15", or M-VAVE's own updater.

## Licence

GPL-3.0-only, as Felucca. Copyright (C) 2026 R. Luke DuBois; the platform: Leo Kuroshita (Hügelton Instruments) and
the M-Vave-OP1 contributors. Keep the licence headers, credit Felucca (and M-Vave-OP1) wherever you publish, and give
your users the source. Details and third-party parts: [LICENSING.md](LICENSING.md).

M-VAVE and FM-1 are trademarks of their respective owners. This firmware is not affiliated with or endorsed by them,
nor by Hügelton Instruments.
