# TRS-80 Model III Space Invaders

A faithful Z80 assembly recreation of Space Invaders for the **TRS-80 Model III**, with original cassette sound effects and optional external MIDI audio. This fork supports the Model III only.

![Space Invaders gameplay](assets/gameplay.gif)

## Editions and downloads

| Edition | Audio | Source | CMD / status |
| --- | --- | --- | --- |
| Cassette (original release) | Original cassette sounds | [space_invaders.asm](space_invaders.asm) ([upstream](https://github.com/TechPrototyper/trs80-space-invaders)) | [space_invaders.cmd](space_invaders.cmd) — existing release |
| Roland SC-55 | All music and effects over MIDI; no cassette audio | [space_invaders_sc55.asm](space_invaders_sc55.asm) | Experimental source; build from source |
| **Roland GAIA SH-01 HARDCORE GM2** | Industrial riff, adaptive music, layered sci-fi effects; all MIDI | [space_invaders_gaia.asm](space_invaders_gaia.asm) | Experimental source; build from source |

The original cassette-only executable and upstream source are retained. Both MIDI editions have migrated to the common Pico 2 interface and require new builds and hardware validation.

## Play

Download an available CMD or assemble the chosen source. On a real Model III, transfer the file in binary mode to your DOS environment (for example, `INVGAIA/CMD` under LDOS) and enter its program name.

In [trs80gp](http://48k.ca/trs80gp.html):

```sh
trs80gp -m3 space_invaders.cmd
trs80gp -m3 zout/space_invaders_gaia.cmd
```

| Key | Action |
| --- | --- |
| Left / right arrows | Move |
| D (GAIA title) | Start AI demo; also starts automatically after title idle |
| SPACE | Start / fire |
| BREAK | Return from gameplay to the splash; press again on splash to exit |

In the original cassette edition, SPACE starts cassette-only gameplay. In the SC-55 edition, SPACE starts all-MIDI gameplay. In the GAIA edition, SPACE starts human play from the title; SPACE or BREAK during a demo returns to the title.

Do not use `-turbo` for normal play: the game and live music are paced by frame delays.

| Splash | Gameplay |
| --- | --- |
| ![Title screen](assets/splash.png) | ![Game screen](assets/gameplay.png) |

## Features

- 55 invaders with pixel-wise movement, flicker-free 64×16 graphics and four destructible shields.
- Mystery ship, increasing wave difficulty and accelerating formation movement.
- Arcade-style title screen, high score and original scrolling credits.
- Optional emulator high-score persistence across sessions using [tools/play.py](tools/play.py).
- Separate SC-55 and GAIA GM2 sound engines using the Model III RS-232 interface.
- GAIA edition: seeded autonomous AI attract mode with predictive flying-saucer interception.

## Roland SC-55 audio

The experimental SC-55 edition routes all music and sound effects to the Sound Canvas, including the accelerating march, shooting, UFO, explosions and player death. Independent MIDI channels allow effects to overlap. No cassette output or cassette fallback is used.

See [SC55.md](SC55.md) for channel assignments, sound design and testing instructions.

## Roland GAIA SH-01 — HARDCORE GM2

A dedicated GM2 edition uses the GAIA's PCM sound engine (native synth channel 1 reserved), an original industrial-metal riff with distortion guitar, synth bass, saw lead, pads, choir, and Power kit percussion. Music accelerates as the formation shrinks, with layered lasers, enemy fire, UFO signals, explosions and a game-over sting. A bounded Z80 MIDI queue services the shared 19200-baud Pico 2 live MIDI transport without blocking on each gameplay note.

See [GAIA.md](GAIA.md) for channel assignments, hardware setup, build instructions and test status. Rebuild the migrated source; emulator and physical hardware tests are pending.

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

[AI and audio technical documentation](GAIA.md#ai-attract-mode)

## Shared Pico 2 MIDI interface

Use the [central Pico 2 hardware](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/tree/main/Pico2/OTG) and [v0.4 live protocol](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/blob/main/INTERFACE.md), Visual build at 19200 baud, 8N1. The game opens live mode with 58h, sends ordinary channel messages and its GM reset, then closes with F4h after panic. No duplicate firmware or hardware is maintained here. New sources require assembly and hardware testing.

## Build from source

Install [zmac](http://48k.ca/zmac.html), then choose the desired edition:

```sh
# Original cassette edition
zmac space_invaders.asm
trs80gp -m3 zout/space_invaders.cmd

# Roland SC-55
zmac space_invaders_sc55.asm
trs80gp -m3 zout/space_invaders_sc55.cmd

# Roland GAIA SH-01 GM2 HARDCORE
zmac space_invaders_gaia.asm
trs80gp -m3 zout/space_invaders_gaia.cmd
```

The sources use `ORG 5500H`. For emulator high-score persistence, run the launcher after assembling the relevant edition:

```sh
python tools/play.py --edition gaia
```

Use `--edition cassette` or `--edition sc55` for the other editions. Set the `TRS80GP` environment variable if the executable is not on PATH.

See [DEVELOPMENT.md](DEVELOPMENT.md) for architecture, graphics regression and audio testing notes, and [GAIA.md](GAIA.md) for the current executable's build provenance.

## Original author and acknowledgements

This project is a fork of [TechPrototyper/trs80-space-invaders](https://github.com/TechPrototyper/trs80-space-invaders). Full credit and sincere thanks go to **Tim Walter (TechPrototyper)** for the original game. The upstream title-screen credits acknowledge Tim Walter and Claude (2024–2026), and inspiration from Space Invaders and Big Five Games.

The original Z80 game engine, formation movement, graphics, sprite generation, collision handling, shields, scoring, wave progression, cassette audio and byte-exact video RAM verification are inherited achievements. The original in-game credits and Git history are preserved. In the GAIA edition every title screen also displays permanent credits: `ORIGINAL GAME: TIM WALTER (TECHPROTOTYPER)` and `WITH CLAUDE - 2024-2026`, independent of the original scrolling credits.

This Model III fork is maintained by [Roy Edmund Antaw (royedmund)](https://github.com/royedmund). Its contributions include SC-55 and GAIA all-MIDI audio, the GAIA UFO Hunter AI attract mode, RS-232/Pico 2 integration and Model III-specific support.

Four-note march design reference: [Ron Jeffries — Space Invaders 37: Sounds](https://ronjeffries.com/articles/020-invaders-30ff/i-37/). This fork uses newly selected pitches and existing formation movement events.

The central MIDI interface carries its own MIT license; it does not extend to the upstream game.

