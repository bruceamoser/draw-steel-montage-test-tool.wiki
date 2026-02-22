# Participants and Results

The **Results** tab is where the GM tracks each hero's per-round outcome and reads the final result of the Montage Test.

---

## Adding Participants

There are two ways to add heroes to the test:

### Drag and Drop

Open the **Actors** sidebar tab. Drag a hero Actor token onto the **drop zone** in the Results tab ("Drop Actor here"). The hero is added with their name and portrait automatically populated from the Actor document.

### Add Participant Button

Click the **+ Add Participant** button. A blank row is added with empty name and portrait. You can type the hero's name directly into the name field.

> **Note:** Adding a participant automatically grants all non-GM users **Observer** permission on this Item if they do not already have it. This ensures players can immediately see the Complications tabs.

---

## Removing Participants

Click the **trash icon** at the end of a participant's row to remove them. This also recalculates the difficulty limits.

---

## Marking Round Results

For each participant, use the dropdowns in the **Round 1** and **Round 2** columns to record the outcome of that hero's power roll:

| Value | Meaning |
|---|---|
| — (blank) | Not yet rolled / no result |
| **Success** | Hero passed their test this round |
| **Fail** | Hero failed their test this round |
| **Neither** | Hero chose an action that produces neither success nor failure (Aid, Ability, etc.) |

---

## The Tally Bar

At the top of the Results tab:

```
Successes: 3 / 6     Failures: 1 / 4
```

The tally bar updates in real time as you set round results:

- **Successes** — counts every "Success" mark across both rounds for all participants
- **Failures** — counts every "Fail" mark across both rounds for all participants

Once a threshold is crossed or all marks are filled in, the **outcome chip** appears:

| Chip | Color | Condition |
|---|---|---|
| Total Success | Green | Successes reached the Success Limit |
| Partial Success | Orange | Time ran out or failures hit limit; successes minus failures is 2 or higher |
| Total Failure | Red | Time ran out or failures hit limit; successes minus failures is less than 2 |

---

## Auto-Limit Recalculation

Every time a participant is added or removed, the Success and Failure Limits are recalculated using:

- The current **Difficulty** setting
- The current **participant count**

The base limits (5 heroes at Moderate difficulty: 6 successes / 4 failures) adjust by ±1 per hero above or below 5, with a floor of 2.

You can always override the calculated limits by editing the number inputs in the header.

See [Difficulty and Limits](Difficulty-and-Limits) for the full table.

---

## Saving Results

Results are saved as part of the Item's `system.participants` field whenever you make a change. Close the sheet at any time and reopen it — all marks are preserved.
