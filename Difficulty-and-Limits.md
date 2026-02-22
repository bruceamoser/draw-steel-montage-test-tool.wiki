# Difficulty and Limits

The Draw Steel RPG defines three Montage Test difficulty levels, each with a base Success Limit and Failure Limit that scale with the number of heroes in the party.

---

## Difficulty Table (Base — 5 Heroes)

| Difficulty | Base Success Limit | Base Failure Limit |
|------------|--------------------|--------------------|
| Easy       | 5                  | 5                  |
| Moderate   | 6                  | 4                  |
| Hard       | 7                  | 3                  |

---

## Scaling by Party Size

Limits adjust **+1 for each hero above 5** and **-1 for each hero below 5**, with a minimum of **2** for each limit.

| Party Size | Easy S / F | Moderate S / F | Hard S / F |
|------------|------------|----------------|------------|
| 3 heroes   | 3 / 3      | 4 / 2          | 5 / 2      |
| 4 heroes   | 4 / 4      | 5 / 3          | 6 / 2      |
| 5 heroes   | 5 / 5      | 6 / 4          | 7 / 3      |
| 6 heroes   | 6 / 6      | 7 / 5          | 8 / 4      |
| 7 heroes   | 7 / 7      | 8 / 6          | 9 / 5      |

The module recalculates automatically when you change the Difficulty dropdown or add/remove a participant.

---

## Manual Overrides

You can always override the auto-calculated limits by editing the **Success Limit** and **Failure Limit** number inputs in the sheet header. This is useful for:

- Tests with custom narrative stakes
- Shortening a test that has run long enough
- Designer adjustments not covered by the standard table

---

## Resolution Rules

Once the test reaches a terminal condition, the outcome is shown in the tally bar:

### Total Success
Successes reach or exceed the **Success Limit** before the failure limit is hit and before all marks are entered.

### Partial Success
Either:
- Failures reach the **Failure Limit**, or
- All participants have results recorded for both rounds (time ran out)

...AND the difference **successes minus failures is 2 or greater**.

### Total Failure
Either:
- Failures reach the **Failure Limit**, or
- All participants have results recorded for both rounds

...AND the difference **successes minus failures is less than 2**.

---

## Individual Power Roll Tiers

Each hero's individual roll within a round is adjudicated at the table against these tiers:

| Test Difficulty | Tier 1 (11 or lower) | Tier 2 (12-16) | Tier 3 (17+) |
|---|---|---|---|
| Easy | Success with a consequence | Success | Success with a reward |
| Medium | Failure | Success with a consequence | Success |
| Hard | Failure with a consequence | Failure | Success |

A natural 19-20 always counts as Tier 3 with a reward, regardless of difficulty.

The GM uses these tiers to adjudicate what the complication for the round costs the hero, and whether their roll counts as a Success, Fail, or Neither for the montage tally.
