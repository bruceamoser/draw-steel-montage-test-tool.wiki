# Developer API

The module exposes a small public API after the `ready` hook for use in macros and other modules.

---

## Accessing the API

```js
const api = game.modules.get("draw-steel-montage").api;
```

`api` is `null` until the `ready` hook fires. In macros this is always safe since macros run after `ready`.

---

## API Methods

### `api.createMontageTest(options?)`

Creates a new Montage Test Item in the world. GM-only.

```js
const item = await api.createMontageTest({
  name: "Escape the Burning Keep",  // optional; defaults to i18n "New Montage Test"
  renderSheet: true                 // optional; opens the sheet after creation
});
```

**Returns:** the created `Item` document.

**Throws:** if the current user is not a GM, or if item creation fails.

---

### `api.openItemsDirectory()`

Opens the Foundry sidebar to the Items tab. Works for all users.

```js
api.openItemsDirectory();
```

---

## Data Model Reference

The module registers a `TypeDataModel` class (`MontageTestDataModel`) on `CONFIG.Item.dataModels["draw-steel-montage.montageTest"]`.

### Schema (`item.system`)

```js
{
  // Plain text or HTML narrative for the test
  description: HTMLField,

  // Difficulty level: "easy" | "moderate" | "hard"
  difficulty: StringField,

  // Computed or manually overridden limits
  successLimit: NumberField,   // integer, min 1
  failureLimit: NumberField,   // integer, min 1

  // Rich-text content per round
  complications: {
    round1: HTMLField,          // visible to players
    round2: HTMLField,
  },

  outcomes: {
    round1: HTMLField,          // GM-only
    round2: HTMLField,
  },

  // Array of participant records
  participants: [
    {
      actorUuid: StringField,   // UUID of the linked Actor
      name: StringField,        // Display name (editable)
      img: StringField,         // Portrait path
      round1: StringField,      // "" | "success" | "fail" | "neither"
      round2: StringField,
    }
  ]
}
```

---

## Utility Functions

Exported from `src/items/montage-test-model.mjs` — available if you import the module's source directly:

### `tallyParticipants(participants)`
Returns `{ successes, failures }` by counting all `"success"` and `"fail"` marks across both rounds for all participants.

### `computeOutcome({ successes, failures, successLimit, failureLimit, allMarksEntered })`
Returns `"totalSuccess"`, `"partialSuccess"`, `"totalFailure"`, or `null` (test not yet resolved).

---

## Example Macros

### Create and open a test

```js
const api = game.modules.get("draw-steel-montage").api;
await api.createMontageTest({ name: "The Race Through Vasloria", renderSheet: true });
```

### Read current test data from an existing item

```js
// Find the first Montage Test item in the world
const item = game.items.find(i => i.type === "draw-steel-montage.montageTest");
if (item) {
  const { complications, outcomes, participants, successLimit, failureLimit } = item.system;
  console.log("Participants:", participants.length);
  console.log("Round 1 complication:", complications.round1);
}
```

### Programmatically mark a result

```js
const item = game.items.getName("Escape the Burning Keep");
const participants = foundry.utils.deepClone(item.system.participants);
// Mark the first hero as "success" in round 1
participants[0].round1 = "success";
await item.update({ "system.participants": participants });
```
