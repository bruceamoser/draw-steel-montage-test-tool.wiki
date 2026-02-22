# Getting Started

## Requirements

| Software | Version Required |
|---|---|
| Foundry VTT | v13 (13.351 or later) |
| Draw Steel System | 0.9.0 or later |

The module **only activates** in worlds using the Draw Steel game system. It will silently do nothing in other systems.

---

## Installation

### Via Manifest URL (Recommended)

1. Open Foundry VTT and navigate to **Add-on Modules → Install Module**.
2. Paste the following URL into the **Manifest URL** field at the bottom:
   ```
   https://github.com/bruceamoser/draw-steel-montage-test-tool/releases/latest/download/module.json
   ```
3. Click **Install** and wait for the download to complete.

### Manual Installation

1. Go to the [Releases page](https://github.com/bruceamoser/draw-steel-montage-test-tool/releases/latest).
2. Download `draw-steel-montage.zip`.
3. Extract the zip into your Foundry VTT `Data/modules/` directory. The extracted folder must be named `draw-steel-montage`.
4. Restart Foundry VTT.

---

## Enabling the Module

1. Open your Draw Steel world.
2. Go to **Settings → Manage Modules**.
3. Find **Draw Steel — Montage Test Tool** and tick the checkbox.
4. Click **Save Module Settings** and allow the page to reload.

You should see a confirmation in the console (`draw-steel-montage | Initialized`).

---

## First Steps

After enabling, the module adds a new item sub-type to the world:

1. Click the **Items** tab in the sidebar (the suitcase icon).
2. Click **Create Item**.
3. In the **Type** dropdown, select **Montage Test**.
4. Give it a name and click **Create Item**.

The Montage Test sheet will open automatically.

> See [Creating a Montage Test](Creating-a-Montage-Test) for a full walkthrough of authoring a test before your session.
