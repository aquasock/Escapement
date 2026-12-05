# Handoff — Escapement / TinyDesk on T-Watch Ultra, 2026-12-04T23:12

Orientation, not authority. **Verify before acting on it.** The files, the flash
and the board are the fact; this file is a claim.

## 2026-12-04: entry 72 — prev/next beside play (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `fb7faf6` (entry 72); fork
`e576a4b`. Both slots flashed, module relinked and flashed, four regions verified.

**Operator has NOT tested.** Walk: open Music, tap prev / play / next, and say
whether the spacing reads as comfortable and the skip glyphs are recognisable.

**THE BAND IS NOW A ROW OF THREE** — prev, play/pause, next, each 8×4 cells, laid
out from the group's left edge so the ROW centres:

```
3 margin + 8 prev + 4 gap + 8 play + 4 gap + 8 next + 3 margin = 38 columns exactly
```

Measured off the rendered screen: glyph runs at cols 4-9, 17-21, 28-33 → boxes at
3, 15, 27.

**THE SKIP GLYPH IS PLAY'S TRIANGLE PLUS A FULL-BLOCK BAR** on the side it points
to; the tip's half block reaches the bar in the middle rows, and that contact is
what makes it read as "skip" rather than "triangle next to a line". **Prev is the
mirror of next**, not an independent drawing. The bar must be a full block —
U+25AE is 6 px in a 16 px cell (renders as dashes) and a half block leaves a gap.

**They call `step()`** — the same function the bottom row's `<` and `>` call,
including "only start audio if something is already playing". Do not fork it.

**Running build:** desktop 2,814,304 B `ota_0`, slot B 3,146,256 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
**host=0x3c24d720**` (moved this cycle). Restore point:
`~/twatch-backup/working-2026-12-04-transport.bin`
(sha256 `b2f606ad02d87784389f731bc3433dfec4d38d95e522ea4bc3f80c88caf853bc`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis — all four confirmed by ear.** Entry 71
recorded the Ogg verdict, so the format line is closed.

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 15-18   the band, 3 touch buttons:  prev | play-pause | next
row 21       now playing
row 22       status (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**THE BOTTOM ROW NOW DUPLICATES THE BAND** and was left in place deliberately —
that duplication is ON TRIAL. The decision: retire the bottom row (quiet
transport) or keep it because "Play" and "Stop" are words that need no decoding
(discoverable). **Three is the operator's stated limit for the band**, so stop
does not go there without a decision.

**THE INVARIANT STILL HOLDS: list index != directory index.** `has_parent()`,
`list_count()`, `row_to_dir()`, `dir_to_row()`. Never index `music_dir_*` with a
list row.

## NEXT

1. **Operator verdict on the three-button row** (spacing, glyph legibility).
2. **The bottom-row decision** — quiet vs discoverable. Take it soon; duplication
   that lingers reads as an accident later.
3. **Delete the 8 `zzogg_*` files** from the library root (verdict now recorded).
4. **Volume control in the band** — the shared Mute/25/50/75/Max stepper with
   AUD-001's taper already scales samples in `sound_stream_write()`. DAC level
   matching needs the operator present (line-output meter).
5. Decode-margin timer in the module.
6. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
7. Progress bar blocked on a total duration the FLAC handle cannot supply.

## Ground rules that keep costing cycles

- **A TOUCH-ART WIDGET IS NEVER FOCUSABLE.** See entries 69/70.
- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). It has moved every cycle in this
  line (`...d618` → `...d678` → `...d680` → `...d720`); always relink.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **`api_stable` fails on any public-header DECLARATION change.** Adding needs a
  `TD_VERSION`/`_MINOR` bump, a `RELEASE_NOTES.md` section, then
  `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <list>`.
  Comment-only edits need nothing.
- **`ninja` may loop "manifest still dirty"**: CMake will not rewrite
  `build.ninja` when content is unchanged, so its mtime never passes
  `CMakeLists.txt`'s. Fix: `touch build/build.ninja` (same per port dir).
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs lack
  `-mtext-section-literals`, so their `.literals` cannot sit within `l32r` reach
  of code at `0x42aa0000`. Math goes through `modhost_t.math` (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`.
- **The portable layer (`src/`) has no console** — no `ESP_LOG*` in
  `src/widgets.c`. Report failures via `win->incomplete` or a return value.
- **Font glyph inventory** (`main/font8x16.c`, Uni2-VGA16, 799 chars): has
  █▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •; **NO quadrant blocks**. A 4-row button is 8×4 cells =
  64×64 px. `▮` is 6 px tall in a 16 px cell — useless for bars. A symmetric
  4-row taper reads as "D"; use a vertical left edge and a `▄▀` slope.
- **RENDER ART BEFORE COMMITTING IT.** `/tmp/preview.py` reads `font8x16.c` and
  draws any candidate at real pixel size. Every failed glyph idea in this line
  was obvious in that preview and invisible in the source.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`).

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **Mirror reads take 1-4 s AND THE LIBRARY ROOT IS FULL OF 3-8 s TONES THAT
  AUTO-ADVANCE.** This has produced false negatives in two cycles (69, 72): the
  track under test finished before the read landed. **Isolate with Home, then one
  action at a time.**
- **The mirror drops keys under rapid input.** Separate invocations, ~1 s apart.
- **The mirror shows characters, not colours.** Prove focus/selection through
  Enter's *effect*.
- **The mirror sometimes goes blank** mid-session; the watch is fine. Hard-reset
  (`--after hard_reset read_mac`) and wait ~18 s.
- **Never run a broad recursive grep** over the whole fork — it gets killed.
- **The mouse CAN be driven from the mirror**: `\x1b[<0;COL;ROWM` press,
  `\x1b[<3;COL;ROWM` release, 1-based cells. Exercises the widget path but NOT
  `td_wm_touch_wants()` — only a finger tests the routing.
- **Arrow keys auto-play while audio runs**; stop playback before navigating.
- **`play()` stops and RESTARTS** a track — Enter on the playing row resets to
  00:00 rather than resuming.
- **The window does not rescan the card on focus.** Close and reopen.
- SFTP needs `--host 10.10.0.18` (tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5.

## 2026-12-04: entry 70 — non-focusable touch button PASSED

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `ea5d37c` (entry 70); fork
`c228eb4`. No code changed, nothing flashed this cycle.

**Operator: *"i tested the button. works perfect. :)"*** on the entry-69 fix. Tap
no longer steals focus; browsing continues uninterrupted.

**THE RULE THAT CAME OUT OF IT: a touch-art widget is never focusable.** Focus is
the wearer's attention being aimed somewhere, not a completeness badge — a
control that does not need the keyboard should not take it. If a control needs
both, put a normal button beside it.

**Running build:** desktop 2,814,032 B `ota_0`, slot B 3,145,984 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d680`. Restore point:
`~/twatch-backup/working-2026-12-04-nofocus.bin`
(sha256 `740cf7bbf893a0a765ebcd86eaf64b6420aee5fbabe71c803c97e7aef3bd378e`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   the band — play/pause touch button, 8x4 cells, centred
row 21       now playing
row 22       status (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**The band has room for prev/next/stop as the same art**, after which the bottom
row is redundant — at the cost of the at-a-glance read of what the four controls
are. Cheaper now: a tap on any of them leaves the list alone.

**THE INVARIANT STILL HOLDS: list index != directory index.** `has_parent()`,
`list_count()`, `row_to_dir()`, `dir_to_row()`. Never index `music_dir_*` with a
list row.

## NEXT

1. **Entry 62's Ogg verdict** — one file, one ear. **Seven cycles old, the oldest
   owed item.**
2. **The band's remaining transport** (decision: quiet vs discoverable).
3. **Volume control in the band** — shared Mute/25/50/75/Max stepper with
   AUD-001's taper already scales samples in `sound_stream_write()`; touch-art is
   now the proven way to reach it. DAC level matching needs the operator present
   (line-output meter).
4. Decode-margin timer in the module.
5. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
6. Progress bar blocked on a total duration the FLAC handle cannot supply
   without an ABI change.

## Ground rules that keep costing cycles

- **A TOUCH-ART WIDGET IS NEVER FOCUSABLE.** See entries 69/70.
- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52).
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **`api_stable` fails on any public-header DECLARATION change.** Adding is
  allowed: bump `TD_VERSION`/`_MINOR`, add a `RELEASE_NOTES.md` section, then
  `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <header
  list from CMakeLists.txt:363>`. Comment-only edits need nothing.
- **`ninja` may loop "manifest still dirty"** in `build/`: CMake declines to
  rewrite `build.ninja` when its content is unchanged, so its mtime never passes
  `CMakeLists.txt`'s. Fix: `touch build/build.ninja` (same for the port dirs).
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs lack
  `-mtext-section-literals`, so their `.literals` cannot sit within `l32r` reach
  of code at `0x42aa0000`. Math goes through `modhost_t.math` (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`.
- **The portable layer (`src/`) has no console** — no `ESP_LOG*` in
  `src/widgets.c`. Report failures via `win->incomplete` or a return value.
- **Font glyph inventory** (`main/font8x16.c`, Uni2-VGA16, 799 chars): has
  █▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •; **NO quadrant blocks**. A 4-row button is 8×4 cells =
  64×64 px. `▮` is 6 px tall in a 16 px cell — useless for bars. A symmetric
  4-row taper reads as "D"; use a vertical left edge and `▄▀` slope.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`).

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send key presses in separate
  invocations with ~1 s spacing, not as a burst.
- **The mirror shows characters, not colours.** Prove focus or selection
  behaviourally (Enter's *effect*), never by eye.
- **Mirror reads take 1-4 s.** A test comparing a clock position must use a short
  read delay, or latency looks like an action (this produced one wrong conclusion
  in entry 69).
- **Never run a broad recursive grep** (`grep -r` over the whole fork) — it gets
  killed. Scope to a directory, or use `grep_files`/`file_search`.
- **The mouse CAN be driven from the mirror**: `\x1b[<0;COL;ROWM` press,
  `\x1b[<3;COL;ROWM` release, 1-based cells. It exercises the widget path but
  NOT `td_wm_touch_wants()` — only a finger tests the routing.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.
- **`play()` stops and RESTARTS** a track — Enter on the playing row resets the
  clock to 00:00 rather than resuming.
- **The window does not rescan the card on focus.** Close and reopen to see a
  folder created while it was open.
- A warm reset (`esptool read_flash`) often leaves the mirror blank — hard-reset
  again (`--after hard_reset read_mac`) and give it ~18 s.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.

## 2026-12-04: entry 69 — touch button no longer steals focus (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `e870dfe` (entry 69); fork
`c228eb4`. Both slots flashed, module relinked and flashed, four regions verified.

**Operator has NOT re-tested.** Report was: tapping play left the keyboard on the
button, forcing a tab back to the list. Reproduced, fixed, and proved with real
mouse events on the glass.

**THE FIX IS `focusable = false`**, and that one boolean gives all three
behaviours because the widget layer already derives them from it:
`widget_press()` won't take focus, `td_widgets_focus_next()` skips it, and it can
never receive `widget_key()`. **The keyboard case was deleted, not left
unreachable** — `widget_key()` only runs on the focused widget.

**IT IS DRAWN AS A LABEL NOW** — window text colours, no frame, no focus or hover
highlight. Reverse-while-pressed kept (only touch feedback). **Cost, accepted:**
the keyboard cannot press it; the bottom row's Play covers that, so nothing is
keyboard-unreachable.

**THE GENERAL RULE: a touch-art widget must never be focusable.** Two controls
competing for the keyboard is exactly the coupling this type exists to avoid. If
a control needs both, put a normal button beside it.

**Proved on the glass (VT mouse events = same widget path as touch, minus the
routing):** clicking fires the button; after every click **Enter still reaches
the list** — twice, by Enter descending into a folder after a click, and by
Enter restarting the selected track from 00:02 after a click had paused it at
00:07.

**Running build:** desktop 2,814,032 B `ota_0`, slot B 3,145,984 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d680` (unchanged from entry 67). Restore point:
`~/twatch-backup/working-2026-12-04-nofocus.bin`
(sha256 `740cf7bbf893a0a765ebcd86eaf64b6420aee5fbabe71c803c97e7aef3bd378e`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   the band — play/pause touch button, 8x4 cells, centred
row 21       now playing
row 22       status (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**The band has room for prev/next/stop as the same art**, after which the bottom
row is redundant — at the cost of the at-a-glance read of what the four controls
are. Cheaper to decide now: a tap on any of them leaves the list alone.

**THE INVARIANT STILL HOLDS: list index != directory index.** `has_parent()`,
`list_count()`, `row_to_dir()`, `dir_to_row()`. Never index `music_dir_*` with a
list row.

## NEXT

1. **Operator re-test** — tap the button, then arrow a track and Enter.
2. **Entry 62's Ogg verdict** — one file, one ear. **Six cycles old.**
3. **The band's remaining transport** (decision: quiet vs discoverable).
4. **Volume control in the band** — shared Mute/25/50/75/Max stepper with
   AUD-001's taper already scales samples in `sound_stream_write()`.
   DAC level matching needs the operator present (line-output meter).
5. Decode-margin timer in the module.
6. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
7. Progress bar blocked on a total duration the FLAC handle cannot supply.

## Ground rules that keep costing cycles

- **A TOUCH-ART WIDGET IS NEVER FOCUSABLE.** See entry 69.
- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52).
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **`api_stable` fails on any public-header DECLARATION change.** Adding is
  allowed: bump `TD_VERSION`/`_MINOR`, add a `RELEASE_NOTES.md` section, then
  `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <header
  list from CMakeLists.txt:363>`. Comment-only edits need nothing.
- **`ninja` may loop "manifest still dirty"** in `build/`: CMake declines to rewrite
  `build.ninja` when its content is unchanged, so its mtime never passes
  `CMakeLists.txt`'s. Fix: `touch build/build.ninja` (same for the port dirs).
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs lack
  `-mtext-section-literals`, so their `.literals` cannot sit within `l32r` reach
  of code at `0x42aa0000`. Math goes through `modhost_t.math` (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`.
- **The portable layer (`src/`) has no console** — no `ESP_LOG*` in
  `src/widgets.c`. Report failures via `win->incomplete` or a return value.
- **Font glyph inventory** (`main/font8x16.c`, Uni2-VGA16, 799 chars): has
  █▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •; **NO quadrant blocks**. A 4-row button is 8×4 cells =
  64×64 px. `▮` is 6 px tall in a 16 px cell — useless for bars. A symmetric
  4-row taper reads as "D"; use a vertical left edge and `▄▀` slope.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`).

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send key presses in separate
  invocations with ~1 s spacing, not as a burst.
- **The mirror shows characters, not colours.** A focus change or a selection
  highlight is invisible — prove behaviourally (Enter's *effect*), not by eye.
- **Mirror reads take 1-4 s.** Any test that compares a clock position must use a
  short read delay, or latency looks like an action. This produced one wrong
  conclusion in entry 69.
- **The mouse can be driven from the mirror**: `\x1b[<0;COL;ROWM` press,
  `\x1b[<3;COL;ROWM` release, 1-based cells. It exercises the widget path but
  NOT `td_wm_touch_wants()` — only a finger tests the routing.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.
- **`play()` stops and RESTARTS** a track — Enter on the playing row resets the
  clock to 00:00 rather than resuming.
- **The window does not rescan the card on focus.** Close and reopen to see a
  folder created while it was open.
- A warm reset (`esptool read_flash`) often leaves the mirror blank — hard-reset
  again (`--after hard_reset read_mac`) and give it ~18 s.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.

## 2026-12-04: entry 68 — finger on the touch button PASSED

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `e3a8226` (entry 68); fork
`01fed97`. No code changed, nothing flashed this cycle.

**Operator: *"works perfect. pass."*** on the touch-art play/pause button. That
closes entry 67 — and settles the thing the agent could not: **a fingertip on
the glass reaches a window's widget for the first time on this port.**

**The rule that held: the desktop is STILL not a touch surface.** The pointer
path is taken only where `td_wm_touch_wants()` reports a touch-art widget
covering the point, and such a widget cannot exist below 4 rows × 8 cols. Fingers
on list rows, title bars and drag targets are as inert as before — which was the
property at risk, since the cheap version of this change would have turned the
framebuffer into a mouse surface. **Do not widen that condition to fix a touch
problem.**

**The 64 px floor is now validated, not argued.** It was reasoned from the 41 px
margin columns; the operator used it without complaint about the target.

**Running build:** desktop 2,814,064 B `ota_0`, slot B 3,146,016 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d680`. Restore point:
`~/twatch-backup/working-2026-12-04-touchart.bin`
(sha256 `3b8689084c26a286d130ab88595a8a54886751c9ae9ada7298bd1b6df087d8af`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   the band — play/pause touch button, 8x4 cells, centred
row 21       now playing
row 22       status (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**The band has room for the rest of the transport** — 8 free rows either side of
the button for prev/next/stop as the same art, after which the four text buttons
along the bottom become redundant. **A decision, not a consequence:** removing
the bottom row costs the at-a-glance discoverability of what the four controls
are. Weigh quiet against discoverable, deliberately.

**New public API (additive, 0.4.0 → 0.5.0, `api/tinydesk.api` recorded):**
`TD_WT_TOUCHART`, `td_touchart()`, `td_touchart_set_art()`,
`td_widgets_touch_hit()`, `td_wm_touch_wants()`.

**PAUSE IS A FLAG, NOT A FOURTH STATE.** `s_pause` stops the loop asking the
amplifier for room; stream open, decoder position kept, ring drains. `s_state`
stays 1 while paused, so end-of-track and auto-advance tests were untouched.

**THE INVARIANT STILL HOLDS: list index != directory index.** `has_parent()`,
`list_count()`, `row_to_dir()`, `dir_to_row()`. Never index `music_dir_*` with a
list row.

## NEXT

1. **Entry 62's Ogg verdict** — one file, one ear. **Five cycles old, the oldest
   owed item.** Those files have played repeatedly through other tests,
   including the new button, with nobody judging the sound.
2. **The band's remaining transport** (a decision: quiet vs discoverable).
3. **Volume control in the band** — the shared Mute/25/50/75/Max stepper with
   AUD-001's cubic taper already scales samples in `sound_stream_write()`; this
   is existing machinery made reachable, and touch-art is now the proven way.
   DAC level matching still needs the operator present (line-output meter).
4. Decode-margin timer in the module.
5. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
6. Progress bar blocked on a total duration the FLAC handle cannot supply
   without an ABI change.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). It moved in entry 67
  (`0x3c24d618` → `0x3c24d680`); the relink handled it.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **`api_stable` fails on any public-header change.** Adding is allowed: bump
  `TD_VERSION`/`_MINOR` in `td.h`, add a `RELEASE_NOTES.md` section, then
  `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <the
  header list from CMakeLists.txt:363>`. The Python contract is separate
  (`TD_PYUI_W_*` in `apps/td_apps.h`) and unaffected by `td_widget_type_t`.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literals` cannot sit within `l32r`
  reach of code at `0x42aa0000`. Math goes through `modhost_t.math` (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; definitions
  outside `extern "C"` get C++ mangling.
- **The portable layer (`src/`) has no console** — no `ESP_LOG*` in
  `src/widgets.c`. Report failures via `win->incomplete` or a return value.
- **Font glyph inventory** (`main/font8x16.c`, Uni2-VGA16, 799 chars): has
  █▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •; **NO quadrant blocks** (▘▝▖▗). A 4-row button is
  8×4 cells = 64×64 px. `▮` is 6 px tall in a 16 px cell — useless for bars.
  A symmetric 4-row taper reads as "D"; use a vertical left edge and `▄▀` slope.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`), pre-existing.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send key presses in separate
  invocations with ~1 s spacing, not as a burst.
- **The mirror shows characters, not colours.** A focus change is invisible —
  confirm it by behaviour (Enter on a row that would otherwise descend).
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.
- **The window does not rescan the card on focus.** Close and reopen to see a
  folder created while it was open.
- The desktop's mouse (VT mouse sequences) is a **different path** from touch.
  The mirror can test widgets by keyboard and mouse, never by fingertip — that
  needs the operator.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.

## 2026-12-04: entry 67 — touch-art button + real pause (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `c260c52` (entry 67); fork
`01fed97`. Both slots flashed, module relinked and flashed, all four regions
verified from a full dump.

**Operator has NOT tested — and the untested part is exactly one thing: A FINGER
ON THE BUTTON.** Everything else was exercised: the art draws, Tab focuses it,
Enter starts/pauses/resumes, the clock freezes, auto-advance still works, Stop
returns the triangle. The touch path itself is the first time this port lets a
framebuffer touch become a pointer event, so it is the interesting unknown.

**If the touch does nothing**, the fault is in `td_wm_touch_wants()` or the
coordinate conversion in `touch.c` — not in the widget, which is known good.

**THE DESKTOP IS STILL NOT A TOUCH SURFACE.** `touch.c` only takes the pointer
path for a framebuffer touch when `td_wm_touch_wants()` says a **touch-art
widget** covers that cell. List rows, title bars and drag targets stay
unreachable by finger, which is the property that kept thumbs off the taskbar.
Do not "fix" a touch problem by widening that condition.

**New public API (additive, version 0.4.0 → 0.5.0, `api/tinydesk.api` recorded):**
`TD_WT_TOUCHART`, `td_touchart()`, `td_touchart_set_art()`,
`td_widgets_touch_hit()`, `td_wm_touch_wants()`.
**`td_touchart()` REFUSES art under 4 rows × 8 cols** and records the refusal on
`win->incomplete` — no console in the portable layer. That floor is the whole
safety argument; do not lower it without re-reading touch.c's header.

**PAUSE IS A FLAG, NOT A FOURTH STATE.** `s_pause` stops the loop asking the
amplifier for room; the stream stays open, the decoder keeps its position, the
ring drains. `s_state` stays 1 while paused, so end-of-track and auto-advance
tests were untouched. `music_status_t` grew `paused`.

**Running build:** desktop 2,814,064 B `ota_0`, slot B 3,146,016 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
**host=0x3c24d680**` (moved this cycle — see the trap below). Restore point:
`~/twatch-backup/working-2026-12-04-touchart.bin`
(sha256 `3b8689084c26a286d130ab88595a8a54886751c9ae9ada7298bd1b6df087d8af`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   the band — play/pause touch button, 8x4 cells, centred
row 21       now playing
row 22       status (time / playing|paused|stopping / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**The band has room for the rest of the transport** — 8 free rows either side of
the button, which is where `<`, `>` and stop would go as the same art and the
four text buttons along the bottom could then retire. That is a decision, not a
consequence; nothing was removed.

**THE INVARIANT STILL HOLDS: list index != directory index.** `has_parent()`,
`list_count()`, `row_to_dir()`, `dir_to_row()`. Never index `music_dir_*` with a
list row.

## NEXT

1. **Entry 67's finger test**, and **entry 62's Ogg verdict** (one file, one ear;
   now four cycles old — those files were played again this cycle untested).
2. Decode-margin timer in the module.
3. DAC level matching — needs the operator present (line-output measurement).
4. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).
5. Progress bar blocked on a total duration the FLAC handle cannot supply
   without an ABI change.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). It moved this cycle
  (`0x3c24d618` → `0x3c24d678` → `0x3c24d680`); the relink handled it.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **`api_stable` fails on any public-header change.** Adding is allowed: bump
  `TD_VERSION`/`_MINOR` in `td.h`, add a `RELEASE_NOTES.md` section, then
  `python third_party/tdsh/tools/check_api.py --record api/tinydesk.api <the
  header list from CMakeLists.txt:363>`. The Python contract is separate
  (`TD_PYUI_W_*` in `apps/td_apps.h`) and unaffected by `td_widget_type_t`.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literals` cannot sit within `l32r`
  reach of code at `0x42aa0000`. Math goes through `modhost_t.math` (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; definitions
  outside `extern "C"` get C++ mangling.
- **The portable layer (`src/`) has no console** — no `ESP_LOG*` in
  `src/widgets.c`. Report failures via `win->incomplete` or a return value.
- **Font glyph inventory** (`main/font8x16.c`, Uni2-VGA16, 799 chars): has
  █▀▄▌▐ ░▒▓ ■▮ ▲▶►◀ •; **NO quadrant blocks** (▘▝▖▗). A 4-row button is
  8×4 cells = 64×64 px. `▮` is 6 px tall in a 16 px cell — useless for bars.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`), pre-existing.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send key presses in separate
  invocations with ~1 s spacing, not as a burst.
- **The mirror shows characters, not colours.** A focus change is invisible —
  confirm it by behaviour (Enter on a row that would otherwise descend).
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.
- **The window does not rescan the card on focus.** Close and reopen to see a
  folder created while it was open.
- The desktop's mouse (VT mouse sequences) is a **different path** from touch;
  the mirror can test widgets by keyboard and mouse but never by fingertip.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.

## 2026-12-04: entry 66 — parent row PASSED; Ogg verdict still outermost

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `67ad00f` (entry 66); fork
`04054fe`. No code changed, nothing flashed this cycle.

**Operator: *"works perfect. pass."*** on the "../" parent row. That closes
entry 65 and the three-cycle UI sequence (63 halve the list → 64 confirm →
65 move the way out into the list).

**ENTRY 62 (Ogg Vorbis) IS STILL `User Test: NOT RUN`** — now the oldest
outstanding item in the log, having survived three UI cycles with no decoder
touched. One of the eight `zzogg_*` files, one ear, closes it. They are still in
the library root for exactly that reason; remove them only after the verdict.

**Running build:** desktop 2,812,720 B `ota_0`, slot B 3,144,560 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d618`. Restore point:
`~/twatch-backup/working-2026-12-04-parentrow.bin`
(sha256 `0c66bbe3c6365b3df41b4fb309a1b49c822339ae9ceabd1f23eb22a0f5f7454e`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   EMPTY — the reclaimed band, 9 rows, approved as space
row 21       now playing
row 22       status (time / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

**THE INVARIANT THAT MATTERS: list index != directory index.** Four functions
are the only place they meet — `has_parent()`, `list_count()`, `row_to_dir()`,
`dir_to_row()`. `row_to_dir()` returns -1 for the parent row, and every
`music_dir_*` accessor already treats out-of-range as absent, so the parent row
is inert by construction everywhere not written for it. **Any new code touching
the list must go through these — do not index `music_dir_*` with a list row.**

## NEXT

1. **Entry 62's Ogg verdict** — one file, one ear. Oldest owed item.
2. **Fill the reclaimed band — volume control.** Drives the existing shared
   Mute/25/50/75/Max stepper (AUD-001's cubic taper, already scales samples in
   `sound_stream_write()`). **DAC level matching is the open decision**: DAC
   applies its own `50% / -18.00 dB`, speaker path does not. USB-006 says the
   DAC's own control STALLs on mute; AUD-001 says sample scaling is exact — so
   hold the DAC at unity and scale samples. **Verifying at the line output needs
   the operator present** — it is a meter/second-device measurement, not
   something the glass can answer.
3. Decode-margin timer in the module (four decoders, one loop, headroom unknown;
   every realtime figure this project holds proves playback kept up, never by
   how much).
4. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61 — hit
   again in entry 65 when a wedged SFTP transfer left two 0-byte MP3s).
5. Progress bar is BLOCKED on a total duration the FLAC handle cannot supply
   without an ABI change reaching blob + module + tests. A cycle of its own.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literals` cannot sit within `l32r`
  reach of code at `0x42aa0000`. Math goes through `modhost_t.math`, libgcc
  doubles through `modhost_t.libgcc`, the decoder itself is float-only (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576 for the former. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; do NOT
  `#include <string.h>`. **Definitions outside `extern "C"` get C++ mangling.**
- Every format is normalised to stereo interleaved int32 at the module boundary,
  mono duplicated. The player's loop has no channel branches; do not add any.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`), pre-existing.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send arrow presses in separate
  invocations with ~1 s spacing, not as one burst — a burst silently loses some
  and the selection ends up somewhere you did not intend. Two false readings in
  entry 65 came from this and from the next item.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.
- **The window does not rescan the card on focus.** A folder created while the
  window is open does not appear until the window is closed and reopened
  (`launch()` only focuses an already-open window).
- `\\t` on the terminal is unreliable for field focus; prefer sending a key and
  reading the echo to confirm focus before a command.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.

## 2026-12-04: entry 65 — "../" row replaces the Up button (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `6e88d93` (entry 65); fork
`04054fe`. Both slots flashed, module relinked and flashed, all four regions
verified from a full dump.

**Operator has NOT tested.** Walk: Music → a folder → confirm `../` reads as the
way out and Enter on it climbs; also confirm its absence at the root looks right.

**The Up button is gone from the transport row.** Below the library root, row 0
of the list is `../`. Enter climbs out. A fresh listing lands on the first real
entry, not on `../`, so opening a folder doesn't put Enter one keystroke from
climbing straight back out.

**The old button was worse in both directions** — below the list rather than
against the tree it climbs, and it had to *disappear* at the root to avoid being
a drawn-and-dead control. An absent row needs no visibility toggle and no
special case.

**THE INVARIANT THAT MATTERS: list index != directory index.** Four functions
are the only place they meet — `has_parent()`, `list_count()`, `row_to_dir()`,
`dir_to_row()`. `row_to_dir()` returns -1 for the parent row, and every
`music_dir_*` accessor already treats out-of-range as absent, so the parent row
is inert by construction everywhere not written for it. **Any new code touching
the list must go through these — do not index `music_dir_*` with a list row.**

Prev/Next skip the parent row exactly as they skip folders. A folder of folders
moves the highlight and starts nothing.

**Running build:** desktop 2,812,720 B `ota_0`, slot B 3,144,560 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d618`. Restore point:
`~/twatch-backup/working-2026-12-04-parentrow.bin`
(sha256 `0c66bbe3c6365b3df41b4fb309a1b49c822339ae9ceabd1f23eb22a0f5f7454e`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
rows 10-20   EMPTY — the reclaimed band, 9 rows, still undecided
row 21       now playing
row 22       status (time / rate / count)
row 23       transport  [ < ][ Play ][ > ][ Stop ]   (26 of 38 cells, starts col 6)
row 24       message line
```

## NEXT

1. **Entry 65's verdict** (a few taps) and **entry 62's** (one Ogg file, one ear).
2. **Fill the reclaimed band — volume control.** Drives the existing shared
   Mute/25/50/75/Max stepper (AUD-001's cubic taper, already scales samples in
   `sound_stream_write()`). **DAC level matching is the open decision**: DAC
   applies its own `50% / -18.00 dB`, speaker path does not. USB-006 says the
   DAC's own control STALLs on mute; AUD-001 says sample scaling is exact — so
   hold the DAC at unity and scale samples. Verify at the line output.
3. Decode-margin timer in the module (four decoders, one loop, headroom unknown).
4. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61 — hit
   again this cycle when a wedged SFTP transfer left two 0-byte MP3s).
5. Progress bar is BLOCKED on a total duration the FLAC handle cannot supply
   without an ABI change.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literals` cannot sit within `l32r`
  reach of code at `0x42aa0000`. Math goes through `modhost_t.math`, libgcc
  doubles through `modhost_t.libgcc`, the decoder itself is float-only (entry 62).
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576 for the former. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; do NOT
  `#include <string.h>`. **Definitions outside `extern "C"` get C++ mangling.**
- Every format is normalised to stereo interleaved int32 at the module boundary,
  mono duplicated. The player's loop has no channel branches; do not add any.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.
- Host suite: `ctest --test-dir build` from the fork root. Expect 50 of 51; the
  standing failure is `board_keys` (`lcd.boot_pattern`), pre-existing.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- **The mirror drops keys under rapid input.** Send arrow presses in separate
  invocations with ~1 s spacing, not as one burst — a burst silently loses some
  and the selection ends up somewhere you did not intend.
- **The window does not rescan the card on focus.** A folder created while the
  window is open does not appear until the window is closed and reopened (`launch()`
  only focuses an already-open window). Do not conclude a listing is broken.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move. This has produced
  two false readings in one cycle.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5 afterwards.
- Module 6:1 SFTP put of a 64 KB file went through at 35-42 KiB/s after restart.

## 2026-12-04: entry 64 — halved list PASSED; Ogg verdict still owed

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `84d014a` (entry 64); fork
`842b646`. No code changed, nothing flashed this cycle.

**Operator: *"looks perfect. pass."*** on the nine-row library list. That closes
entry 63.

**ENTRY 62 (Ogg Vorbis) IS STILL `User Test: NOT RUN`.** The operator said "ok.
nice" in passing before asking for the layout cycle — an acknowledgement, not a
verdict, and it names no file played. It is recorded as owed rather than assumed.

**The build that answers it is still on the watch**: entry 63/64 changed only
window layout, no decoding path, so the `zzogg_*` files play exactly as entry 62
left them. One file and one ear closes it without a rebuild.

**Running build:** desktop 2,812,144 B `ota_0`, slot B 3,143,952 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d618`. Restore point:
`~/twatch-backup/working-2026-12-04-halfList.bin`
(sha256 `5eb6ee4aaea7528f6f704f59990f6827fbc2bf1b9549c9a03a17326ff7c11d0a`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis.**

## Window layout as it stands (23-row client, maximised)

```
row 0        path line
rows 1-9     library list (9 rows; computed from client rect, floor 3)
rows 10-20   EMPTY — the reclaimed band, 9 rows
row 21       now playing
row 22       status (time / rate / count)
row 23       transport  [ Up ][ < ][ Play ][ > ][ Stop ]
row 24       message line
```

The band was left empty deliberately and the operator has now seen it and
called it right, so it is decided space available to be filled.

## NEXT

1. **Fill the reclaimed band — volume control** (operator's queued subject).
   The shared Mute/25/50/75/Max stepper already exists for the emulators with
   AUD-001's cubic taper and already scales samples in `sound_stream_write()`,
   so this drives existing machinery rather than inventing a law.
   **DAC level matching is the open decision**: the DAC applies its own
   `50% / -18.00 dB`, the speaker path does not, so outputs are not level-matched
   and the shared control governs neither in OTG host mode. USB-006 says the
   DAC's own volume STALLs on mute and does not sound like its reading on
   headphones; AUD-001 says sample scaling is exact — that argues for holding the
   DAC at unity and scaling samples. Verify at the line output, not by ear.
2. Entry 62's Ogg verdict (one file, one ear).
3. Decode-margin timer in the module (four decoders, one loop, headroom unknown).
4. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61);
   delete the 8 Ogg test files (4 MiB in the library root).
5. A progress bar was NOT put in the band: it needs a total duration the FLAC
   handle cannot supply without an ABI change to the module.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literal` sections cannot be placed
  within `l32r` reach of code at `0x42aa0000`. Math goes through
  `modhost_t.math`, libgcc doubles through `modhost_t.libgcc`, and the decoder
  itself is float-only. See entry 62.
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576 for the former. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; do NOT
  `#include <string.h>`. **Definitions outside `extern "C"` get C++ mangling.**
- Every format is normalised to stereo interleaved int32 at the module boundary,
  mono duplicated. The player's loop has no channel branches; do not add any.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and wedges on any
  timeout — `ssh restart` from the Terminal is the fix.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback (`music stop` in a Terminal) before navigating if only the selection
  should move.

## 2026-12-04: entry 63 — library list halved (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `eb11524` (entry 63); fork
`842b646`. Both slots flashed, module relinked and flashed, all four regions
verified from a full dump.

**Operator has NOT looked at it yet.** Just open Music and say whether the
nine-row list reads right and whether the empty band under it is the shape
wanted.

**The list is now 9 rows, was 17.** Height is COMPUTED FROM THE CLIENT RECT, not
a row count: this window opens MAXIMISED (`TD_OPEN_MAXIMIZED` is set for the
board), so the client is 23 rows on a 40x26 screen, not the 20x38 the descriptor
asks for. A literal `-12` would be half of one size and wrong on the next.
`LIST_ROWS_ABOVE`/`LIST_ROWS_BELOW` name the budget; floor is 3 rows.

**BOTTOM LAYOUT NOW:**

```
row 0        path line
rows 1-9     library list (was 1-17)
rows 10-20   EMPTY — this is the reclaimed space
row 21       now playing
row 22       status (time / rate / count)
row 23       transport  [ Up ][ < ][ Play ][ > ][ Stop ]
row 24       message line
```

**The empty band is deliberate, not a bug.** It was left unfilled rather than
invented upon — what goes there is a UI decision. The queued candidate is the
volume control (the operator's stated next subject), which wants a slider's
width; alternatives are a progress bar (needs a total duration the FLAC handle
cannot supply without an ABI change) or a larger now-playing block.

**Running build:** desktop 2,812,144 B `ota_0`, slot B 3,143,952 B `ota_1`.
Module 52,501 B text + 11,270 B constants, `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d618`. Restore point:
`~/twatch-backup/working-2026-12-04-halfList.bin`
(sha256 `5eb6ee4aaea7528f6f704f59990f6827fbc2bf1b9549c9a03a17326ff7c11d0a`).

**Formats: FLAC, MP3, WAV, Ogg Vorbis** — all four playing.

## NEXT

1. **Fill the reclaimed band** — volume control is the queued subject.
2. Decode-margin timer in the module (four decoders, one loop, headroom unknown;
   the audio clock is I2S-paced and cannot measure it).
3. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61);
   delete the 8 Ogg test files (4 MiB in the library root).

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- **Any UI-string edit changes the image size**, which forces: flash app →
  `read_modaddr.py` → `make flac` → flash module. Batch edits before building.
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Vendored decoders and the blob's two windows: prebuilt libs (libm, libgcc)
  lack `-mtext-section-literals`, so their `.literal` sections cannot be placed
  within `l32r` reach of code at `0x42aa0000`. Math goes through
  `modhost_t.math`, libgcc doubles through `modhost_t.libgcc`, and the decoder
  itself is float-only. See entry 62.
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576 for the former. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"`; do NOT
  `#include <string.h>`. **Definitions outside `extern "C"` get C++ mangling.**
- Every format is normalised to stereo interleaved int32 at the module boundary,
  mono duplicated. The player's loop has no channel branches; do not add any.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** fine but not multi-line Terminal output. Use
  System Monitor for heap figures, SSH for tables — never for a memory
  measurement (a connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and wedges on any
  timeout — `ssh restart` from the Terminal is the fix.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback (`music stop` in a Terminal) before navigating if only the selection
  should move.

## 2026-12-04: entry 62 — Ogg Vorbis plays (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `c0ba3d1` (entry 62); fork
`6a80a45`. Both slots flashed, module relinked and flashed, all four regions
verified byte-for-byte from a full dump before the board ran it.

**Formats now: FLAC, MP3, WAV, Ogg Vorbis.** All four confirmed playing.

**Operator has NOT tested.** Walk: in the library root, play `zzogg_44k_st_q5`
(ordinary) and `zzogg_tone_3s` (short), then any older format to confirm no
regression.

**Measured on the glass:** all 8 Ogg files appear and play. 60 s q5 stream
advanced 31 s of audio in 31 s wall time. q10 (215 KiB codebooks — hardest
PSRAM case) sustained realtime through 30 s and auto-advanced. 8 kHz mono and
48 kHz stereo both play. PSRAM fell 7,527 → 7,240 KB during decode, confirming
the codebooks land in PSRAM. FLAC/MP3/WAV still play after the handle grew
80 → 88 bytes.

**THE BIG FINDING — VENDORED CODE AND THE BLOB'S TWO WINDOWS.** libm.a and
libgcc's double routines are built WITHOUT `-mtext-section-literals`, so their
constants sit in `.literal` sections. This blob's linker script must put those
in the data window (0x3cca0000) while code runs from the instruction window
(0x42aa0000); `l32r` cannot span 1.6 GB, so the link fails "dangerous
relocation: l32r: literal target out of range". Putting literals in the
instruction window is impossible — data reads from it fault. Therefore:
- **math goes through the host table** (`modhost_t.math`: sin/cos/pow/floor/
  log/exp/ldexp + float variants). Firmware links libm; blob forwards.
- **libgcc doubles too** (`modhost_t.libgcc`) for the seek path we never call.
- **the decoder is float-only** — two setup helpers converted from double to
  float (recorded in `stb_vorbis.vendored.md`, validated against ffmpeg to
  0.0003 dB).

**Any future vendored decoder hits the same wall.** Check `-mtext-section-literals`
in whatever prebuilt library a decoder needs before designing around it.

**Other machinery added, all in `modshim.c` / `modhost.h`:**
- `realloc` in the host table (took a reserved slot; ABI unchanged). Its
  accounting reads the old size BEFORE the realloc — on a move the pointer is
  freed and the first draft was a use-after-free.
- `qsort` implemented as heapsort (a no-op sort silently corrupts codebooks).
  Validated against insertion sort over 300 random trials.
- `.__errno` stub (newlib libm wants one).
- `link.ld` sends `.data` to `.rodata`: stb_vorbis declares five tiny lookup
  tables without `const`; checked by searching for assignments, not assumed.

**Running build:** desktop 2,812,112 B `ota_0`, slot B 3,143,904 B `ota_1`.
Module 52,501 B text + 11,270 B constants at `0xC00000`/`0xE00000`,
`inst=0x42aa0000 data=0x3cca0000 host=0x3c24d618`. Restore point:
`~/twatch-backup/working-2026-12-04-vorbis.bin`
(sha256 `d93e5b826b8f8174baf91764f6c1546d696b76e235b3bd2144ab1b4ce0806c2d`).

## NEXT, in the log's order

1. **A decode-margin timer inside the module.** Four decoders share one loop and
   Vorbis is the heaviest. The audio clock is I2S-paced so it cannot measure
   headroom — it shows "keeps up", not "keeps up by how much". Blob rebuild only,
   no app change. Take it before stacking anything else on the player.
2. **Volume / level matching** (operator's stated subject). DAC at unity +
   sample scaling, per USB-006 / AUD-001; verify at the line output.
3. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61);
   delete the 8 test Ogg files (4 MiB in the library root) once heard.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. **Every UI-string edit changes the size — batch edits before building.**
- **Make does not track flag changes.** After editing module CFLAGS you must
  `rm -f modules/build/*.o` or the old objects are reused silently.
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- Stack frames: `mp3dec_decode_frame()` 16,592 B, stb_vorbis 2,496 B; play task
  stack is 24,576 for the former. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"` in the module
  source; do NOT `#include <string.h>`. **Definitions outside `extern "C"` get
  C++ mangling and fail to link** — that cost a cycle here.
- Every format is normalised to stereo interleaved int32 at the module boundary,
  mono duplicated. The player's loop has no channel branches; do not add any.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables — never for a memory measurement (a
  connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset (`esptool read_flash`) sometimes leaves the SD unmounted or the
  mirror blank — reset again across a full boot.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and wedges on any
  timeout — `ssh restart` from the Terminal is the fix.
- **Arrow keys auto-play the next/previous track while audio is running**; stop
  playback before navigating if only the selection should move.

## 2026-12-04: entry 61 — mono confirmed by ear

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `2290269` (entry 61); fork
`c85087a`. No code changed, nothing flashed this cycle.

**Operator: *"sounds perfect to me"*** on a 45 s monophonic MP3 of Pink Floyd's
"In The Flesh", encoded from the same source as the stereo copy already on the
card. The half-speed fault would have played it an octave low and taken ~90 s;
the clock ran 26 s of audio in ~26 s of wall time. Arithmetic and ear now agree.

**Test files removed** — `zzmono45.mp3` and a zero-byte `zzmonotest.mp3` (left by
a failed upload) are off the card; root listed afterwards to confirm.

**NEW SMALL DEFECT, found by accident:** a **zero-byte audio file reports
`finished`, not an error.** `fread` returns 0, the loop breaks before the module
is ever called, and the state machine moves 1 → 2. So a truncated copy or a
failed transfer looks like a track that played correctly. Pre-existing. Worth
fixing alongside something else: any file yielding no samples should end in the
error state with a name.

**SFTP wedged twice more; `ssh restart` cleared it both times.** Uploads of 3.3,
1.2 and 0.9 MB timed out (each leaves the single client slot held, no banner for
the next attempt); after restart the same 0.9 MB went through at 36.9 KiB/s,
md5-verified. Recognise this before suspecting the network.

**Running build unchanged from entry 59:** desktop 2,801,280 B `ota_0`, slot B
3,133,056 B `ota_1`, module 38,917 B text + 9,540 B data, `inst=0x42aa0000
data=0x3cca0000 host=0x3c24d608`. Restore point
`~/twatch-backup/working-2026-12-04-wav.bin`
(sha256 `89d265b0f95fbb31d5bbf061d0d57430e603cfad9784f8688362a92ccd985339`).

**Formats: FLAC, MP3, WAV — all three confirmed on the glass.**

## NEXT: Ogg Vorbis — measure before designing

Everything below was measured on this toolchain; none of it is built.

```
stb_vorbis v1.25, public domain, single file
  .text 24,948 B   .rodata 1,456 B   worst stack frame 2,496 B
  float -> hardware add.s/mul.s (S3 has a single-precision FPU)
  needs: libm (sin cos pow floor log exp ldexp — statically links into the blob,
         proven with a host link test) and a REAL qsort (a no-op silently
         corrupts the codeword/floor tables)
  PSRAM: 160 KiB @q1, 190 @q5, 215 @q10  <-- codebook tables are runtime-parsed,
         cannot be const in flash
```

**The open question is realtime, not size.** Tables must live in PSRAM; no data
cache; a dependent PSRAM read costs ~179 ns (EMU-003). Vendor it and measure
frames-vs-wall-time with a decode-only timer FIRST; a negative result is a result.

**TEST MATERIAL NOW EXISTS** — 8 Ogg files written to
`/sd/media/audio/zzogg_*.ogg` (4.0 MiB), generated with ffmpeg as single-stream
Vorbis (audio-only; stb_vorbis rejects a muxed video stream). Each was opened
and fully decoded by stb_vorbis v1.25 on the host before being written, so a
decode failure on the watch is the watch and not the file:

```
zzogg_44k_st_q5.ogg    60 s  44100  2ch   190 KiB tables
zzogg_44k_mono_q5.ogg  30 s  44100  1ch   199 KiB
zzogg_48k_st_q5.ogg    30 s  48000  2ch   190 KiB
zzogg_22k_st_q3.ogg    30 s  22050  2ch   146 KiB
zzogg_44k_st_q1.ogg    30 s  44100  2ch   160 KiB   <- smallest codebooks
zzogg_44k_st_q10.ogg   30 s  44100  2ch   215 KiB   <- largest codebooks
zzogg_8k_mono.ogg      10 s   8000  1ch   116 KiB   <- rate extreme
zzogg_tone_3s.ogg       3 s  44100  2ch   189 KiB   <- fast smoke test
```

The measured PSRAM figures above confirm the earlier estimate across the
quality range. They are INVISIBLE in the browser until `.ogg` is admitted in
`name_is_audio()` — that is the point of the cycle, not a fault.

Then: volume/level matching (DAC at unity + sample scaling, per USB-006/AUD-001,
verify at the line output); `.m3u` playlists; a decode-margin timer in the module;
the zero-byte-file fix above.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- `mp3dec_decode_frame()` has a **16,592-byte stack frame**; the play task stack
  is 24,576 for that reason. Measure any new decoder with `-fstack-usage`.
- The module cannot call libc. Declare byte routines `extern "C"` in the module
  source; do NOT `#include <string.h>`.
- Every format is normalised to stereo interleaved int32 at the module boundary.
  Mono is duplicated. The player's loop has no channel branches and must not grow
  any — that assumption is what broke mono before entry 59.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables — never for a memory measurement (a
  connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset sometimes leaves the SD unmounted — Music shows `(no card)`.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and wedges on any
  timeout — `ssh restart` from the Terminal is the fix.

## 2026-12-04: entry 60 — WAV PASSED on the glass

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `6eb7296` (entry 60); fork
`c85087a`. No code changed, nothing flashed this cycle.

**Operator: *"clip10 and full play perfect. pass."*** The two WAVs named as the
test play correctly from the Music browser.

**Not covered by that sentence:** the mono fix. The evidence there is a clock
(75 s mono MP3 → 22 s of audio across ~22 s wall; the old fault showed ~11 s),
not a listen, and both files the operator named are stereo. **One mono file,
one ear, still owed.**

**Formats now: FLAC, MP3, WAV.** Running build unchanged from entry 59:
desktop 2,801,280 B `ota_0`, slot B 3,133,056 B `ota_1`, module 38,917 B text +
9,540 B data, `inst=0x42aa0000 data=0x3cca0000 host=0x3c24d608`. Restore point
`~/twatch-backup/working-2026-12-04-wav.bin`
(sha256 `89d265b0f95fbb31d5bbf061d0d57430e603cfad9784f8688362a92ccd985339`).

## NEXT: Ogg Vorbis — measure before designing

Everything below was measured on this toolchain; none of it is built.

```
stb_vorbis v1.25, public domain, single file
  .text 24,948 B   .rodata 1,456 B   worst stack frame 2,496 B
  float -> hardware add.s/mul.s (S3 has a single-precision FPU)
  needs: libm (sin cos pow floor log exp ldexp — statically links into the blob,
         proven with a host link test) and a REAL qsort (a no-op silently
         corrupts the codeword/floor tables)
  PSRAM: 160 KiB @q1, 190 @q5, 215 @q10  <-- codebook tables are runtime-parsed,
         cannot be const in flash
```

**The open question is realtime, not size.** Tables must live in PSRAM; no data
cache; a dependent PSRAM read costs ~179 ns (EMU-003). A cycle that vendors the
decoder and measures frames-vs-wall-time with a decode-only timer is the honest
first step, and a negative result is a result.

**No test material exists:** neither card holds a single `.ogg`. Generate with
ffmpeg (`-vn -c:a libvorbis`); audio-only, since stb_vorbis rejects a muxed video
stream.

Then: volume/level matching (DAC at unity + sample scaling, per USB-006/AUD-001,
verify at the line output); `.m3u` playlists; a decode-margin timer in the module.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- `mp3dec_decode_frame()` has a **16,592-byte stack frame**; the play task stack
  is 24,576 for that reason. Measure any new decoder with `-fstack-usage` — an
  overflow reboots the watch with no message.
- The module cannot call libc. Declare byte routines `extern "C"` in the module
  source; do NOT `#include <string.h>`.
- Every format is normalised to stereo interleaved int32 at the module boundary.
  Mono is duplicated. The player's loop has no channel branches and must not
  grow any — that assumption is what broke mono before entry 59.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables — never for a memory measurement (a
  connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset sometimes leaves the SD unmounted — Music shows `(no card)`.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP to the watch needs `--host 10.10.0.18`; the tool defaults to .15.

## 2026-12-04: entry 59 — WAV plays; mono half-speed fault fixed (verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `17d9916` (entry 59); fork
`c85087a`. Both slots flashed; module relinked, flashed, read back identical.

**Formats now: FLAC, MP3, WAV.** (Before this cycle: FLAC and MP3 only — WAV was
never supported, despite the four `.wav` files sitting on the card.)

**Operator has NOT tested.** Walk: Music → `clip10` or `full` in the root →
a track from `Various` (MP3) → one from The Wall (FLAC).

**THE REAL FIND WAS A BUG, NOT THE FEATURE.** Mono has been broken for every
format since MP3 landed: the player computes `frames = samples/2` and calls
`sound_stream_write_stereo_wait()`, so a mono stream arrived as half the frames
with one channel read as two — half speed and garbled. Fixed at the module
boundary: every format is normalised to stereo interleaved int32, mono
duplicated into both channels. Proven on the glass with a 75 s mono MP3: 22 s of
audio across ~22 s of wall time (the old fault would show ~11 s).

**WAV specifics:** a parser, not a library (~900 B). State machine because chunk
boundaries fall anywhere in a 16 KB window; skips LIST/INFO/bext by declared
length and honours the RIFF pad byte on odd-sized chunks. Integer PCM, 1–2 ch,
8/16/24/32-bit, plus WAVE_FORMAT_EXTENSIBLE. Float/ADPCM/>2ch → ERROR.

**Host-verified against ffmpeg** using the real parser extracted from the module:
16-bit, 24-bit, EXTENSIBLE all bit-exact; 8-bit mono bit-exact vs a mono
reference (ffmpeg's mono→stereo upmix applies gain — compare in mono); 300 KB
JUNK + odd LIST gives identical PCM; float WAV refused.

**Running build:** desktop 2,801,280 B `ota_0`, slot B 3,133,056 B `ota_1`.
Module 38,917 B text + 9,540 B data at `0xC00000`/`0xE00000`, `inst=0x42aa0000
data=0x3cca0000 host=0x3c24d608`. Restore point:
`~/twatch-backup/working-2026-12-04-wav.bin`
(sha256 `89d265b0f95fbb31d5bbf061d0d57430e603cfad9784f8688362a92ccd985339`),
all four regions verified byte-for-byte.

## NEXT: Ogg Vorbis (measured, not yet built)

Measured on this toolchain before promising it:

```
stb_vorbis v1.25, public domain, single file
  .text 24,948 B   .rodata 1,456 B   worst stack frame 2,496 B
  float -> hardware add.s/mul.s (S3 has a single-precision FPU)
  needs: libm (sin cos pow floor log exp ldexp — statically links into the blob,
         proven with a host link test) and a REAL qsort (a no-op silently
         corrupts the codeword/floor tables)
  PSRAM: 160 KiB @q1, 190 @q5, 215 @q10  <-- codebook tables are runtime-parsed,
         cannot be const in flash
```

**The risk is placement, not size.** Tables must live in PSRAM; this board has no
data cache and a dependent PSRAM read costs ~179 ns (EMU-003), so "does it
sustain realtime" is unknown. Measure on the device FIRST — a 30-second file,
frames against wall time, plus a decode-only timer (the audio clock is I2S-paced
and cannot measure headroom).

Also note: **no `.ogg` exists on either card.** Test material must be generated
(ffmpeg works: `-vn -c:a libvorbis`) or supplied. An Ogg carrying a video stream
is rejected by stb_vorbis; single-stream music Oggs are fine.

Then: volume/level matching (DAC at unity + sample scaling, per USB-006/AUD-001);
`.m3u` playlists; a decode-margin timer in the module.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address: after any rebuild diff `g_modhost_ptr` (new ELF) against the
  blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- `mp3dec_decode_frame()` has a **16,592-byte stack frame**; the play task stack
  is 24,576 for that reason. Measure any new decoder with `-fstack-usage` — an
  overflow reboots the watch with no message.
- The module cannot call libc. Declare byte routines `extern "C"` in the module
  source; do NOT `#include <string.h>`.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables — never for a memory measurement (a
  connected SSH session alone costs ~30 KB internal, entry 58).
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset sometimes leaves the SD unmounted — Music shows `(no card)`.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.
- SFTP to the watch needs `--host 10.10.0.18`; the tool defaults to .15.

## 2026-12-04: entry 58 — the "30 KB RAM transient" was the SSH server

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `5c819d4` (entry 58); fork
`dcf812f` (unchanged — the diagnostic was reverted, tree byte-identical).

**ENTRIES 56 AND 57 WERE WRONG AND THIS CORRECTS THEM.** There is no 30 KB
transient in the music path. Measured with a heap trace sampling three pools at
twelve named points: `play()` entry 76,099 B internal free, never below 67,319
through the whole start, low-water 61,451 B. The 8,192-byte state block is the
only internal allocation; in/out/pcm are PSRAM (confirmed by the 114,700-byte
PSRAM drop = 16,384 + 32,768 + 65,536) and the 24,576 stack is PSRAM (−24,580,
plus a 356-byte internal TCB).

**What actually eats internal RAM, measured on a clean boot:**
```
boot                              74 KB free / 68 KB min-free
+ play + 4 track changes + stop   65 KB      / 56 KB        (n=2, identical)
+ SSH server started               —         / 39 KB
+ SSH session connected          17,379 B    /  8,327 B     ← the 27–31 KB range
```
The old readings were taken in boots where SSH was already resident from
diagnostic work, then attributed to the player.

**THE LESSON: suspect the instrument before the firmware.** An unreproducible
memory figure cost a full flash cycle. Measure internal RAM with **no SSH
server running**, and use System Monitor (an app, which the mirror renders)
rather than a terminal command (which it does not).

**Real, small, already known:** about 9 KB of free internal does not come back
after playback — consistent with the I2S ring (3×900×4 = 10,800 B) allocated on
first open and kept. Current free after playback ≈ 65 KB against the 65,536-byte
SSH admission floor, so a session started straight after playback is refused
(entry 51's behaviour, new direction).

**Running build:** app 2,801,216 B, sha256
`d9a879d1a8da9c8eb8f890c9768a72ec474e3e8f2021f0d8be193ecfcf5cbeab` — the same
image entry 57 passed. Module 38,029 B text + 9,520 B data, `linked_host`
`0x3c24d600`, bases `inst=0x42aa0000 data=0x3cca0000`. Both formats re-confirmed
playing after the reflash. Restore point:
`~/twatch-backup/working-2026-12-04-postmeasure.bin`
(sha256 `3bcdc10f1ca2cbadc0a00823a4cd4568c9aff7cc660a38ca6b48fc41dd38ba7c`),
all four regions verified byte-for-byte against the tree.

## NEXT: volume / level matching

The operator's stated next subject. DAC sits at its own `50% / -18.00 dB`, the
speaker path applies no such attenuation, so outputs are not level-matched and
Mute/25/50/75/Max governs neither in OTG host mode.

The reference already argues one way: USB-006 measured the DAC's own volume as
refusing SET_CUR on MUTE and not sounding like its reading on headphones; AUD-001
measured sample scaling as exact and named linear-in-dB with 50 % at −18.00 dB as
what the shared control already implements. So **hold the DAC at unity and let
the shared control scale samples**, and verify at the DAC's line output rather
than by ear.

Then, smaller: `.m3u` playlists; a decode-margin timer in the module (blob
rebuild only); the "no playable audio" line is now only reachable on WAV/image
folders.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address, so after any rebuild diff `g_modhost_ptr` (new ELF) against
  the blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- Defaults point at `$(PORT)/build`, which does not exist. Pass
  `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- `mp3dec_decode_frame()` has a **16,592-byte stack frame**; the play task stack
  is 24,576 for that reason. Measure any new decoder with `-fstack-usage` — an
  overflow here reboots the watch with no message.
- Toolchain `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set `IDF_PATH`,
  `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH`, then `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, all still live

- USB mirror renders the **app UI** but not multi-line Terminal output. Use System
  Monitor for heap figures, SSH for tables — but never for a memory measurement.
- Some terminal commands hang the shell with no output; Ctrl+C recovers.
- A warm reset sometimes leaves the SD unmounted — Music then shows `(no card)`.
  Reset again across a full boot.
- The terminal loses focus easily after a window closes; type a character and
  check it echoes before sending a command.

## 2026-12-04: entry 57 — entry 56 PASSED on the glass

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `faedf9f` (entry 57); fork
`dcf812f`. No code changed and nothing was flashed this cycle — the watch runs
entry 56's images unmodified.

**Operator: *"sounds perfect. pass"*** MP3 plays from the Music browser beside
FLAC, through the one module, with the transport and folder walk unchanged. The
word "sounds" is the audio check by ear that the counters could not give.

**Not covered by that sentence** (still open, not passed):
- the ~30 KB internal RAM transient on a track change (low-water 27 KB)
- the decode margin at 320 kbps (the audio clock is I2S-paced, so it cannot
  measure headroom — only that realtime is sustained)

**Running build:** desktop 2,801,216 B in `ota_0`, slot B 3,133,008 B in `ota_1`.
Module 38,029 B text + 9,520 B constants at `0xC00000`/`0xE00000`, linked for
`inst=0x42aa0000 data=0x3cca0000 host=0x3c24d600`. Restore point:
`~/twatch-backup/working-2026-12-04-mp3.bin`
(sha256 `254017a4beb22c3916394a0f79516b3c8e51dd3aa356424970b84f01d0475c6b`).

**THE MUSIC LINE IS FUNCTIONALLY COMPLETE FOR THIS CARD.** 999 files, 76 folders,
both formats, browse and play.

## What is next, in the order the log argues for

1. **The internal RAM transient** (memory cycle, not music). ~30 KB taken during
   a track change; candidates narrowed to the stream re-open and the task
   stop/start in `play()`. Method: heap trace with the record buffer in PSRAM and
   `addr2line` against the linked ELF — exactly how entry 46 named
   `CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL`. Do this before stacking anything on
   the player, since the low-water dips below the 65,536 SSH admission floor.
2. **The operator's stated next subject: volume.** The DAC applies its own
   `50% / -18.00 dB`, the speaker path does not, so the outputs are not
   level-matched and Mute/25/50/75/Max governs neither in OTG host mode. Reference
   already says: the DAC's own volume control is not usable on headphones
   (USB-006) and sample scaling measured exact (AUD-001) — evidence for holding
   the DAC at unity and scaling samples.
3. Decode-margin timer inside the module (small, blob rebuild only).
4. `.m3u` playlists — matters more now that a folder of 105 shuffled singles
   plays but not in an authored order.

## Ground rules that keep costing cycles

- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address, so after any rebuild diff `g_modhost_ptr` (new ELF) against
  the blob's `linked_host` (header bytes 40..52). Both must be checked.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- `read_modaddr.py` and `make flac` default to `$(PORT)/build`, which does not
  exist. Pass `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.
- `mp3dec_decode_frame()` has a **16,592-byte stack frame**; the play task stack
  is 24,576 for that reason. Measure any new decoder's frame with
  `-fstack-usage` before trusting it — an overflow here reboots the watch with
  no message.
- The toolchain's `export.sh` fails on a missing `riscv32-esp-elf-gdb`; set
  `IDF_PATH`, `IDF_PYTHON_ENV_PATH`, `IDF_TOOLS_PATH` and put
  `~/.espressif/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin` on
  `PATH` by hand, then use `ninja -C build-desktop` / `build-slotb`.

## Instrument faults, both still live

- **The USB mirror renders the app UI but not multi-line Terminal output.** Use
  System Monitor for heap figures (it is an app) and SSH for tables.
- **The terminal blocks on some commands.** `mem heap` leaves the shell
  unresponsive with no output; Ctrl+C recovers. Assume any table command may
  hang and have Ctrl+C ready.
- A warm reset (`esptool read_flash`) sometimes leaves the SD card unmounted —
  Music then shows `(no card)`. Reset again across the full boot.

## 2026-12-04: entry 56 — MP3 plays beside FLAC (operator verdict OWED)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `7443f7e` (entry 56); fork
`dcf812f`. Both slots flashed and read back identical; module rebuilt, flashed
and read back identical; `otadata` erased; board on `ota_0`.

**Operator has NOT tested.** Walk: Music → `Various` → play any track → `>` a
few times → `Artists` → `Pink Floyd` → `1979 - The Wall` → play a FLAC (that is
the regression, since the handle layout changed under it).

**Running build:** desktop 2,801,216 B in `ota_0`, slot B 3,133,008 B in `ota_1`.
Module 38,029 B text + 9,520 B constants at `0xC00000`/`0xE00000`, linked for
`inst=0x42aa0000 data=0x3cca0000 host=0x3c24d600`. Restore point:
`~/twatch-backup/working-2026-12-04-mp3.bin`
(sha256 `254017a4beb22c3916394a0f79516b3c8e51dd3aa356424970b84f01d0475c6b`).

**How it works:** the module sniffs the container (`fLaC` / `ID3` / 0xFF sync),
so `modcall_t` is unchanged. MP3 (minimp3, CC0) expands its int16 output to int32
in place, backwards, so the player's loop is identical for both formats. ID3v2
tags are counted out, not buffered (tags run to 215 KB against a 16 KB window).

**THE TRAP: `mp3dec_decode_frame()` has a 16,592-byte stack frame** on this
toolchain (`-fstack-usage`), and the play task had 8,192 — starting an MP3
**rebooted the watch with no message**. Now `MODFLAC_STACK` is 24,576, in PSRAM.
Any future decoder needs its stack frame measured before it is trusted.

**REMOVED:** the per-track `/sd/modflac.txt` write (`dump_state`). It was a FATFS
write per track and redundant since entry 52.

**OPEN — THE INTERNAL RAM TRANSIENT IS NOT FIXED AND NOT ATTRIBUTED.** Removing
`dump_state` did **not** fix it. Fresh-boot System Monitor readings: 74 KB free /
68 KB min-free; browsing a 105-file folder unchanged (listing is in PSRAM);
one MP3 playing 66/60 (the 8,192-byte state block); **four track changes → 65/27**.
So ~30 KB of internal RAM is taken transiently in the stop/start path. Steady
state is healthy; the low-water passes below the 65,536 SSH floor momentarily.
Next step is a heap trace around `play()` (the entry-46 method), not another
subsystem switch.

**MEASUREMENT NOTE — the audio clock cannot measure decode speed.** Elapsed time
is frames/rate and frames are I2S-paced, so it tracks wall time whether or not
the decoder has headroom. This cycle established only that 320 kbps and 48 kHz
streams sustain realtime. A real figure needs a decode-only timer inside the
module.

**Ground rules that keep costing cycles:**
- `check_addr_fresh.py` compares **image size only**. The loader also compares the
  API-table address, so after any rebuild diff `g_modhost_ptr` (new ELF) against
  the blob's `linked_host` (header bytes 40..52). Both were checked this cycle.
- Any app-size change forces: flash app → `read_modaddr.py` → `make flac` → flash
  module. Every UI-string edit changes the size. **Batch edits before building.**
- `read_modaddr.py` and `make flac` default to `$(PORT)/build`, which does not
  exist. Pass `--app-bin ../build-desktop/tinydesk.bin` and
  `APP_ELF=.../build-desktop/tinydesk.elf APP_BIN=.../build-desktop/tinydesk.bin`.

**INSTRUMENT FAULT (unchanged):** the USB mirror renders the app UI fine but not
multi-line command output from the Terminal. Use System Monitor for heap figures
(it is an app, so the mirror renders it) and SSH for tables.

## 2026-12-04: entry 55 — entry 54 PASSED on the glass

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `70f83c4` (entry 55); fork
`a539788`. No code changed and nothing was flashed this cycle — the watch runs
entry 54's images unmodified.

**Operator: *"perfect. pass."*** The Music folder browser works as a wearer meets
it: Start menu → Music, folders descend and climb, a FLAC in an album folder
plays. Entry 54's mirror-based readings and the operator's verdict now agree from
two directions.

**Not covered by that sentence** (so still owed, not passed): auto-advance was
exercised by the agent only; `Various` and its "no FLAC here" line were not named;
no MP3 played because none can — 640 of 999 files on this card are MP3.

**Running build:** desktop 2,801,376 B in `ota_0`, slot B 3,133,168 B in `ota_1`,
FLAC blob at `0xC00000`/`0xE00000` linked for `inst=0x42aa0000 data=0x3cca0000
host=0x3c24d688`. Restore point:
`~/twatch-backup/working-2026-12-04-musicbrowse.bin`
(sha256 `50b30631b063689a1793a3c1d7cf17f4f6254a5bda8f3f8819de634f9aa2aabb`).

**NEXT: MP3 — the only remaining gap in the music line.** The browser reaches 76
folders and can fill 359 of them. Decided shape: minimp3 (CC0, single header, no
allocation, MPEG1/2/2.5 layer III) in the same `modules` blob beside micro-flac,
selected by a format field on `modcall_t`, decoder state in PSRAM (a 16 KB
internal block would starve the SSH floor). The format is admitted in exactly one
place — `name_is_flac()` in `music_player.c` — which is where a second extension
belongs. **Decode rate at 320 kbps is UNMEASURED** and is the number that could
change the plan; time it before deciding whether the write loop needs anything.

**Still owed from entry 54, both instrument limits:** the desktop's own `mem heap`
after `.dram0.bss` grew 2,432 bytes (the USB mirror will not render multi-line
command output; use SSH, and read before the session exists). The by-ear audio
check is now partly answered — the operator heard the music to pass it.

## 2026-12-04: entry 54 — Music browses the card as a folder tree

**Fork `a539788`.** Both slots flashed and read back identical, `otadata` erased,
board on `ota_0`.

**The Music window walks folders now.** It was one flat directory of 256 `.flac`
names, so this card's 999 files across 76 folders showed only the two test tones.
Now: folders + FLAC, folders first, natural sort (`Disc 10` after `Disc 9`),
Enter descends/plays, Up climbs (hidden and inert at the root), playing row
matched by path, finished track auto-advances to the next file in the folder.

**Verified on the glass** (USB mirror): `/sd/media/audio` root; 18 artists in
order; Pink Floyd's 14 albums 1967→1994; The Wall's 26 tracks 01→26 with the path
line reading `../Pink Floyd/1979 - The Wall`; play with a live clock; the 8-second
tone finished and tone1000 started by itself; Stop → idle; Up reselected the
folder just left (proved by scrolling out of row 18 of 18).

**Empty folders say why:** `no FLAC here (105 other files)` / `empty folder`.
`Various` is 105 MP3s and `TMBG - Flood` is 19 — both were silent-empty before.

**THE MODULE LESSON — `check_addr_fresh.py` IS NOT ENOUGH.** The two mmap bases
did **not** move (`inst=0x42aa0000 data=0x3cca0000` before and after), so the
freshness check PASSED, but the API-table address moved with the rebuild:
`linked_host` 0x3c24d548 → 0x3c24d688. The loader compares that too, so the blob
would have been refused. **After any app rebuild, diff `g_modhost_ptr` from the
new ELF against the blob's `linked_host` (bytes 40..52 of the header), not just
the size.** Rebuilt → 440 Hz tone 352,800 frames, 0 errors, handle `464c4143`.

**Cost paid:** `+2,432` bytes of `.dram0.bss` (41,984 → 44,416) for the bigger
path buffers. Measured `tinydesk` stack 2,724 never-touched with the deepest
folder open — above the 2,048 floor.

**INSTRUMENT FAULT, new and different from entries 37/51:** the USB mirror stops
rendering multi-line command output. `mem heap` leaves the Terminal blank no
matter the window size, and single-line `ssh status` stopped rendering too after
the first session. The mirror still renders the *app UI* fine, which is why the
browse verification worked. For tables: start SSH, read, close — and read the
heap BEFORE the session exists, or redirect to a card file and `cat` it over SSH
(attempted; the redirect produced an empty file, so it is unproven).

## 2026-12-03: entry 53 — audio follows the USB-C DAC (PASSED on the glass)

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `0444a2d` (entry 53); fork
`5b697f2`. Flashed both slots, verified, board on `ota_0`.

**Operator: *"pass. everything works perfect. i can plug and unplug the dac during
playback and the audio switches perfectly now."*** Both directions of the rule:
DAC in → speaker silent, audio on the DAC. DAC out → speaker returns.

**What was missing:** the DAC path was never broken — `uac2` worked since entry 17
— but nothing fed it. `sound_stream_write_stereo_wait()` wrote to I2S
unconditionally. Now `dac_route(rate)` decides **per write**, not at stream open,
which is why mid-song plug/pull works with no state to unwind. While routed,
nothing goes to I2S so the amp's ring drains and the speaker goes quiet.

**The rate is the admission test** — DAC offers 8000/16000/32000/44100/48000/96000.
Music + Pokemon Mini (44100) and Tamagotchi (16000) can route; **Game Boy (43691)
and NES (44172) cannot** and stay on the speaker rather than being silently
resampled into a pitch change. Routing those is a separate decision.

**Also:** `s_stream_rate` remembered at open; `moddata.at` app size → 2798944.
Module bases were **re-read and had NOT moved**, so no module rebuild was needed —
the rule is a check, not a reflex. `check_addr_fresh.py` passes.

**Speaker path verified separately** (fallback must be tested to be a fallback):
440 Hz tone audible with no DAC, 352,800 frames, 0 errors.

**OPEN:** DAC volume is `50% / -18.00 dB` and attenuates samples; the speaker path
does not. Outputs are **not level-matched**, and Mute/25/50/75/Max governs neither.
Options: drive `uac2 set vol` from the shared volume control, or hold DAC at unity.

**Not exercised:** reconnect under full-ring load (USB-003 — a jack change is a USB
disconnect). Pulled/replaced during playback worked; a deliberate re-enumeration
mid-stream was not provoked.

**Recovery note:** in OTG host mode there is **no USB console** — only telnet (23).
Switch to "Normal: PC" in Settings → USB to get the USB mirror back.

## 2026-12-03: entry 52 — module bases refreshed; MUSIC PLAYS

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `b8b5476` (entry 52); fork
`79f365d`. Desktop up, music working, operator confirmed audible.

**The bug was the `moddata.at` staleness every entry since 46 flagged as owed.**
The flashed FLAC blob was linked for `inst 42ae0000 / data 3cce0000` against a live
`0x42aa0000 / 0x3cca0000`. The loader refused it, exactly as MOD-002 designed:

```
module linked for inst 42ae0000 data 3cce0000 host 3c2820e8,
live 42aa0000 3cca0000 3c24d548 -- rebuild it: make modaddr && make flac
```

**`music: playing` IS NOT PROOF.** The shell command prints it *before* the decode
task runs, so a refused module still says "playing". Only bare **`music`** (no
args) reports `state error/playing/done` plus the real reason. I reported
"music plays" earlier this session on the strength of that line — it was wrong.

**Fixed and verified:** `read_modaddr.py` re-read the pair off the board's storage
(`/root/modaddr.txt`), `moddata.at` rewritten, module rebuilt (26,725 B text +
1,976 B rodata), flashed to `0xC00000` and `0xE00000`, both read back identical.
440 Hz tone: 352,800 frames, 0 errors. 5:58 track: 658,944 frames, 0 errors,
**operator heard it**.

**TOOLING TRAP:** `make flac` and `read_modaddr.py` default the app image to
`$(PORT)/build/`, which the asymmetric split made non-existent. Pass
`APP_ELF`/`APP_BIN` = `build-desktop/tinydesk.*` (and `--app-bin` for the reader),
or `addrcheck` fails with "build the app first" on a fully built tree.

**Standing rule:** any change to app image SIZE moves both module bases → owes
`make modaddr` + module rebuild + reflash of both regions. Size usually does NOT
change, which is how this went stale silently. `check_addr_fresh.py` is the guard
and it passes now — keep it passing.

**Not tested:** the on-glass Music app/picker after the rebuild (fix verified from
the shell only).

## 2026-12-03: entry 51 — use SSH for diagnostics, not the USB mirror

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `e17e361` (entry 51); fork
`37d37ab`. Watch running, SSH up, desktop on `ota_0`.

**`tools/watch-ssh.py` — use this to read tables off the board.**

```sh
tools/watch-ssh.py --ping                    # is the slot free?
tools/watch-ssh.py 'mem tasks' 'bt status'   # several cmds, one connection
```

The USB mirror is 40x26 and scrolls tables away; SSH returns plain unwrapped text.
That limitation cost cycles (entry 37 and every `py -c` workaround since).

**Four traps, all in the tool's docstring:**
- **One channel per connection.** A second `exec_command()` fails
  `Secsh channel 1 open FAILED: Administratively prohibited` + EOFError. Looks
  like auth/firewall; it isn't. One shell channel, many commands.
- **`invoke_shell()` with NO pty.** With a pty you get an ANSI repaint of the
  desktop's Terminal, not output — that reads as a hang.
- **No pipes.** `mem heap | head` fails `tdsh: open '-4'`. Redirect to a file.
- **One client at a time** (SSH-003). I hung the slot with unclosed connections
  this session and the operator had to reboot. The tool closes in `finally`.

**THE COST — govern how you use it:**

```
                 free   largest   min-free
USB shell      78,303    31,744     72,519
SSH session    28,815     8,192      4,939
```

~49 KB of internal RAM and it collapses the largest free block to 8 KiB. Use it
to read a table, then close it. **Not started at boot** (`ssh.autostart = 0`) —
after any reboot it must be started from the glass or over telnet first.

**Telnet (23) is not an alternative interface:** it logs in but hands you the
desktop's Terminal window, so keystrokes go through the desktop's escape parser
(a typed `ssh start` was swallowed once). Needs an ANSI-stripping client.

## 2026-12-03: entry 50 — BLE and WiFi coexist under a 2 MiB transfer

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `4ef4059` (entry 50); fork
`b498e16`. No firmware changed or flashed.

**RESULT: both radios run together, neither drops.** Xbox controller paired into
the controller slot (`78:86:2E:BB:45:79`, -36 dBm); WiFi associated (10.10.0.18);
SSH server up. Then, with both up:

- 2 MiB **upload** at 39.8 KiB/s, md5 verified
- 2 MiB **download** at 98.2 KiB/s, md5 verified, byte-identical
- controller **still live after**: report counter 36 → **191** on operator button
  presses. That distinction matters — 36 is the connection-setup count and would
  not move if reports stopped.

**Speeds beat SSH-001 (28.9 / 74.0 KiB/s) but do not lean on it** — different AP,
different day. What it proves is that BLE input does not degrade the transfer.

**THE WARNING: internal min-free fell to 20,199** during transfer (`free 58151`),
against 78,327 at SSH start-up and the 65,536 floor. The admission check runs once,
before the server's task exists; it is a start-up gate, not a session guarantee.
`ssh status` also read `Internal RAM free: 58907` with both radios up.

**Command facts that cost a round each:** `wificonnect` takes a SAVED SSID and
rejects an inline password — provisioning is `wifiadd <ssid> <password>`. And a
password typed at the shell **is echoed to the panel**, so it lands in any capture.

**Board left clean:** test payload removed from the card, `/tmp` emptied and
verified, controller + WiFi still connected, no build or flash.

**Not tested:** BLE under WiFi at the ~409 KB/s ceiling (NET-001), a reconnect
during transfer, or the BLE UART console streaming while transferring.

## 2026-12-03: entry 49 — cold-boot panel test RAN; fault not reachable by power cycle

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `c940715` (entry 49); fork
`b498e16`. No firmware changed or flashed. Board left on the desktop, `ota_0`.

**RESULT: a real power cycle into slot B gives a working panel.** Operator held
the power key to power off, pressed again; slot B came back with its menu drawn.
Stage trail confirms independently: stage 10 (MENU) at 1,946 ms.

**Why the first attempt proved nothing:** `slotb_confirm()` runs only after an app
starts (`slotb.c:648`). Powering off while still in the picker leaves the slot
unconfirmed, the bootloader marks it ABORTED and falls back to the desktop — which
is what `otadata` showed (one VALID, one ABORTED). **Correct protocol: start a
cartridge first, then power cycle.** After that both entries read VALID.

**Why the panel works despite the code order:** `panel_init()` sends the whole
CO5300 init table from `display_init()`, *before* `slotb_peripherals()` raises
ALDO2/P07. An unpowered CO5300 would ignore it and come up with no correct
picture. It shows one, so the panel HAD power at init — the expander kept its P07
latch and the rail was back before the table went out.

**INFERRED, NOT MEASURED:** the step "ALDO2 returns at power-up / expander is not
depowered with the SoC". Nothing read PMU power-on defaults or expander CONFIG0
across the transition.

**So:** entry 33's "luck" framing overstates the risk — a wearer cannot reach the
fault by turning the watch off and on. The ordering is still worth fixing as
**robustness**, not as a bug fix (battery-disconnect would still init an unpowered
panel). Nothing fails today because of it.

**Instrument facts to reuse:**
- `esp_ota_select_entry_t` is **32 bytes/sector**: `ota_seq`(4) + `seq_label[20]`
  + `ota_state`(4 at offset 24) + `crc`(4). Not 80.
- `esptool ... --after no_reset` silences the USB mirror until a hard reset
  (TOL-006) — looks like a dead watch. Happened twice this cycle.
- Read `otadata` before trusting which slot booted.

**If the mechanism is ever wanted:** read XL9555 CONFIG0/OUTPUT0 at slot B start,
before `board_display_power_on()` runs. P07 still configured as output ⇒ latch
survived.

## 2026-12-03: entry 48 — the IRAM alias measured; 98% is load-bearing

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `19576b5` (entry 48); fork
`b498e16`. Nothing built or flashed — this cycle read two ELFs and their maps.
Watch still runs entry 47's reverted build.

**The 1:1 cost is proven, not assumed.** `.iram0.text` 113,915 + vectors 1,027 +
end 257 = 115,199; `.dram0.dummy` = 115,200. `_heap_start` = `dram0_0_seg` origin
+ `.data` + `.bss` + that dummy. Both personalities have **identical** IRAM
(`_iram_text_start` 0x40378404 → `_iram_text_end` 0x40394200) because emulator
code is flash-resident; their `_heap_start` differs by exactly the `.bss`+`.data`
difference (50,152 = 49,768 + 384). So **1 byte of `IRAM_ATTR` = 1 byte of data
RAM.** 115,200 / 0x53700 = 33.7%, so "a third of the DRAM segment" was right.

**What's in it — all required:** `spi_master` 3,416 (flash ops with cache off);
BT `lld_con/scan/adv` 8,732 (radio ISR timing); `phy_reg` 2,771; `esp_flash_api`
2,761 (same cache-off reason); `xtensa_vectors` 1,506; USB `hcd_dwc` 1,305;
`spi_bus_lock` 1,109; `cpu_start` 1,006; newlib `locks` 923. Plus WiFi packet
processing, FreeRTOS, TLSF, ringbuf.

**Only disposable slice: 2,220 B of RMT** (`rmt_tx` 1,791 + `rmt_encoder` 429),
pulled in *solely* by MicroPython's `td_py_hw_esp.c.obj`. Port never calls RMT.
MicroPython also drags in Wiznet — flash only, 0 IRAM.

**NOT established:** 2,220 is read off the IRAM section, not measured as a heap
delta. The ratio is proven; that specific saving is not.

**Conclusion — the last big lever is also a dead end.** Same shape as entry 47:
looks reclaimable, is the price of correctness. Memory line is now complete:
every large item named, every apparent lever tested.

**If RMT is ever removed:** one cycle, edit the bindings, rebuild both, flash,
read `mem heap` against 78,459 / 72,519 — and note it moves both module bases,
so `make modaddr` + module reflash is owed.

## 2026-12-03: entry 47 — the reserve is NOT a lever; halving it measured and reverted

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `e864ba4` (entry 47); fork
`b498e16`. Watch runs the reverted build (sizes identical to entry 44's, so no
module rebuild owed).

**Do not try to reclaim `CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL` again.** Halving
32,768 -> 16,384 was built, flashed and booted. Result, against 32,768:

```
            total    used    free   min-free
32768      305951  226728   79223      72527
16384      289879  211092   78787      62659
```

Free went **down** 436 B; the reported total fell by almost exactly the 16,384
removed; **min-free fell 9,868 to 62,659 — below the 65,536 SSH floor.** The
reserved bytes do not return to the general pool when the figure shrinks. Entry
46's "reclaimable" claim was reasoning from the mechanism, not measurement.

**Reverted and verified:** both files back at 32,768, rebuilt, both slots flashed
and read back identical, `otadata` erased, board reports `free 78459 / min-free
72519 / largest 31744` (pre-experiment was 72,527). `/root/modaddr.txt` still
`inst=0x42aa0000 data=0x3cca0000`; `music` plays.

**Correction to entry 46: there are TWO 32,768 regions, not one.**
- `0x3fcbb380` — the reserve; this is the one the setting controls (halved when
  the setting did, pointer-identical across the change).
- `0x3fcf0000` — 32,768 B, 32,032 free, **did not move**. Identity NOT
  established. Entry 41 called this the reserve; that attribution is now
  contradicted. Untouched memory, not a fault.

**Backup taken before the experiment:**
`~/twatch-backup/working-2026-12-03-1920-pre-reserve.bin`, sha256
`da845d83...7eada`, verified against the chip and against both build files.

**Memory line is closed, both outcomes recorded:** tasks clear the 2,048 floor
(44, passed on glass 45); heap low-water is MicroPython's init, not card reads
(44); the 32 KiB is named (46); reclaiming it is a measured dead end (47).

## 2026-12-03T19:41: full 16 MiB backup taken before the reserve change

**`~/twatch-backup/working-2026-12-03-1920-pre-reserve.bin`**, 16,777,216 B,
sha256 `da845d830c2c6d415f3e6293434517e50db68ceab30c0522f1304bff9567eada`
(hash also saved beside it as `.sha256`).

Taken with `scripts/watch-backup.sh`, which reads then verifies against the chip
with the board held in the bootloader, so NVS writes cannot invalidate it.
**Verify: `-- verify OK (digest matched)`.**

Independently checked beyond the script's own verify:

- size is exactly 16,777,216 B
- the partition table decodes and matches `partitions.csv` (nvs, phy_init,
  ota_0, ota_1, coredump, otadata, storage, modules, moddata)
- `ota_0` region (`0x20000`, 2,798,752 B) **byte-identical** to
  `build-desktop/tinydesk.bin`
- `ota_1` region (`0x400000`, 3,130,384 B) **byte-identical** to
  `build-slotb/tinydesk.bin`

So a restore returns exactly the entry 44/46 build on both personalities.

## 2026-12-03: entry 46 — the 32 KiB is `CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL`

**NAMED, AND IT IS NOT A LEAK.** Escapement `main` `2b3b849`; fork unchanged at
`e4bfbe9`. Nothing committed to the fork this cycle — diagnostic code was reverted.

**The chain, from a heap trace:** `main_task` (`components/freertos/app_startup.c:176`)
→ `esp_psram_extram_reserve_dma_pool(CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL)`
→ `heap_caps_malloc(32768, MALLOC_CAP_DMA|MALLOC_CAP_INTERNAL)`
(`components/esp_psram/esp_psram.c:406`) → `heap_caps_add_region_with_caps`.

**This reconciles entries 41 and 44.** The pool is allocated OUT OF the main
internal heap (so it shows there as a *used* 32,768 block — what entry 44 saw)
and re-registered as its own region (what entry 41 saw at `0x3fcf0000`). Same
mechanism, two halves.

**Also named:** the 9,356-byte block is the BT controller's pool
(`malloc_internal_wrapper`, `bt.c:690`) — the block that vanishes with
`bt.enable = 0`.

**IT HAS NEVER BEEN USED:** region `min_free` == `free` == 32,032. So lowering
`CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL` returns up to 32,768 bytes to general
internal heap. **That is an operator decision** — it's a safety knob, not waste.

**Method worth reusing:** `mem blocks` (sizes) + `mem tasks` (stack homes) shows
whether a block is a task; then `CONFIG_HEAP_TRACING_STANDALONE` with a
PSRAM-backed record buffer started from a **C constructor** (covers the whole
boot, not just post-`app_main`), then `addr2line` the PCs against the ELF.

**Board state:** restored to entry 44's build. Diagnostic build reverted because
any image-size change moves both module mmap bases. Rebuilt size `0x2ab4a0`
(2,798,752) — same as entry 44 — and `/root/modaddr.txt` still reads
`inst=0x42aa0000 data=0x3cca0000`; `music` still plays. `ota_0` rewritten and
read back identical; `ota_1` untouched, still entry 44's slot B.

**If you want the instrument kept:** `mem who` / `mem peek <hex>` / `mem trace`
were written and then reverted. Adding them changes the image size, so a module
rebuild (`make modaddr` + reflash `0x0C00000`/`0x0E00000`) must happen in the
same cycle.

## 2026-12-03: entry 45 — entry 44 PASSED on the glass; memory line closed

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `06d68b7` (entry 45); fork
`t-watch-ultra` `e4bfbe9`. **No test owed.**

**Operator: *"i played gbc. worked perfect."*** That closes entry 44's resize.
It was the half that could not be measured — slot B runs the app-touch callbacks
on `tdtouch` and has no shell. Reaching a cartridge means tapping the picker, so
the press path was exercised before the game even started. It also re-confirms
slot B boots the new `ota_1` and a cartridge runs under it.

**Not established:** no number. Slot B has no `mem tasks`, so the only figure is
the desktop's 2,432 of 4,608.

**The memory line is closed except one item.** Every port task clears the 2,048
floor; heap low-water is explained (MicroPython init 4,100 B, not the card read).
**Remaining: the 32,768-byte buffer at `0x3fcbb380`** — Bluetooth, WiFi, the SD
card and the panel bus are all excluded by measurement (entry 44). Next step is a
malloc trace recording return addresses above 16 KB.

**The watch runs entry 44's images unmodified:** `eae6af85` in `ota_0`,
`9e2833d1` in `ota_1`.

## 2026-12-03: entry 44 — memory line closed except one unnamed buffer

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `7c66fa3` (entry 44); fork
`t-watch-ultra` `e4bfbe9`. **FLASHED AND RUNNING — USER TEST OWED.**

**Built, flashed and verified this cycle:** desktop `eae6af85...` and slot B
`9e2833d1...`, both slots written, both read back byte-identical to their OWN
build, both confirmed to differ from each other, `otadata` erased and read back
all `0xFF`, desktop up on `ota_0`. Image sizes unchanged (2,798,752 /
3,130,384), so **no `make modaddr`, no module reflash owed**.

**The three answers:**

- **The 32,768 block is NOT Bluetooth.** Still present at `0x3fcbb380` with
  `bt.enable = 0`. Not a task stack (that address is in no task's home). Not
  WiFi (pools are 8+8 x 1,600 B, in the 1-2 KB bucket; still there with
  `network autowifi off` and no `wifi` task at all). Not the SD card (unchanged
  after `sd umount`). Not `spi_bus_initialize` (`max_transfer_sz` `0x40000+8`).
  It is an IDF component's early internal buffer. **Next step is a malloc trace
  that records the return address above 16 KB**, not another subsystem switch.
- **Min-free dip was NOT the card read.** Ladder on one fresh boot: `74195`
  before MicroPython, `70095` after `py -c "print(1)"`, and **the same 70095**
  after a 1 KiB read and after a 64 KiB read. The 4,100 bytes are MicroPython's
  own init. A fresh boot's 74,195 clears the 65,536 SSH floor.
- **`tdtouch` fixed: 3,072 -> 4,608.** Was 768 never-touched, 1,616 under the
  floor. Now reads **2,432**, inside by 384. Cost: internal free 80,019 ->
  78,599, min-free 68,559 (still above 65,536).

**All port tasks now clear the 2,048 floor:** tdsh 7,820, statusbar 4,068,
tdtouch 2,432, tdpaint 2,820, tdpwrkey 2,908, tinydesk 2,720, tdpusher 2,320,
bleuart 2,220.

**Instrument traps re-met this cycle:** slot B's USB mirror is dead whenever it
draws pixels (DSP-003) — read its stage trail at `0x1A000` instead (this boot:
`SLBS` stage 5 = SD, 1,576 ms). A coredump whose app SHA matches neither running
build is stale, not a panic. `grep`, `rm -f`, `log` and `modload` do not exist in
tdsh. `board set <key> <value>` is the supported writer for `board.conf`.

**Pre-existing tooling trap, reported not fixed:** `modules/moddata.at` records
`inst=0x42ae0000 data=0x3cce0000 app=3129296`; the board reports
`inst=0x42aa0000 data=0x3cca0000`. So `check_addr_fresh.py` refuses every module
link from this tree. Harmless to the running firmware (`music` plays, so the
flashed blob matches the live mapping). Refresh with `make modaddr` (board
booted) then reflash `0x0C00000` and `0x0E00000`.

**THE TEST OWED:** go through slot B into a cartridge and use the touch margins —
that is the resized task. `/etc/board.conf.bak` is still on the littlefs.

## 2026-12-03: entry 43 — shell stack PASSES; `tdtouch` was under its floor

**BOTH REPOS PUSHED AND CLEAN.** Escapement `main` `05cbd82` (entry 43); fork
`t-watch-ultra` `e1f36a6`. No firmware built or flashed this cycle; the watch
still runs entry 41's build (`ota status`: `0.4.0`, built Nov 27 21:50, `ota_0`).

**Entry 41's owed verdict is closed: PASS.** `tdsh` is 20,480 bytes and holds
**7,420 never-touched** after `py -c` listing a bucket and reading 64 KiB from
`/sd/media/tama/rom.bin`. That is 13,060 used against a 4,096 floor. The low-stack
warning cannot fire there. Deepest point is slightly deeper than entry 41's
12,660 — a new high-water, not a regression.

**Entry 41's seven, all still inside the 2,048 floor** (never-touched): tinydesk
2,720, statusbar 2,580, tdpaint 2,820, tdpwrkey 2,204, bleuart 2,220, tdpusher
2,320, tdsh 7,420.

**NEW: `tdtouch` (touch poll task, `main/touch.c:1274`) is at 768 never-touched
of a 3,072 stack** — 1,616 under the floor, and it was never in entry 41's seven.
Pre-existing (present in the first reading, before any probing). Not fixed; a fix
is a source change plus a build and a flash of both slots. Honest size from the
high-water is 2,304 used + 2,048 = 4,352.

**Heap:** free 80,019, largest 31,744, **min-free 63,991** (entry 41: 80,767 /
74,071). Current free still clears the 65,536 SSH floor; the LOW-WATER no longer
does. A 64 KiB MicroPython read is the plausible cause — lead, not finding, not
isolated against a smaller read.

**Tool defect found and fixed:** `tools/scrollread.py` opened `/dev/ttyACM0`,
which is the **TinyTang** on this workstation — two of my commands went into the
Tang's shell (`command not found`, nothing changed). It now imports
`watch-screen.py`'s by-id resolver and refuse-if-not-Espressif guard; `--port`
added. Fork `e1f36a6`. **Use `tools/watch-screen.py` or the fixed `scrollread.py`;
never a bare ttyACM path.**

**Method notes worth keeping** (both cost time this session):
- The USB mirror sends only CHANGED cells — a capture into a blank model is
  incomplete until something forces a full repaint.
- With the Terminal focused, Ctrl+L is eaten by the shell as clear-screen, not
  passed to the desktop. It emptied the window and looked like lost output.
- What worked: `mem tasks > /tmp/f`, then `py -c` printing just the fields
  wanted as one short line. `grep` and `rm -f` do not exist in tdsh.

## 2026-12-03: entry 42 — the port README corrected to two images

**BOTH REPOS ARE PUSHED AND CLEAN.** Escapement `main` at `074b6e1` (core-log
entry 42); fork `t-watch-ultra` at `4d5c712` (pushed to `aquasock/tinydesk`).
Documentation only — no source changed, nothing rebuilt, nothing flashed, so the
watch still runs entry 41's images.

**What was actually wrong in `ports/twatchultra/README.md`** (each verified
against the two linked ELFs, not against the entry that reported it):

- It said "the same app image is flashed into BOTH OTA slots". Entry 38 made them
  asymmetric. Now fixed, with the two build commands and the hand-written
  `0x400000` write, plus the warning that the old one-image flash silently puts a
  second desktop in `ota_1` and loses the emulators.
- Slot headroom was from a pre-2026-11-17 build. Measured now: desktop 2733 KiB
  used / 1235 KiB free, slot B 3057 KiB used / 911 KiB free. **Slot B is the
  larger image, so it is the real slot budget** — the reverse of what the old
  prose implied.
- `Maps` was missing from both the Start-menu entry list and the four-app table.
- Three places told a reader to type emulator commands. **They are not typeable on
  the watch in either personality**: the desktop has the shell and (since entry
  38) no `gb`/`nes`/`pm`/`tama`/`maps` command; slot B has the commands and no
  shell or console.
- Small: `/fs` is 4 MB not 9.9 MB; five touch hooks not four; the Tamagotchi has
  touch input and the IMU is driven (`main/imu.c` registers `imu`, links into
  both images), so neither belonged under Known gaps. LoRa and the microphone
  have no source file and remain undriven.

**This file's own "Open" list below is stale and predates entries 28–41.** Do not
work from it. Corrections, verified against the log: item 1 (verify entry 27's
Hold reveal) was passed in entry 28; item 2's duplicate card-side Tama `.tdlink`
was deleted in entry 31; item 3 `/root/Apps/pm.py` and item 20/21 remain as
stated; the volume item was NARROWED, not closed, in entry 30 — the Tamagotchi
moved onto the shared control, so what remains unproven for the NES and Pokemon
Mini is only that their own button reaches it. **Entry 41 is the authority**, and its
Next Steps are the live order of work.

**New item entry 42 adds:** because the emulator commands are unreachable, so are
the diagnostics behind them — `gb status`'s `te:` line, `pm status`, `tama
status`, and `nfc`/`gps`/`music` are all unobtainable on a watch running the
shipped images. Decide (shell in slot B, or an on-glass diagnostic surface)
before the next cycle needs one.

**Still owed from entry 41:** the operator's shell verdict — open a Terminal, run
something in `py` that touches the card, confirm no `W tdsh: local USB shell low
stack`; and the `bt.enable = 0` → `mem blocks` boot that would settle the
32,768-byte block. `/etc/board.conf.bak` is still on the littlefs.

## 2026-11-27: the 57 KB was not two buffers — and entry 39 over-trimmed the shell

**FLASHED, VERDICT OWED.** Fork `d7f17c9`. Operator needs to re-test the shell.

**The 57 KB was never one thing.** Of the two blocks (32,768 and 24,576), the
24,576 was the SHELL'S STACK — the thing entry 39 had just cut. `mem blocks`
reports sizes, not owners, which is why it wasn't recognised.

**Entry 39's shell trim was unsafe.** Running real MicroPython drove the shell to
12,660 bytes used of 16,384, leaving 3,724 — below the 4,096 tdsh warns under:

```
W tdsh: local USB shell low stack: minimum free=3324 bytes
```

The board said so itself. Now reversed.

**Rule now stated in `main/CMakeLists.txt`:** every task keeps ≥2,048 bytes
never-touched at its worst OBSERVED point; tasks running arbitrary code keep
≥4,096.

| task | now | free |
|---|---|---|
| tdsh | 20,480 | 7,820 |
| tinydesk | 6,144 | 2,704 |
| statusbar | 6,144 | 4,072 |
| tdpaint | 4,096 | 2,820 |
| tdpwrkey | 4,096 | 2,880 |
| bleuart | 3,072 | 2,208 |
| tdpusher | 3,072 | 2,324 |

`tdpwrkey` and `tdpusher` are now **above** upstream — applying the rule showed
upstream's own sizes left 1,864 and 1,808 free, both under the floor.

```
              entry 39    entry 41 (now)    pre-trim
free           89,963        80,767          74,172
min-free       83,267        74,071          57,307
```

6,595 bytes instead of 15,791 — but every task inside a stated margin, and
min-free still clears the 65,536 SSH floor.

**Still unattributed: the 32,768 block.** `bt status` says the radio took 44,288
bytes total, so Bluetooth is the strongest CANDIDATE — not a finding. The
decisive test (boot with `bt.enable = 0`, read `mem blocks`) was not run.

**Also found, untouched:** a separate region at `0x3fcf0000`, exactly 32,768 bytes,
**zero allocated** — that's `CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL`. A real knob,
but it exists to prevent a runtime allocation failure, so it was left alone.

`/etc/board.conf.bak` was created on the littlefs during preparation and can be
deleted.

## 2026-11-27: task stacks trimmed from measurement (entry 39)

**PASSED. Operator: "pass. gbc emu works perfect."** Entry 40 records the verdict.
Fork `d9b91be`. That report also closes entry 38's open item: reaching the GBC
emulator means the asymmetric slot B image booted AND Pusher A returned to the
desktop, so launch → emulator → return is now walked, not reasoned.

Re-read after the session: free 89,947, **min-free 83,251** — 16 bytes off the
pre-session reading, i.e. unchanged. Well above tdsh's 65,536 SSH floor, which
this port dipped below at 57,307 before the trim.

Precision note: this shows an emulator session does not put the heap back. It does
NOT prove each of the seven stacks has enough margin — a high-water mark only
records where a task has been.

Internal DRAM, read from `mem heap` on the board before and after:

```
              before      after      delta
free          74,172     89,963     +15,791
min-free      57,307     83,267     +25,960   <-- the important one
```

min-free is the low-water mark since boot and it used to dip BELOW the 65,536
bytes tdsh's SSH server refuses to start under. It no longer does.

| task | was | used | now |
|---|---|---|---|
| tdsh | 24,576 | 9,476 | 16,384 |
| tinydesk (UI) | 8,192 | 3,460 | 6,144 |
| statusbar | 8,192 | 3,568 | 6,144 |
| tdpaint | 4,096 | 1,276 | 3,072 |
| tdpwrkey | 3,072 | 1,208 | 2,048 |
| bleuart | 3,072 | 856 | 2,048 |
| tdpusher | 2,560 | 740 | 2,048 |

`tdsh` and `UI_TASK_STACK` sizes were overridden via `#ifndef` + a CMake define,
NOT edited: the first lives in the tdsh **submodule** (must never be pushed to),
the second in a file every other board in the fork shares.

**New tool: `tools/scrollread.py`** — models DECSTBM scroll regions and keeps
scrollback. This is what made `tools/watch-screen.py` show an EMPTY Terminal
window while the shell was working; do not conclude "the shell is wedged" from
that tool. Its missing scroll-region support is entry 37's recorded limitation.

**Gotcha that cost time:** `tools/watch-screen.py 2` sends a literal `2` as
keystrokes — the second argument is keys, not a duration. Call it with no args.

**Next lever, unattributed:** two internal blocks of 32,768 and 24,576 B (57 KB,
~25% of what the desktop holds). Consistent with the Wi-Fi dynamic RX pool plus a
32 KB peer, NOT proven — the histogram shows sizes, not owners. A `mem blocks`
reading from a boot that never initialised the radio would settle it.

**Stale coredump at 0x7E0000** from a build that no longer exists locally;
`espcoredump.py` refuses it on SHA mismatch. Not evidence either way.

## 2026-11-27: ASYMMETRIC OTA SLOTS — desktop and slot B are now two images

**FLASHED AND PASSED ON THE GLASS.** Operator: *"pass. emulators boot the same and
we are down to 72kb."* Fork committed and pushed at `50d5f54`; log entry 38 written.
Watch `80:45:6b:46:df:54`.

**Desktop internal SRAM free: 72 KB** (peak use 63 KB, PSRAM 7.6 MB free, 0
dropped frames), read off the desktop's own System Monitor after the verdict — not
just the operator's number.

The cycle is closed. Everything below is the detail that entry 38 compresses.

### Flashed state (verified, not assumed)

```
ota_0 0x20000   build-desktop/tinydesk.bin  2,798,752 B
                sha256 23f03b336ccc53128ef3419764c0de9707cb8003898338d6754b5664d76da8ad
ota_1 0x400000  build-slotb/tinydesk.bin    3,130,384 B
                sha256 45c362a2caa9edd38cd0abd7d6d831b49c28984ac80e6622ac0440d91cea06fb
```

Both read back from flash and `cmp`'d against their OWN build — byte-identical.
The two slots are confirmed to differ from each other, which is the point.
otadata erased (0x7F0000, all 0xFF read back), so `ota_0` is the default boot.
Backup taken BEFORE the flash: `~/twatch-backup/pre-asym-2026-11-27-2052.bin`,
16,777,216 B, sha256
`04aed5948b46842ef1e9da20a8fd839d31975f93c2d007dd94424a340fb3147c`.

**Desktop confirmed running** by `tools/watch-screen.py` in the FORK: taskbar reads
`[Start]  root  Offline` with a blank desktop. That is the split desktop image
booting from `ota_0`.

### Verified from the host

- `check_personality.py`: desktop has no `gb_/pm_/tama_/nes_/maps_` start symbols
  and a WEAK `board_startup_override`; slot B has all five and a STRONG one.
- Both images report app version `0.4.0`, so the new launcher version check passes.
- Desktop binary carries all four launcher labels and NO emulator command strings
  (`gb [start [rom]` absent); slot B carries both.
- Host suite 48/49 — only the long-standing `board_keys`/`lcd.boot_pattern`.

### NOT verified — needs a finger

RESOLVED: the operator ran the emulators and passed them (*"emulators boot the
same"*). The Start menu tap → slot B path works. What is still unwalked is the
REST of slot B's apps and Pusher A's return under this split, though both are
untouched code and the launch path that reaches them is proven.

If slot B fails to launch, the bootloader's rollback returns the watch to the
desktop on the next reset — but note the asymmetry: a rollback now lands on the
OTHER PERSONALITY, not the same one.

### Known residual risk in the source

`s_apps[]` in `slotb.c` and `slotb_app_descs[]` in `slotb_apps.h` are joined by
POSITION. A `_Static_assert` checks they are the same LENGTH, so adding an app to
one and not the other is a compile error. REORDERING one without the other is NOT
caught and would launch the wrong app or show the wrong label. Order is currently
gb, pm, tama, map in both.

Deliberately not fixed by a comment-only edit after the flash: `esp_app_desc`
embeds the build timestamp, so any rebuild needs a reflash of both slots to keep
the board matching its source.

## 2026-11-27: ASYMMETRIC OTA SLOTS — design notes (pre-flash)

**BUILT AND VERIFIED LOCALLY; NOT FLASHED, NOT SEEN ON THE GLASS.** No board was
attached (`/dev/ttyACM*` absent, only a SIPEED debugger). Operator's call, made
explicitly: asymmetric slots were the original plan, symmetric slots were only
scaffolding while slot B was being proven, and slot B is proven.

### What changed

One source tree, one shared `sdkconfig`, two build directories:

```sh
cd ports/twatchultra
python $IDF_PATH/tools/idf.py -B build-desktop -DTD_PERSONALITY=desktop build
python $IDF_PATH/tools/idf.py -B build-slotb   -DTD_PERSONALITY=slotb   build
python3 check_personality.py          # gate: reads both ELFs
```

| | bytes | `.dram0.bss` | `.dram0.data` |
|---|---|---|---|
| baseline (one image) | 3,129,504 | 91,648 | 26,988 |
| desktop | 2,798,752 | 41,984 | 26,588 |
| slot B | 3,130,384 | 91,752 | 26,972 |

**50,152 bytes of internal DRAM freed on the desktop** — more than the 35 KB
estimated, because the cores' `.data` and component-level statics went with the
`.bss`. Heap start moved `0x3fcc1170` → `0x3fcb4de0`.

Files: `main/slotb.h` (rewritten boundary doc), `main/slotbl.c` (new, desktop
half), `main/slotb_apps.h` (new, shared key table + inline NVS), `main/slotb.c`
(slot B half only), `main/CMakeLists.txt` (`TD_PERSONALITY`), `main/link_twatch.c`
(emulator registrations guarded), `check_personality.py` (new gate).

### Verified

- Both images build clean, no warnings from the new code.
- `check_personality.py`: desktop defines **no** `gb_/pm_/tama_/nes_/maps_` start
  symbols and its `board_startup_override` is **W**; slot B has all five and the
  override is **T**. All checks pass.
- Host suite 48/49 — only the long-standing `board_keys`/`lcd.boot_pattern`.
- `sdkconfig` is unchanged and shared (ESP-IDF keeps it at the project root, so
  the two builds physically cannot disagree).

### Behaviour change to test for

The desktop no longer has in-process emulator commands. `gb start`, `nes`,
`pm`/`tama do ...`, `maps`, `pmbench`, `gbcbench` are gone from the desktop
build; the Start menu launchers and `slotb play <key>` replace them. This is the
intent, but it is a real change and should be confirmed on the glass.

### Flash — BOTH SLOTS, DIFFERENT FILES NOW

```sh
# desktop -> ota_0, slot B -> ota_1. NOT the same file twice any more.
write_flash 0x20000 build-desktop/tinydesk.bin 0x400000 build-slotb/tinydesk.bin
# then read both back and cmp against their own build, then erase otadata 0x7F0000
```

`slotb_launch()` and `slotb` now compare the two slots' app-descriptor version
strings and REFUSE to switch on a mismatch, naming both versions. So a half-flash
produces a message rather than a reboot into a personality that cannot answer.

### Still owed

- Flash + cold boot into slot B, Pusher A back, desktop still draws. That is the
  acceptance test and it needs the operator.
- `ports/twatchultra/README.md` still describes the symmetric single-image design.
- Slot B was NOT trimmed: it is still desktop + emulators. That was deliberate
  (phase one removes only what the desktop does not need), and trimming it is the
  next cycle if the RAM there ever matters.
- `core-log.md` has no entry yet: the cycle has not reached a user verdict.

## 2026-11-27 resumption: TMAP v3 sketch found, then REVERTED on operator order

**The trees are clean at the entry-37 state.** Escapement `main` `eb44c31`, fork
`t-watch-ultra` `b775885`; `git diff` empty in both, no untracked files. Nothing
was built, flashed, or logged for the sketch below, so no log entry was written.

Earlier today (about 19:33, after `b775885`) a previous agent left **uncommitted,
never-built** work converting map tiles from RGB565 (v2) to 8bpp indexed (v3): fork
`maps.c`/`maps.h` (193+/205-), Escapement `tools/maps_tiles.py` (182+/36-) plus an
untracked `tests/test_maps_crc.c`. The fork's build dir was older than the edits.
The operator ordered it discarded -- *"revert back. I dont trust that agents work."*
-- and it was: both trees restored to `HEAD`, untracked test deleted.

What the sketch got wrong is kept because the next attempt will face the same
traps. Verified by reading and by running the shipped logic:

- `tools/maps_tiles.py` `closest_palette()` seeded `best_dist = 1`, so only an
  exact palette hit registered. Ten sample RGB565 colours mapped to index 0
  (black) except exact-grey `0x8410`. A generated tile would have been near-flat.
- The per-tile palette block was filled from the xterm 256-colour terminal palette
  (6 levels/channel + 24 greys), not from the tile's own colours, which entries
  36/37 required.
- Fork `compose_row()` packed 8-bit palette bytes as if 5/6/5 (`<<11`, `<<5`), so
  channels overflowed into each other.
- One shared `s_palette` served the whole 2x2 square while every file carried its
  own palette, so indices absent from the first tile read black elsewhere.
- The header-refusal path read `h.format` from an uninitialised `h`.
- `maps.h` declared `maps_xterm_palette*` / `maps_closest_xterm` extern with no
  definition in `main/` (dead, unreferenced).
- The host test passed 18/18 but re-declared the parser instead of including
  `maps.h`, so it could not catch firmware drift -- the "model written from
  intention tests the intention" trap this log records three times.

Discarded work is archived at `/tmp/escaperead/reverted/` (ephemeral):
`fork-maps-v3.patch`, `escapement-maps_tiles-v3.patch`,
`escapement-test_maps_crc-v3.c`. Ask the operator before restoring any of it.

Also confirmed: `core-syntax.md` line 317 still says "The active Tang-Phosphor log
began at entry 1" -- the wrong device, carried open since entry 29.

No board attached at resumption: only a SIPEED USB Debugger on the serial bus, no
`/dev/ttyACM*`.

## One line

**THE MAP LAUNCHER IS CALLED "Maps" AND THE OPERATOR PASSED IT** -- *"pass. looks
good"*. Entry 37. Fork `b775885` pushed, Escapement pushed, verified 16 MiB backup
of that exact build exists.

**THE START MENU APP TABLE IS EXACTLY FULL, AND THIS IS THE NEXT BLOCKER.** 27
built-in apps + Music + this port's four = 32, and `TD_MAX_APPS` is 32. Maps took
the last slot. `td_app_register()` returns -1 when full and nothing reports it, so
the next app added would simply not appear in the menu — indistinguishable from an
app that was never built. Registration now logs a refusal *and* the occupancy at
boot. **The two honest ways past it: raise `TD_MAX_APPS` in
`include/tinydesk/td_config.h` (4 bytes a slot) or retire an entry.** That is an
operator decision, not an implementation detail. Candidates for retirement have all
been unused on this board: Store, Remote Desktop, Software Update, MQTT.

**A tile is drawn at 1:1 and never scaled** (a tile's aspect is 1.25, the
framebuffer's 1.625 — drawing "at framebuffer size" stretches the map 30%). Four
tiles = 512 KB. A slide reads two tiles, not four.

**Pan range is measured: 96 px across, 48 down, against 256 px per arrow press.**
Panning frames; the arrows travel. A 3x3 square gives 512/768 px for 1.2 MB — same
code, bigger array.

**The agent's screen tool cannot read the Start menu.** It does not model DECSTBM
scroll regions, so anything below the fold renders as garbage — duplicated rows are
the tell. **Confirm menu content with the operator or with `strings` on the image**,
not with that tool. It also used to corrupt long SGR sequences (fixed this cycle,
and the fix broke bare `ESC 7`/`ESC 8` until that was handled too — both regressions
are recorded in the entry).

**Only the desktop route has been seen on the glass.** Slot B installs the same
touch hook via `slotb_run()`, so the Start-menu route for Maps is reasoned rather
than exercised.

**Latest shipped behaviour:** all three consoles pick their cartridge from the same
navigator. Game Boy and Pokemon Mini reveal Save/Load savestates on Hold. The
Tamagotchi also reveals Save/Load on Hold — into its own `tama.sav`, not a
savestate — with Save at the top of the left column and Load in the third. Its right
column reads Hold / blank / sound level / rate / Pause. The terminal cursor is not
painted.

**Still open from before:** the original "rom not found" (entries 11–12) is
closed on the operator's verdict, **not** on a demonstrated cause — the
successful run overwrote the record that would have said which fault it was.

**Known stale document:** `ports/twatchultra/README.md` still describes the
Tamagotchi's margins as `Pause, Save, Load, Speed, Sound` / `Hold, Shot, blank,
blank, Reset`. That is two layout cycles old. It is named as the next cycle in
entry 28; do not trust it until it is fixed.

## Standing invariants that cost a cycle each

- **A picker path needs a 256-byte buffer, and a short one fails SILENTLY.** `strncpy`
  caps and NUL-terminates, so an over-long path becomes a well-formed path to the
  wrong file, which reads as "no rom at ..." and gets blamed on the card. `tama.c`
  had 64 until entry 25 because its default path is only 22 characters — the default
  is exactly what hides the bug. `gb.c`, `pm.c` and `slotb.c` all use 256.
- **A touch consumer must not be welded to a shell command.** `tama_register_command()`
  registered Tama's consumer, and slot B never calls it because slot B has no shell —
  so the app would have run perfectly and been unpressable. The split is
  `*_install_touch_hook()` (gb, nes, pm, tama), called together in `slotb_run()`.
- **THE PICKER PAINTS LABEL OVERRIDES, AND `paint_margins()` CONSULTS OVERRIDES
  BEFORE THE APP TABLES.** So every slot `gbpick_run_cfg()` touched keeps the
  picker's word — PgUp, PgDn, the two arrows, Enter and Up — unless the app
  overwrites it. An app that overrides only the slots whose words change will come
  up wearing the picker's furniture. **`display_margins_set(DISPLAY_MARGINS_APP)`
  will NOT fix it either**: the picker already left the driver in APP mode, so the
  call returns on its own `mode == s_margin_mode` guard without painting. The
  per-slot or per-column writes are what repaint. This made the Tamagotchi look
  like it had no controls at all (entry 26).
- **An app that writes both columns in full every paint does not need a separate
  clear** — and clearing first costs an extra full-height paint per column and
  FLASHES the table's words for one frame. `paint_column_state()` overwrites every
  override by construction. The strip is the exception: only `display_margin_btn_label()`
  writes it, so it still has to be cleared explicitly on start and on stop.
- **A hidden word must be an explicit `" "`, never a `NULL`.** A `NULL` clears the
  override and falls back to the shared table — showing exactly the word being
  hidden. Both `gb.c` and `tama.c` depend on this for their Hold-reveal Save/Load.
- **A slot index is named in THREE independent places, and the host test is the
  only thing holding them together.** The label (`left_label_app()` / `right_label_app()`
  in `edges.h`), the action (`s_map` in `tama_ui.c`, or the emulator's own handler)
  and the painter (`paint_column_state()` / `pm_paint_state()`). Moving a button means
  moving all three plus `tests/test_tama_ui.c`'s slot indexes. `left_label_app()` is
  the SHARED app-mode table, not any one app's: Game Boy, Pokemon Mini and the picker
  each overwrite every left slot on entry, which is the only reason a change there
  cannot leak into them. Check that before editing it.
- **The Hold latch is drained ABOVE the pause branch, in both branches.** A paused
  guest produces no frames, and a pause is precisely when a player reaches for Save.
  A busy-only or idle-only drain leaves the held state unpainted for as long as the
  pause lasts (DSP-009, third application).
- **There is ONE cartridge picker, configured per console.** `pk_cfg_t` in
  `gbpick.h` holds what is console-specific (extensions, roots, title);
  `gbpick_run_cfg()` is the navigator. **Do not add a second picker or special-case
  inside it** — the whole point is that paging and touch cannot drift between
  consoles. `gbpick_run()` is a wrapper over `pk_gb`.
- **Pokemon Mini's control geometry is the Game Boy's, deliberately copied, not
  derived.** `PM_DPAD_*` and `PM_PAD_*` are absolute numbers matching `GB_*`;
  `s_pad_pos[2]` holds A and B. It fits because PM's picture is 192 rows against
  GB's 288, NOT because the glass differs. If you change either emulator's layout,
  decide whether the other follows — they are the same on purpose.
- **PM's margin words come from STATE, not a table.** `pm_paint_state()` is the one
  description of both columns in both held states; the old `PM_LEFT`/`PM_RIGHT` static
  tables are gone. Add a state there, not an override beside it.
- **PM's Hold gates C too.** C is a real `MINX_KEY_C` button and it is blanked AND
  inert while Hold is down — a blank button that fires is the phantom-button fault.
  The gate is the same `s_hold` the painter reads, so drawn and live cannot drift.
- **Both savestates have the same shape and the same trap.** Serviced by the GUEST
  task between frames, never the touch callback: a torn savestate is silent, where
  the same mistake with the panel panicked (DSP-009). **PokeMini's core leaves the
  ROM check to the caller** — `CheckSSFile` copies the stored path out and compares
  nothing, and `LoadSSFile` validates nothing — see **EXT-006**. gnuboy's has the
  same gap; see **EXT-005**.
- **PM's label table is NOT the Game Boy's.** PM has a real C button on
  `MINX_KEY_C`; GB has no C. Copying the labels would remove a working control.
- **Whole-picture pushes are TE-gated; NOTHING ELSE IS.** `display_picture_rows()`
  waits for one TE edge before its first band. **Do not add a second gate**, and in
  particular never gate `push_pixels_buf()` — that is per band, so a frame would wait
  up to a refresh eighteen times. The gate fails open at 20 ms by design: a frozen
  watch is worse than a torn frame. **If you see tearing again, read the `te:` line in
  `gb status` before theorising** — `timeout` climbing means the pin or ISR stopped
  delivering. LCD-015 has the contract (rising edge, drain before taking).
- **While an app owns the pixels, ONLY ITS BLIT TASK MAY PAINT.** `gb_blit_task`,
  `nes_blit_task`, `pm_blit_task`. A touch callback may record state and return.
  `display_margin_label()` paints synchronously on the caller's task and takes
  the SPI bus, so calling it from a touch callback asserts at
  `spi_master.c:1310` (`spi_device_release_bus`) because the blit task is mid
  polling-transaction and `spi_device_acquire_bus()`'s `ESP_ERR_INVALID_STATE` is
  unchecked. This is DSP-005 violated a third time — see **DSP-009**.
- **A dynamic label needs a latch drained in BOTH loop branches.** An idle or
  paused cartridge produces no frames; a running one always has a frame waiting
  and never reaches the idle branch. One branch only = a label that sits stale.
- **A control that SHARES A SLOT with another control branches on state, and the
  slot's hit test is collected unconditionally.** `gb_app_touch()` collects
  `save_pt`/`load_pt` before it knows whether Hold is down, then splits after the
  loop. The third left slot is the volume when idle and Load during a hold.
- **A model of the code is not the code.** The host simulation for entry 17 passed
  while the shipped line was wrong, because it was transcribed from what the code
  was SUPPOSED to do. For a handler whose inputs were rewired, grep each local for
  an assignment besides its declaration — mechanical, not behavioural.
- **A column repaint covers the glass, not just the framebuffer, and it is
  painted LATER than the app's own controls.** So repaint only the slots whose
  words changed: `display_margin_labels(col, texts, last_slot)` stops the window
  at `last_slot`'s bottom row. Repainting the full column and then redrawing the
  controls is correct and *visible* — a clip and a repaint on every press, which
  the operator reported. `_Static_assert`s in `gb.c` pin A, B and the d-pad below
  the word region.
- **The terminal cursor must not be painted.** `display_cursor_draw()` defaults
  off. The desktop shows and homes the cursor leaving a full-screen screen, so a
  cell-based driver would invert cell (0,0) into a solid white block — EXT-004.
  A real text caret is the INVERSION, never the U+2588 glyph.
- **The `0x1B000` failure record sector is LAST-WRITE-WINS.** If the "rom not
  found" symptom returns, read `tools/watch-slotbrec.py` BEFORE playing anything
  that works, or the evidence is gone.
- **Blanks are drawn but not live.** Safe today because `slotb_run()` claims the
  pixels before the picker appears, so `edge_press()` is unreachable. Any new
  owner of the glass must claim it.
- **No `display_fill()` in a redraw path** — it pushes the whole panel and the
  caller paints over it: a visible flash and double the panel time. See entry 13.
- **The picker's bands tile the framebuffer under a `_Static_assert`.** With the
  fill gone, an unclaimed row is a permanent stripe, not a blink.

## What changed, entries 8–27 (all pushed)

Read the entry, not this list, before trusting a claim.

- **Entry 8 (fork `8904b22`)**: the picker's `..  (back)` row is gone; the bar
  right of Enter is **"Up"**.
- **Entry 9 (fork `bbbbb9e`)**: `slotb_app_go(sel, direct)` owns every exit
  decision; `gb_last_error()` names the real reason a start refused.
- **Entry 10 (fork `d1f2bc0`)**: every margin slot drawn; Up at a console root
  returns to the console list with the current console highlighted.
- **Entry 11 (fork `e15e01b`)**: console screen had been borrowing `list_dir()`'s
  label array; fixed, plus the `0x1B000` failure record and its reader.
- **Entry 12 (fork `75e8a00`)**: the reader compared magic as bytes and rejected
  a good record; fixed.
- **Entry 13 (fork `8dff372`)**: the picker no longer paints a black frame before
  every repaint — a move repaints two rows plus the footer.
- **Entry 14 (fork `3a28bb6`, supersedes the crashing `f9fa9a6`)**: Mute/25/50/75/
  Max volume on the third left button of Game Boy, NES and Pokemon Mini; and the
  panic that version caused, fixed.
- **Entry 15 (fork `c1a5975`, supersedes its own `27a7d3d`)**: Game Boy's
  top-right slot is Hold — blanks the other five column words and makes them
  inert while pressed. Two wrong versions first (A clipped, then A visibly
  clipped-and-redrawn); the shipped one stops the repaint above the cluster.
- **Entry 16 (fork `eef4294`)**: the white block was the terminal's block cursor;
  `display_cursor_draw()` gates it off by default. EXT-004 records the contract.
- **Entry 17 (fork `74d9ed0`, supersedes `3e75636` and `4240979`)**: Pause/Reset
  blanked; Hold reveals **Save**/top and **Load**/third as savestates
  (`gnuboy_save_state`/`load_state`, `<rom>.st0`). The first build broke the
  volume button — a local left declared and never assigned — fixed in `74d9ed0`.
- **Entry 18 (no fork change)**: diagnostic-only. The tearing is an unaligned
  18-band push; the TE line is configured and unused. LCD-015 records it. The
  instrumentation built for this was over-done, froze the emulator twice, and is
  **stashed, not deployed**.
- **Entry 19 (no fork change)**: read the CO5300 datasheet and schematic. TE has
  three modes; polarity is rising; LCD-015 corrected — the driver already sent
  TEON, and only the host side was missing.
- **Entry 20 (fork `e5fe7aa`)**: TE sync. Rising-edge ISR on GPIO 6, one gate per
  picture in `display_picture_rows()`, drained then taken with a 20 ms fail-open
  bound. Tear gone. `gb status` gained a `te:` line.
- **Entry 21 (fork `0407271`)**: the picker became a config-driven navigator;
  `pk_gb` and `pk_pm` are tables, `slotb_start_pm` gives Pokemon Mini a chooser.
- **Entry 22 (fork `fbaf1f2`)**: Pokemon Mini's d-pad upright and its whole
  control geometry copied from the Game Boy. The 45° transform is deleted, not
  neutralised.
- **Entry 23 (fork `26e62b3`)**: PM's Hold/Save/Load. Five dead words removed,
  held state is a real gate (C included), Save/Load are savestates via the
  core's own calls. EXT-006 records that the core leaves the ROM check to the
  caller.
- **Entry 24 (fork `262e26c`)**: PgUp/PgDn above the arrows; menu icons are a
  motif; names shortened to GBC / NES / PokéMini. The `(B)` suffix went with the
  card-side `.tdlink` that it disambiguated.
- **Entry 25 (fork `672004e`)**: Tamagotchi picker as the fourth config; slot B
  row and desktop entry `●☼ Tama V3`. Fixed tama.c's 64-byte ROM path and split
  `tama_install_touch_hook()` out of its shell-command registration.
- **Entry 26 (fork `9941946`)**: the picker's words off the Tamagotchi's margins,
  and both columns relaid out — right is Hold/blank/Sound/rate/Pause, left is
  Save and Load. Pause and Speed moved; Shot, Reset and Exit lost their slots.
- **Entry 27 (fork `8db2c31`)**: Save and Load revealed by Hold. Built, flashed,
  slots verified, host test green; **user test passed in the session after**, and
  the verdict is recorded in entry 28.
- **Entry 37 (fork `b775885`)**: the map launcher renamed to "Maps" in both menus.
  Exposed that the app table is full at 32; registration now logs refusals and
  occupancy.
- **Entry 36 (fork `ed5b3a3`)**: the 2x2 tiled map walked by the margin arrows.
  `tools/maps_tiles.py` writes the set (per-tile files plus `start.txt`). Fixed a
  slide-past-the-edge reboot and a desktop path with no touch consumer.
- **Entry 35 (fork `97c6011`)**: the maps slot B app -- one static 320x416 map
  image at native scale, cropped by `tools/maps_tile.py` and blitted with
  `display_picture_rgb()`. Legibility confirmed at z15. Registered in both menus;
  `maps` shell command with start/stop/draw/status.
- **Entry 34 (fork `b00c1e4`)**: F11 retired from the desktop's left margin --
  label and key together, box kept. Also cleared the two stale `edges.h`
  comments entry 32 owed a flash cycle.
- **Entry 33 (fork `d6ae9f0`)**: documentation only. Slot B written up in both
  READMEs. Found a latent cold-boot panel ordering fault (rail raised after
  `display_init()`), a duplicated NVS paragraph, and the false "padding is
  unused" note.
- **Entry 32 (fork `a1f8b9f`)**: documentation only. The NES marked backburnered in
  both READMEs, the Tamagotchi's real margin layout written down, and two stale
  figures corrected (app size, host test counts).
- **Entry 31 (fork `0cc6c8f`)**: the NES and the card-side `Tamagotchi V2-3`
  launcher off both menus. NES code kept, reachable by the `nes` shell command.
  The `.tdlink` was deleted on the device, not in this repository.
- **Entry 30 (fork `7d28941`)**: the Tamagotchi's Sound on the shared volume
  control -- boots muted, steps up, wraps. Deleted its private stepper; added
  `sound_volume_step()` and `sound_volume_muted()` to `sound.c`.
- **Entry 29 (fork `257be10`, supersedes `41949bf`)**: the Tamagotchi's up-time
  counter in the top strip, in guest seconds derived from the emulator's cycle
  count. Load persists it in a sidecar `/sd/saves/tama/tama.age`. Fixed two
  things on the way: the strip never existed in slot B, and a refused panel band
  was reported as painted.
- **Entry 28 (fork `94ac276`)**: the Tamagotchi's Save moved from left slot 1 to
  slot 0 — Save / blank / Load, matching Game Boy and Pokemon Mini. Three tables
  moved together (`left_label_app()`, `tama_ui.c`'s map, `paint_column_state()`).
  Image size unchanged, so `check_addr_fresh.py` passed and no module reflash.

## Where things live

- Project control: `/run/media/vash/GIT/Escapement`, `main`, **log at entry 28**.
- Active code: `/run/media/vash/GIT/tinydesk-twatch`, branch `t-watch-ultra`,
  HEAD `b775885`, pushed to `fork`. Push to `fork` (`aquasock/tinydesk`) only —
  **never** `origin` (upstream, read-only).
- `.ai/core.md` is RESTRICTED. Do not edit without an explicit instruction.
- **The flash holds entry 29's build**, and a full backup of it exists:
  `~/twatch-backup/working-2026-11-25-1145-tama-uptime.bin`, 16,777,216 B,
  sha256 `be09e1f877aa3df3e7ce193f2e07ccbef3dfbceb6685e95ad5614d41f1d36f13`,
  verified against the chip with the board held in the bootloader, and both OTA
  slots inside it hash to `f30f3ef7…` -- the entry 29 build. The previous
  backup, `working-2026-11-25-0910-tama-save-top.bin`, holds entry 28.

```
Fork        /run/media/vash/GIT/tinydesk-twatch  branch t-watch-ultra  HEAD b775885
Project     /run/media/vash/GIT/Escapement       branch main          log entry 37
Port        /dev/ttyACM0  (also /dev/serial/by-id/usb-Espressif_...-if00)
Build       3,129,504 B  sha256 ecf7f8cf92e56ffcd3696943fefd3229700ac14c5d5f367f40a0f56f692c2c48
Module      flac.bin 26,725 B sha256 639f1d770edc6d18849eb4d34a14961d975b3050eb0b8bb84dfa1de1b8b07a31
            flac.data.bin 1,976 B sha256 4eccdad2da2a42f3deb7b79b156cf346f81a034401c1d66b386bf2e036587c11
            host=0x3c2820e8  inst=0x42ae0000  data=0x3cce0000  app=3129504
            (host moves with almost every build; re-check, then rebuild)
Backup      ~/twatch-backup/working-2026-11-25-2300-maps-menu.bin
sha256      7f832add5d34a5264f242032965f1babbf38b5a7fa6b7c0fbda8ba4bd7fa4455
            Holds ENTRY 37's build. Verified against the chip, and inside it both
            app slots hash ecf7f8cf... and the modules region hashes 639f1d77...
            -- each matching the build. The previous backup holds entry 36.
            (whole 16 MiB; both app slots and flac.bin verified inside)
SUPERSEDED  working-2026-11-24-1320-volume-button.bin — holds the CRASHING
            f9fa9a6 build (volume painted from the touch task). Do not restore.
            working-2026-11-24-1350-volume-button-fixed.bin,
            working-2026-11-24-1745-hold-volume-cursor.bin and
            working-2026-11-24-1900-saveload-volfix.bin,
            working-2026-11-24-2115-clean-noinstrument.bin,
            working-2026-11-24-2135-te-sync.bin,
            working-2026-11-24-2215-pm-picker-ui.bin,
            working-2026-11-24-2250-pm-hold-saveload.bin,
            working-2026-11-25-0030-menu-icons-names.bin and
            working-2026-11-25-0045-tama-picker.bin — right for their cycles,
            superseded by entry 26.
DO NOT USE  working-2026-11-23-2230-upbar-nomenu.bin.STALE-MODULE
Layout      ota_0 0x20000, ota_1 0x400000 (0x3E0000 each), coredump 0x7E0000,
            otadata 0x7F0000, storage 0x800000, modules 0xC00000, moddata 0xE00000
```

## THE TRAPS THIS AREA RE-TAUGHT

1. **The IDF project root is `ports/twatchultra`, not the repo root.** The repo
   root holds a separate host CMake tree (`build/`, Unix Makefiles, ~40 host
   tests). Running `idf.py build` from the root fails on a generator mismatch.
2. **`export.sh` fails on this machine** — it wants `riscv32-esp-elf-gdb`, which
   is not installed, and returns non-zero before exporting anything. Export the
   environment by hand instead; the recipe below works and is what entry 13 used.
3. **A backup taken between flashes is not a backup.** Take it AFTER the last
   region of a cycle is flashed, and verify the app slots inside it rather than
   trusting the command that wrote it.
4. **A size change *usually* moves the module addresses — check, do not assume.**
   The gate is `python3 modules/check_addr_fresh.py ../build/tinydesk.bin
   moddata.at`, and it only compares sizes. The three addresses a blob depends on
   are `inst`, `data` (both in `moddata.at`) and `g_modhost_ptr` (regenerated by
   `gen_addr.py ../build/tinydesk.elf build/modaddr.h`). Entry 13 grew the image
   by 240 bytes and none of the three moved.
5. **A host test passing is not evidence about the glass.** `test_twatch_edges`
   covers display and margin rules only. `gbpick.c` and the emulator margin
   wiring run on the board alone.
6. **A panic is diagnosable — read the coredump, do not theorise.** The console
   is compiled out (`CONFIG_ESP_CONSOLE_NONE`), so a crash leaves no serial
   output; the 64 KB coredump partition at `0x7E0000` is the only record, and
   `espcoredump.py` decodes it into the task name, the assert string and the
   backtrace. Entry 14's crash was named this way in one read instead of being
   guessed at. Recipe below. **It is last-write-wins like the slot B record:**
   read it before rebooting into anything else if a fault matters.

## Instrument traps that have cost real time

- `esptool ... --after hard_reset run` does **not** reset this board out of the
  bootloader. `otatool` (`read_otadata`, `switch_ota_partition`) does.
- Screen captures interleave with keystrokes; `ls` can come back blank or
  garbled. Re-check with a different command shape. Four wrong conclusions came
  from this.
- A rebuilt image is **never** byte-identical (build date embedded) — so compare
  a rebuild against its own read-back, not against last cycle's hash.
- `otadata` enum: NEW 0x0, PENDING_VERIFY 0x1, **VALID 0x2**, INVALID 0x3,
  ABORTED 0x4, UNDEFINED 0xFFFFFFFF.
- A reset inside the 30 s confirm window rolls back to the other slot; slot B's
  exit, and this project's flash procedure, erase otadata for that reason.
- **When the operator says they are testing, send no commands.** The USB mirror
  is dead while a picture owns the panel (DSP-003).
- **The USB mirror cannot show a panel artifact.** It carries the terminal stream,
  not framebuffer pixels. A defect the operator can see at a cell may be invisible
  to `tools/watch-screen.py` and to every host check — the cursor block of entry 16
  was. Ask what the size, colour, position and permanence are, then look for the
  mechanism that produces exactly those four.
- **A panic reading `assert failed: <fn> <file>:<line>` means a driver contract
  was broken, not a bug in the driver.** Check the task in the coredump's task
  table against which task is allowed to call that function.
- **Before closing a cycle, check the commit CONTAINS what it calls.**
  `git show HEAD:<file> | grep <symbol>` for the declaration as well as the use;
  a commit that calls a function it does not declare will not build from a clean
  checkout, and the tree can look clean while that is true. It happened once here
  (`65301a4`) and needed `--force-with-lease` to repair.

## Slot B stage trail at flash 0x1A000 (magic "SLBS")

1 ENTER, 2 RAILS, 3 DISPLAY, 4 BOARDCFG, 5 SD, 6 EMU_START, 7 EMU_STOP,
8 RETURN, 9 SETBOOT_FAILED, **10 MENU** (out of band — written every time the app
menu is drawn, so a menu found on the glass can be read rather than guessed at).
FAIL codes 90..93 for display, board config, SD and no-ROM.

## Slot B failure record at flash 0x1B000 (magic "SBRC")

```c
uint32 magic; uint32 uptime_ms; char why[48]; char path[256];
```
Written by `slotb_record()` — picker's 5 refusals, the cartridge handed over
(`why="pick"`), and `gb_start()`'s refusals with `gb_last_path()`. Read:

```sh
cd /run/media/vash/GIT/tinydesk-twatch && tools/watch-slotbrec.py
```

Old `SLBS` content there is pre-entry-93 boot mark debris, not a record.

**THE MAGIC IS A uint32, SO ITS BYTES ARE `CRBS`, NOT `SBRC`.** The first reader
compared bytes against `b"SBRC"` and reported "no record" on a good one. Compare
the number. Any new reader of this sector has the same trap.

## Open, in the order I would take them

1. **VERIFY ENTRY 27 ON THE GLASS — it is the only shipped change with no user
   verdict.** Run the Tamagotchi and check four things, in order of how easily they
   fail silently: Save and Load are ABSENT when the emulator opens and appear while
   Hold is held; they disappear on release rather than sticking; they still appear
   and disappear while the game is PAUSED (the branch the latch was moved above);
   and an unarmed press of the left slots after a release does nothing and is
   silent. If the words STICK, the fault is in the drain or the transition test. If
   they FLASH "Save" on open, something paints before `s_hold` is assigned.
2. **The Tamagotchi has TWO Start menu entries**, and the card-side one is the
   noise: `●☼ Tama V3` is native (entry 25), and `py Tamagotchi V2-3` is a `.tdlink`
   to `/root/Apps/tama.py` that opens a Terminal and echoes its command first. This
   is the same duplicate the `(B)` suffix once marked on Pokemon Mini, which entry 24
   resolved by deleting the `.tdlink` rather than by adding a suffix. Delete
   `/root/Start menu/Tamagotchi V2-3.tdlink` (a shell command on the littlefs, not a
   commit) and update `scripts/apps/README.md`, which still documents it as live.
3. **`/root/Apps/pm.py` is orphaned** — nothing points at it. Left in place
   deliberately; removing it would also mean updating `scripts/apps/README.md`.
4. **The Tamagotchi's Shot, Reset and Exit have no margin slot** since entry 26's
   layout, so they are reachable only from the shell (`tama do shot`, `do reset`);
   Exit is also what Pusher A does. With Save and Load now on the left under Hold,
   the blank at right 1 is the only thing separating the arm from the sound level and
   may be worth using.
5. **The Tamagotchi's checkpoint is a single shared `/sd/saves/tama/tama.sav`**,
   unlike Game Boy's and Pokemon Mini's per-cartridge paths keyed on the ROM name.
   Correct with one ROM; the moment the picker offers a second it becomes the
   cross-cartridge collision of EXT-005/EXT-006.
6. **A short Tama ROM cannot say why it was refused.** `read_rom()` requires exactly
   `TMC_ROM_BYTES` and there is no `why` hook, so a truncated dump shows slot B's
   generic "did not start".
7. **Watch the `te:` line in `gb status` for a while.** The gate aligns the START of
   a picture and does not bound its LENGTH, so a returning tear would mean the band
   run itself has outgrown one refresh — the answer then is fewer, larger transfers,
   not better alignment. A climbing `timeout` count with `edges` static means the pin
   or the ISR has stopped.
8. **Pokemon Mini has no `why` hook**, so a refused start still cannot say its
   reason the way `gb_last_error()` does. That is the one piece of margin
   behaviour that still does not match the Game Boy's.
9. **The cross-cartridge savestate refusal is unexercised** on PM: the comparison
   exists because the core does not make it (EXT-006), not because a wrong state
   was seen loading. Two cartridges and one deliberate mismatch would be the
   first evidence the refusal path itself works.
10. **The stall-log experiment is stashed, not deployed** (`stash@{0}` on the fork,
   "stall instrumentation (not deployed)"). Do not restore it as-is: its freeze
   watchdog writes to the card **from the blit task**, and that task owns the panel,
   which is the leading candidate for the two freezes seen while it was running. Any
   future instrument must write from a task that does not own the panel, and must
   not rely on a stop-time dump — a hang prevents stopping.
11. **A savestate gives NO feedback on the glass.** The column words are identical
   before and after, so the only evidence is the 150–250 ms stutter and a wearer
   cannot tell a save from a missed press. A brief acknowledgement in the pressed
   slot is the obvious next cycle, and it should be built on a report.
12. **The other left-column buttons still have no duty.** On Game Boy they are now
   BLANK (blanked in entry 17) — honest but unfinished. The NES still draws
   "Pause" and "Reset" and handles neither, and the Pokemon Mini's "Exit" and
   "Save" buzz and do nothing. Use the Hold button's shape: hit test in the
   callback, act via a latch the blit task drains.
13. **The savestate stall (150–250 ms) is accepted, not solved.** A background
   write or a smaller state would fix it; the button is not the lever.
14. **The picker's start-up repaints each left-column label at full height**, about
   ten full-height pushes before the first frame. Pre-existing, visible only as
   launch latency, and `paint_column_range()` is the tool for it.
15. **The volume is only tested on Game Boy.** The code path is shared; the test
   is not. Whether the NES and Pokemon Mini steps sound as even is unverified.
16. **Startup audio burst**: 99% of drops are two episodes (sec 0 = 7,177;
   sec 14 = 3,915). The recorded theory ("stream opens before ROM load") is
   **wrong**: `sound_stream_open()` is near line 1490, `gnuboy_load_rom()` near
   1427. Likely the I2S ring draining. Instrument: the per-second `gbhist` record.
   **Note:** streams now start Muted, so the burst is inaudible unless the volume
   is raised first — which may itself change what `gbhist` shows.
17. **The desktop's two emulator entries are still `.tdlink` → `.py`** and open a
   Terminal — the same noise entries 5–6 removed from slot B.
18. **Picker rescans the card on every launch** — five taps to a cartridge. A
   remembered selection is the cheapest remaining win, and the `retail` level can
   be collapsed to one tap.
19. **A failed cartridge returns to the desktop, not the picker** — costly for
   someone sampling 1,143 ROMs. Needs a remembered directory plus a retry, and
   should be built on a report.
20. **The Tamagotchi's save is a single shared `/sd/saves/tama/tama.sav`**, unlike
    Game Boy's and Pokemon Mini's per-cartridge paths keyed on the ROM name. Correct
    with one ROM; the moment the picker offers a second it becomes the cross-cartridge
    collision of EXT-005/EXT-006, so per-ROM naming turns into a correctness
    requirement rather than tidiness.
21. **A short Tama ROM cannot say why it was refused.** `read_rom()` requires exactly
    `TMC_ROM_BYTES`, and there is no `why` hook, so a truncated dump shows slot B's
    generic "did not start" — the same gap Pokemon Mini has.
22. **`lcd.boot_pattern = 1` in `board.conf` re-enables the RGB bring-up bands** —
    implemented, default off, **never exercised**. One line and a reboot to test.
23. **The `0x1A000` trail and the `0x1B000` record are both owed removal** once
    slot B runs a few cycles without an unexplained failure.
24. **Open question, the operator's to decide:** `spi_device_acquire_bus()`'s
    return is unchecked in `paint_column()`, so a second-writer mistake panics
    instead of skipping a repaint. Loud is what made entry 14 a one-read
    diagnosis; checking it trades that for resilience.
25. **`core-syntax.md` still names the wrong target** — "deployed to the Tang"
    and "the active Tang-Phosphor log". The formatting rules are sound, the
    device name is not. Needs the operator's word because it is a `.ai/` file.

**Walked and closed: do not re-open these on the strength of this file.**
The Tamagotchi being the only emulator missing from slot B (entry 25). The exit
path and stage 8 RETURN (entry 12), the console labels, the blank margins,
Up-at-root, the Up bar (entries 10–12), the picker's redraw (entry 13), the
volume button on Game Boy (entry 14), the Hold button (entry 15), the white block
in the framebuffer's corner (entry 16), Save/Load plus the blanked placeholder slots
(entry 17), the "stutter" being a torn frame (entry 18), the TE fix itself
(entry 20), the Pokemon Mini picker (entry 21), its controls (entry 22), and its
Hold/Save/Load (entry 23).

## Build / flash

```sh
cd /run/media/vash/GIT/tinydesk-twatch/ports/twatchultra
export IDF_PATH=/home/vash/esp/esp-idf-5.3.1
export IDF_TOOLS_PATH=/home/vash/esp/idf-tools
export IDF_PYTHON_ENV_PATH=/home/vash/esp/idf-tools/python_env/idf5.3_py3.14_env
export ESP_ROM_ELF_DIR=/home/vash/esp/idf-tools/tools/esp-rom-elfs/20240305
export PATH=$IDF_PYTHON_ENV_PATH/bin:$(ls -d /home/vash/esp/idf-tools/tools/xtensa-esp-elf/*/xtensa-esp-elf/bin|head -1):$IDF_PATH/tools:$PATH
python $IDF_PATH/tools/idf.py build

# both slots, then read them back and compare, then clear otadata
python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 --before default_reset \
       --after no_reset write_flash 0x20000 build/tinydesk.bin 0x400000 build/tinydesk.bin
python -m esptool ... read_flash 0x20000 <size> /tmp/a.bin     # and 0x400000
cmp build/tinydesk.bin /tmp/a.bin && cmp build/tinydesk.bin /tmp/b.bin
python -m esptool ... erase_region 0x7F0000 0x2000
python -m esptool ... --after hard_reset chip_id                # leaves bootloader
```

Module, only when `inst`, `data` or `g_modhost_ptr` has moved:

```sh
cd modules
python3 check_addr_fresh.py ../build/tinydesk.bin moddata.at
python3 gen_addr.py ../build/tinydesk.elf build/modaddr.h   # compare to the old one
python3 read_modaddr.py --port /dev/ttyACM0 -o moddata.at   # needs a booted board
make flac
```

## Reading a panic (the only crash record this build has)

The console is compiled out, so a crash writes to the coredump partition and
nowhere else. This is the exact sequence that named entry 14's fault:

```sh
cd /run/media/vash/GIT/tinydesk-twatch/ports/twatchultra
export IDF_PATH=/home/vash/esp/esp-idf-5.3.1
export IDF_PYTHON_ENV_PATH=/home/vash/esp/idf-tools/python_env/idf5.3_py3.14_env
export PATH=$IDF_PYTHON_ENV_PATH/bin:$(ls -d /home/vash/esp/idf-tools/tools/xtensa-esp-elf/*/xtensa-esp-elf/bin|head -1):\
/home/vash/esp/idf-tools/tools/xtensa-esp-elf-gdb/14.2_20240403/xtensa-esp-elf-gdb/bin:$PATH

python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 --before default_reset \
       --after no_reset read_flash 0x7E0000 0x10000 /tmp/coredump.bin

# -t raw is required: the partition holds a raw core dump, not the ELF variant.
# The ELF must be the build that is RUNNING, or every symbol is wrong.
python $IDF_PATH/components/espcoredump/espcoredump.py info_corefile \
       -t raw -c /tmp/coredump.bin build/tinydesk.elf > /tmp/cd.txt 2>&1
grep -E "Crashed task|Panic reason|#[0-9]" /tmp/cd.txt | head -20
```

Read the **task table** too — `STACK USED/FREE` per task is how stack headroom
gets measured instead of guessed. The dump is overwritten by the next panic.

## Card

`/run/media/vash/ESCAPEMENT` when in a PC — `media/gbc/retail` (543),
`media/gb/retail` (600), bucket cap 61 in `tools/gbcstage.py`, `media/nes/retail`,
`media/pokemini/retail`, `media/tama/rom.bin`. ROM defaults resolve
**retail → homebrew → flat root** (`GB_ROM_HB`, `NES_ROM_HB`, `PM_ROM_HB`).
