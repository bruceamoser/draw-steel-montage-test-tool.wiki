# The Item Sheet

The Montage Test Item Sheet is a tabbed window with four tabs. This page describes each section in detail.

---

## Header

At the top of the sheet, above the tabs:

| Element | Description |
|---|---|
| **Name field** | Editable directly by the GM. This name appears in the Items sidebar and in any player view. |
| **Difficulty** | Dropdown: Easy / Moderate / Hard. Changes here recalculate limits automatically. |
| **Success Limit** | Number input. Recalculated by difficulty + participant count. Can be overridden manually. |
| **Failure Limit** | Number input. Same as above. |

Players see the name but not the difficulty config row.

---

## Basic Tab

| Element | Who sees it | Notes |
|---|---|---|
| **Description** | All (with permission) | ProseMirror editor. Resizable. Saved on close. |

Use the Description for player-facing narrative framing and any special rules for the test.

---

## Round 1 Tab

| Element | Who sees it | Notes |
|---|---|---|
| **Complications** | All (with permission) | ProseMirror editor. Resizable, scrollable. |
| **GM Outcomes** | GM only | ProseMirror editor. Hidden from players entirely. |

---

## Round 2 Tab

Identical structure to Round 1, but for the second round of the test.

| Element | Who sees it | Notes |
|---|---|---|
| **Complications** | All (with permission) | ProseMirror editor. Resizable, scrollable. |
| **GM Outcomes** | GM only | ProseMirror editor. Hidden from players entirely. |

---

## Results Tab

The Results tab is primarily GM-facing. Players with access see only the tally bar.

### Tally Bar

Displayed at the top of the Results tab:

- **Successes: X / Limit** — current success count vs. the Success Limit
- **Failures: X / Limit** — current failure count vs. the Failure Limit
- **Outcome chip** — once the test resolves, shows "Total Success", "Partial Success", or "Total Failure"

### Participants Table (GM only)

| Column | Description |
|---|---|
| Portrait + Name | Hero portrait (from linked Actor) and editable name field |
| Round 1 | Dropdown: — / Success / Fail / Neither |
| Round 2 | Dropdown: — / Success / Fail / Neither |
| Trash icon | Remove this participant |

See [Participants and Results](Participants-and-Results) for full instructions on adding heroes and reading the outcome.

---

## Editor Controls

All rich-text editors in this module use **ProseMirror** (the same engine as Journal Entries):

- The **formatting toolbar** appears above the editor when it is active
- Resize the editor by **dragging the bottom edge** upward or downward
- Scroll inside the editor if content is longer than the visible area
- Content is saved automatically when you **close the sheet** or submit the form

---

## Permissions Summary

| Tab / Field | GM | Observer | No Access |
|---|---|---|---|
| Name (header) | Edit | Read | Hidden |
| Difficulty / Limits | Edit | Hidden | Hidden |
| Basic — Description | Edit | Read | Hidden |
| Round 1/2 — Complications | Edit | Read | Hidden |
| Round 1/2 — GM Outcomes | Edit | Hidden | Hidden |
| Results — Tally bar | View | View | Hidden |
| Results — Participants table | Full edit | Hidden | Hidden |
