# Draw Steel — Montage Test Tool Wiki

Welcome to the wiki for the **Draw Steel — Montage Test Tool** Foundry VTT module.

This module provides Directors with a dedicated **Montage Test Item** — a persistent, tabbed sheet for running Montage Tests in the Draw Steel RPG system.

---

## Quick Navigation

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Installation, enabling the module, first steps |
| [Creating a Montage Test](Creating-a-Montage-Test) | How to create and author a Montage Test Item |
| [The Item Sheet](The-Item-Sheet) | Tab-by-tab walkthrough of the sheet |
| [Participants and Results](Participants-and-Results) | Adding heroes, marking round results, reading the tally |
| [Difficulty and Limits](Difficulty-and-Limits) | Difficulty table, auto-limit calculation, resolution rules |
| [For Players](For-Players) | What players see, how to grant access |
| [Developer API](Developer-API) | Public API, macro examples, data model reference |

---

## Overview

Montage Tests in Draw Steel are group challenges where each hero contributes rolls over two rounds. The module tracks:

- **Complications** for each round (player-visible)
- **GM Outcomes** for each round (GM-only notes)
- **Per-hero results** (Success / Fail / Neither, per round)
- **Automatic tallying** against difficulty-scaled limits
- **Computed overall outcome** (Total Success / Partial Success / Total Failure)

Montage Tests are stored as standard Foundry **Items**, giving you persistence, duplication, folder organization, compendium support, and Foundry's permission system at no extra cost.

---

## At a Glance

```
Items sidebar → Create Item → Montage Test
                ↓
         Fill in the sheet
           [Basic]   [Round 1]   [Round 2]   [Results]
```

- **Basic** — name, description, difficulty, limits  
- **Round 1 / Round 2** — complications (players see) + GM outcomes (GM only)  
- **Results** — add participants, mark Success/Fail/Neither, read the outcome  
