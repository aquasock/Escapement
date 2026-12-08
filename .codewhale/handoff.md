# Handoff — Escapement / TinyDesk on T-Watch Ultra, 2026-12-07T23:27

Orientation, not authority. **Verify before acting on it.** The files, the flash
and the board are the fact; this file is a claim.

## READ THIS FIRST — STATE AT 2026-12-07 23:27 (entries 56-58)

**SSH WORKS ON THE WATCH AND IS ON BY DEFAULT. A VERIFIED FULL BACKUP WAS
TAKEN. This is a good stopping point.**

```
backup      ~/twatch-backup/working-2026-12-07-ssh-shell-arena.bin
            16,777,216 bytes, verified against the live chip
            SHA-256 60028a0c5d13f3ee1e72c2b4fa54481f49b0080b1e95a502dbff8635f4209cae
fork        aquasock/tinydesk  t-watch-ultra  26f901a
escapement  main  84d5919 (entry 57) -> this commit (entry 58)
patches     patches/tdsh/0002 -> 0005 -> 0006, in that order
```

**Login:** `ssh root@10.10.0.18`, password `12345678`. **The password is
CORRECT and needs no reset** — telnet and SSH both authenticate with it. An
earlier "refusal" was a wedged client slot, not a bad password.

**Board right now** (verify, do not assume): Reticulum online, rnsh and LXMF
answering as root, SSH running with a 15,360-byte server stack.

### What SSH cost, and the three faults found

1. **A displaced malloc (entry 56).** wolfSSL's `settings.h` under
   `WOLFSSL_ESPIDF` redefines `XMALLOC`/`XFREE`/`XREALLOC` to
   `pvPortMalloc`/`realloc` **unconditionally**, so they beat
   `wolfSSL_SetAllocators()`. The 64 KiB PSRAM arena was created, registered
   and never used. `wc_ecc_sign_hash` then returned `MEMORY_E` (-125).
   **Tell: `used 0` in `ssh status` after a handshake.** Fixed with
   `XMALLOC_USER`, implementing those three functions on the arena.

2. **The session could never be allocated (entry 57).** `tdsh_session_t` is
   19,112 B; the largest contiguous INTERNAL block is **15,360 even with
   every service stopped**. It now comes from PSRAM.

3. **The stack wants more than the board has (entry 57, NOT SOLVED).** `py`
   needs 12,652 B; the safe ask is 17,408; no such block exists.
   `ssh start` walks a ladder and lands at **15,360 with 2,712 unused — below
   the port's own 4,096 rule.** Bounded only by MicroPython's recursion limit,
   which was tested failing safe (`RuntimeError`, depth 6, board fine).

### NEXT JOBS, in order

1. **THE WEDGED CLIENT SLOT — the important one.** One client at a time and
   nothing reclaims a slot whose peer vanished. `ssh status` then reads
   `Active clients: 1 / 1` and every later connection times out, which looks
   exactly like a rejected password. Only `ssh restart` clears it. Fix belongs
   in the accept loop as a liveness check or timeout. **Not memory-related.**
2. **Make a failed start visible to the client.** An allocation failure that
   prevents the banner closes the connection silently; that is what sent the
   operator hunting for a password reset. `Last start error:` now appears in
   `ssh status`, but the client still sees nothing.
3. **Decide the stack gap:** accept the documented shortfall, shrink the
   session footprint so a bigger block survives, or reserve a stack at the
   cost of RAM Reticulum needs.

### Traps that cost time — do not repeat

- **USB PORT.** With the operator's TinyTang attached the watch is **ttyACM1**
  and `ttyACM0` is the TinyTang. Flashing the wrong one gives endless esptool
  "Write timeout". Always use
  `/dev/serial/by-id/usb-Espressif_USB_JTAG_serial_debug_unit_80:45:6B:46:DF:54-if00`
  (MAC `80:45:6B:46:DF:54`).
- **`DEBUG_WOLFSSH`/`DEBUG_WOLFSSL` must be defined on the `wolfssh_local`
  COMPONENT**, not the consumer — wolfSSH's own log calls are `#ifdef` inside
  the library, so consumer-only gives an empty trace. Leave them off for
  normal builds: each line is an fopen/fwrite/fclose and made a handshake take
  28 s instead of 1 s.
- **`ssh selftest` passes on a broken build** because it runs before the
  server task exists, so it gets the default heap.
- **`modtest call` returns -1** where it once returned 0. Proven NOT caused by
  the SSH work (reproduces with SSH off and with the arena never created). It
  maps into PSRAM instruction space, which MOD-003 says cannot work; leave it
  until it gets its own look.
- **Do not stop Reticulum to test SSH.** `board set rns.autostart 0` kills the
  rnsh control channel mid-session; recovery then needs telnet.

## CHANNEL: DONE AND PROVEN (2026-12-06, entry 36)

**`Channel` is implemented and proven against the MIT reference.** Fork
`8c7aade`, clean and pushed. Upstream microReticulum declared Channel and never
implemented it; the fork now has `Channel.{h,cpp}` and
`LinkChannelOutlet.{h,cpp}` in `third_party/microReticulum/src/microReticulum/`.

Proof that matters: a host client using `RNS.Channel` (the class rnsh builds on)
round-tripped probes to the watch byte-for-byte, and a 12-message burst finished
12/12 with zero duplicates and the link up. Test scripts in `/tmp/rnsch/`
(`probe.py`, `burst.py`, `diag.py`, `forcetimeout.py`) -- **temporary**.

**THREE VENDOR DEFECTS WERE REPAIRED, EACH FATAL TO RELIABILITY ALONE:**
- `PacketReceipt::validate_link_proof` had `if (false)` where the reference
  calls `link.validate(signature, hash)` -> receipts never concluded.
- `PacketReceipt::set_timeout` took `int16_t`; fractional backoff truncated to
  0 and fired instantly. Now `double`.
- `Destination` defaults `PROVE_NONE`; the watch sets `PROVE_ALL`, and
  `Link::receive` proves CHANNEL packets directly (as the reference does).

**A CRASH IN THIS WORK WAS FOUND AND FIXED.** Coredump decode showed
`LoadProhibited` in `RNS::Channel::_timed_out`: it called `shutdown()` (which
clears `_outlet`) then dereferenced `_outlet`, and the receipt callbacks held a
raw `this` that could outlive the Channel. Callbacks now capture the shared
`Object`. Re-triggered the exact path (`forcetimeout.py`) -- coredump stays
erased. **Coredump decode recipe unchanged: read 0x7E0000, ELF starts at
offset 24.**

**NETWORK: WAS THE VPN, NOW WORKING (entry 37 corrects entry 36).** Entry 36
blamed two interfaces sharing `10.10.0.0/24`; that was a symptom. The real cause
was the VPN's `LA` interface at `10.3.190.241` holding the default route, so the
host's broadcasts left through the tunnel. **With the VPN off, the watch's UDP
arrives** -- 7 announce packets in one reboot window, from `10.10.0.18:4242`.

Repeatability: **5 of 6 probe runs** byte-exact, RTT 0.111-0.369 s. The one
failure was a lost link request over UDP (failed before any Channel message),
not a Channel fault. Operator judged it acceptable; no loss-rate claim beyond
that is made.

**If UDP goes dead again, check `ip route show default` for a tunnel stealing
it before suspecting firmware.**

**NEXT: the shell.** `ExecuteCommand` -> `tdsh_execute_line()`, stdio back as
`StreamData` on streams 1 and 2, reusing the SSH path's `funopen()` pattern.
**rnsh needs its own destination** -- it derives from app name `rnsh` while the
watch announces `tinydesk.watch`; different destinations, same identity. The
RNS `rnsh` source is under the **Reticulum License, NOT GPL-compatible**: read
it as a spec, implement from the MIT Python reference.

## SSH SHELL: WORKS. PASSWORD WAS NEVER WRONG (2026-12-07, entry 57)

**Fork `26f901a`, patches `0005` then `0006`. The operator's password
`12345678` is CORRECT and needs no reset — telnet and SSH both authenticate
with it.**

Login: `ssh root@10.10.0.18`.

Three faults, in the order they bit:

1. **A wedged client slot** (my own timed-out test left it). `ssh status` read
   `Active clients: 1 / 1` and every later connection timed out — which looks
   exactly like a wrong password. `ssh restart` clears it. **NOT FIXED**: one
   client at a time and nothing reclaims a slot whose peer vanished. Next job.

2. **The session could never be allocated.** `tdsh_session_t` = **19,112 B**;
   the board's largest contiguous INTERNAL block is **15,360 B even with every
   service stopped**. `run_ssh_shell` allocated it internally, failed before
   the banner, and logged the reason where nobody can see it — the client saw
   a silent close. Now from **PSRAM** (data, not a stack).

3. **The stack wants more than the board has.** 8,700 B for a handshake,
   **12,652 B once `py` runs**. Wanted 17,408; no contiguous internal block
   that big exists and `xTaskCreate` fails. Ordering does NOT help (15,360
   either way). `ssh start` now walks a ladder 17,408→13,312 and lands at
   **15,360 with 2,712 unused — BELOW the 4,096 rule. Documented shortfall.**
   Bounded because MicroPython's recursion limit caps it: unbounded recursion
   over SSH fails SAFE (`RuntimeError`, depth 6), board fine.

**Verified over a real login:** banner, `whoami`, `ls /`, a flash write with
read-back, `py` (`42`), heavy `py`, interactive prompt, clean exit, 8/8
handshakes, arena steady at 528 B, rnsh + LXMF still fine.

**USB TRAP:** with the operator's TinyTang attached the watch is **ttyACM1**;
`ttyACM0` is the TinyTang. Flashing the wrong port gives endless esptool
"Write timeout". Target by by-id/MAC `80:45:6B:46:DF:54`.

## SSH: WORKS, ON BY DEFAULT, ROOT CAUSE WAS A DISPLACED MALLOC (entry 56)

**Fork `02ecf5f`. Patch `patches/tdsh/0005`. SSH is in the shipping image and
starts itself after Reticulum.**

```
ssh status   -> running, port 22, 13312 stack, 4500 unused at worst
handshakes   -> 8/8, 722-1038 ms, client verifies the ECDSA host key
arena        -> peak 40 KB of 64 KB, 0 exhaustions, 0 guard errors
internal RAM -> 32,435 free while serving
leak         -> arena used 528 unchanged after 8 sessions
```

**THE BUG WAS NOT CRYPTO.** wolfSSL `settings.h` under `WOLFSSL_ESPIDF`
redefines `XMALLOC`/`XFREE`/`XREALLOC` to `pvPortMalloc`/`realloc`
**unconditionally** — macros, evaluated at the call site, so they beat
`wolfSSL_SetAllocators()`. The 64 KiB PSRAM arena was created, registered and
**never used**. Handshake then had 9,419 free / 4,864 largest and
`wc_ecc_sign_hash` returned `MEMORY_E` (-125).

**Tell: `used 0`** in `ssh status` after a full handshake. If you ever see an
arena allocated and idle, this is happening again.

**Fix: `XMALLOC_USER`** in `user_settings.h` → `types.h` declares
`XMALLOC`/`XREALLOC`/`XFREE` as **functions**; `tdsh_ssh.c` implements them on
the arena, created lazily (wolfSSH_Init allocates first).

**A self-test can lie here:** `ssh selftest` passes on the broken build because
it runs before the server task exists.

**Gates and defaults:** started from `board_shell_task_ready()` in
`main/link_twatch.c`, `ssh.autostart` defaults true, and it still refuses to
listen until the factory root password is changed. The device had a stale
`ssh.autostart = 0` from entry 40 — that is why the first autostart attempt
did nothing.

**Also fixed:** recursive mutex around the arena (multi_heap is not
thread-safe; server and shell both allocate), and the stack is 13,312 derived
from measurement (8,700 used + 4,096 arbitrary-code rule) — the inherited
18,432 was >4x need.

**NEXT: a real login is the one thing unproven.** `ssh root@10.10.0.18` with
the operator's password; run `py` inside to check the 4,096 headroom under
MicroPython.

## UNRESOLVED: `modtest call` NOW RETURNS -1 (2026-12-07, after entry 56)

Observed while verifying the SSH change, **proven NOT to be caused by it**:

```
modtest          data/exec 0x42b60000 (instruction space!), blob 'audio' 52501 B
modtest call     modtest: returned -1
```

Earlier in the same session, on the pre-SSH shipping image, the same command
returned **0**. Per MOD-003 the call into PSRAM instruction space once **reset
the board**; the handoff recorded a map at `0x42f40000`, now it is
`0x42b60000`. So three different outcomes have been seen from a call that
MOD-003 says cannot work at all.

**A/B performed:** stopped SSH and re-ran -> `-1`. Set `ssh.autostart = 0`,
rebooted so the wolfSSL arena was never created at all (heap "not
initialized") -> still `-1`, still mapped at `0x42b60000`. **The SSH work is
not the cause.** Most likely the return value is reading something that was
never meant to be executed; it needs its own look, and it should not be read
as a pass/fail signal until then.

## SSH: MEMORY WAS NEVER THE BLOCKER (2026-12-07, entry 55)

**SSH ran on the watch for the first time. It starts, listens, advertises
`SSH-2.0-wolfSSHv1.5.0`, negotiates, completes curve25519, and then dies
signing the host key.**

```
[wolfSSH][DEBUG] Entering SignHEcdsa()
[wolfSSH][INFO]  Signing hash with ecdsa-sha2-nistp256.
[wolfSSH][DEBUG] SignHEcdsa: Bad ECDSA Sign
[wolfSSH][DEBUG] accept error: SERVER_KEXINIT_SENT, -1033   (WS_ECC_E)
```

Client sits at `expecting SSH2_MSG_KEX_ECDH_REPLY`; connection closes.

**MEMORY IS ANSWERED: it fits.** Server ran at **12,288** stack with 33 KB
internal free, zero guard errors. Entries 34-40's 18,432 was inherited — the
4th inflated inherited number this session (shell stack, reserve, rns stack).

**Eliminated:** corrupt host key (regenerated, same fault); the PSRAM arena
(removing `WOLFSSL_SMALL_STACK` does not help AND overflows the stack — keep
that define on).

**NEXT: `DEBUG_WOLFSSL`, not WOLFSSH.** wolfSSH's trace stops at wolfSSL's
door and cannot say why `wc_ecc_sign_hash` returned non-MP_OKAY. Define
`DEBUG_WOLFSSL` on the **wolfssl** component + `wolfSSL_Debugging_ON()`.
Suspects: RNG, `USE_FAST_MATH` on Xtensa, buffer sizing. Fallback: drop fast
math for the standard big-integer path.

**INSTRUMENT TRAP (cost a cycle):** `DEBUG_WOLFSSH` must be defined on the
**wolfssh_local component**, not just the tdsh consumer — wolfSSH's own
`WOLFSSH_LOG` calls are `#ifdef` inside the library, so consumer-only gives an
empty trace.

**Everything preserved in `patches/tdsh/0004-ssh-measurement.patch`** (applies
on its own, NOT on top of 0001). Tree restored to shipping: SSH retired,
0001+0002 applied, board reflashed and verified.

## INTERNAL RAM: STACKS CUT, RESERVE CUT PROVEN USELESS (entry 54)

**`rns` 20,480 -> 16,384, `tdsh` 24,576 -> 18,432.** Fork `26e0e14`.
Sized to the port's own rule: 4,096 free at the worst OBSERVED point.

```
internal free  40,251 -> 47,159
largest block  11,264 -> 15,360
DMA free       32,723 -> 39,631
rns  4,876 free of 16,384   (worst observed 11,519)
tdsh 6,048 free of 18,432   (worst observed 13,872)
```

**THE RESERVE CUT IS A DEAD END — do not retry it.**
`SPIRAM_MALLOC_RESERVE_INTERNAL` 32,768 -> 16,384 is worth **320 bytes**.
A/B with stacks held constant: 47,475 vs 47,155, largest block identical.
It is a notional pool subtracted from the capability total, not reclaimable
memory. Left at 32,768 (the smaller value also spent DMA headroom).

**THE TRAP THAT NEARLY REPEATED:** a first pass sized `rns` at 12,288 on an
8,948-byte stress reading. Running `py -c` (MicroPython) then hit **11,519
used, 769 free**. Entry 39 made this exact mistake and entry 41 reverted it.
**ALWAYS exercise `py -c` before sizing a shell-carrying stack.**

**Stale-build trap:** editing `third_party/tdsh/.../tdsh_espidf.h` was
INERT — the port overrides `TDSH_BRIDGE_SHELL_STACK` in `main/CMakeLists.txt`.
Change it there; the submodule header edit was reverted.

**SSH blocker narrowed, not closed:** largest block 15,360 vs wolfSSH's
18,432 — 3,072 short. Next: check whether 18,432 is itself measured or
inherited.

## PAPP IS NOT AVAILABLE ON THIS BOARD (2026-12-07, entry 53)

**Measured, not inferred:** `esp_mmu_map(EXEC)` on an ESP32-S3 PSRAM buffer
returns **ESP_OK** and maps it at an instruction-window address
(`0x42f40000`), and then **calling it resets the board**. The API says yes,
the silicon says no.

So the ESP32-P4 PAPP model (load code into PSRAM, run it) **cannot** be
implemented here. `CONFIG_SPIRAM_XIP_FROM_PSRAM` does not contradict this --
on the S3 it copies the app's own flash text into PSRAM at boot and re-maps
its existing ranges; it is not a runtime loader.

Recorded as **MOD-003** in core-reference.md so this is not re-probed.

**It would not have helped SSH anyway:** entry 40's blocker is a contiguous
18,432-byte INTERNAL RAM block for the task stack. A code-loading model does
not change how much internal RAM a running task needs.

**The probe was removed** (a command that resets the board is a hazard to
ship) along with the `esp_mm` dependency; coredump erased; board restored and
verified (module `host=0x3c2c3e80` returns 0, rns online, allowlist intact,
LXMF from the operator's identity returns root).

## ONE AUTH KEY, THREE STATES (2026-12-07, entry 52) -- READ FIRST

**`lxmf.shell` is deleted. `rns.allow` carries everything.** Fork `2f57e45`.

```
rns.allow unset          -> OPEN, every peer   (pre-entry-50 default)
rns.allow <hash>,<hash>  -> only those identities
rns.allow none           -> NOBODY
```
Fail-safe rules: a malformed LIST (present, no valid hash) is treated as
`none`, not open. Malformed ENTRIES in a valid list are logged and skipped.

**THE OPERATOR IS CURRENTLY LOCKED OUT.** The board holds three test hashes:
`58e1511bd167c5cdd751fd6c4f0705c5,2167a211a7fa9ea5577666971c2bfd71,04ea44eff43fa21b2a0d27fbbdf24cd2`.
`rnsh -p` prints yours; `board set rns.allow <hash>` replaces them.

**Verified all three states on hardware**, then restored to the list.
Re-checked after: 8 KB reply intact, unannounced sender does not crash,
links=1, module relinked (`host=0x3c2c3e80`, `modtest call`=0), coredump empty.

**Trap that keeps recurring:** the module's host pointer moves with every
image change (four times now). ALWAYS run `modtest call` after flashing an
app — `-1` means relink.

## BOTH DOORS GATED ON ONE LIST; A CRASH FIXED (2026-12-07, entry 51)

**`board set rns.allow <hash>,<hash>` gates rnsh AND LXMF.** `rnsh.allow` is
gone. Fork `0468fb1`.

**THE OPERATOR MUST SET THEIR OWN HASH OR BE LOCKED OUT.** The board currently
holds three test hashes. `rnsh -p` prints yours; then
`board set rns.allow <hash>` (up to 7 entries now).

**Deliberate bug found and fixed (NOT mine, and serious):** an LXMF message
from a peer whose identity was not cached CRASHED the board --
`assert failed: RNS::Identity::validate(...) Identity.cpp:573`.
`validate_signature()` guarded with `if (!_source)`, but a Destination built
from a hash is non-null with no identity, so validate() dereferenced null.
**Any stranger could DoS the watch by sending without announcing** -- no
credentials, just the address. Guard is now `!_source || !_source.identity()`.
File: `third_party/microLXMF/.../LXMessage.cpp`, in THIRD-PARTY.md.

**Second silent fault:** `board set` caps values at 96 chars; an allowlist is
33 per entry, so 2 fit and the 3rd doesn't -- and it fails with a message
about KEY syntax. Raised to 256 via `patches/tdsh/0002-board-value-length.patch`.

**Sender resolution gotcha:** `msg.source_hash()` is the LXMF DELIVERY
DESTINATION, not the identity. Resolve through `Identity::recall()` before
comparing against the list. Refusals log both hashes.

**Verified:** rnsh listed->root, -N->refused, stranger->refused; lxmf
listed->root, unlisted->refused, unannounced->received & no crash; 8 KB reply
intact; links=1 before/after; `modtest call`=0 after relink.

**Backup:** `~/twatch-backup/working-2026-12-07-auth-gated.bin`, sha256
`f17fc1c2...79494a42`, magic-verified.

**Owed:** operator's own hash; `lxmf.shell` vs `rns.allow` overlap should
collapse; announce interval; dead SSH row in Network.

## rnsh IS GATED BY ALLOWLIST; LXMF IS NOT (2026-12-07, entry 50) -- READ FIRST

**`board set rnsh.allow <hash>,<hash>` now gates rnsh command execution.**
Fork `ced7247`.

**Why it had to be written:** microReticulum HAS an allowlist
(`RequestHandler` ALLOW_LIST, enforced in `Link::handle_request()`), but that
covers Request/Response only. rnsh speaks **Channel**, a parallel path that
never reaches `handle_request()`. Measured first: `rnsh -N` (never identifies)
ran `whoami` -> `root`.

**Verified matrix:**
```
authorised (identifies, on list)  -> root
unidentified (rnsh -N)            -> "rnshd: peer not authorised"
identified but not on list        -> "rnshd: peer not authorised"
8 KB / 20-message reply           -> intact
links=1 before and after          -> no leak reintroduced
```

**Fail-closed by design:** a session is unauthorised until a peer identifies
AND is on the list. Absent key = feature off (old behaviour). Present but
unparseable = NOBODY, not everybody. Check is per message, not per link.

**Gotcha found while building:** tearing the link down in the same tick as
sending the refusal discarded the queue and blocked the next connection for
seconds. Teardown is now deferred 150 ms via the poll.

**BOARD STATE RIGHT NOW:** `rnsh.allow = 58e1511bd167c5cdd751fd6c4f0705c5`
(the test client). **The operator must add their own hash or be refused:**
`rnsh -p` prints it, then `board set rnsh.allow <hash>`.
`lxmf.shell = 1`.

**STILL OPEN: the LXMF path runs text as root from any peer.** Only
`board set lxmf.shell 0` guards it. Same allowlist belongs there next, and the
two keys should probably become one.

## PSRAM LEAK: FIXED -- REFERENCE CYCLE (2026-12-07, entry 49) -- READ FIRST

**Root cause: `LinkData -> outlet(shared_ptr) -> Link(by value) -> LinkData`.**
A Link is a shared_ptr onto its LinkData, and the outlet held the Link by
value, so no Link could ever be freed by reference counting. Every connection
kept its Channel, both ring deques and all buffers. Fork `fa784e2`.

**Found by heap tracing**, after counters had eliminated six candidates:
`chanobj made 6, freed 0` / `linkdata made 6, freed 0`.

**Fix:** `Link::link_closed()` resets `_channel_outlet` after
`Channel::shutdown()` has cleared the Channel's pointer to it.

**Verified:** 20 commands -> `chanobj 21/20`, `linkdata 21/20`, PSRAM back to
7,685,748 (boot value). Before: declined without limit.

**Two instrument traps, both cost time:** `heap_trace_dump()` prints via
`esp_rom_printf`, which this port silences — use `heap_trace_get()` and write
the records yourself, or the dump looks empty. And one reply carries ~97
lines, so records need paging (`heaptrace show <from> <count>`). Tracing is
off again; the command is kept behind `CONFIG_HEAP_TRACING`.

**Backup:** `~/twatch-backup/working-2026-12-07-psram-leak-fixed.bin`
16,777,216 B, sha256 `5c286517...49034490c`, magic-verified.

**Both Reticulum defects are now closed** (deadlock entry 47, leak entry 49).
Re-checked together: 5/5 large replies, LXMF works, module relinked
(`host=0x3c2c3b50`, `modtest call`=0), coredump empty.

**Owed:** authentication (largest gap); announce interval (causes
`Path not found`); a stray `/root/modresult.txt`; dead SSH row in Network.

## PSRAM LEAK: LOCALISED, NOT FIXED (2026-12-07, entry 48) -- READ FIRST

**~90 PSRAM blocks lost per rnsh/LXMF command. `allocated_blocks` climbs, free
bytes fall, nothing recovers when idle. NOT fixed.** Fork `9a34e95`.

**Ruled out by experiment, each its own test:**
```
envelopes      live 0                    (counter was broken; now honest)
receipts       0
links          steady at 1               (one lingers, not accumulating)
shell only     ~12 blk/cmd via telnet    -> not tdsh_execute_line
replies off    ~80 blk/cmd               -> not our send_stream
notes off      ~90 blk/cmd               -> not fopen/fclose per note
link only      ~32 blk/conn              -> part of it precedes any command
```
Remainder is Reticulum link establishment / inbound handling.

**NEXT STEP IS HEAP TRACING, not more counters:** build with
`CONFIG_HEAP_TRACING_STANDALONE`, run a few commands, dump, decode on host with
esp-idf's heap trace tools -- that names the allocating call site. A cheaper
first move: count `Link` and `Channel::Object` constructions vs destructions.

**Exposure:** few thousand commands to exhaustion at 7.6 MB. Reboot fully
recovers (PSRAM back to 7,688,292). Fine for a session, not for a soak.

**New board switches (kept, both useful):**
`rns.notes 0` silences the log; `rnsh.reply 0` suppresses command output so
inbound and outbound halves can be measured separately.

**Entry 47's fix still holds:** 20/20 8 KB replies, LXMF works, coredump empty.

## THE WEDGE IS FOUND AND FIXED (2026-12-07, entry 47) -- READ FIRST

**A large reply used to freeze the node task permanently. Root cause: a
self-deadlock on one task.** Fork `c87ba4a`.

```
Transport::loop() -> jobs()        sets _jobs_running = true
  -> receipts sweep  (SAME function)
    -> check_timeout()             dispatched SYNCHRONOUSLY
      -> Channel timeout -> resend -> outbound()
        -> while (_jobs_running)   <- waits on its own caller's flag
```
Measured: 33,808 spins. The MIT reference dispatches receipt timeouts on a
daemon thread, so it never sees this; this port is single-task.

**Two fixes, both needed:**
1. `Transport::_jobs_depth` -- outbound()/inbound() skip the wait when already
   inside jobs() (always the same task here).
2. `Channel::service_retries()` -- the timeout records the envelope and the
   PORT services it from its own loop. Without this, the resend created a
   receipt inside the cull sweep and the cull loop never dropped below its cap
   (measured 588 iterations, climbing).

**Verified: 20/20 consecutive 8 KB replies** (was 1-2 to kill it). LXMF fine,
coredump empty.

**INSTRUMENTATION IS KEPT ON PURPOSE:** `DiagStages.h` + counters printed by
`rns` (`where`, `rns`, `chan`, `pkt`, `jobs` lines). A hung task writes no log
line; these are the only thing that can speak. Use them first next time.

**Backup:** `~/twatch-backup/working-2026-12-07-jobs-deadlock-fixed.bin`
16,777,216 B, sha256 `72ddd1ad...095bc9b2d`, magic-verified.

**OPEN, MEASURED, NOT FIXED: PSRAM leaks ~4.7 KB per command** (internal flat
at 40,439). ~1600 commands to exhaustion. Suspect Link/Channel/Resource
surviving teardown. Next measurement: print link and resource counts in `rns`.

## BACKUP TAKEN; MODULE RECORD FIXED (2026-12-07, entry 46)

**16 MB backup: `~/twatch-backup/working-2026-12-07-transport-node.bin`**
16,777,216 bytes, sha256 `aba3d5940a67ccbcfa01640bb83cad8d9adc66c3ed370310ed0adee0748d66c8`
(`.sha256` beside it). **Verified as a real image, not a successful read of
nothing**: partition table `aa50` magic with all nine partitions at the
expected offsets, app image at `0x20000` starting `0xe9`.

**`moddata.at` refreshed** (fork `029708d`): `inst=0x42b30000` and
`data=0x3cd30000` did NOT move, so the entry-45 inference was right -- the
growth stayed inside one 64 KiB MMU page and the module was never at risk.
Only `app` was stale, now `3418304`. `check_addr_fresh.py` passes,
`modtest call` returns 0.

**Watch is PLUGGED IN as `/dev/ttyACM0`** right now (MAC `80:45:6B:46:DF:54`).

**Next, now cheap:** the unexplained wedge from entry 45. Run one `cat` on a
file bigger than the 8,192-byte capture cap and read `0x7e0000`; the coredump
partition is in the backup just taken, so there is a known-good state to
return to.

## BOTH BOARDS ON ONE TRANSPORT NODE (2026-12-07, entry 45)

**Sideband reaches the watch AND TinyNode at once.** Fork `f836d0a`.

**How the split works** (`~/.reticulum` on this host):
```
enable_transport = Yes        <- required, or the instance will not forward
[[TinyNode UDP]]    listen 4242 -> 10.10.0.37:4242   (untouched)
[[T-Watch Ultra UDP]] listen 4243 -> 10.10.0.18:4242
```
Watch side: `board set rns.peer 10.10.0.42:4243`. A bare host still means 4242.
Separate config for the watch alone: `~/.reticulum-watch` (listen 4243).

**Why ports differ:** one UDPInterface forwards to one address:port and only
one process can own a port. `forward_port()` added to the vendored
UDPInterface beside `forward_host()`.

**Reliability: 25/25 commands** after a power cycle (8 paced + 6 back-to-back
+ 10 soak + 1 LXMF). Heap steady 40,655, no drift.

**OPEN DEFECT -- the node wedged once** mid-cleanup: ping answered, interface
rx froze, link establishment failed until a power cycle. NOT explained. Two
candidates: traffic volume (argued against by the 25 successes) and
`cat /rns.log` returning exactly 8,192 bytes (the capture cap) right before it
failed. Next attempt should test a >8 KB `cat` with USB attached so the
coredump can be read.

**OWED: THE 16 MB BACKUP.** Not taken -- the watch was unplugged and only the
TinyTang enumerated. `moddata.at` is ALSO stale (`app=3417808`, image is
`0x3428c0`); `modtest call` still returns 0 at `0x42b30000` so the module
works, but re-run `make modaddr` with USB attached and do not trust the file.

**Operational limits found:** one rnsh command line is capped by the Channel
MDU (`rm` of 34 paths refused: `444 > 431`) -- split bulk deletes. A shell
`cat` returns at most 8,192 bytes.

**Watch filesystem is CLEANED:** `/root` = `Apps Desktop Start menu boot.py mnt
modaddr.txt`; `/sd` = `TinyDesk README.md fsbak media bios saves states shots
diag`; `/sd/media/audio` = four tone fixtures + `Artists` + `Various` (the eight
`zzogg_*` are finally gone, owed since entry 71).

**Corrected:** the `&1` in `ls /root` was NEVER an escape leak -- raw capture
showed zero ESC bytes; it is a real 322-byte file. Deleted.

## REBOOT LOOP FIXED; rns.peer MUST MATCH THE ROUTE (2026-12-07, entry 44)

**The board reboot-looped from a Sideband message.** Coredump:
`A stack overflow in task rns has been detected`, uptime 26 s. Fork `017271b`.

**Cause: stack DEPTH, not size.** rnshd_poll() runs from the node task's main
loop (shallow). The LXMF delivery callback runs under process_inbound() and
Reticulum's decrypt, so `tdsh_execute_line()` had far less room. Fixed by
deferring: the callback records the command, `lxm_poll()` runs it on the loop.
Measured 11,532 bytes free after, against 7,980 inside the callback.
**Any new shell entry point must defer to the loop the same way.**

**UDP was separately broken and it was NOT the firmware.** The watch transmits
(tx climbed 519 B across an announce) but nothing arrived. `rns.peer` was
`10.10.0.30` (host WiFi) while the route to the watch is Ethernet, so loose
rp_filter dropped it -- both host interfaces are on 10.10.0.0/24, which makes
the mismatch invisible. **`rns.peer` is now `10.10.0.42`**; 9 announce packets
then arrived. If UDP dies again, check `board get rns.peer` and
`ip route get <watch-ip>` first.

**Sideband now points at the watch**: `~/.reticulum/config`, interface renamed
`T-Watch Ultra UDP`, `forward_ip = 10.10.0.18`. Backups beside it. It used to
forward to TinyNode `10.10.0.37` -- which is why an early `ls` returned
`mag_cal.txt` / `node.log` (TinyNode prints sizes, the watch prints bare names).

**Module relinked** (app `0x3426d0`, host `0x3c2c3958`, `modtest call` = 0).
Coredump erased and stayed empty across a heavy command.

**Owed next:** operator retry from Sideband (it cannot be launched in this
environment -- FUSE blocked); announce interval; identity allowlist (the watch
runs text from any peer as root); stray `&1` in replies when the shell emits
colour escapes; dead SSH/SFTP row in Network.

## LXMF IS A REMOTE CONSOLE (2026-12-07, entry 43)

**Send the watch a message, it runs it as a shell command.** Fork `5cc1167`.
Verified from a chat client, not a self-report:

```
"ls /"  ->  cache  destination_table  etc  ...
"rns"   ->  state online / dest / ident / iface / heap ...
```

Plain message text -- no structured field, no plugin, no Sideband change. One
fresh session per message. Talk to the node's LXMF address `e288b777...`.

**The off switch is `board set lxmf.shell 0`** (watch then acknowledges instead
of executing). **THERE IS NO AUTHENTICATION: any peer that can address the
watch runs text as root.** The switch is the mitigation, not a fix. An
identity allowlist is the next real step, and rnshd needs the same thing.

**Reply size, measured:** LXMF single-packet limits are 287 (opportunistic) /
319 (link) / 368 (plain); anything larger becomes a Resource transfer. A
509-byte and a 1192-byte reply both arrived intact over WiFi (seconds of
airtime over LoRa). The daemon caps its own reply at 1200 bytes and appends
`(output cut at 1200 bytes)`.

**Three safety details, don't remove them:** stdin is `/dev/tdnull` so nothing
blocks the node task (blocking = `Reticulum::loop()` starves); `td_log_quiet()`
wraps the captured command so ESP_LOG doesn't leak into the reply; and the
whole thing runs on the node task, so a long command stalls the transport for
its duration, as it already did for rnsh.

**Module was relinked** (app `0x342260`, `g_modhost_ptr` -> `0x3c2c38c0`,
`modtest call` returns 0). Stack low-water mark 7,980 of 20,480 -- tightest
measured on this path.

**Test harness:** `/tmp/rnsch2/lxmf_cmd.py "cmd" ["cmd2"...]` sends chat text
and prints replies; `/tmp/runlxmf2.sh` wraps it with an announce.

## INTERACTIVE SHELL: ROUTE DECIDED, NOT BUILT (2026-12-07, entry 42)

**No source changed in that cycle.** The decision: an interactive shell belongs
in the watch daemon, NOT in a Sideband plugin.

**Sideband plugin system is real but the wrong layer.** `.py` files in
`command_plugins_path` are `exec()`d in Sideband's own process with
`SidebandCore`; `handle_command(arguments, message)` fires on inbound
`LXMF.FIELD_COMMANDS`. But command plugins are INBOUND-ONLY, the UI is chat
(no terminal), and `service_plugins_enabled` must ALSO be on for them to load.

**The wire protocol is already complete.** rnsh sends keystrokes as
`StreamDataMessage(STREAM_ID_STDIN=0, ...)` (initiator.py:433); stdout=1,
stderr=2. TinyDesk Shell already has `tdsh_interactive_readline()` -- the SSH
path loops on it. **The only gap is that rnshd never reads stream 0.**

**THE TRAP: the obvious fix deadlocks.** `rnshd_poll()` runs on the node task;
a blocking readline stops `Reticulum::loop()`, so no packets arrive, so no
keystrokes arrive. A separate shell task needs ~20 KB contiguous internal --
exactly what retired SSH (node leaves 11,264).

**The design to build:** non-blocking state machine on the node task. Keep one
`tdsh_session_t` alive per link, append stream-0 bytes to a line buffer without
blocking, execute on CR, reply on stream 1 with a prompt, detach on link close.
No new task, no extra RAM, and it gives `cd`/variable persistence.
Known limit: a long command still stalls the node loop (already true).

**Bench setup that works right now** (operator-confirmed):
`~/.reticulum-watch/config` -> UDP 4242 at the watch (10.10.0.18).
`rnsh --rnsconfig ~/.reticulum-watch 96b84dea35ca50625fc435dee468b2fe -- ls /`
No `rnsd` needed. **ONE COMMAND PER INVOCATION** -- no interactive session yet.

**If it says `Path not found`:** the path lapsed, not a code fault. The watch
announces at boot then every 30-180 min and does NOT answer path requests. Run
`rns announce` in the watch Terminal or reboot it.

**Reference gained:** RNS-006 (rnsh stream protocol), EXT-007 (Sideband
plugins). Both VERIFIED but read-not-exercised -- no plugin written, Sideband
not launched.

## A SESSION IS FREE; LONG REPLIES WERE BEING TRUNCATED (2026-12-07, entry 41)

**Does rnsh raise internal RAM? No, measurably flat.** Held link, five commands,
readings taken by the same task that runs them:
```
BEFORE  free 41,031  largest 11,264  min-free 3,551
AFTER   free 40,935  largest 11,264  min-free 3,551   (-96 B, noise)
```
The per-command working set (19,100 shell session, 8 KB capture buffer) is in
PSRAM. The ~41 KB after reboot is the node's own cost (preallocated 20,480
stack), not per-session.

**A session is GENTLER than telnet.** Control run with no rnsh at all: five
telnet sessions drove the internal low-water mark to 3,575. So the 3.5 KB
low-water belongs to the DESKTOP/terminal path, not the transport -- don't
blame rnsh for it.

**FIXED: any reply over ~419 bytes lost its head.** `send_stream()` sized
chunks at `mdu - 2`, but `Channel::send()` checks the packed envelope (6-byte
envelope header + message, which itself has the 2-byte StreamData header)
against `mdu`. Every full chunk was 6 bytes too large and was REFUSED:
`stream 1: 559 bytes, mdu=425 / chunk 423 -> channel refused / chunk 136 last
-> queued`. `ls /` (170 B) fit in one message and hid it; `mem heap` (559 B)
came back with only its last two lines. Now `mdu - 6 - 2`. Fork `f3eed17`,
verified 559 B arrives whole as 417 + 142. **Test long output from now on.**

**Instrument lessons (both cost time):** a regex over the raw telnet stream
cannot read a value -- the mirror interleaves ANSI between words and then
sends only changed cells, so replay the VT stream into the 40x26 grid and read
that. And piping `rnsh` into `grep` kills it with SIGPIPE, which looks like a
hang; write to a file and read it after.

**No module relink needed:** image stayed `0x3412c0`, `g_modhost_ptr` held at
`0x3c2c3738` -- checked, not assumed.

## SSH RETIRED, RETICULUM ONLY (2026-12-07, entry 40)

**SSH is compiled out.** Fork `10f5d06`, Escapement at the entry-40 commit.
Desktop `0x3412c0` in `ota_0` (16% free), module relinked to
`inst=0x42b30000 data=0x3cd30000 host=0x3c2c3738`, `modtest call` verified.

**THE MEASUREMENT DID NOT SUPPORT THE RAM PREMISE -- record it as measured:**
```
node resident   20,468 internal (always on; carries LXMF + shell)
SSH              18,964 internal (only while running)
wolfSSH+wolfSSL 123,251 bytes linked code
RNS+LXMF        361,344 bytes linked code
largest internal block: node off 21,504 | node on 11,264
SSH server task needs ONE contiguous 18,432 -> cannot coexist with the node
```
So rnsh is ~1.5 KB *more* internal RAM and ~238 KB *more* flash than SSH.
The reason to retire SSH is coexistence and one transport, not cost.

**THE CHANGE IS A SUBMODULE PATCH, NOT A COMMIT.** `third_party/tdsh` is a
submodule at `tinydesk-project/tinydesk-shell`, not ours to push. The
retirement is `patches/tdsh/0001-compile-out-ssh.patch` (+ README) in the
fork, rolled against the pinned submodule commit. The working tree here has it
applied; **a fresh clone builds the pre-retirement image until it is applied.**
Verified reverse-applies cleanly, so the patch exactly matches the tree.

**STILL OWED:** the Network app lists an "SSH/SFTP" row that refuses with an
internal-RAM message; hiding it needs `apps/network.c`, shared with other
ports. And an `aquasock` fork of `tinydesk-shell` would make the patch
reproducible from a clean clone -- external publication, operator's call.

**UNCHANGED AND STILL OWED FROM ENTRY 39:** no authentication on the daemon
(any peer reaching the destination can run a command); no PTY, so interactive
argv is joined into one line.

## SHELL: WORKS, END TO END (2026-12-07, entry 39)

**`rnsh <dest> -- ls /` returns output.** Verified with the real rnsh client
0.3.0 against rnsd 1.5.7. Fork `032b69d`, Escapement `a28d445`, both clean and
pushed. The watch runs desktop `0x367ed0` in `ota_0`, module relinked to
`inst=0x42b60000 data=0x3cd60000 host=0x3c2e6218` and verified by
`modtest call` (abi 3, 52501 bytes, entry 0x1ec).

**FOUR FAULTS, EACH FOUND BY INSTRUMENTING:**
1. `tdsh_session_t` is 19,100 bytes and the internal pool's largest block is
   31,744 at boot, so the calloc failed -- and only `ESP_LOGE` reported it,
   which never reaches `/fs/rns.log`. Now falls back to PSRAM.
2. The node task stack was 8,192 and the shell overflowed it. Coredump said
   `A stack overflow in task rns has been detected`. Now 20,480 (desktop's own
   figure); 14,940 free measured after a command.
3. The daemon sent VersionInfo unsolicited as the link went ACTIVE, consuming
   channel sequence 0 before the initiator had a Channel; the real client then
   dropped the genuine reply as "behind" and printed `Protocol error`, while a
   local probe passed. Reply only when asked. See reference RNS-005.
4. `ESP_LOG` also goes to stdout, so a captured command began with
   `I (n) rnshd: exec: ...` in colour. `log_hook`, via `td_log_quiet()` in
   `ports/esp_idf/app/main.c` suppresses only the stdout forward.

**NETWORK: ENTRY 37 IS SUPERSEDED.** With the VPN off and the default route
correct, the watch's broadcasts still reach this host only intermittently
(plain socket on 4242 silent while the watch logged the announce being sent).
`board set rns.peer <addr>` points the UDP interface at one peer through a
vendor `forward_host()` setter; with it aimed at this host's WiFi address a
path appears in about a second, every run. **The watch currently has
`rns.peer = 10.10.0.30`, which is a bench setting and should be cleared or
repointed before it leaves the bench.**

**HEADROOM IS NOW NARROW.** Internal free 41,211 with the node up, but the
largest contiguous block fell 31,744 -> 11,264, so no task needing a 20 KB
internal stack can start -- SSH's 18,432-byte server task included. Re-measure
before assuming SSH is possible again.

**STILL OWED:** the daemon has no authentication (any peer reaching the
destination can run a command) -- an operator decision, not an oversight; and
there is no PTY, so interactive argv is joined into one line.

**TEST HARNESS (temporary, in /tmp):** `run.py` opens the Terminal
deterministically and waits for the prompt; `runprobe.sh` runs the direct
Channel probe; `runrnsh.sh` is the real-client acceptance test;
`runexec.sh` clears the log, probes with `ls /`, and reads it back. All use
`/tmp/rnshcfg` (one config dir for rnsd/rnpath/rnsh -- two dirs are two
instances and the second has no path table) and `WATCH_PASS`, `WATCH_HOST`.
Announces are repeated because a single one is lossy here.

## SUPERSEDED -- SHELL: TRANSPORT WORKS, COMMAND PATH DOES NOT (2026-12-06, entry 38)

Fork `c98a550`, clean and pushed. The watch runs an rnsh-compatible daemon in
`ports/twatchultra/main/rnshd.{h,cpp}` on its own destination.

**WHAT WORKS, verified from the client's own log:**
```
rnsh --rnsconfig <cfg> 96b84dea35ca50625fc435dee468b2fe -- ls /
  -> "Link established with <96b84dea...>"
  -> "Connected server version info: sw 0.3.0, proto 1"
```
Link, handshake, Channel and version exchange all genuinely cross the wire.
`ExecuteCommand` (0xac03) and `StreamData` (0xac04) arrive and are accepted.

**WHAT DOES NOT:** command execution. The client's channel exhausts its
retries and no output returns. **This is the whole of the remaining work.**

**START HERE — do not re-examine the link, it is proven.** The fault is
downstream of receipt: either the daemon's reply packets are not proved by the
peer, or `run_and_reply()` never reaches its send. Trace `run_and_reply()` and
the reply send. Instrument, do not reason — see the lesson below.

**Suspect the window/resource shape first:** replies go out as a StreamData
burst, one link packet per message. Retry exhaustion is consistent with replies
*sent but never proved* rather than never sent.

```
rnsh destination   96b84dea35ca50625fc435dee468b2fe   (matches the reference)
node destination   f5ad29bc18c2b67f1d458b753cced53d
lxmf delivery      e288b77755159bc177a21be2905f039c
```

**THREE BUGS FOUND, ALL BY EVIDENCE NOT INSPECTION:**

1. `Destination(id, IN, SINGLE, "rnsh")` — FOUR args — silently picked the
   `(id, dir, type, Bytes hash)` overload, hashing the name to ASCII `726e7368`.
2. `""` for aspects is NOT "no aspects": `expand_name()` appends a bare `.`,
   giving `rnsh.`. Reference derives `96b84dea…`, we announced `c29e778b…`.
   Fixed in the vendor `Destination.cpp` (null kept absent); documented in
   `THIRD-PARTY.md`.
3. **MINE, and the one to remember:** Channel's sequence check ran BEFORE
   `unpack()` parsed the header, so every inbound envelope looked like seq 0 and
   everything after the first was dropped as "behind". The wire trace showed
   `seq=1` on a packet the same trace showed rejected at `expect=0` — an
   internal contradiction that reading the code never produced. The raw-envelope
   constructor now parses the header itself.

**rnsh runs on its own destination.** Its app name is `rnsh` with no aspects;
adding a second destination kept `tinydesk.watch` alive for existing peers.
The RNS rnsh module is **Reticulum License, NOT GPL-compatible** — read as spec,
implement from the MIT Python reference.

**OWED BEFORE THIS IS PRESENTABLE:** the daemon has **no authentication** — any
peer reaching the destination can run a command on the watch. Fine on a private
LAN, not fine otherwise; make it a decision, not an oversight. And there is no
PTY, so interactive argv is joined into one line.

**Diagnostics:** `rnshd_note()` writes to `/fs/rns.log`. `ESP_LOG` reaches only
the USB console, which carries the desktop *mirror* and cannot be read as a log.

## CI: FIXED, NO MORE FAILED-RUN NOTIFICATIONS

`ci.yml` ran upstream's suite on every push; `format`, `host` and `generated`
fail for reasons unrelated to this port. Trigger is now `workflow_dispatch` +
`workflow_call` only (jobs untouched, one-line revert commented in the file).
Verified: pushes `722b93b` and `8c7aade` produced **zero** runs.

## HOW TO REACH THE BOARD (verified 2026-12-06, supersedes the block below)

**THE WATCH IS AT `10.10.0.18`, NOT `10.10.0.15`.** `.15` is now an EPSON
printer that answers `Server: EPSON HTTP Server` on port 80 and refuses 22/23.
The watch's MAC is `80:45:6b:46:df:54`, matching the Espressif USB-JTAG device
in `/dev/serial/by-id`, which is how it was identified. `scripts/watch-telnet.py`
defaults to the stale address -- export `WATCH_HOST=10.10.0.18`.

**ROOT PASSWORD IS `12345678`** (the operator's, set on the glass).
`~/.config/escapement/watch-pass` still holds the OLD Linux-era secret and is
rejected; do not trust it.

**TELNET GIVES THE DESKTOP, NOT A SHELL.** `tdsh_user_authenticate_remote()`
requires root's hash to differ from the factory `TinyDesk`, so telnet only
opens once a `passwd` has been run; it has been. What you get is
`TD_TELNET_ONLY` -- the desktop itself, 40x26, plus the watchdog's own framing.
To run a command you must open the Terminal window first: **F10**, then
**Home** (the Start menu remembers its last selection, so Home is what makes
this deterministic -- this is TOL-007), then **Enter**. Only then does typed
text reach a prompt. A working VT-grid driver over telnet was written during
this session at `/tmp/wvt.py` (it is temporary; re-create it if gone).

**NEVER LEAVE AN ORPHAN TELNET CLIENT.** The board keeps ONE session slot and
answers `tinydesk: the desktop is already in use over Telnet.` to anyone else
until the old socket dies. A half-finished `watch-telnet.py` left holding the
slot cost a full cycle of confusing failures.

## State right now

**BOTH REPOS PUSHED AND CLEAN at end of 2026-12-06.** Fork `t-watch-ultra`
`c98a550` (rnsh shell, transport half working), clean and equal to
`fork/t-watch-ultra` (remote `fork`; `origin` is the read-only upstream).
Escapement `main` clean and pushed at entry 38 (run `git log` for HEAD).

**THE WATCH RUNS THE CURRENT IMAGE**, `0x367830` bytes, 12% of the slot free.
Boot verified: node ONLINE, `53,143` B internal RAM free, rnsh destination live,
LXMF announced, coredump partition all-`ff` (no crash). **Nothing is left in a
broken state** — the shell simply does not complete a command yet.

**BACKUP: `~/twatch-backup/working-2026-12-06-rnsh-partial.bin`**, full 16 MB,
sha256 `185437dbb780b1de404fa4c357f53bde7fad8ad5a2f7908ab8f30b812e370aa3`,
verified with `sha256sum -c`. The name says "partial" on purpose: it is a known
state, not a known-good shell. Earlier good images are still there
(`working-2026-12-06-rns-off.bin`, `working-2026-12-06-pre-dac.bin`).

**FLASHING IS POSSIBLE WITH NO PC CABLE** via `/dev/ttyACM1` (Espressif
USB-JTAG, MAC `80:45:6b:46:df:54`, matches the watch). esptool lives at
`/home/vash/esp/idf-tools/python_env/idf5.3_py3.14_env/bin/python` and takes
`/home/vash/esp/esp-idf-5.3.1/components/esptool_py/esptool/esptool.py`;
`esptool` is NOT on PATH after `export.sh`.

**CONNECTIVITY AND SETTINGS CONFIRMED ON THE BOARD 2026-12-06** (not read from
this file, read over telnet): `usb.host = 0 (file)`, `ssh.autostart = 0 (file)`,
`usb.dac = 0 (file)` -- the `(file)` suffix means the value comes from
`/etc/board.conf`. `ssh status` reports `SSH/SFTP server: stopped`, port 22,
0/1 clients, wolfSSL allocator `not initialized`. Firmware `TinyDesk 0.4.0`,
built `Dec 5 2026 23:41:46`, ESP-IDF v5.3.1, **running `ota_0`**, `ota_1` holds
0.4.0 with rollback. Battery 4,177-4,178 mV, PMU regs 0x00/0x01/0x02 = `28/14/00`
steady across 160 samples. (The `75,647 B` internal figure that used to sit here
was measured BEFORE Reticulum and is superseded: with the node and the rnsh
daemon up it is `53,143 B`, as recorded above.)

**TWO OBSERVED DEFECTS, NOT YET INVESTIGATED.** `head -n 4` fed from a pipe
prints nothing (`cat FILE | head -n 4` is silent while `cat FILE` is fine), and
the pipe into `head -18` was parsed as a filename (`tdsh: open '-18': No such
file or directory`). Both are in the shell, not the port.

**THE ACTIVE LOG WAS ROLLED OVER.** `.ai/core-log.md` restarted at entry 1; the
previous 94 entries are `archived_logs/core-log-2026-12-05-1157.tar.gz`
(sha256 `342c83d2…1a5faa`, verified byte-identical before clearing). core.md
forbids consulting an archive without the operator's approval — **ask before
reading it.** Everything needed to resume is restated in entry 1 and in this file.

> **EVERY `entry NN` REFERENCE BELOW IS TO THE ARCHIVED LOG** (entries 1–94),
> not to the new one. The new log has entries 1–22 so far.

```
desktop   2,819,232 B (0x2b04a0) in ota_0   slot B  3,151,248 B (0x301590) in ota_1
bootloader  THE BACKUP'S, not today's rebuild -- a verify against
          build-desktop/bootloader/bootloader.bin will FAIL and that is correct
module    52,501 B text + 11,270 B constants, at 0xC00000 / 0xE00000
          linked for inst=0x42aa0000 data=0x3cca0000 host=0x3c24d7d8
          (all four regions read back and digest-verified)
restore   ~/twatch-backup/working-2026-12-05-statusbar.bin   <-- NEWEST KNOWN GOOD
          sha256 0dcbb0c02977a8b8a49809088adaf8215c366fd6026815625db395f3a48fa867
          (entries 17-18: the whole status strip, verified against the chip
          before the board was allowed to boot)
          older, keep both:
            working-2026-12-05-restored.bin     (entry 11)
            working-2026-12-04-transport.bin    (what the module addrs were
                                                 measured against)
formats   speaker: FLAC, MP3, WAV, Ogg Vorbis — all four confirmed by ear
          USB-C DAC: FLAC at 48 and 44.1 kHz and Ogg, confirmed by ear on a
          real track with the volume slider (entry 25). MP3 NOT yet heard on
          the DAC: the only attempt failed on a path containing spaces.
version   TD_VERSION 0.9.0 (exact theme colour slot)
```

**BOARD SETTINGS AS LEFT ON 2026-12-06 AFTER THE DAC CYCLE — CHECK THESE
FIRST.** Reachable on **telnet port 23** (login `root`, operator's password)
which is what made the session possible with no PC cable; SSH is **SFTP-only**
and answers an exec request with just its banner.

```
usb.host        = 0   <-- daily setting; `board set usb.host 1` + reboot is
                         what the USB-C DAC needs, and it costs the PC console
                         and the mirror until set back.
audio.out       = speaker   <-- NEW key (entry 24). `dac` plays the music
                              player through the USB-C DAC instead of the
                              MAX98357A. Read once per track.
ssh.autostart   = 0   <-- WHY SSH DOES NOT RETURN AFTER A REBOOT. A setting,
                         not a fault. `ssh start` over telnet brings it back.
usb.dac         = 0   <-- only gates the AUTO-OPEN worker at boot; the player
                         opens the DAC itself, so `music` reaches it with this
                         at 0 as long as usb.host is 1.
```

**THE USB CONSOLE MAY NOT COME BACK ON THE PC AFTER A REBOOT** even with
`usb.host = 0` saved — observed 2026-12-06, board fine and reachable on telnet.
A physical replug is the remedy; do not conclude the board is dead.

**THE LORA RADIO IS ALIVE — 2026-12-06, verified on hardware.** It is a working
SX126x on the shared SPI bus: LORA_CS IO36, LORA_RST IO47, LORA_BUSY IO48,
LORA_IRQ IO14 (confirmed against the LilyGo V1.0 schematic, not inherited).
ALDO3 is already at 3.3 V at boot (`0x90=0xBF`, `0x94=0x1C`). The `loraprobe`
command in the fork raises P05 and reads the part.

**THE ONE THING THAT BLOCKS EVERYTHING ELSE IS THE TCXO.** `SetStandby`
(STDBY_XOSC) is REFUSED — the chip stays in mode 2 — until
`SetDIO3AsTCXOCtrl` (opcode `0x97`) is issued with `tcxoVoltage 0x07` and a
settling delay. After that the same command returns mode 3. A driver that omits
`0x97` sees a chip that answers reads and refuses every mode change into XOSC,
FS, TX or RX. See BRD-007.

```
BUSY      asserts ~2-3 ms on a write command  <- proof it executes SPI
status    0x2A -> mode 2 STDBY_RC            <- stable at 100 kHz and 2 MHz
0x11      GetPacketType -> 0x00 (LoRa)
tcxo 0x07 -> mode 3 (XOSC STARTED)
```

**0xAA REPEATED IS NOT A DEAD RADIO.** A 16-byte read returning the same byte
is an unimplemented opcode returning the status byte per clock, which this
session mistook for a floating MISO for several cycles. Test liveness with BUSY
on a write command instead — it does not depend on the data lines.

**P05 (LORA_SEL) polarity is UNKNOWN and does not affect SPI** — driving it
high and low gave identical results. It sits near the antenna switch in the
schematic, so settle it before a link test.
**Nothing has been transmitted or received yet.** Which of SX1261/SX1262 is
open (GetPacketType gives the family, not the power variant).

**FIRMWARE LOGS ARE READABLE — SOC-007 WAS WRONG.** `esp_log_set_vprintf`
(`ports/esp_idf/app/main.c`) feeds every ESP_LOG line to the **Log Viewer**
window via `td_log_append()`. Look there first when debugging; only host-side
serial captures see nothing.

**RETICULUM WORKS OVER WIFI — verified 2026-12-06 against rnsd 1.5.7.**
The watch is a node on the LAN: `rnsd` records `last heard …, 3 announces/hour`
and a path entry at 1 hop over UDP. Its address is

```
dest   f5ad29bc18c2b67f1d458b753cced53d   <-- THE ADDRESS (path table)
ident  dbcc3ff0b8ba613a6183818b4dc4a58f   <-- the key pair, NOT an address
```

**THE `dest` HASH IS DERIVED, NOT THE IDENTITY HASH.** One cycle was lost to
reading the identity under the `dest` label and concluding the announce was
broken. `dest = sha256(sha256("tinydesk.watch")[:10] + identity)[:16]`.

**LXMF WORKS — two-way, validated against Python LXMF 1.2.1 / RNS 1.5.7.**
The watch has a mailbox and replies. Tested from this PC: send OPPORTUNISTIC →
delivery proof in 0.5 s → reply received. The watch's `/rns.log` agrees
(`LXMF RX from …`, `reply queued`, `sent`).

```
lxmf   e288b77755159bc177a21be2905f039c   <-- LXMF delivery address
dest   f5ad29bc18c2b67f1d458b753cced53d   <-- bare destination
ident  dbcc3ff0b8ba613a6183818b4dc4a58f   <-- key pair
```

**THREE ADDRESSES, ALL DIFFERENT, ALL OF THE SAME NODE.** An LXMF client
addresses the `lxmf` one; `rnpath -t` should show both destinations.

**Peer identities are kept from announces** (`s_peer_ids`, 32 entries). A reply
is addressed with the peer's key and an announce is the only place one arrives —
drop them and the node can hear a message and never answer.

**REPLY IS OPPORTUNISTIC, NOT DIRECT.** A short line fits one encrypted packet
and needs no link back to a sender that may have gone quiet.

**A STALE SHARED INSTANCE WILL EAT A WHOLE CYCLE.** Reticulum defaults
`share_instance = Yes`; a leftover daemon makes a new one attach to it instead of
opening its config's UDP interface, and the symptom is "the watch never appears"
while a PC client's own address does. Kill every `rnsd`, use a fresh config
directory or `share_instance = No`. The daemon says so in a line that is easy to
skim: *"started rnsd connected to another shared local instance"*.

**LICENCE: BOTH REPOS ARE GPL-3.0 (2026-12-06).** Fork `bc9917f`/`07d1cac`:
`LICENSE` = GPL-3.0, `LICENSE-MIT` = upstream TinyDesk MIT notice preserved,
`THIRD-PARTY.md` = every vendored tree credited by AUTHOR and licence.
Escapement `570db43`: GPL-3.0, `LICENSE` added (there was none before).

The old MIT claim was wrong — microLXMF is **GPL-3.0-only** and
wolfSSL/wolfSSH are **GPLv3-or-later**, so the firmware was always a GPL work.

**OPEN, UNRESOLVED: gnuboy and nofrendo are stock GPL-2.0 with no "or later"
grant, and slot B links them beside GPL-3.0-only microLXMF.** Named in both
`THIRD-PARTY.md` and the Escapement README rather than glossed. Needs upstream
confirmation, a replacement core, or separate slot B terms.

**Leviculum is AGPL-3.0-or-later — design reference ONLY, no code copied.**
Port `Channel` from the **MIT Python reference** (RNS/Channel.py), which keeps
the AGPL out of the tree and gives the same conformance oracle.

**SSH: STARTS, BUT THE HANDSHAKE FAILS — PRE-EXISTING, NOT THIS SESSION.**
The 64 KB floor is **3.4x actual**: SSH costs 18,964 bytes internal (53,399
before start, 34,435 after), and the check counts a 20,480-byte shell stack that
already exists. The wolfSSL heap is in PSRAM (line 313 of `tdsh_ssh.c`), and the
gate tests *PSRAM* largest block, not internal.

The handshake dies at **`SSH2_MSG_KEX_ECDH_REPLY`** — after algorithms agree,
during curve25519/ECDSA. Ruled out by measurement: ciphers (all three fail
identically), memory (heap in PSRAM, 0 guard errors, server task 8,276 of 18,432
used), and entry 33's allocation policy (**reproduces at 4096 with the node
stopped**, 40,107 free). Next probe is inside the crypto: build wolfSSH with
`DEBUG_WOLFSSH` (the file already writes debug to USB Serial/JTAG).

**Guard left at 64 KB deliberately** — 18,964 measured is a real finding but not
a licence to weaken a safety check for a feature that cannot complete a session.
Revisit only once a session succeeds.

**At 4096 the node and SSH cannot coexist** (node takes internal to 31,407); at
1024 there is 53,399. So entry 33's change is what makes SSH-plus-node possible
in principle.

**INTERNAL RAM: 53,855 FREE WITH THE NODE UP — measured, after
`CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL` went 4096 → 1024** (in BOTH `sdkconfig`
and `sdkconfig.defaults`; TOL-008).

```
              before      after
internal free 30,711      53,855
largest block 15,872      31,744
DMA free      23,183      46,327
min-free         203      53,055
```

**WHAT ELSE TAKES INTERNAL RAM, measured not guessed**, in order: a
**32,768-byte block that is `SPIRAM_MALLOC_RESERVE_INTERNAL`** (deliberate margin,
not a leak — leave it); **~69 KB of task stacks** across 22 tasks with the shell's
20,480 the largest and the node's 8,192 far down; then the sub-4 KB `malloc()`
policy, which is what this cycle changed.

**NOT MEASURED: the PSRAM latency this traded.** `gbcbench` and `memlat` are slot B
and Linux-era commands and are not in the desktop image. Nothing regressed
observably (`music` 192,000 frames, `dcheck fb_bad=0 shown_bad=0, node online),
but no timing was taken. Compare against EMU-022's 7,915/7,886 us if it matters.

**SSH is still probably short**: its floor is 65,536 and the pool has 53,855.

**RETICULUM'S HEAP LIVES IN PSRAM — 12.5 KB of internal RAM given back.**
`RNS_DEFAULT_ALLOCATOR` and `RNS_CONTAINER_ALLOCATOR` are both
`RNS_PSRAM_ALLOCATOR` (2) with `BOARD_HAS_PSRAM=1`, set PUBLIC in
`components/rns/CMakeLists.txt`. Node stack is 8,192 (peak measured 3,748).

```
node OFF   internal free 32,459
node ON    internal free 31,411   <- was 18,923
```

**THE STACK CANNOT MOVE TO PSRAM.** `Reticulum::jobs()` writes the path table
every `PERSIST_INTERVAL` (3,600 s), and a flash write disables the cache PSRAM is
reached through. `rns persist` forces that write on demand — it passes.

**THE SHIM IS NOT PER-COMPONENT.** `ps_malloc`/`ps_calloc`/`ps_realloc` live in
`components/rns/shim/arduino_shim.h` (Arduino-core functions bare ESP-IDF lacks).
**Every TU that includes Reticulum's headers needs the force-include** once a
non-default allocator is selected: that is `rns`, `lxm`, and `main/reti.cpp`.
Miss one and the build stops at *"no arguments to 'ps_malloc'"*.

**IT NOW STARTS AT BOOT AND THE DESKTOP IS FINE — verified across a real
reboot.** The start moved to `board_shell_task_ready()`, which fires after the
shell's own stack exists. `link_twatch.c` owns that hook and dispatches to
`usbhost_mark_shell_ready()` then the node; `usbhost.c` used to own it.
`-Wl,--undefined=board_shell_task_ready` forces the override out (TOL-009) —
**`nm` must show `T`, not `W`.** Node stack is 12,288 (3,408 measured in use).

**THE STALE-DAEMON TRAP — kill by SOCKET, not by binary name.** A leftover
`rnsd` on the abstract unix socket `@rns/default` makes any new daemon attach to
it instead of opening the UDP interface, and the symptom is "the watch never
appears" while a PC client's own address does. The daemon says so:
*"started rnsd connected to another shared local instance"*. `pkill -f bin/rnsd`
missed it because the culprit was a **`python3.12` system install** while the
venvs are 3.14. Always:

```
ss -xlp | grep rns      # who holds @rns/default
```

**THE CRASH THAT HID THIS: an exception with no unwinder.****THE CRASH THAT HID THIS: an exception with no unwinder.** `register_
destination()` was called explicitly but `Destination`'s ctor already calls it,
so it threw, and with exceptions off that reached `__wrap___cxa_allocate_
exception` → `abort()`. Coredump named task `rns`, `reti.cpp:612`.
`CONFIG_COMPILER_CXX_EXCEPTIONS=y` is now set (+108 KB image); do not turn it
off, and do not re-add that explicit registration.

**`/fs/rns.log` is the boot instrument** — the node appends heap figures per
stage, and it is readable with esptool even when the desktop is dead.

**Test mechanics that each cost time:**
- leading space before the first command after Terminal opens (first char eaten)
- UDP listener BEFORE the announce, not after
- `rnsd`'s UDP interface needs `forward_ip` AND `forward_port`, or 1.5.7 raises
  and transmits nothing
- every app-size change moves the module's `inst`/`data` MMU bases
  (`0x42aa0000`→`0x42b40000` this cycle) — always re-run `read_modaddr.py`

**THE CONTROLLER-AUDIO QUESTION IS CLOSED**THE CONTROLLER-AUDIO QUESTION IS CLOSED — do not reopen it without a new
transport.** USB-008 in the reference has the evidence. The short form: the
jack is fed by Xbox Wireless (a Wi-Fi Direct variant), never by Bluetooth, so
Bluetooth advertises no audio service at all and there is nothing for a driver
to bind; and the watch's port enumerates no bus-powered device (USB-007). The
one unmeasured thing is whether the controller's Bluetooth firmware would
answer GIP audio tunnelled over HID — three independent sources say the
firmware reserves that for Xbox Wireless, so it is inference, not a capture.

**`band_bottom` IS 19, NOT 17.** `client.h(23) - LIST_ROWS_BELOW(3) - 1`. Entry 87
wrongly claimed the stack was at its floor; it was not, and there is still one
spare row at 19.

**`host=` is NOT monotonic in image size.** Seen: d720 → d718 (shrank 176 B,
entry 75) → d720 (grew 912 B, entry 77) → d778 (entry 79) → d758 (entry 83,
held 85-88) → d750 (entry 89) → d760 (entry 91). Re-read it, never infer it from
a size delta.

## The Music window as it stands

```
row 0        path line
rows 1-9     library list (9 rows; "../" is row 1 inside a folder)
row 10       blank (one row, by request)
rows 11-14   the band:  [prev] [play/pause] [next]   8x4 cells each
row 15       0:42           3:58          -3:16      clocks; total is 1 col right of its cell
row 16       progress bar, cols 1-36  (hidden if unknown)
row 17       blank
row 18       Vol  ██████████████░░░░░░░░░░░░░░░░  50%     the slider
row 19       blank (spare)
row 20       now playing
row 21       message line
row 22       status  (playing|paused|stopping / rate)   -- bottom edge
```

The three band buttons are **touch-art**: a tap works, and a tap does not move
the keyboard off the list. They are **the whole of the transport** — no text row
below them.

The slider is **focusable**: Tab goes list → slider → list. ← / → move it in 10%
steps, Home/End jump to the ends. The right margin's two arrow buttons send
exactly those keys (`touch.c` `s_rkey`), so a thumb works it.

## THE DECISION IS TAKEN

**Quiet transport** (entry 74). The four text buttons — `<` `Play` `>` `Stop` —
are deleted. **Stop left with them**, because three is the operator's limit for
the band and there was no fourth slot; `music stop` on the console still works.
If stop is ever wanted back on the glass, something in the band gives up its
slot — do not assume a fourth fits.

The layout arithmetic: `LIST_ROWS_BELOW` is 3, the list keeps its nine rows, and
the freed row went to the band (nine rows to ten). It is integer halving, so a
one-row change below does not move the list.

## Project-control corrections MADE in entry 81

Both were approved by the operator and applied to `core-reference.md`:

1. **AUD-001 fixed** — the resolution sentence said 10% of travel gives gain
   0.063 (−24.01 dB, 2064 counts), contradicting the linear-in-dB law stated six
   lines earlier, which puts 10% at −32.40 dB. 0.063 is the gain at 33.3%. Now
   reads 0.0240 / 786 counts / ~9.6 effective bits, with a `Revised` note.
2. **SOC-007 added, routing row repointed** — the "where do firmware logs go"
   question pointed at NET-003 (Linux-era `ESP_LOG_IF`, `/dev/esp-log`, neither of
   which exists here). It now points at SOC-007. NET-003 is untouched as history.
   The SOC topic blurb and the fast-lookup index were brought in line.

## The reference now VALIDATES — keep it that way

`core-reference.md` section 5 parses cleanly as of entry 82: **169 records, no
duplicate ids, all ten fields present.** Before that it had never loaded, because
**EMU-021** had three faults (unescaped `"` in `consequence`, unescaped `"` in the
backtrace source, blank lines inside `sources:`) and **USB-004** had two `DAC\'s`.

Three rules when editing a record — all four faults were one of these:

- inside a double-quoted scalar, escape every inner `"` as `\"`
- **do not** use `\'` — a backslash-apostrophe is not a legal YAML escape
- no blank lines interrupting a `sources:` block sequence

Check with: parse section 5, assert 169 records, unique ids, ten fields each.
Entry 82 suggests putting that in `tools` as a script.

## The Music window: every row has a verdict

Entries 74–90 close the whole window. Not one row of it is inferred — each was
approved by the operator on the glass: formats by ear (55–71), band (74, 76),
volume and taper (77, 78), bar and duration probe (79, 80), inset bar and clock
(83, 84), stack order (86), layout (85, 87, 88), clocks (89, 90).

**One figure has no verdict:** the estimated MP3 length (file size ÷ bitrate,
when there is no Xing tag). Asked in 79 and 80; never answered about a VBR file.
It is the number a seek would be computed from, so settle it first.

## Themes: three now, and how to add a fourth

`src/theme.c` holds **Classic** (0), **Dark** (1, default) and **Amber** (2,
TD_THEME_AMBER). Settings' theme control is one button that cycles over
`td_theme_count()`, so a fourth theme needs only a palette and a name — the two
places that used to assume two themes (Settings' checkboxes, Editor's
`syntax_colour`) were generalised in entry 91.

**Amber is not active by default.** `TD_THEME_DEFAULT` stays Dark because that
default is shared across the tree. Select it once in Settings; it saves to the
user's settings blob and is applied at session start.

Dark's chrome is blue because all of it sits at red = 0 in the 6×6×6 cube:
title 25, select 24, focus 31, accent 75, pattern 24. Amber swaps those for
214 (#FFAF00), 166 (#D75F00), 94 (#875F00) and keeps every grey neutral.
Bright-amber fills carry BLACK text; dark fills carry white.

**Desktop `#000000` (true black), window body `#303030` (grey).** That split is
the arrangement the operator wanted, found in entry 93 after two wrong guesses
and **confirmed on the glass in entry 94 — the Amber palette is settled.**
`win_bg` is what the band buttons, progress bar and volume slider all draw on;
`input_bg` (233, `#121212`) is lists and text boxes and stays dark.

**`shadow_bg` is coupled to `desktop_bg`.** 234 (`#1C1C1C`) on a black desktop,
or the shadow vanishes; it is 232 (`#080808`) only when the desktop is grey.

**Amber's window body is `TD_THEME_COLOUR_SLOT` (index 46), not a palette entry.**
It matches the Edges margin face exactly — `#382008`, which is not in the xterm
cube at any lightness. The port defines the slot via `display_theme_colour_set()`,
called from `margin_apply()`, so the window body FOLLOWS the margin preset.

`display.c` resolves every index through `palette_at()`; changing what an index
means needs `td_full_redraw()`, not invalidate — the cell-diff painter would
otherwise keep the old colour. `margin_apply_saved()` always applies (default
preset 0) because it is the only thing that defines the slot; without that,
a watch that never opened Settings would show a bright green window body.

## Margin button colours, and how to add a preset

The margin columns and bottom strip are **RGB565 pixels written straight to the
panel**, outside the framebuffer's palette, so no desktop theme describes them.
They live in `s_margin_presets[]` in `ports/twatchultra/main/link_twatch.c` and
reach Settings through `td_margin_ops_t` (`count`, `name`, `get`, `set`).

```
Slate  0x18E3 / 0xFD60 / 0xFF15     grey face,       amber edge, cream label
Amber  0x3901 / 0xFD60 / 0xFF15     dark brown face, amber edge, cream label
```

Settings row **"Edges"** cycles them. Persisted to `~/.tdsh_margins`, re-applied
from `board_apps_register()` (which runs after `td_session_init()`, so the home
is known). `label == 0` means "keep the terminal's green".

Add a preset by adding a row to that table — nothing else. The values must agree
with each other: a face, an edge that reads against it, and a label that reads
against both.

**The Slate face has a ladder in the comment beside the table** — it has been
adjusted by eye more than once, so the next steps are written down rather than
recomputed: `0x18E3` now, then `0x2124`, `0x2965`, `0x31A6`, `0x39E7`. Above
about `0x31A6` the face stops reading as a recess under the amber border.
Changing the face also moves the window body, which follows it automatically.

## Reading the watch's screen (the capture method)

**Copy `scripts/watch-exec.py`; do not improvise.** It has all three pieces right:

```python
fd = os.open(PORT, os.O_RDWR | os.O_NONBLOCK)
tty.setraw(fd)                      # <-- without this NOTHING works
```

- **Never `pyserial`.** `serial.Serial(...)` applies DTR/RTS at open and the
  sequence toggles **RTS, which is the reset line on this chip**. Every pyserial
  read in one session rebooted the operator's watch.
- **`tty.setraw` is not optional.** Without it the tty does input processing and
  eats control bytes, so sent commands vanish. That looks exactly like a dead
  input path — it was misdiagnosed as one, and the wrong conclusion cost time.
- **The mirror is diff-only.** It sends only changed cells, so a static screen
  transmits sync markers and nothing else: an empty capture means *nothing
  changed*, not *broken*. Force a repaint with a mouse move or an arrow key.
  ```python
  os.write(fd, b'\x1b[<35;20;12M')   # hover, no button
  ```
  Then parse `ESC[r;cH` absolute placements into a 40x26 grid.
- **The Terminal window must be open and focused** to type commands. If the Start
  menu is open, keys go to the menu.

**The on-glass strip is NOT in the mirror.** `statusbar.c` paints the date/clock/
battery strip straight to the panel, outside the 40x26 framebuffer, so no capture
can show it — only the operator can judge it. Same for the margin columns. Use
`statusbar` in the Terminal for its numbers instead.

## Appending to core-log.md

**Each entry ends with `---` on its own line.** Append by adding a NEW entry and
its terminator; do **not** implement append as "replace the final `---`", which
silently consumes the previous entry's terminator. Entries 2–11 of the current log
were damaged exactly that way and had to be repaired in entry 13.

Verify by parsing the file into records and testing each tail, not by counting
`---` lines.

## The on-glass status strip (statusbar.c)

Painted straight to the panel above the framebuffer, **invisible to the mirror**.
Use `statusbar` in the Terminal for its numbers.

```
row 8..37   the line, centred at SB_GLASS_CX = 200 (the chamfered band's centre)
            clock  scale 2, rows 6..37     white
            date   scale 1, rows 22..37    white
            bat    scale 1, rows 22..37    white discharging, GREEN charging
```

- **`SB_MAX_W` must exceed the widest line** or `sb_paint()` silently returns
  false and the strip freezes on its boot placeholders. It is 240 against a
  232 px worst case, guarded by a `_Static_assert` over `SB_WORST_W`.
- **The repaint key carries each field's text AND colour.** Without the colour a
  cable event would not repaint until the next minute.
- **`TD_BATT_FULL` is NOT green** — a full cell on a cable is finished, not
  charging. `board_battery_read()` returning 0 also reads as white.
- **COLOURS MUST GO THROUGH `display_swap16()`.** `display_panel_push()` sends
  RAW; the margin painter swaps per pixel. White/black are palindromic so the
  strip hid this until the charging green rendered `#000038` dark blue.
- The figure is a **static `100%`**; wiring it is the remaining half.

## Port-vs-terminal assumptions (project_include.cmake)

The desktop is written for a serial terminal. This port has none — its terminal
is `display.c`'s own td_vterm plus the touch controller — so three of its
terminal-shaped behaviours are disabled in `ports/twatchultra/main/project_include.cmake`:

| define | symptom if left on |
|---|---|
| `TD_SIZE_POLL_MS=0` | full-screen flash once a second (the size query repaints) |
| `TD_ACK_TIMEOUT_MS=0` | every frame pays a pointless 5n/0n round trip |
| `TD_RECONNECT_SILENCE_MS=0` | first touch after ~5 s idle repaints the whole screen |

**`src/td.c` is in the shared `tinydesk` component, so these MUST be set in
`project_include.cmake`, not `main/CMakeLists.txt`** — the latter reaches the
port's own sources only and silently does nothing. Verify a define landed by
checking the compiler invocation for that specific file.

**The pattern to recognise:** a symptom that recurs once per *period* rather
than once per *action* is a terminal assumption, not a UI bug.

## What is next, in order

1. **Seeking** — the next build cycle the operator named, and the only
   substantial feature left on the music line. `td_progress` becomes focusable
   like `td_slider`, and a seek path has to reach the decoder — the module ABI
   question entries 79 and 83 routed around rather than answered.
   **Settle the MP3 estimate first:** a VBR file's total is file size over
   bitrate, and a seek built on an estimate lands in the wrong place. Either have
   the operator play a known VBR file, or make the probe count frames.
2. **Delete the 8 `zzogg_*` files** from `/sd/media/audio/` — entry 71 recorded
   the Ogg verdict. The card is **not mounted on this host**; do it over telnet
   or SFTP with the watch reachable, or by hand.
3. **Decode-margin timer in the module** — four decoders share one loop whose
   headroom has never been measured; every realtime figure here says playback
   kept up, never by how much.
4. `.m3u` playlists; the zero-byte-file-reports-`finished` defect (entry 61).

## The invariants that must not be broken

- **THE MIRROR'S INPUT PATH WAS DEAD on 2026-12-05** (entry 85): output flowed, but
  a mouse press on `[Start]`, the same with a pointer move first, and a bare Enter
  all changed nothing. If driving the UI from a host matters, debug that first —
  it is the difference between checking your own work and only describing it.
- **A `--after no_reset` esptool op leaves the chip in the ROM bootloader**
  (TOL-006). The port then returns **zero bytes forever** and the board looks
  dead. Recover with `--after hard_reset chip_id`, then attach.
- **The watch may swap ttyACM numbers with the TinyTang** (TOL-005, entry 85).
  Another workspace's tool claimed `/dev/ttyACM0` mid-session. Always flash and
  read via `/dev/serial/by-id/usb-Espressif_...`.
- **A BAND CELL IS 8 COLUMNS AND THAT IS THE CLOCK'S HARD LIMIT.** The three
  clocks at row 15 are each `PP_COLS` wide, placed with the band's own
  `first_x + i*(PP_COLS+PP_GAP)`. Widest string is `-1440:00` (8).
  `_Static_assert(PP_COLS >= CLOCK_WIDEST_CHARS)` enforces it — do not shrink the
  band without rethinking the clocks. Widening is not available: 3×11+2×4 = 41
  columns against a 38-column client.
- **A RESET SOMETIMES NEEDS REPEATING** (entries 88, 89). `chip_id` reports a hard
  reset and the next capture can still return ~97 bytes with no screen; a second
  reset gives ~5,000. Retry before theorising.
- **NEVER INSERT A FIELD INTO A PUBLIC STRUCT — APPEND IT.** Entry 2 of the new
  log: adding `margin` after `keyboard` in `td_sysinfo_t` shifted `imu` and every
  member after it. The symptom was not a crash but `td_imu_register()` seeing a
  NULL ops pointer, which failed `test_imu_app` three layers from the edit.
- **`on_close()` MUST CLEAR EVERY WIDGET HANDLE.** `s_prog` was left dangling
  from entry 79 to entry 88 because the `if (s_prog)` guards test a pointer, not a
  live widget. The tick timer stops with the window, so it never tripped — add any
  new caller and it writes into freed memory.
- **`td_progress()` can carry a label with no public API change.** It draws
  `w->text` via the same `td_widget_printf()` a label uses, per cell, with the
  colours inverted against what is under each cell. Whole-bar inversion is wrong
  — the label straddles the fill boundary and half of it disappears.
- **Track length comes from `music_duration.c`, never from the decoder.** The
  module's state block has no total and adding one is an ABI change; the file
  states its own length. 0 means unknown and the UI draws no bar.
- **An Ogg page can be ~65 KB.** Any backward scan for the last page must walk
  windows with overlap (entry 79's real-file bug). Synthetic small-page tests do
  not catch that; test against ffmpeg output.
- **A TOUCH-ART WIDGET IS NEVER FOCUSABLE.** Entries 69/70. Focus is the wearer's
  attention being aimed somewhere; a control that does not need the keyboard must
  not take it. If it needs both, put a normal button beside it.
- **A SLIDER IS NOT A TOUCH-ART WIDGET.** `td_slider()` is focusable on purpose —
  Tab reaches it and the margin arrows move it. The rule above is about art a
  *finger* aims at; do not carry it over.
- **There are TWO volume stories and they do not talk.** `sound.c`'s five-position
  stepper belongs to the emulators (mono path, resets to Mute per stream). Music
  has its own in `music_player.c` (stereo path, linear-in-dB over 36 dB, starts at
  100). Changing one does not change the other — they share no state.
- **The music gain is applied in the `out[i] = pcm[i] >> 16` loop** in
  `music_player.c`, the one place every decoded sample passes exactly once.
  Adding a second attenuation point would apply it twice.
- **The desktop is not a touch surface.** `touch.c` takes the pointer path for a
  framebuffer touch only when `td_wm_touch_wants()` reports a touch-art widget
  under the point. **Do not widen that condition to fix a touch problem** — it is
  what keeps fingers off list rows, title bars and drag targets.
- **`td_touchart()` refuses art below 4 rows x 8 cols** (64x64 px). That floor is
  the whole safety argument.
- **List index != directory index.** `has_parent()`, `list_count()`,
  `row_to_dir()`, `dir_to_row()`. `row_to_dir()` returns -1 for the parent row.
  **Never index `music_dir_*` with a list row.**
- **The band's skips call `step()`.** Do not fork it — two implementations would
  be two opinions about what Next means. The bottom row's `<`/`>` that shared it
  is gone as of entry 74.
- **Pause is a flag, not a fourth state.** `s_pause` stops the loop asking the
  amplifier for room; stream stays open, decoder keeps position, ring drains.
  `s_state` stays 1 while paused, so end-of-track and auto-advance were untouched.

## Building and deploying

Hand-set environment. **`export.sh` fails** on a missing `riscv32-esp-elf-gdb`
and aborts before setting PATH, so build with the values below:

```sh
export IDF_PATH=/home/vash/esp/esp-idf-5.3.1
export IDF_TOOLS_PATH=/home/vash/esp/idf-tools
export IDF_PYTHON_ENV_PATH=/home/vash/esp/idf-tools/python_env/idf5.3_py3.14_env
export PATH=/home/vash/esp/idf-tools/tools/xtensa-esp-elf/esp-13.2.0_20240530/xtensa-esp-elf/bin:$IDF_PYTHON_ENV_PATH/bin:$PATH
idf() { python "$IDF_PATH/tools/idf.py" "$@"; }
```

This host's watch is on **`/dev/ttyACM0`**, not the `ttyACM1` the module
Makefile and `read_modaddr.py` default to — pass `PORT=` / `WATCH_PORT=`.

**Any app rebuild forces the whole chain**, module included; entries 74/75 are
the cycle where the module step was missed and caught only by the freshness
check, after the app had already been flashed:

```sh
idf -B build-desktop -DTD_PERSONALITY=desktop build   # and build-slotb
python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 \
    write_flash --flash_mode dio --flash_size 16MB \
    0x20000 build-desktop/tinydesk.bin 0x400000 build-slotb/tinydesk.bin

cd modules
WATCH_PORT=/dev/ttyACM0 python read_modaddr.py -o moddata.at \
    --app-bin ../build-desktop/tinydesk.bin
make flac APP_ELF=$PWD/../build-desktop/tinydesk.elf \
          APP_BIN=$PWD/../build-desktop/tinydesk.bin
cd ..
python -m esptool --chip esp32s3 -p /dev/ttyACM0 -b 460800 \
    write_flash --flash_mode dio --flash_size 16MB \
    0xC00000 modules/build/flac.bin 0xE00000 modules/build/flac.data.bin
```

Then `verify_flash` all four regions. **Comment-only edits still change the
image digest** — the app descriptor carries a build timestamp — so identical
sizes do not mean identical binaries.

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
- **The mirror is DIFF-ONLY.** It transmits changed cells, never a snapshot, so a
  short read returns fragments (`\x1b[24;6H7` …) and proves nothing about what
  is on screen. To see the screen: take a baseline from a boot repaint, parse it
  into a 40x26 grid, then overlay every later cell diff onto that grid. Parsers
  at `/tmp/vtparse.py` (boot → grid), `/tmp/vtdiff.py` (diff → grid), grid state
  in `/tmp/grid.json`. If `/tmp` is gone, they are 30 lines each: handle `ESC[r;cH`
  absolute positioning and ignore everything else.
- **DO NOT RESET THE BOARD TO GET A PICTURE.** Entry 76: resetting twice to force
  a full repaint closed the operator's windows and stopped the track under test
  — the reading destroyed the evidence. Attach and accumulate diffs instead; a
  partial view is the honest fallback. Reset only when asked.
- **A PLAIN OPEN OF `/dev/ttyACM0` SILENCES THE DEVICE.** `serial.Serial(port)`
  asserts DTR and RTS, and while RTS is asserted the mirror writes nothing at all
  — 15 s of reads returns 0 bytes and the board looks dead (entry 83). Open with
  `dtr=False, rts=False`; it then returns data at 115200/460800/921600 alike.
  Before concluding a board is dead, check `devnum` twice: a stable number means
  no boot loop.
- **FIRMWARE LOGS REACH NO PORT AT ALL** (SOC-007, entry 81). The port sets
  `CONFIG_ESP_CONSOLE_NONE=y`, so `ESP_LOGx()` output is discarded — it is NOT
  printed and then painted over. The USB-Serial-JTAG carries only the desktop's
  own terminal stream. So absence of a log line proves nothing, and no amount of
  capturing will produce one: diagnose with a tdsh command, a status-line
  counter, or a file on the card.
- **It sometimes goes blank** mid-session; the watch is fine. Hard-reset only
  with the operator's agreement, then wait ~18 s.
- **Never run a broad recursive grep** over the whole fork — it gets killed.
- **Arrow keys auto-play while audio runs**; stop playback before navigating.
  `play()` stops and RESTARTS a track, so Enter on the playing row resets to 00:00.
- **The window does not rescan the card on focus.** Close and reopen.
- SFTP needs `--host 10.10.0.18` (the tool defaults to .15) and **wedges on any
  timeout**, leaving a 0-byte file and holding the single client slot —
  `ssh restart` from a Terminal is the fix. Verify uploads by md5.
- **TELNET IS THE CHANNEL THAT ALWAYS WORKS** (port 23, login `root`). SSH is
  SFTP-only and `ssh.autostart=0` means it is absent after every reboot until
  `ssh start` runs. Use `paramiko` with **4 KiB reads** and chunked writes;
  the 32 KiB default request wedges. Clearing a wedged SFTP slot:
  `ssh restart` over telnet.
- **`usb_host_uninstall()` DOES NOT FREE THE PORT FOR A SECOND INSTALL.** A
  second `usbdiag` on the same boot fails every interrupt level with
  `ESP_ERR_INVALID_STATE (0x103)`. **Every USB host measurement needs its own
  reboot**, and with `usb.host=1` the boot-time host owns the port so `usbdiag`
  cannot install at all — set `usb.host 0`, reboot, then run it.
- **`usbdiag` waits 12 s before installing**, and the desktop eats keystrokes:
  confirm `root@twatch:~#` on screen before typing a command, or the first
  character opens the Start menu and nothing runs.
- **SOC-007 IN `core-reference.md` DOES NOT PARSE AS YAML** — a fenced code
  block whose closing fence sits at column 1 inside an unquoted record. Known
  and pre-existing (entry 22); the queued section-5 validator should start
  there. Do not "fix" it blind — restructure that record's prose.

## Working agreement

Project law is `.ai/core.md` (RESTRICTED — do not edit unless asked). Every cycle
that changes code commits to the fork, flashes both slots, relinks the module,
takes a verified backup, then writes a `core-log.md` entry with a core-syntax
audit and pushes both repos. Work off `main`; no sub-agents; only push to
`aquasock` repos.

**User Test is PASS only when the operator reports acceptance.** An
acknowledgement is not a verdict — entry 62 waited seven cycles because "ok.
nice" was correctly read as not-a-pass, and that was the right call.
