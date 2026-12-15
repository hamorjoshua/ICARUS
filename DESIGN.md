# 07 · Yield Stack (Coupled-Cost Stack): design notes

Living brainstorm doc.

## Pitch
Push-your-luck engine building on a cycling deck. Storing cards gives resources but raises threat. Breach at 12 threat flushes your buffer and permanently shrinks it.

## Core loop
- Front two cards: Store (yield in, threat up), Upgrade (spend yield; points scale 0/1/2/5 by state), Cool & pass (−1 threat).
- At 12 threat a breach flushes the buffer and buffer capacity drops by 1. At 0 capacity you lose.
- Win: 25 points across all cards after 6 loops.

## What's interesting
- **Coupled cost:** the action that powers you also endangers you. Breach as a permanent cap loss is a strong consequence.
- Steep point curve (state 3 = 5) rewards focusing on a few cards.

## What isn't working yet
- Hard: random play never won and a shallow look-ahead won only 20%. Could just be tuning.
- Cool & pass is the only pressure valve, and it's slow.

## Ideas
- A deliberate "vent" action: dump the buffer to reset threat without losing capacity.
- Cards with different threat profiles, so what you choose to store is a real choice.

## Series-wide note
The UI always starts from seed 1 (`initRun()` / `initRun(1)` in `src/ui.js`), so every run is the same, even where the rules call for a shuffle. Fix this before judging replay value.
