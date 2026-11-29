# GAIA SH-01 — HARDCORE GM2 edition

An experimental, all-MIDI soundtrack and sound-effects edition for the TRS-80 Model III. The original game engine, graphics and credits are inherited from Tim Walter's Space Invaders. No cassette sound is used. Other editions remain unchanged.

## Connection

Use the existing [Model III RS-232 MIDI interface](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out) at 9600 baud, 8N1: Model III -> MAX3232 -> Arduino Nano D10 RX -> D1 MIDI OUT at 31250 baud -> GAIA MIDI IN. Use RAW mode (fast v0.3 firmware or a compatible raw bridge); power-cycle the Nano after timed playback. No Pico, parallel port, new wiring, or MIDI Clock framing is required.

### Updated central MIDI transport compatibility

The central project now supplies [GMMIDI low-latency firmware](https://github.com/royedmund/TRS-80-Model-III-Simple-Midi-Out/tree/main/player/gmmidi/firmware/GMMIDI_NANO) with optional NeoSWSerial interrupt reception (255 usable RX bytes), a 512-byte playback FIFO and an 80 ms framed clock lead. Use the default HOST_BAUD=9600UL in RAW mode for this game: the framed lead is not applied in RAW. The existing fast v0.3 firmware remains the hardware-tested baseline; the newer GMMIDI firmware is host/mock-tested only. MIDICLOCK v0.2 also supports legacy RAW at 9600. Do not use the 19200-baud firmware profile with INVGAIA.CMD. The game deliberately sends no F6/F1/F2/F3 framing or MIDI Clock; note timing follows gameplay. UART reset E8h, baud E9h=EEh, control EAh=6Fh, TX data EBh, status bit 6.

Set GAIA RX/TX CHANNEL to 1; leave the GM parts enabled, and receive bank select/program change enabled. Channel 1 is reserved for the native virtual analog engine; the game uses the separate 15-part GM2 PCM engine, not custom analog patches. Start with the GAIA volume low. The game broadcasts GM2 System On when entering the title/game, and changes patches, volume, pan and effect sends on its assigned channels. Use a dedicated instrument, not a shared MIDI chain. Consult [Roland's manual](https://static.roland.com/assets/media/pdf/SH-01_OM.pdf) and [support note on GM parts](https://support.roland.com/hc/en-us/articles/201973589-GAIA-SH-01-How-to-Turn-Off-the-GM-Parts).

## Sound design

| MIDI channel (1-based) | GM program (1-based) | Role |
| --- | --- | --- |
| 1 | Reserved | Native GAIA |
| 2 | 39 Synth Bass 1 | Four-note invader pulse |
| 3 | 31 Distortion Guitar | Industrial riff |
| 4 | 82 Saw Lead | Countermelody |
| 5 | 90 Warm Pad | Dark sustained notes |
| 6 | 53 Choir Aahs | Atmospheric harmony |
| 7 | 81 Square Lead | Laser shot |
| 8 | 99 Crystal | UFO signals |
| 9 | 128 Gunshot | Arcade explosion layer |
| 10 | Power kit (program 17) | Kick, snare, hi-hat, crash |
| 11 | 98 Soundtrack | Player death / finale |
| 12 | 119 Synth Drum | Enemy torpedo |
| 13 | 82 Saw Lead | Second laser layer |

Original 16-step riff, title bass pulse, formation-triggered bass during gameplay, progressively shorter step intervals (8/6/4/3 game frames according to surviving invaders), independent percussion gates, and a game-over sting. Patches use GM2 melodic bank MSB 121, LSB 0 and drum bank MSB 120, LSB 0. Program numbers in assembly are zero-based. Reverb and chorus sends are requested per channel; actual sonic results depend on the GAIA PCM implementation.

## Runtime transport

9600 baud 8N1 has a theoretical ceiling of 960 bytes/sec (320 complete three-byte MIDI messages/sec); MIDI DIN is faster at 31250 baud. The Z80 queues atomic three-byte messages in a 256-byte ring with 255 usable bytes; new attacks are skipped at occupancy >=192, leaving space for gate releases. FrameDelay periodically polls UART TX readiness and emits a byte without waiting. UFO and bass triggers are rate-limited. A failed gate release retries on the next frame. Scene transitions use bounded synchronous sends for GM2 initialization and per-channel panic (sustain off, all notes off, all sound off). Pending bytes are discarded before panic, whose status bytes resynchronize the stream. No timed-stream protocol is used.

## Build and test

```sh
zmac space_invaders_gaia.asm
trs80gp -m3 zout/space_invaders_gaia.cmd
```

Download [INVGAIA.CMD](INVGAIA.CMD) or rebuild with zmac. Transfer the CMD in binary mode (e.g. INVGAIA/CMD under LDOS). SPACE starts/fires, arrows move, BREAK returns to the title and then DOS. The title starts music automatically. Press D to start an autonomous demo, or leave the title idle for 300 game-frame delays. SPACE starts human play from the title; during the demo SPACE or BREAK returns to the title. Demo play returns automatically after game over or 2,400 gameplay frames. Demo scores never modify the persistent high score. The five-column sidebar displays DEMO and MODE on separate rows, without touching the playing field. Every title screen permanently credits Tim Walter (TechPrototyper) and Claude (2024–2026), in addition to the inherited scrolling credit.

### AI attract mode

The computer uses a separate 16-bit nonzero Galois LFSR (polynomial B400h) and advances the session seed before each demo, mixing it before selecting the initial player position, formation column/direction and enemy-fire delay. The flying saucer is the AI's highest priority: whenever active it overrides invader targeting and torpedo avoidance. A new bullet reaches row 0 on its 14th update including the firing frame; 13 UFO updates precede impact, so the AI leads the target by 6 or 7 columns depending on movement phase and direction. It fires when aligned (including after moving one column) and holds fire if the UFO will leave the screen before impact. Shields, invader collisions and the single-active-bullet rule remain unchanged; hits are not guaranteed. When no UFO is active, the AI periodically selects a surviving invader column, aims at it, varies firing and attempts to dodge close enemy torpedoes. Alien firing and UFO random choices use the demo PRNG; manual play retains the original refresh-register randomness. The seed cycle contains 65,535 distinct states per loaded session; identical visible opening positions are possible and a cold program reload restarts the seed sequence (no hardware entropy or disk writes). The 300/2400 counts are frame based, not calibrated seconds. Verify the GAIA produces drums, guitar, bass and choir, then test both weapons, UFO, explosions, player death, game over, and BREAK during dense playback. Check for stuck notes, dropped attacks, or slowed graphics. If no sound, verify RAW mode, wiring, GM parts enabled, receive channel 1 and bank/program settings. If notes hang, use the instrument's panic/reset or power-cycle as needed.

Status: experimental assembled CMD with UFO-priority attract mode, permanent title credits and two-line DEMO MODE HUD. Source blob 3ae1cf67003af73520723a7823d0f2325f8cbe2d; custom two-pass Z80 encoder (zmac unavailable). 5,960-byte CMD, 5,860-byte payload, 24 contiguous load records, load 5500h–6BE3h, entry 5500h, stack 7FFFh. Relative branches and CMD record round-trip passed; encoder reproduced the previous published CMD byte-for-byte. GitHub binary SHA and size verified. Compiled credit/HUD strings, blit addresses and lengths verified. Previous isolated 12,996-case UFO routine and 65,535-state seed checks remain applicable; no full gameplay simulation, independent zmac comparison, physical hardware test or timing measurement yet.
