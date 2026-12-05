# Handoff — Escapement / TinyDesk on T-Watch Ultra, 2026-12-05T00:28

Orientation, not authority. **Verify before acting on it.** The files, the flash
and the board are the fact; this file is a claim.

## State right now

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `118b62a` (entry 73); fork
`e576a4b`. Nothing flashed since entry 72.

```
desktop   2,814,304 B in ota_0        slot B   3,146,256 B in ota_1
module    52,501 B text + 11,270 B constants, at 0xC00000 / 0xE00000
          linked for inst=0x42aa0000 data=0x3cca0000 host=0x3c24d720
restore   ~/twatch-backup/working-2026-12-04-transport.bin
          sha256 b2f606ad02d87784389f731bc3433dfec4d38d95e522ea4bc3f80c88caf853bc
          (all four regions verified byte-for-byte against their builds)
formats   FLAC, MP3, WAV, Ogg Vorbis — all four confirmed by ear
```

## The Music window as it stands

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 15-18   the band:  [prev] [play/pause] [next]   8x4 cells each
row 21       now playing
row 22       status  (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

The three band buttons are **touch-art**: a tap works, and a tap does not move
the keyboard off the list.

## THE OPEN DECISION, ASKED FOR BUT NOT TAKEN

**The bottom row now duplicates the band.** Entry 72 left it deliberately and
said so. The choice:

- **quiet transport** — retire the bottom row; the band is the whole of the
  controls; three is the operator's stated limit for the band
- **discoverable** — keep it, because `Play` and `Stop` are words that need no
  decoding

Duplication that lingers reads as an accident later. **Ask this first.**

Stop has no band button (three is the limit), so its fate depends on the answer.
**The volume control is queued for the band and wants this decided first** — it
is a fourth thing competing for the same space.

## What is next, in order

1. **The bottom-row decision** (above).
2. **Delete the 8 `zzogg_*` files** from `/sd/media/audio/` — entry 71 recorded
   the Ogg verdict, so they are done; removing them returns the root to its
   pre-format state.
3. **Volume control in the band** — drives the shared Mute/25/50/75/Max stepper
   with AUD-001's cubic taper, which already scales samples in
   `sound_stream_write()`. **The DAC level-matching half needs the operator
   present**: it is a line-output measurement against a meter or second device.
   USB-006 and AUD-001 argue for holding the DAC at unity and letting sample
   scaling be the only attenuation.
4. **Decode-margin timer in the module** — four decoders share one loop whose
   headroom has never been measured; every realtime figure here says playback
   kept up, never by how much.
5. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
6. Progress bar — **blocked** on a total duration the FLAC handle cannot supply
   without an ABI change reaching blob + module + tests.

## The invariants that must not be broken

- **A TOUCH-ART WIDGET IS NEVER FOCUSABLE.** Entries 69/70. Focus is the wearer's
  attention being aimed somewhere; a control that does not need the keyboard must
  not take it. If it needs both, put a normal button beside it.
- **The desktop is not a touch surface.** `touch.c` takes the pointer path for a
  framebuffer touch only when `td_wm_touch_wants()` reports a touch-art widget
  under the point. **Do not widen that condition to fix a touch problem** — it is
  what keeps fingers off list rows, title bars and drag targets.
- **`td_touchart()` refuses art below 4 rows x 8 cols** (64x64 px). That floor is
  the whole safety argument.
- **List index != directory index.** `has_parent()`, `list_count()`,
  `row_to_dir()`, `dir_to_row()`. `row_to_dir()` returns -1 for the parent row.
  **Never index `music_dir_*` with a list row.**
- **The skip buttons and the bottom row's `<`/`>` both call `step()`.** Do not
  fork it — two implementations would be two opinions about what Next means.
- **Pause is a flag, not a fourth state.** `s_pause` stops the loop asking the
  amplifier for room; stream stays open, decoder keeps position, ring drains.
  `s_state` stays 1 while paused, so end-of-track and auto-advance were untouched.

## Building and deploying

Hand-set environment (`export.sh` fails on a missing `riscv32-esp-elf-gdb`):

```sh
export IDF_PATH=/home/vash/esp/esp-idf-5.3.1
export IDF_PYTHON_ENV_PATH=/home/vash/esp/idf-tools/python_env/idf5.3_py3.14_env
export IDF_TOOLS_PATH=/home/vash/.espressif
PATH=$PATH:/home/vash/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin
```

**Any UI-string edit changes the image size**, which forces the whole chain:

```sh
ninja -C ports/twatchultra/build-desktop   # and build-slotb
esptool.py --chip esp32s3 -p /dev/ttyACM1 --baud 921600 write_flash \
    0x20000 ports/twatchultra/build-desktop/tinydesk.bin \
    0x400000 ports/twatchultra/build-slotb/tinydesk.bin
cd ports/twatchultra/modules
python3 read_modaddr.py --port /dev/ttyACM1 --app-bin ../build-desktop/tinydesk.bin
make flac APP_ELF=$PWD/../build-desktop/tinydesk.elf APP_BIN=$PWD/../build-desktop/tinydesk.bin
cd ..
esptool.py --chip esp32s3 -p /dev/ttyACM1 --baud 921600 write_flash \
    0xC00000 modules/build/flac.bin 0xE00000 modules/build/flac.data.bin
esptool.py --chip esp32s3 -p /dev/ttyACM1 --baud 921600 erase_region 0x7F0000 0x2000
```

**Batch UI edits before building.** Host suite: `ctest --test-dir build` from the
fork root — expect 50 of 51, only the standing `board_keys` failure.

## Traps, in the order they have cost cycles

- **`check_addr_fresh.py` compares image size only.** The loader also compares the
  API-table address. After any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). It has moved every cycle in this
  line (`...d618` -> `...d678` -> `...d680` -> `...d720`) — always relink.
- **`api_stable` fails on any public-header DECLARATION change.** Adding is
  allowed: bump `TD_VERSION`/`_MINOR` in `td.h`, add a `RELEASE_NOTES.md` section,
  then `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <the
  header list from CMakeLists.txt:363>`. Comment-only edits need nothing.
- **`ninja` may loop "manifest still dirty"**: CMake will not rewrite
  `build.ninja` when content is unchanged, so its mtime never passes
  `CMakeLists.txt`'s. Fix: `touch build/build.ninja` (same per port dir).
- **Make does not track flag changes.** After editing module CFLAGS:
  `rm -f modules/build/*.o` or old objects are reused silently.
- **The portable layer (`src/`) has no console.** No `ESP_LOG*` in
  `src/widgets.c` — report failures via `win->incomplete` or a return value.
- **The module cannot call libc.** Byte routines `extern "C"`; definitions outside
  `extern "C"` get C++ mangling. Prebuilt libs lack `-mtext-section-literals`, so
  math goes through `modhost_t.math` (entry 62).
- **Measure stack frames** with `-fstack-usage` before trusting a decoder:
  `mp3dec_decode_frame()` is 16,592 B, stb_vorbis 2,496 B; the play task stack is
  24,576.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and the `APP_ELF`/`APP_BIN` above.

## Art on the glass

- **RENDER BEFORE COMMITTING.** `/tmp/preview.py` reads `font8x16.c` and draws any
  candidate at real pixel size. Every failed glyph idea in this line was obvious
  in that preview and invisible in the source. If `/tmp` is gone, recreate it: it
  parses the `{0xCP, {…}}` table and paints the 8x16 cells into a 64x64 bitmap.
- **Font inventory** (Uni2-VGA16, 799 chars): has `█▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •`;
  **NO quadrant blocks** (`▘▝▖▗`). A 4-row button is 8x4 cells = 64x64 px.
  `▮` is 6 px tall in a 16 px cell — useless for bars.
- **A symmetric 4-row taper reads as a letter "D".** Use a vertical left edge and
  a `▄▀` slope. The skip glyph is that triangle plus a full-block bar, with the
  tip's half block reaching the bar in the middle rows.

## Reading the watch from a host

- **USB mirror renders the app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables, and **never measure memory with SSH
  connected** (~30 KB internal by itself, entry 58).
- **Reads take 1-4 s AND THE LIBRARY ROOT IS FULL OF 3-8 s TONES THAT
  AUTO-ADVANCE.** This produced false negatives in two cycles (69, 72): the track
  under test finished before the read landed. **Isolate with Home, then one action
  at a time.**
- **The mirror drops keys under rapid input.** Separate invocations, ~1 s apart.
- **It shows characters, not colours** — prove focus or selection through Enter's
  *effect*, never by eye.
- **The mouse CAN be driven from the mirror**: `\x1b[<0;COL;ROWM` press,
  `\x1b[<3;COL;ROWM` release, 1-based cells. It exercises the widget path but NOT
  `td_wm_touch_wants()` — only a finger tests the touch routing.
- **It sometimes goes blank** mid-session; the watch is fine. Hard-reset with
  `esptool.py ... --after hard_reset read_mac` and wait ~18 s.
- **Never run a broad recursive grep** over the whole fork — it gets killed.
- **Arrow keys auto-play while audio runs**; stop playback before navigating.
  `play()` stops and RESTARTS a track, so Enter on the playing row resets to 00:00.
- **The window does not rescan the card on focus.** Close and reopen.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5.

## Working agreement

Project law is `.ai/core.md` (RESTRICTED — do not edit unless asked). Every cycle
that changes code commits to the fork, flashes both slots, relinks the module,
takes a verified backup, then writes a `core-log.md` entry with a core-syntax
audit and pushes both repos. Work off `main`; no sub-agents; only push to
`aquasock` repos.

**User Test is PASS only when the operator reports acceptance.** An
acknowledgement is not a verdict — entry 62 waited seven cycles because "ok.
nice" was correctly read as not-a-pass, and that was the right call.
