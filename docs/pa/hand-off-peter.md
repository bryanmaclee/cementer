# Hand-off — Peter (live)

`as of: P8 close · 2026-07-19 · operator: peter` (machine: **garage/shop desktop** — hostname `AdiPDesk`, user `poliv`, clone `C:\Users\poliv\Documents\GitHub\cementer`; Pi: **CementSerial**, user `serial123`, reached at `cementserial.local` over WiFi — IP is network-dependent)

> Peter's per-operator hand-off (multi-operator partition, S6). Optimize for Peter's next-session pickup.
> Peter's PA rewrites this at his wraps; Bryan does not edit it (CODEOWNERS -> Peter).
>
> **Session-start order (multi-operator):** fetch -> `git worktree add .coord coord` (if absent) -> read
> `.coord/ledger.md` tail + `.coord/claims/bryan.md` + `.coord/inbox/peter/` -> THEN this file +
> `status.md`/`changelog.md` on `main`. Shared truth = `status.md` + `changelog.md`; live coordination =
> the coord branch.
>
> **Machine note:** three machines — the **garage/shop desktop** (`AdiPDesk`/`poliv`, did P3-P6 **and P8**),
> the **field laptop** (`P-Tech1`/`pjoli`, did P7 field work), and the **cementer laptop** (the production
> DAQ consumer, runs the Intellisense job software, **never runs Claude**). Auto-ID at session start with
> `hostname`+`whoami`. **P8 was the garage desktop** (bench build territory) — the P7 header's "field laptop"
> was that session's machine, not this one.

## > P8 close (2026-07-19) -- doc-currency + Amphenol build prep; field-ref sheet issued; awaiting pinout data

**RESUME POINT for P9 = wire/solder the v2 Amphenol pass-through, once the operator returns with the traced
6-pin Amphenol pinout.** P8 was a light garage-desktop session: synced this clone (the P3-P7 docs PR **merged**
to `main` since P7), locked the connector **gender/direction** design question, and produced a **portable field
reference** for the Amphenol pinout trace + wiring. No hardware built yet — the operator paused to go trace the
Amphenol pinout on the bench. **Next input needed from the operator: TXD pin #, GND pin #, and how many of the
6 Amphenol pins are populated.** Then: fold the mapping into `scope.md`, regenerate the field sheet with real
pin numbers, and produce the wire-by-wire build sheet.

### Operator's roadmap (directive — Intellisense parallel-splitter MVP before Totco)
1. ~~**Field test the Intellisense DAQ unit** (DB9 split-off)~~ ✅ **DONE P7 2026-06-29** (steps 2 + 3 PASSED).
2. **Build the v2 hardware prototype with the Amphenol connectors** — the **permanent inline pass-through**
   (data + GND pass straight through on **passive continuous conductors** to a 2nd Amphenol; opto branches off
   the same node; stays inline + broadcasts WiFi in parallel). **← WE ARE HERE.** Prereq: **map the 6-pin
   Amphenol pinout** (operator tracing next).
3. **Garage-test the Amphenol prototype** through the same bench gate, **then field test** it.
4. **Intellisense parallel-splitter MVP done BEFORE Totco.** Totco stays deferred until then.

### What P8 settled (durable — don't re-litigate)
- **Connector gender/direction is a NON-ISSUE for one proto.** The passive listen tap is **direction-agnostic**:
  it only reads TXD referenced to GND, and Intellisense is transmit-only (one driver, no contention), so
  insertion orientation can't matter. **No gender-benders needed** — the operator inserts at the consumer-side
  inline junction, which is upstream-independent of the pump-side gender variation (some pumps present male from
  the DAQ, some female). The cable is a continuous harness, so a given through-wire carries the same signal
  regardless of which side is male.
- **The ONE real trap is pin MIRRORING across a gender change** (male/female faces mirror), NOT direction. Fix:
  wire the proto's two connectors together **by metered continuity, not by visual pin position** — buzz
  TXD-IN↔TXD-OUT and GND-IN↔GND-OUT to confirm. Folded into `scope.md` "v2 field form factor".

### Field-reference deliverable (P8)
- **`Amphenol Proto.pdf` on the operator's desktop** (3 pages): Part 1 = pinout-trace procedure (continuity
  from the known DB9 pin2=TXD/pin5=GND + a live −5.5 V probe cross-check, with a fill-in table); Part 2 =
  wiring diagram + component table + the 3 invariants; Part 3 = verify-before-trust checklist + the P6 solder
  gotcha. Purpose (operator directive): a **printable/offline sheet so no Claude login is needed in the field.**
- **Source is version-controlled:** [`docs/changes/serial-split-tap/amphenol-proto.html`](../changes/serial-split-tap/amphenol-proto.html).
  Regenerate the PDF: `msedge --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="<out>.pdf"
  "file:///<abs-path>/amphenol-proto.html"`. **Update it next session** with the real traced pin numbers in
  the Part-1 table + Part-2 diagram blanks.

## ! OPEN -- for P9
1. **Wire/solder the v2 Amphenol proto** (above) — blocked on the operator's traced pinout. Then garage-gate
   (same step-1 recipe) -> field.
2. **Regenerate the field-ref sheet** with the real Amphenol pin numbers filled in (currently blanks).
3. **Totco — DEFERRED** until the Intellisense parallel-splitter MVP is done (operator directive). When
   resumed: same circuit, 2nd 6N137 channel, 9600 8N1, `Rin` 1.5 k; DTR-gated so validate via coexistence;
   pin-4 DTR jumper confirm test; map the 6-pin Amphenol pinout.

## Coord state (the `.coord` worktree -- RETAINED across sessions on purpose)
- `.coord` worktree on branch `coord`. Fast-forwarded `4137f96 -> 3f01295` at P8 start (was 2 behind — P7's
  close block, pushed from the field laptop, wasn't on this clone). P8 close block **pushed direct** this wrap.
  `claims/peter.md` reset to **idle**.
- **Do NOT remove the `.coord` worktree** -- it's the live coordination channel. (Recreate on a fresh clone
  with `git worktree add .coord coord`.)
- **Bryan:** claim idle (B6 closed). `bryan/flobase-reconcile` branch still present (flobase tooling only —
  `.claude/CLAUDE.md` fenced region + `.pa-base/profile`; no source / no PA-doc change, no coord OPEN block).
  **No contention** with the serial-split arc.

## Environment caveats (garage desktop `AdiPDesk` + Pi) -- IMPORTANT, reusable
- **This clone path:** `C:\Users\poliv\Documents\GitHub\cementer` (garage desktop). The **field laptop** is
  `C:\Users\pjoli\...` (separate clone; sync only via `origin`). Cross-machine: **always `git fetch` + ff both
  `main` and the `.coord` worktree at session start** — P8 opened with `main` behind (P3-P7 PR had merged) AND
  `.coord` 2 behind (P7's pushed close block).
- **Toolchain here:** Go **1.26.4**, Node present, `web/dist` built. `make`/`gh` **NOT installed**; run recipes
  directly; drive GitHub via REST with the cached git token (external writes need operator OK).
- **Git config (re-check at session start):** `core.hooksPath=scripts/git-hooks` ✅ · `core.autocrlf=false` ✅
  (both correct at P8). Probe: `git config core.hooksPath` + `git config core.autocrlf`.
- **PDF / browser rendering (P8 finding — reusable):** the operator's default browser is **Opera** (Chromium),
  but **Opera blocks headless mode** — `opera --headless ... --print-to-pdf` **hangs and produces nothing.**
  For any HTML→PDF render use **Edge headless** instead (`C:\Program Files (x86)\Microsoft\Edge\Application\
  msedge.exe --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=...`). Use Opera only for
  *interactive* browsing (operator preference). Also: a hung browser call launched via the **PowerShell tool**
  wedged all later `pwsh` spawns (`EPERM uv_spawn`); recover by `TaskStop`-ing the hung task and/or driving the
  render from the **Bash tool** (different shell binary) — Bash ran Edge cleanly.
- **Desktop path:** `C:\Users\poliv\Desktop` (operator does **NOT** use OneDrive — no redirection). Resolve via
  `[Environment]::GetFolderPath('Desktop')`.
- **Pi reach:** put the Pi + laptop on the same network (phone hotspot in the field); `ssh serial123@cementserial.local`
  + browser `http://cementserial.local:8080`. If `.local` won't resolve, grab the Pi IP from the network's
  device list. `ERR_CONNECTION_REFUSED` on :8080 = Pi reachable but cementer not running (SSH in + start it).
- **Pi UART:** `/dev/serial0 -> ttyS0` (mini-UART). console **OFF** + hardware **ON** (`enable_uart=1` locks the
  clock so 19200 is accurate). A reboot can reset it to the 9600 trap -> garbage at 19200; re-check. cementer
  sets its own port baud via `-baud` (defaults **9600** -> pass `-baud 19200`). Device flag = **`-serial`**
  (NOT `-source`, a replay file).
- **Cross-compile recipe (laptop PowerShell):** `$env:GOOS='linux'; $env:GOARCH='arm64';
  $env:CGO_ENABLED='0'; go build -o cementer-arm64-new ./cmd/cementer` then reset the env vars; CGO-free
  (modernc SQLite). `scp cementer-arm64-new serial123@<pi>:~/` (note the `:~/`; stop the running binary first —
  a live ELF = "text file busy"). Web UI needs a real `web/dist` (`cd web && npm run build`, Node >= 20).
- **Shell confusion is the #1 time-sink:** laptop = PowerShell (`$env:`, `.\`, `scp`, drive letters); Pi = bash
  (`~/`, `kill`, `pkill`, `stty`, `cat`, `&`). Background a Pi process with `... > ~/cementer.log 2>&1 &`.

## State as of P8 close
| Item | State |
|---|---|
| `main` | `077b579` (P3-P7 docs PR **#12 merged**; this clone synced `ac2dd16 -> 077b579` at P8 start). P8 wrap docs land via a fresh PR |
| Active arc | `serial-split-tap` — Intellisense DB9 split-off **field-verified** (P7); building the **v2 Amphenol pass-through** next |
| Blocker | operator tracing the **6-pin Amphenol pinout** (TXD/GND pins + populated count) — needed before wiring |
| Proto board | soldered, validated bench (P6) + field (P7); `Rin` locked 1 k. v2 = same circuit re-fronted onto Amphenols |
| Field-ref | `Amphenol Proto.pdf` (operator desktop) + source `docs/changes/serial-split-tap/amphenol-proto.html` (regen via Edge headless) |
| Pi binary | `~/cementer-arm64-new` (has `-format`); reached via `cementserial.local` |
| Feature branch | `peter/p3-doc-currency` **merged + deleted** (PR #12). P8 wrap on a fresh `peter/p8-*` branch |
| coord | ff'd to `3f01295` at P8 start; P8 close block pushed direct; `claims/peter` idle |
| Tests | hardware/docs arc (zero Go source change) -- `go vet ./...` ok · `go test ./...` ok (api/daqformat/printcfg/store pass) |
| Bryan | idle (B6 closed); `bryan/flobase-reconcile` present (flobase tooling, no contention) |
| Next | operator returns with Amphenol pinout -> wire/solder v2 proto -> garage gate -> field. Intellisense MVP before Totco |
