# TRS-80 Model III Space Invaders

A faithful Z80 assembly recreation of Space Invaders for the **TRS-80 Model III**, with original cassette sound effects and optional external MIDI audio. This fork supports the Model III only.

![Space Invaders gameplay](assets/gameplay.gif)

## Editions and downloads

| Edition | Audio | Source | CMD / status |
| --- | --- | --- | --- |
| Cassette (original release) | Original cassette sounds | [Upstream project](https://github.com/TechPrototyper/trs80-space-invaders) | [space_invaders.cmd](space_invaders.cmd) — existing release |
| Yamaha EMT-10 march | MIDI four-note march; cassette effects; cassette-only option | [space_invaders.asm](space_invaders.asm) | [INVEMT.CMD](INVEMT.CMD) — experimental assembled build |
| **Yamaha EMT-10 title edition** | Automatic *Echoes from the Void* title music, MIDI march and cassette effects | [space_invaders_emt_title.asm](space_invaders_emt_title.asm) | Build from current source |
| Roland SC-55 | All music and effects over MIDI; no cassette audio | [space_invaders_sc55.asm](space_invaders_sc55.asm) | Experimental source; build from source |
| **Roland GAIA SH-01 HARDCORE GM2** | Industrial riff, adaptive music, layered sci-fi effects; all MIDI | [space_invaders_gaia.asm](space_invaders_gaia.asm) | [INVGAIA.CMD](INVGAIA.CMD) — experimental assembled build |

The original cassette CMD and earlier EMT-10 march CMD are retained as separate releases. The title edition was previously assembled, but the latest source contains additional cleanup fixes and needs a fresh build. The SC-55 edition also needs assembly and hardware testing.

## Play

Download an available CMD or assemble the chosen source. On a real Model III, transfer the file in binary mode to your DOS environment (for example, `INVEMT/CMD` under LDOS) and enter its program name.

In [trs80gp](http://48k.ca/trs80gp.html):

```sh
trs80gp -m3 space_invaders.cmd
trs80gp -m3 INVEMT.CMD
```

| Key | Action |
| --- | --- |
| Left / right arrows | Move |
| D (GAIA title) | Start AI demo; also starts automatically after title idle |
| SPACE | Start / fire |
| BREAK | Return from gameplay to the splash; press again on splash to exit |
| M + SPACE | Select EMT-10 MIDI gameplay in the march or title edition |
| M (title edition) | Toggle title music and select audio mode before starting |

In the EMT-10 march edition, SPACE alone selects cassette-only audio. In the title edition, SPACE starts with the current audio mode; music is enabled on the first splash. In the SC-55 edition, SPACE starts all-MIDI gameplay. In the GAIA edition, SPACE starts human play from the title; SPACE or BREAK during a demo returns to the title.

Do not use `-turbo` for normal play: the game and live music are paced by frame delays.

| Splash | Gameplay |
| --- | --- |
| ![Title screen](assets/splash.png) | ![Game screen](assets/gameplay.png) |

## Features

- 55 invaders with pixel-wise movement, flicker-free 64×16 graphics and four destructible shields.
- Mystery ship, increasing wave difficulty and accelerating formation movement.
- Arcade-style title screen, high score and original scrolling credits.
- Optional emulator high-score persistence across sessions using [tools/play.py](tools/play.py).
- Separate EMT-10, SC-55 and GAIA GM2 sound engines using the Model III RS-232 interface.
- GAIA edition: seeded autonomous AI attract mode with predictive flying-saucer interception.

## Yamaha EMT-10 music

**Echoes from the Void** is an original dark sci-fi title theme, alternating native strings (program 6) and choir (program 8) with up to four simultaneous notes. The 643-byte embedded MIDI event table loops in approximately 38 seconds at a nominal 30 frames/sec, without a MIDI file parser. Actual timing depends on the Model III and serial overhead.

The title theme stops when gameplay begins and resumes on return to the splash if EMT-10 mode is selected. The latest source preserves that selection at game over and retries incomplete MIDI cleanup.

Both EMT-10 editions use a four-note march — G2, F2, E♭2, C2 — triggered by the existing formation movement. As invaders are eliminated, the march accelerates. The native EMT-10 program is 64 (Electric Bass + Piano 1 split); all four notes fall below the split. Shooting, explosions, UFO chirps and death retain the original cassette sounds.

## Roland SC-55 audio

The experimental SC-55 edition routes all music and sound effects to the Sound Canvas, including the accelerating march, shooting, UFO, explosions and player death. Independent MIDI channels allow effects to overlap. No cassette output or cassette fallback is used.

See [SC55.md](SC55.md) for channel assignments, sound design and testing instructions.

## Roland GAIA SH-01 — HARDCORE GM2

A dedicated GM2 edition uses the GAIA's PCM sound engine (native synth channel 1 reserved), an original industrial-metal riff with distortion guitar, synth bass, saw lead, pads, choir, and Power kit percussion. Music accelerates as the formation shrinks, with layered lasers, enemy fire, UFO signals, explosions and a game-over sting. A bounded Z80 MIDI queue services the existing 9600-baud RS-232 RAW bridge without blocking on each gameplay note. No parallel port or firmware changes required.

See [GAIA.md](GAIA.md) for channel assignments, hardware setup, build instructions and test status. [INVGAIA.CMD](INVGAIA.CMD) (5,960 bytes) has been assembled and its CMD records checked; emulator and physical hardware tests are pending.

## AI demo mode — UFO Hunter (GAIA edition)

![Retro-style diagram showing the UFO Hunter AI leading the saucer by six or seven columns and its targeting priorities](assets/ai-ufo-hunter.svg)

*Illustration of predictive interception, not an emulator screenshot.*

The autonomous attract mode lets the Model III play against its own alien formation with the full GAIA soundtrack and effects. Press **D** on the title screen or wait 300 idle title frames. The computer plays for up to 2,400 gameplay frames or until game over, then returns to the title. SPACE or BREAK interrupts the demo; demo scores never overwrite the human high score. The five-column sidebar displays **DEMO MODE** on two separate lines.

### Decision priorities

| Priority | AI behaviour |
| --- | --- |
| 1 — Flying saucer | Absolute priority. Predict its future position, align the ship and fire; hold fire if the saucer will depart before impact. |
| 2 — Incoming torpedo | Attempt to dodge close enemy fire when no saucer is active. |
| 3 — Invader formation | Select a living alien column, track its movement and vary firing. |

The bullet reaches row zero on its 14th update including the firing frame. Since the UFO moves every second frame and the bullet is updated first, the AI leads by six or seven character columns, depending on direction and movement phase. Shields and other invaders can still block a shot, and only one player bullet may be active at a time.

### Randomised demonstrations

A separate 16-bit Galois LFSR (B400h) provides 65,535 distinct non-zero seed states. Each successive demo advances and mixes its session seed before choosing the player's opening position, formation column, direction and enemy firing delay. Enemy and UFO random decisions use this same demo generator. Human gameplay retains its original randomness. Visible starting arrangements may coincide, and reloading the program resets the seed sequence; this is deterministic pseudo-randomness rather than hardware entropy.

**Validation:** the compiled UFO decision routine passed 12,996 isolated instruction-emulation cases. The seed-state cycle and CMD load records have also been checked. Full emulator gameplay and physical hardware testing remain pending.

[Download INVGAIA.CMD](INVGAIA.CMD) · [AI and audio technical documentation](GAIA.md#ai-attract-mode)

## RS-232 to MIDI interface

```text
TRS-80 Model III RS-232 (9600 baud)
  -> MAX3232
  -> Arduino Nano (D10 RX / D1 TX)
  -> MIDI OUT (31250 baud)
  -> Yamaha EMT-10, Roland SC-55 or GAIA SH-01 MIDI IN
```

- [Hardware setup, wiring and parts list](hardware/README.md)
- [Circuit schematic](hardware/minimal-midi-out.svg)
- [Arduino Nano fast v0.3 firmware](firmware/serial_to_midi_fast/serial_to_midi_fast.ino)
- [MIDI interface license](hardware/MIDI-INTERFACE-LICENSE.txt)

Use the Nano firmware in **RAW mode**; power-cycle the Nano if it was previously used for timed MIDI playback or has faulted. EMT-10 users should connect the cassette and MIDI module audio outputs to separate amplifiers or a suitable audio mixer. SC-55 users only need the module audio output.

The [central Model III MIDI project](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out) remains the primary location for firmware and interface development. For the GAIA game, use the existing fast v0.3 RAW bridge or the newer [GMMIDI low-latency Nano firmware](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/tree/main/player/gmmidi/firmware/GMMIDI_NANO) with HOST_BAUD=9600 and RAW mode. Its NeoSWSerial receive ring is experimental; no framed clock or 80/160 ms timed buffering is used by the game. The 19200-baud profile is not compatible with INVGAIA.CMD, which retains the 9600-baud UART setting. Power-cycle after timed playback or a fault before starting the game.

## Build from source

Install [zmac](http://48k.ca/zmac.html), then choose the desired edition:

```sh
# EMT-10 march / cassette option
zmac space_invaders.asm
trs80gp -m3 zout/space_invaders.cmd

# EMT-10 title music
zmac space_invaders_emt_title.asm
trs80gp -m3 zout/space_invaders_emt_title.cmd

# Roland SC-55
zmac space_invaders_sc55.asm
trs80gp -m3 zout/space_invaders_sc55.cmd

# Roland GAIA SH-01 GM2 HARDCORE
zmac space_invaders_gaia.asm
trs80gp -m3 zout/space_invaders_gaia.cmd
```

The sources use `ORG 5500H`. For emulator high-score persistence, run the launcher after assembling the relevant edition:

```sh
python tools/play.py --edition title
```

Use `--edition march` or `--edition sc55` for the other editions. Set the `TRS80GP` environment variable if the executable is not on PATH.

See [INVEMT-BUILD.md](INVEMT-BUILD.md) for the existing experimental march binary's build provenance and [DEVELOPMENT.md](DEVELOPMENT.md) for architecture, graphics regression and audio testing notes.

## Original author and acknowledgements

This project is a fork of [TechPrototyper/trs80-space-invaders](https://github.com/TechPrototyper/trs80-space-invaders). Full credit and sincere thanks go to **Tim Walter (TechPrototyper)** for the original game. The upstream title-screen credits acknowledge Tim Walter and Claude (2024–2026), and inspiration from Space Invaders and Big Five Games.

The original Z80 game engine, formation movement, graphics, sprite generation, collision handling, shields, scoring, wave progression, cassette audio and byte-exact video RAM verification are inherited achievements. The original in-game credits and Git history are preserved. In the GAIA edition every title screen also displays permanent credits: `ORIGINAL GAME: TIM WALTER (TECHPROTOTYPER)` and `WITH CLAUDE - 2024-2026`, independent of the original scrolling credits.

This Model III fork is maintained by [Roy Edmund Antaw (royedmund)](https://github.com/royedmund). Its contributions include the EMT-10 march and original title soundtrack, SC-55 and GAIA all-MIDI audio, the GAIA UFO Hunter AI attract mode, RS-232/Nano integration and Model III-specific support.

Four-note march design reference: [Ron Jeffries — Space Invaders 37: Sounds](https://ronjeffries.com/articles/020-invaders-30ff/i-37/). This fork uses newly selected pitches and existing formation movement events.

The copied MIDI interface materials carry their own MIT license; it does not extend to the upstream game.

## Shared MIDI transport — MIDICLOCK v0.2 (experimental)

The central [TRS-80 MIDI transport](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/tree/main/transport) now defines an output-only, length-prefixed RS-232 protocol with tempo records and Nano-generated 24 PPQN MIDI Clock. See the [protocol specification](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/blob/main/transport/PROTOCOL.md) and [Nano firmware](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/blob/main/transport/firmware/MIDICLOCK/MIDICLOCK.ino). Existing D10 RX / D1 MIDI TX wiring remains unchanged. The new firmware supports the existing raw note streams and fast FD/F9 buffered transport as compatibility modes; those modes do **not** generate MIDI Clock. This is software-tested, not physically validated.

The EMT-10 title and gameplay march (and the separate SC-55 version) retain their existing raw MIDI output. Clock framing and adaptive march tempo have not yet been implemented; introducing the 160 ms buffered lead would affect synchronisation to game events.

For now, use the existing executable and its documented matching firmware for the known baseline; optionally test raw/legacy compatibility with MIDICLOCK v0.2. Do not send new framed records to old firmware. The Yamaha EMT-10 ignores MIDI Clock itself. The shared transport's clock-enabled MIDISD and EMTPLAY builds are available in the central repository. No executable or game code is changed by this documentation update.
