# Hand-off — Peter (live)

`as of: P9 close · 2026-07-29 · operator: peter` (machine: **field laptop** — hostname `P-Tech1`, user `pjoli`, clone `C:\Users\pjoli\Documents\GitHub\cementer`; Pi: **CementSerial**, user `serial123`, reached at `cementserial.local` over the phone hotspot — IP is network-dependent)

> Peter's per-operator hand-off (multi-operator partition, S6). Optimize for Peter's next-session pickup.
> Peter's PA rewrites this at his wraps; Bryan does not edit it (CODEOWNERS -> Peter).
>
> **Session-start order (multi-operator):** fetch -> `git worktree add .coord coord` (if absent) -> read
> `.coord/ledger.md` tail + `.coord/claims/bryan.md` + `.coord/inbox/peter/` -> THEN this file +
> `status.md`/`changelog.md` on `main`. Shared truth = `status.md` + `changelog.md`; live coordination =
> the coord branch.
>
> **Machine note:** three machines — the **garage/shop desktop** (`AdiPDesk`/`poliv`, did P3-P6 + P8),
> the **field laptop** (`P-Tech1`/`pjoli`, did P7 + **P9**), and the **cementer laptop** (the production
> DAQ consumer, runs the Intellisense job software, **never runs Claude**). Auto-ID at session start with
> `hostname`+`whoami`.

## > P9 close (2026-07-29) -- Amphenol pinout CONFIRMED; build sheet folded into the field-ref + PDF in-repo

**RESUME POINT for P10 = wire/solder the v2 Amphenol pass-through proto**, then garage-gate -> field. The
last blocker (the traced pinout) is **resolved** — no build happened this session because the operator was
**not at the bench**. Everything needed to wire it is now in the repo (field-ref HTML + PDF + `scope.md`).

### The confirmed Amphenol pinout (P9 — the P8 blocker, now closed)
Pins labelled **a–f** on the field Amphenol:
- **c = TXD** · **a = GND** · **d = GND** (a↔d bridged — **one doubled ground**) · **b, e, f = unused**.
- **Signal ground FLOATS free of chassis** — no pin buzzes to the connector shell. This is deliberate
  ground-loop isolation on the pumping unit. **Design consequence (load-bearing): never bond the pump's a/d
  ground to Pi ground anywhere** — the 6N137 optical barrier is the ONLY permitted bridge between the two
  domains. The floating ground is *why* the galvanic isolation matters here, not just nice-to-have.
- **How confirmed:** DC-sign + continuity, NOT the DB9 cross-check (harness was **not reachable** this
  session). a/d idle **~+6.5 V above c** → c is the −6.5 V RS-232 mark = TXD (matches the Intellisense
  −6.35 V P4 / −5.5 V P7). Continuity: a↔d beeps (one net), c isolated, nothing to shell.
  ⚠ **The DMM sign is treacherous on a live data line (P7 lesson) — the pinout stands on the continuity +
  the mark-polarity reasoning; the live UART decode is the FINAL gate.** If c/a were somehow swapped it just
  won't decode (passive listen, nothing at risk) — swap and re-run.

### v2 wiring (folded into `scope.md` + the field-ref)
Inline adapter, two Amphenols IN↔OUT. Jumper every live pin straight across on **passive continuous copper**:
**c-IN↔c-OUT (TXD), a-IN↔a-OUT + d-IN↔d-OUT (GND)**; b/e/f left open. Opto branches off the **c (TXD) /
a (GND)** node. Circuit = the proven P6/P7 proto unchanged: `Rin` **1 k**, 6N137 (VE→Vcc, 0.1µF decouple),
1N4148 antiparallel, Vo→Rpu 1k→**3.3 V (never 5 V)** + Vo→Pi GPIO15/RXD pin 10. ⚠ **Wire the two connectors
by METERED CONTINUITY, not visual pin position** (male/female faces mirror — the P8 trap). TVS (P6KE12CA,
12 V — correct for this ~±6.5 V line) is **field-hardening only; do NOT populate for the garage bench**.

### Deliverables landed this session (docs-only; zero Go source change)
- **`docs/changes/serial-split-tap/amphenol-proto.html`** — Part 1 now has a **CONFIRMED banner + filled pin
  table**; Part 2 diagram blanks filled (TXD=c, GND=a, d=2nd bridged ground straight through); footer -> P9.
- **`docs/changes/serial-split-tap/amphenol-proto.pdf`** — **NEW, version-controlled in-repo** (operator
  directive this session: "put this as a .pdf in the repo" — supersedes P8's desktop-only PDF). Rendered via
  Edge headless. **Regenerate whenever the HTML changes** (recipe in env caveats below).
- **`scope.md`** "v2 field form factor" — pinout marked ✅ DONE P9 with the full mapping + wiring + the
  never-bond-grounds rule; field-ref paragraph updated (PDF now in-repo).

## ! OPEN -- for P10
1. **Wire/solder the v2 Amphenol proto** (above) — the operator returns to the bench. Then garage-gate (same
   step-1 recipe: `cementer -serial /dev/serial0 -baud 19200 -format intellisense` -> clean 14-field frames +
   live chart) -> field (coexistence: consumer clean with Pi powered AND unpowered).
2. **PR `peter/p8-amphenol-fieldref -> main`** carries P8 **+ P9** docs — **OPEN, refreshed at P9 push**, still
   **unmerged** (CODEOWNERS routes it to Peter; merge when the operator authorizes). NOTE the branch name says
   "p8" but now carries P8+P9 (prior pattern: `peter/p3-doc-currency` carried P3-P7).
3. **Totco — DEFERRED** until the Intellisense parallel-splitter MVP is done (operator directive). When
   resumed: same circuit, 2nd 6N137 channel, 9600 8N1, `Rin` 1.5 k; DTR-gated so validate via coexistence;
   pin-4 DTR jumper confirm test; map its 6-pin Amphenol pinout.

## Coord state (the `.coord` worktree -- RETAINED across sessions on purpose)
- `.coord` worktree on branch `coord`. ff'd to `2d272e5` at P9 start (Bryan's P8 "main advanced" notice). P9
  close block **pushed direct** this wrap; `claims/peter.md` reset to **idle**.
- **Do NOT remove the `.coord` worktree** — it's the live coordination channel. (Recreate on a fresh clone
  with `git worktree add .coord coord`.)
- **Bryan:** claim idle. `bryan/flobase-reconcile` branch still present (flobase tooling only —
  `.claude/CLAUDE.md` fenced region + `.pa-base/profile`; no source / no PA-doc change). **No contention.**

## ⚠ P9 incidents (reusable — don't re-pay)
- **Bash-tool CWD drift bit hard.** A persisted `cd .coord` from earlier made the Bash tool's CWD the `.coord`
  worktree, so a bare `git checkout -b peter/p8-amphenol-fieldref` **switched the `.coord` worktree off the
  `coord` branch** (the `coord` branch itself was untouched). Fixed with `git -C <.coord> checkout coord` +
  `git -C <main> checkout <branch>`. **Lesson: use `git -C <abspath>` / absolute paths for every git op —
  never trust the tool CWD across calls, especially with the `.coord` worktree live.**
- **Safety-classifier outage (transient).** Bash + PowerShell repeatedly returned "temporarily unavailable,
  cannot determine safety" for any non-trivial command (git, Edge launch) while a bare `echo` passed. Not a
  repo/command fault. **Recovery = wait and retry**; file edits (Read/Edit/Write) don't route through the
  classifier, so doc work continued through it. Eventually cleared and the render + wrap ran normally.

## Environment caveats (field laptop `P-Tech1` + Pi) -- IMPORTANT, reusable
- **This clone path:** `C:\Users\pjoli\Documents\GitHub\cementer` (field laptop). The **garage desktop** is
  `C:\Users\poliv\...` (`AdiPDesk`; separate clone; sync only via `origin`). Cross-machine: **always fetch +
  ff both `main` and the `.coord` worktree at session start.**
- **Toolchain here:** Go **1.26.4**, Node **24.17.0**, `web/dist` present (built). `make`/`gh` **NOT
  installed**; run recipes directly; drive GitHub via REST with the cached git token (external writes need
  operator OK).
- **Git config (re-check at session start):** `core.hooksPath=scripts/git-hooks` ✅ · `core.autocrlf=false` ✅.
  Probe: `git config core.hooksPath` + `git config core.autocrlf`.
- **HTML→PDF render (reusable):** operator's default browser is **Opera (Chromium) but it BLOCKS headless**
  (hangs, no output). Use **Edge headless** from the **Bash tool** (a PowerShell-tool hung-browser call once
  wedged later `pwsh` spawns — EPERM):
  `"/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --disable-gpu
  --no-pdf-header-footer --print-to-pdf="<win-abs>.pdf" "file:///<win-abs>.html"`. The Chromium
  `task_manager` ERROR line is benign — the PDF still writes.
- **Pi reach (field):** Pi + laptop on the **phone hotspot**; `ssh serial123@cementserial.local` + browser
  `http://cementserial.local:8080`. If `.local` won't resolve, grab the Pi IP from the phone's device list.
  `ERR_CONNECTION_REFUSED` on :8080 = Pi reachable but cementer not running (SSH in + start it).
- **Pi UART:** `/dev/serial0 -> ttyS0` (mini-UART). console **OFF** + hardware **ON** (`enable_uart=1` locks
  the clock so 19200 is accurate). A reboot can reset it to the 9600 trap; re-check. cementer sets its own
  port baud via `-baud` (defaults **9600** -> pass `-baud 19200`). Device flag = **`-serial`** (NOT `-source`,
  a replay file). Pi binary `~/cementer-arm64-new` (has `-format`); field data `~/cementer-fieldtest/`.
- **Cross-compile (laptop PowerShell):** `$env:GOOS='linux'; $env:GOARCH='arm64'; $env:CGO_ENABLED='0';
  go build -o cementer-arm64-new ./cmd/cementer` then reset env vars; CGO-free (modernc SQLite). `scp
  cementer-arm64-new serial123@<pi>:~/` (stop the running binary first — a live ELF = "text file busy").
  Web UI needs a real `web/dist` (`cd web && npm run build`, Node >= 20) embedded at build time.
- **Shell confusion is the #1 time-sink:** laptop = PowerShell (`$env:`, `.\`, `scp`, drive letters); Pi =
  bash (`~/`, `kill`, `pkill`, `stty`, `cat`, `&`). Background a Pi process with `... > ~/cementer.log 2>&1 &`.

## State as of P9 close
| Item | State |
|---|---|
| `main` | `077b579` (unchanged; PR from `peter/p8-amphenol-fieldref` = P8+P9 docs OPEN + refreshed, unmerged) |
| Active arc | `serial-split-tap` — **v2 Amphenol pinout CONFIRMED** (c=TXD, a·d=GND bridged, floating); next = wire/solder |
| Blocker | **cleared** — pinout traced. Next need = operator at the bench to build the proto |
| Field source | a real Intellisense DAQ; Amphenol **c=TXD, a·d=GND**, ~±6.5 V, ground floats from chassis |
| Proto circuit | proven P6 bench + P7 field; `Rin` locked 1 k; v2 = same circuit re-fronted onto Amphenols |
| Field-ref | `amphenol-proto.html` (pins filled) + **`amphenol-proto.pdf` (NEW, in-repo)** — regen via Edge headless |
| Feature branch | `peter/p8-amphenol-fieldref` = P8+P9 docs, **PUSHED**; PR to `main` OPEN + refreshed, unmerged |
| coord | ff'd `2d272e5` at start; P9 close block **pushed direct**; `claims/peter` idle |
| Tests | docs-only (zero Go source change) — `go vet ./...` ok · `go test ./...` ok (api/daqformat/printcfg/store pass) |
| Bryan | idle; `bryan/flobase-reconcile` present (flobase tooling, no contention) |
| Next | operator back at bench -> wire/solder v2 proto -> garage gate -> field. Intellisense MVP before Totco |
