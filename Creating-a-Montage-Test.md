# Creating a Montage Test

This page walks through authoring a complete Montage Test from scratch — typically done before your session starts.

---

## Step 1 — Create the Item

**As GM:**

1. Open the **Items** sidebar tab.
2. Click **Create Item**.
3. Set **Type** to **Montage Test**.
4. Enter a descriptive name (players will see this as the item name).
5. Click **Create Item**.

The sheet opens automatically.

Alternatively, use the API in a macro:

```js
game.modules.get("draw-steel-montage").api.createMontageTest({
  name: "Cross the Burning Bridge",
  renderSheet: true
});
```

---

## Step 2 — Basic Tab

The **Basic** tab is the first thing you see when the sheet opens.

### Name
The item name at the top of the sheet. Edit it inline by clicking the name field.

### Description
A rich-text field (ProseMirror editor) for the player-facing framing of the test. This is a good place for:
- The narrative setup ("The bridge is collapsing. You have moments to reach the other side.")
- Special rules that apply to this test
- Any context players need before rolling

Click inside the editor to start typing. The toolbar appears at the top of the editor. Content is saved when you close the sheet or switch away.

### Difficulty
Select **Easy**, **Moderate**, or **Hard** from the dropdown. This automatically recalculates the **Success Limit** and **Failure Limit** fields based on the number of participants currently in the test.

See [Difficulty and Limits](Difficulty-and-Limits) for the full table.

### Success Limit / Failure Limit
These are set automatically but can be adjusted manually. Lower numbers make the test easier to resolve; higher numbers extend it.

---

## Step 3 — Round 1 and Round 2 Tabs

Each round tab contains two editors:

### Complications
Write the complication that applies during this round. This is **visible to all players** who have Observer (or higher) permission on the item.

Examples:
- *Round 1: The bridge sways violently. Each hero must move carefully or lose their footing.*
- *Round 2: Burning debris falls from above. Heroes acting in the second half of the round have disadvantage.*

Resize the editor by dragging its bottom edge. Scroll inside it if content is long.

### GM Outcomes
Write your planned narrative outcomes for this round. This is **GM-only** and never shown to players.

A good structure:
- **Total Success:** The party crosses without difficulty; no one takes damage.
- **Partial Success:** Most heroes make it, but one is singed by debris (lose 1d6 HP).
- **Total Failure:** The bridge collapses. All heroes take 2d10 fire damage and must spend a recovery.

---

## Step 4 — Grant Player Access

Before the session, right-click the item in the Items sidebar and choose **Configure Ownership**.

Set each player to **Observer** (or **Owner** if you want them to see but not edit). Players with Observer or higher will see the Basic description and the Round Complications. They will **not** see GM Outcomes.

See [For Players](For-Players) for details on the player view.

---

## Step 5 — Reuse and Templates

After a session, right-click the item and choose **Duplicate** to keep a filled-out copy for reference while working with a fresh one.

For recurring test structures, store a blank template in a **World Items Compendium** and import it at the start of each relevant session.
