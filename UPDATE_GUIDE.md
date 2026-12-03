# Updating your save or remix

Tested 2026-11-11 on a real save from before 11.11: the fixed `Clock: Time Line` trigger was copied from
this repository into the save with the in-game State Editor, the save was reloaded, and on the next turn the
game's Logs showed `Clock: Time Line effect applied`. A whole section (`aiInstructions`) was also pasted to check
that the editor accepts and compares it.

```mermaid
flowchart TD
    A([New update published]) --> B{Starting fresh<br/>or keeping a save?}
    B -->|Starting fresh| N([Start a new game:<br/>you get everything])
    B -->|Keeping a save or remix| C[Back up first:<br/>copy your save or remix JSON somewhere safe]
    C --> D[Open CHANGES.md<br/>find every update newer than your save]
    D --> E{Where are you updating?}

    E -->|Running game| F[Settings → Creator Tools → State Editor]
    E -->|Remix in Studio| R[Open your remix's world JSON in Voyage Studio]

    F --> G{Which section changed?}
    G -->|triggerDefinitions,<br/>parties.quests, parties.questTriggers,<br/>parties.arcs, parties.narrativeEvents| H[In the save these live under<br/>parties → your party → triggers / quests /<br/>questTriggers / arcs / narrativeEvents]
    G -->|Any other content or settings section<br/>npcs, traits, abilities, aiInstructions ...| I[Same name in the sidebar:<br/>npcs, traits, aiInstructions ...]

    H --> J[Copy ENTRY BY ENTRY:<br/>open entries/section/INDEX.md, find the name,<br/>paste its file's value over the entry with the same key,<br/>add new keys, delete removed ones]
    I --> K{Small change or whole section?}
    K -->|A few entries| J
    K -->|Whole section changed| L[Select all in that section,<br/>paste sections/section.json]

    J --> M[Review changes:<br/>check it lists only what you meant,<br/>e.g. 1 change across 1 section]
    L --> M
    M --> S[Save changes]
    S --> T[Reload the game, play one turn]
    T --> V{Did it take?}
    V -->|Yes| W([Done])
    V -->|Not sure| X[Settings → Creator Tools → Logs:<br/>search the trigger name, look for<br/>effect applied]
    X --> W
    V -->|Something broke| Y[Restore your backup,<br/>or send /feedback in game on that turn]

    R --> R1[Replace whole sections from sections/<br/>or single entries from entries/,<br/>triggerDefinitions can be replaced whole here]
    R1 --> R2[Save, then start a new game on your remix]
    R2 --> W

    classDef warn fill:#fff3cd,stroke:#d4a106,color:#000;
    class C,H,Y warn;
```

> **Is your save on Voyage v38?** Since December 2026 Voyage runs saves in a new format. If the State Editor's
> sidebar shows sections named `entities.parties`, `entities.Trigger`, `entities.npcs` and so on, follow
> [Saves on Voyage v38](#saves-on-voyage-v38-entities-sections) below: the steps are the same idea, but entries are
> found by name inside id-keyed records.

## Step by step (running game)

1. **Back up.** In game, **Settings → Game → Save a Copy** (the copy appears on your home page), or copy your
   save's JSON before changing anything.
2. **Find what changed.** [`CHANGES.md`](CHANGES.md) lists every update; [`releases/<release>.changes.md`](releases/)
   names each added, modified and removed entry.
3. **Open the editor.** In game: **Settings → Creator Tools → State Editor**. The sidebar lists the save's sections
   with the same names as the files in [`sections/`](sections/).
4. **Triggers, quests and events live inside `parties`.** In a save, the repository's `triggerDefinitions` is
   `parties → (your party) → triggers`, and `parties.quests`, `parties.questTriggers`, `parties.arcs`,
   `parties.narrativeEvents` are `parties → (your party) → quests / questTriggers / arcs / narrativeEvents`.
5. **Copy entries, not the whole `parties` section.** A running save keeps its own state inside its party (which
   events already ran, which loaders already unpacked, your storage values), so pasting a whole trigger list over
   it would reset your game. Replace only the entries the release lists: open `entries/<section>/INDEX.md`, find the
   entry by name, and paste its value over the entry with the same key. Add new keys; delete removed ones.
   - **Adding a new trigger:** triggers run in the order they are listed, so put a new one where the release says
     (for example `Combat: animals stay dead` goes right after `Combat: turning points`). Search the trigger it
     follows, go to the `}` that closes it, type a comma, and paste the new entry as `"Name": { ... }`. Paste it
     exactly as published: don't add fields such as `embeddingId`.
6. **Other sections can be pasted whole** (for example `aiInstructions`, `traits`): select everything in that
   section and paste `sections/<section>.json`. The editor compares by value, so an identical section shows
   "0 changes".
   - **NPCs are different: never paste over a save's whole `npcs` section.** A running save also holds the
     people your story created (a tested save had 319 NPCs against the world's 299) and gives every NPC a
     `"status"` field the world files don't have, so a whole-section paste is refused, and if it went through it
     would delete those people. Update NPCs **field by field**: type the NPC's name and the field in the State
     Editor search (for example `Izuku Midoriya basic info`), open the result, and paste the new text from
     `entries/npcs/` (`basicInfo`, `hiddenInfo`, `personality`, `abilities`, `visualDescription`, `portraits`).
     Leave `status`, the location and the health fields alone. A brand-new NPC is easiest to meet in a new game.
   - **Never paste a file from `releases/`.** The `*.hashes.json` files are fingerprints used to compute the change
     lists. They look like sections but hold file names and hashes, not game data.
7. **Review changes**, check that it lists only what you meant (a single trigger showed as
   "1 change across 1 section" with a before/after), then **Save changes**.
8. **Reload and play a turn.** To confirm a trigger works, open **Logs**, search its name, and look for
   "effect applied".
9. **Never copy meta sections** (`compatibilityRevision`, `heroesVersion`) and never paste over `characters`,
   `chatLog` or other save-only sections.

## Saves on Voyage v38 (`entities.*` sections)

Tested 2026-12-03 on a real v38 save (674 changes across 7 sections, read back identical). The repository's files
keep the older layout; each entry's content is the same record the live v38 world holds under that name, so you copy
the same values, just into a different place.

1. **Back up first:** **Settings → Game → Save a Copy**.
2. **Running triggers are in `entities.Trigger`.** Each trigger is a record with an 8-character id, shaped like
   `"Ab3dE7gH": { "id": "Ab3dE7gH", "components": { "Trigger": { "name": "Clock: Time Line", ... } } }`.
   Search the trigger's **name**, then inside its `Trigger` block replace `conditions`, `effects`, `script`,
   `recurring` and `phase` with the values from `entries/triggerDefinitions/<name>.json`. **Keep the record's id**
   and any `definitionId` that is already there.
3. **`entities.triggerDefinitions`** holds the templates. If the trigger has an entry there, update its
   `TriggerDefinition` block the same way. Don't create new entries here: the editor refuses them, and triggers run
   fine without one.
4. **Adding a new trigger:**
   1. In `entities.Trigger`, add a record with a new, unused 8-character id (letters and digits, e.g. `Nw1203aB`).
      Put the published entry's fields inside `components → Trigger`.
   2. In `entities.parties → (your party) → components → Party → triggers`, add `"Nw1203aB": true`. This list sets
      the run order: put the new id right after the trigger the release says it follows.
5. **Events and quests** (`entities.narrativeEvents`, `entities.quests`) are also keyed by generated ids. Find an
   event by its `originId` (the event's name in this repository) and a quest by its name. Update the definition
   fields (title, beats, target turns, completion effects; for quests the quest text and steps) and leave `status`
   and `turnsActive` alone.
6. **Places in typed conditions and effects are location ids.** In a v38 save, the place in a `party-location`
   condition or effect, and the `location` of an `npc-placement` effect, is the id the save's `entities.locations`
   uses for that place. For almost every place the id is just its name. Check these three: **U.A. Academy**,
   **Endeavor Hero Agency** and **Hawks Hero Agency**. If one of them appears there under an 8-character code
   instead of its name, use that code in typed conditions and effects. Area names stay names, and scripts keep the
   place names.
7. **Other sections** (`aiInstructions`, `entities.traits`, `entities.abilities` ...): replace single records by
   name. The NPC rule from step 6 of [Step by step](#step-by-step-running-game) still applies: update
   `entities.npcs` field by field, never the whole section.
8. **Keep every trigger under 10,000 characters.** Paste published entries as they are; don't merge triggers or
   append extra code. If one trigger is over the limit, the game discards every trigger change made in that
   step, not only that trigger's.
9. **Review changes → Save changes**, reload, play a turn, and check **Logs** for the trigger name.

What the v38 editor refuses (nothing is saved when it does, so press **Discard**):

| Message | Cause |
|---|---|
| `New entities require an unused 8-character entity ID` | A new record was keyed by its name. Use an 8-character id. |
| `cannot edit protected entity ...` | Renaming or deleting a world record (a place, faction, NPC). Leave those as they are. |
| `Entity ID ... is already owned by another collection` | An area was moved to a different location. Areas stay where the save has them. |
| `Close and reopen the state editor` | The editor session expired. Close it, reopen, and paste again. |

**Saves from before 12.03:** if U.A. Academy, Endeavor Hero Agency or Hawks Hero Agency appears under an 8-character
code in `entities.locations`, scripts in that save that check those places by name won't recognize them. For those
saves, the One For All mode and the campus-heavy updates are easiest on a new game.

## If the editor says "State edit did not save"

| Error | Cause | Fix |
|---|---|---|
| `npcs > <name> > status: Expecting string ... but instead got: undefined` | A whole `npcs` file was pasted into a save; save NPCs need `status`, and the save has NPCs of its own. | Discard. Update the NPCs field by field instead (step 6); never paste a whole `npcs` file into a save. |
| `<section> > <name>: Expecting string ... but instead got: {"file": "<name>.json", "name": ..., "sha": ...}` | A file from `releases/` (a fingerprint list) was pasted. | Discard, then paste `sections/<section>.json` instead. |
| `parties > ... > systemResults > memory > playerMemories / relevantMemoryResults / storyMemoryResults > ... > embeddingId: Expecting string ... but instead got: undefined` | Not your edit. As of November 18, 2026 the editor on voyage.io rejects **any** change to `parties` because of the save's own memory lookup results (reproduced on a fresh 8-turn save). Adding `"embeddingId": ""` or a made-up id does **not** get past it. | In the same edit, empty the three lookup lists under `parties → (your party) → systemResults → memory`: `"playerMemories": {}`, `"relevantMemoryResults": { "memories": [] }`, and `"storyMemoryResults": { "memories": [] }` (keep any other keys inside them). Then Review changes → Save. These are the memories the game looked up for the last turn (every entry has a `score`); the game rebuilds all three on your next turn (tested: 4, 8 and the story list were back after one turn). Your story, summaries and relationships are stored elsewhere and are not touched. |

Nothing is saved when the editor shows this message, so your game is unchanged: press **Discard** and try again
with the right file.

## Notes

- Updates that change many triggers are still easiest on a **new game**: a canon moment whose day already passed
  in your save won't start, even with its trigger copied in.
- If something goes wrong, restore your backup, or send a report with **/feedback** in game on that turn.
