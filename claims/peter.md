# claim — peter

> Advisory, **optimistic** (NOT a lock). Overwrite THIS file only; reset to idle at session close.

```
status:     idle
session:    P9 (closed 2026-07-29)
arc:        —
branch:     —
intent-sha: —
since:      —
note:       P9 closed (field laptop P-Tech1). v2 Amphenol pinout CONFIRMED (P8 blocker closed); no hardware built (operator not at bench). Pins a-f: c=TXD, a=GND, d=GND (a<->d bridged, one doubled ground), b/e/f unused; signal ground FLOATS free of chassis (never bond a/d to Pi ground - the 6N137 is the only bridge). Confirmed by DC-sign + continuity (DB9 cross-check deferred, harness unreachable; live UART decode = final gate). Folded mapping + wire-by-wire (jumper c/a/d straight through by metered continuity; opto off c/a; Rin 1k) into scope.md; filled the field-ref amphenol-proto.html + rendered a version-controlled amphenol-proto.pdf in-repo (operator directive). Branch peter/p8-amphenol-fieldref now carries P8+P9; PR to main refreshed (open, unmerged). No source contention. Next = wire/solder v2 proto at the bench (P10).
```
