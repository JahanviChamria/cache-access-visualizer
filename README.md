# Cache Access Visualizer

A single-screen, step-through visualizer of a direct-mapped cache running row-major vs column-major array traversal. Live hit-rate counter. Every miss labeled compulsory, conflict, or capacity as it happens.

**Live demo:** https://jahanvichamria.github.io/cache-access-visualizer/

| | row-major | column-major |
|---|---|---|
| **hit rate** | **75.0%** | **0.0%** |

Same 16×16 int array. Same 256 B cache. The only change is loop order.

![Column-major run with conflict misses and the A/B comparison](screenshot.png)

## How the mapping works, traced on one conflict miss

An address maps by block = addr / 16, set = block mod 16, tag = block / 16. Here is access #48 of the column-major run, exactly as the tooltip shows it:

```
addr 0x3C8 → block 60 → set 12 → tag 3
set 12 currently holds tag 2 (block 44)
tags mismatch → evict tag 2, load block 60 → MISS
```

A fully associative cache of the same 256 B would still hold block 60 from the previous column. The miss comes from where the block is forced to sit, not from how much room the cache has. That is a conflict miss.

## The 3C classification

A shadow fully-associative LRU cache of equal capacity runs silently alongside the real one. First touch of a block is compulsory. If the shadow cache would have hit, the miss is a conflict. If the shadow cache missed too, it is capacity. The three patterns split cleanly:

| pattern | compulsory | conflict | capacity | hit rate |
|---|---|---|---|---|
| row-major | 64 | 0 | 0 | 75.0% |
| column-major | 64 | 192 | 0 | 0.0% |
| strided (8) | 64 | 0 | 192 | 0.0% |

## Config

16 sets × 16-byte blocks = 256 B direct-mapped cache. The array is 16×16 4-byte ints = 1 KB, four times the cache, so no loop order can fit the whole array and hide the story. Row-major reads 4 consecutive ints per block: one miss, then three hits. Column-major jumps a full 64-byte row per access, touches 16 blocks per column, and those blocks fight over 4 of the 16 sets.

## Run it

Open `index.html`. No build step.

Controls: play, pause, single-step, speed slider, reset. Patterns: row-major, column-major, strided with a stride slider. The A/B button shows both loop orders' final stats side by side. Every state is reachable by single-stepping and exactly reproducible from reset.

`node sim.js` runs the same model headless and prints the hit rates above.
