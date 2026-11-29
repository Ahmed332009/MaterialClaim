**Two readability fixes to the pricing screens.** No calculation changed - claims, payments,
upkeep and protections behave exactly as before.

## 1. Why the hours change with the size

The price is **meant** to be proportional to area, and the upkeep clock scales with area
too. That is why the hours move when you select a different rectangle:

| Selection | Blocks | Price | Drains | How long it lasts |
| --- | --- | --- | --- | --- |
| 8x8 | 64 | 24h | 0.25h per real hour | ~96 real hours |
| 16x16 | 256 | **96h** | 1h per real hour | ~96 real hours |
| 32x32 | 1024 | 384h | 4h per real hour | ~96 real hours |

**The price always buys the same ~96 real hours, whatever size you pick.** A bigger claim
costs more and also drains faster. So 16x16 showing 96h and a bigger selection showing more
is correct, not a bug.

To make that obvious in game, the claim menu now shows:

- **`Per 16x16 (256 blocks): 96 hours`** - the baseline price, always visible
- **`Drains: N hours per real hour`**
- **`So N hours of upkeep lasts about N real hours`**

## 2. "hours/h" is gone

Five screens said `Rate: 1 hours/h`, which is unclear. They now say
**`Drains: 1 hours per real hour`**. Same number, plain wording.

## MaterialClaim_Chunk

Unchanged.

Needs Paper 1.21.1+ and Java 21+.
