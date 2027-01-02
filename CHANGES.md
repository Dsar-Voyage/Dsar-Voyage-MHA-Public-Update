# Release notes

Each published update lists the sections and entries it changed, so you can copy only those into your
save or remix (see the [README](README.md) for how). The machine-generated list for every release is in
[`releases/`](releases/).

---

## 01.02 — Canon Events Update (published 2027-01-02)

Eleven player-report fixes on top of 01.01.2, the biggest set in a while. Full list:
[`releases/01.02.changes.md`](releases/01.02.changes.md).

**Copying tip:** this release also reorganizes background scripts. 133 `Side Resume: …` triggers are now one
(`Side Resume: dispatcher`), and the twelve `Wardrobe: group …` triggers share three engines. Take the whole `triggerDefinitions`
section rather than single entries, and remove the old `Side Resume: …` triggers.

- **Events stay open until you leave (`triggerDefinitions` and `parties.narrativeEvents`):** new `Events: open until you
  leave`; changed the endings of the canon events. Stepping out for a moment no longer ends an event. It ends when its story
  is finished, after about four turns away, after a night's sleep, or when you skip ahead.
- **Events always get their start (`triggerDefinitions`):** new `Events: a lost start comes back (before the story)`; changed
  the `Event Fold: dispatcher` triggers. An earlier event that is still open no longer swallows the next one.
- **Kamino opens on time and stays open (`triggerDefinitions`):** the same triggers. After a skip or a night's sleep, a canon
  event opens on the next turn and can't finish on the turn it begins.
- **"Skip to" an event goes straight there (`triggerDefinitions`):** changed `Clock: Skip Days`, `Clock: Skip waits for class
  exercises` and `Clock: Skip unclear`. Naming an event works like naming its date, up to 75 days per skip.
- **Internship skips land at an agency (`triggerDefinitions`):** new `Internship Week: the agency the story gave you`; changed
  `Clock: Skip unclear` and `Place Guard: agency (after the story)`. Copy all three together.
- **The festival winner you name stays the winner (`triggerDefinitions`):** changed `Festival: the calendar follows this
  story` and `Sports Festival: result note`. Everyone goes by the result of your story.
- **Waking up in the dorm (`triggerDefinitions`):** new `Place Guard: woke up in the dorm`. The map follows when the story
  brings you home overnight.
- **The Musutafu shopping street (`triggerDefinitions`):** changed `Travel: named shop`. It leads to the shops around Musutafu
  station, not to Kamino.
- **Similar moves are learned (`aiInstructions` and `triggerDefinitions`):** changed the learned-ability instructions and
  `Special Moves: the player's name`. A move trained under a new name is a new move, even if it's close to one you have.
- **One For All in the war (`triggerDefinitions`):** new `One For All: he wakes` and `One For All: before the raids`; changed
  `One For All: Jaku`. Copy all three together. Shigaraki wakes up when you go for him and keeps after you.
- **Japan after the war (`triggerDefinitions`):** new `World: Japan after the war` and `World: the Academy is in the air`. Until
  the Final War is over, streets are empty, shops are closed and U.A. is full of evacuees.

## 01.01.2 — Internship and Kamino Update (published 2027-01-01)

Four more player-report fixes on top of 01.01.1. Full list: [`releases/01.01.2.changes.md`](releases/01.01.2.changes.md).

- **Your first school day always starts in the morning (`triggerDefinitions`):** changed `Clock: Start`. A school start no
  longer opens at night, and skips its first day, when the opening only mentions a night. A late hour written into your own
  opening, like 10:40 p.m., still counts. This one matters for new games only.
- **No more lost day at bedtime (`triggerDefinitions`):** changed `Clock: Sleep` and `Clock: Waking gives the next date`. Copy
  both together. Resting until the afternoon or evening keeps the day; going to bed after that brings exactly the next
  morning.
- **Classmates intern where they should (`triggerDefinitions`):** new `Internships: who goes where` and `Hero Name Day: the
  board (before the story)`. Copy both together. From the end of April on, the story knows each classmate's choice, and
  Midoriya waits for Gran Torino's late invitation. A story that has settled it differently stays as it is.
- **You play the Kamino evening yourself (`triggerDefinitions`):** changed `Clock: Skip Band` and `Kamino: All For One on
  screen`. Copy both together. Skipping to a time on the day of an event leaves that event to be played, and the televised
  fight waits until you've had time to join in.

## 01.01.1 — Festival and Promises Update (published 2027-01-01)

Happy New Year, and thank you for all your support! Three more player-report fixes on top of 01.01. Full list:
[`releases/01.01.1.changes.md`](releases/01.01.1.changes.md).

- **The Sports Festival plays to its end (`triggerDefinitions` and `parties.narrativeEvents`):** new `Festival: open until
  you leave`, `Festival: match tracker` and `Festival: the results so far`; changed `Event Lazy: load 1` and the event `The
  U.A. Sports Festival`. Copy all five together. Lunch no longer ends the festival. Single player has one fixed bracket,
  every result is written down, and the medals and internship offers follow those results.
- **Classmates remember deals and promises (`triggerDefinitions`):** new `Agreements: written down`, `Agreements: second
  try` and `Agreements: remembered`. Copy all three together. The game keeps what you asked for and what they answered, and
  the story gets those words back when you bring that person up again. Agreements from before the update aren't stored.
- **No more surprise trips to the Wilderness (`triggerDefinitions`):** new `Place Guard: wilderness (after the story)`;
  changed `Place Guard: after the story`. Copy both together. A walk on campus or through Musutafu keeps you where the
  story says you are.

## 01.01 — New Year Update (published 2027-01-01)

Three more player-report fixes on top of 12.31. Full list: [`releases/01.01.changes.md`](releases/01.01.changes.md).

- **The League hires you for the USJ (`triggerDefinitions`):** new `Canon: the League hires for the USJ [Independent
  Villain]`; changed `Event Fold: dispatcher 2`. In the days before April 9 an independent villain gets a paid offer from
  the League and can accept, haggle or refuse. Kurogiri's gate takes the hired crew to the USJ.
- **Time skips land on the day you asked for (`triggerDefinitions`):** changed `Clock: Date Sync` and `Clock: Skip sets the
  engine clock`. Copy both together. The calendar follows the date in the story after a skip; only talking about another
  day doesn't move it.
- **A skipped Sports Festival has one result (`triggerDefinitions` and `parties.narrativeEvents`):** new `Festival: the
  calendar follows this story`; changed `Sports Festival: results`, `Hero Name Day: your offers` and the events `Hero Name
  Day` and `The Offer Board`. Copy all five together. The medals are set once, you can name the winner in your skip, and
  the internship offer board matches.

## 12.31 — Three More Fixes (published 2026-12-31)

The second small update: three more player-report fixes on top of 12.30.1. Full list:
[`releases/12.31.changes.md`](releases/12.31.changes.md).

- **Room King (`triggerDefinitions` and `parties.narrativeEvents`):** new `Room King: your effort` and `Room King: the tour
  keeps its pace`; changed `Room King: your door` and the event `The Dorm Room King Contest`. Copy all four together.
  Work you put into your room or your food counts, every room gets one score, and the highest score wins. The tour stops at
  your door and you open it.
- **Ordinary criminals (`triggerDefinitions`):** new `Combat: knocked out, the breathing goes on`; changed `Combat: a
  killing blow (any path)`, `Combat: the dead stay dead`, `Combat: the dead are known dead` and `Combat: fight director`.
  They need the 12.30.1 killing entries. A normal hit knocks an unnamed criminal out; a clear choice to finish the fight
  is respected.
- **The Forest Camp gate (`triggerDefinitions`):** new `Camp: through the gate to the bar`; changed `Place Sync: camp`.
  Going through Kurogiri's gate during the raid moves you to the League's bar on the map, and you stay there.
- **`aiInstructions`:** the matching rules for these fixes.

## 12.30.1 — Three Fixes (published 2026-12-30)

The first of a series of small updates: three player-report fixes on top of 12.30. Full list:
[`releases/12.30.1.changes.md`](releases/12.30.1.changes.md).

- **Killing a named villain (`triggerDefinitions`):** new `Combat: a killing blow (any path)`, `Combat: knocked out, not
  dead` and `Combat: what a killing brings`; changed `Combat: turning points`, `Combat: knocked-out foes taken away`,
  `Combat: the dead stay dead` and `Combat: the dead are known dead`. Copy all seven together. A beaten villain can be
  killed on every path, stays dead, and the police, the school or the Commission respond step by step.
- **Class president votes:** new `Class vote: the ballot waits for the player` and `Class vote: the story opens the
  ballot`, with the quest `Class Representative` and two story starts. Promised votes are counted, and nothing is counted
  before the player has voted or passed.
- **Training:** new `Scene: strangers keep out`; the `U.A. Academy`, `U.A. Stadium`, `Ground Beta` and `Training Ground
  Gamma` locations, the `U.A. Campus` region, the `U.A. Faculty` NPC type and the `U.A. Weekly Timetable` lore: training
  grounds are open to students after classes and on free days, with no booking.
- **`aiInstructions`:** the matching rules for all three fixes.

## 12.30 — Portrait Vote Update (published 2026-12-30)

The community's winning portraits, plus player-report fixes on top of 12.25. Full list:
[`releases/12.30.changes.md`](releases/12.30.changes.md).

- **Portraits (`npcs`, `triggerDefinitions`):** the winner of the [portrait vote](https://dsar-voyage.github.io/MHA-portrait-vote/)
  for every look, on every version of a character; 259 looks changed. The picture links are in the NPC records and in the
  wardrobe, story and event triggers, so copy both.
- **Classmates after the Sports Festival, Summer Training and the Provisional License:** `Wardrobe: group 1`-`6`,
  `Bonds: stage version follows the relationship`, `Health: care ...` and the `Record Guard:` triggers reach the current
  version of a student: clothes, friendship, first aid and joining the party.
- **Preparing first:** the `Prepared hit:` triggers (new: `Prepared hit: it worked`) make the next hit land harder after
  a preparation that worked.
- **Fights:** `Spar: the blow counts ...` and `Combat: turning points`: a sparring partner is knocked out, never dead;
  training dummies and robots take their own hits.
- **Skips:** the `Clock:` triggers land on a weekday or a named date.
- **Internships and work-study:** a player who competed always has offers. New `Work-Study: only what you agreed to` and
  `Work-Study: an offer is on the table`: nobody is signed up for a place they never agreed to.
- **Items (`aiInstructions` > `ItemGenerationAndUsage`):** armor and gear made for the player is its own new item.
- **Quests:** `Class Representative` and `Choosing a Hero Name` never complete because days were skipped.
- **Side events:** the `Side Resume:` triggers invite the player instead of moving them.

## 12.25 — Holiday Update (published 2026-12-26 UTC, main draft 1164m)

Three new Quirks and a large round of player-report fixes on top of 12.22. Full list:
[`releases/12.25.changes.md`](releases/12.25.changes.md).

- **New Quirks (`traits`, `traitCategories` > `Quirk Family`, `abilities`):** Arsenal and Checkmate (ideas by Mega) and
  Cloud (idea by Arcanum), with 39 abilities.
- **Transformations:** `Combat: Quirk form upkeep` and the `Quirk Form: Active` trait give extra Power while a form or
  Full Cowl is active in a fight, for a little Stamina each turn.
- **Skips and time:** the `Clock:` triggers (new: `Skip lands (next turn)`, `Skip Band told (after the story)`,
  `Skip Band lands (next turn)`, `hold the day (after the story)`) make skips land, keep the header date in step with
  the story and stop bedtime from skipping an extra day.
- **Sports Festival and internships:** skips go to the end of the festival and to the agency the player picked; the
  `Place Guard:` triggers keep the player in the right city. `Record Guard: students (after the story)` 1-4 stop
  classmates from appearing twice.
- **Hero name:** `Choosing a Hero Name` completes only when the player has given a name (or chosen to keep their own).
- **All Might and faculty:** U.A. teachers' records and the `U.A. Faculty` trait know his true form. One For All stays
  secret.
- **Arrests and villains:** new custody triggers hold an arrest until release or escape. A clearly worded kill on a
  downed character is final, with children, a few family members and the player's party protected.
- **Learning moves (`abilities` > `Special Move Training`, `aiInstructions` > `generateLearnedAbilities`):** training
  teaches the move the player named; warm-ups and travel teach nothing.
- **Narrator (`aiInstructions`):** also `generateStory`, `generateActionInfo`, `generateNPCUpdates` and `generateNewNPC`.
- **Portraits:** none changed.

## 12.22 — You Said It, We Fixed It (published 2026-12-22, main draft 1128m)

Player-report fixes on top of 12.21. Full list: [`releases/12.22.changes.md`](releases/12.22.changes.md).

- **Transformed card (`triggerDefinitions`):** `Quirk: transformation state` turns the card on only for named full-form
  abilities or a plain transformation, ends it on "human form", "deactivate quirk" or a removal request, and clears a
  stuck card once. `Quirk: transformation ends` ignores what characters say out loud.
- **Clubs:** `Club: join`, `Club: leave`, `Club: practice` and `Club: practice day` need the club to be named; "Kendo"
  alone is Itsuka Kendo, and a refusal never signs the player up.
- **Level cap:** new `Mechanics: student stage 1`-`3 late` and `repair` move a save on when the story has passed a stage
  whose event never closed. `Mechanics: level cap stage 2` / `stage 3 (...)` stop repeating the attribute point at the cap.
- **Quirk Assessment:** `Canon Beat: The First-Day Quirk Assessment` (also the One For All version) and
  `Day Plan: Quirk test turns [1-A]`: the softball throw plays once, the endurance run waits for the player.
- **Overhaul meeting:** new `Event Cast: the League meets Overhaul here` brings the cast to the player.
- **One For All start:** `One For All: events written for Izuku 2` and `parties.quests` > `Hero Work-Study`: Izuku no
  longer holds the work-study place at Sir Nighteye's agency.
- **Narrator (`aiInstructions` > generateStory):** small wording edits in Turn Structure, Character Behavior and Combat
  Narration.
- **Portraits:** none changed.

## 12.21 — Your Team, Your Call (published 2026-12-21, main draft 1117g)

Player-report fixes on top of 12.18. Full list: [`releases/12.21.changes.md`](releases/12.21.changes.md).

- **Battle Trial (`triggerDefinitions`):** the random lottery and `Battle Trial: grudge round [random]` / `Day Plan: day 3
  [random]` are removed. New `Battle Trial: team draw`, `Battle Trial: pick Team A`-`J`, `Battle Trial: round 1`-`5 note`
  and `Battle Trial: round N own match Team X` (each for Class 1-A and 1-B) give canon teams, the 21-students/20-slips
  scene and the player's choice of team (3 vs 2). `Day Plan: day 3 ... [choice]` and `Canon Beat: Battle Trial: Heroes
  and Villains` no longer fix teams or foreshadow the draw. `parties.narrativeEvents` > `Bakugo at the Gate` follows the
  real result, and `Side Event: starts 1` no longer starts it at Ground Beta mid-trial.
- **School life (`aiInstructions` generateStory, generateDialogue, generateEncounters, generateNpcChatSummary,
  generateNewNPC; `gameModes` > `Heights Alliance`; `locations` Ground Beta, Gym Gamma, Training Ground Gamma, U.A.
  Academy, U.A. Stadium, USJ; `worldLore` > `U.A. Grounds and Facilities`):** permissions in one line, no bookings,
  forms or invented clerks; new `Campus: rules stay light (U.A. Academy|Gym Gamma)` triggers.
- **Refusals:** new `Social: player turns down food`, `Social: no food offers`, `Social: player accepts food again`;
  generateStory > `MHA Bonds and Social Life`: a refusal stands, no invented promises, sign-ups, plans or chores.
- **Transformations:** `Quirk: transformation state` / `Quirk: transformation ends` react to changing, not to the noun.
- **Room King:** `Side Event: starts 1` starts the Dorm Room King Contest for Class 1-A only.
- **Portraits (`npcs` 143, `premadeCharacters`):** back to the 12.16 portraits, except the aged-up looks players liked:
  Mineta, Izuku, Dark Shadow, Kendo, Monoma, Shiozaki, Tetsutetsu, Shoda, Toga, Hood and the Nomu. A portrait vote
  will decide the future set.

## 12.18 — Rivals (published 2026-12-18, draft 1099)

Player-report fixes and the aged-up cast on top of 12.16. Full list: [`releases/12.18.changes.md`](releases/12.18.changes.md).

- **Portraits (`npcs` 174, every stage version; `premadeCharacters`):** 373 aged-up portraits for Class 1-A and 1-B,
  the Big Three, the rival-school students, Shinso, Hatsume, Toga, the Nomu and the premade characters. The outfit and
  event portraits change through `Pack: load 49`-`51` and the `Portrait Swap: ...` triggers (`triggerDefinitions`).
- **Relationships:** `Bonds: stage version follows the relationship` lets relationships grow from day one and carry over
  to the Sports Festival, Summer Training and Provisional License versions.
- **Quirk Assessment:** `parties.quests` > `The First-Day Quirk Assessment` and `Canon Beat: The First-Day Quirk
  Assessment` (+ One For All) let a player whose results clearly beat Momo's take first place.
- **Combat:** `Combat: stage version takes the hits` keeps damage on the student in the scene; `Record Guard: students
  (before/after the story)` now swap old versions out everywhere, not just on campus; `Combat: turning points` ends the
  fight for a knocked-out foe and takes knocked-out villains away.
- **Forest camp raid:** new `Camp: raid cast for outsiders` puts the students in Beast's Forest and the Deep Forest for
  villain and outsider players.
- **Battle Trial:** new `Battle Trial: grudge round [random]` plays the canon Izuku vs. Bakugo clash; `Day Plan: day 3 [random]`.
- **License Exam:** new `License Exam: Toga as Camie`, `License Exam: the disguise breaks`, `License Exam: Camie goes home`.
- `compatibilityRevision`: Voyage v39.14 format.

## 12.16 — Fixes from your reports (published 2026-12-16, draft 969)

Player-report fixes on top of 12.15. Full list: [`releases/12.16.changes.md`](releases/12.16.changes.md).

- **One For All games keep Izuku out:** `One For All: Izuku elsewhere` now sends every Izuku record home to Midoriya
  Residence each turn; the openings `First Day at U.A.`, `Move-In Night at Heights Alliance` and `Squad: Class 1-A
  Together` (storyStarts) drop his beats for a One For All character. New `realms`/`regions` > `Offstage Wing`/`locations` >
  `Offstage Hold` is an unused hidden place (no effect in play).
- **Summer camp:** the destination stays a surprise until the buses stop (`Day Plan: day 124 [1-A]`, `[1-B]`,
  `[Faculty]`, `Day Plan: after a skip`); the raid waits for the night and the Test of Courage comes first, with Kota at
  his hideout and Ragdoll on the course (new `Camp: the raid waits for the night`, `Camp: Test of Courage first`).
- **Travel:** "Go to Foundational Hero Studies" takes you to today's lesson (new `Travel: to Foundational Hero Studies`).
- **School Festival:** Gentle Criminal and La Brava appear under their own names on the supplies run (new
  `School Festival: Gentle and La Brava`).
- **Sports Festival:** the story remembers who really won (new `Sports Festival: results`, `Sports Festival: result note`).
- **Kamino:** the All For One vs All Might fight happens on screen (new `Kamino: All For One on screen`; `npcs` >
  `Shigaraki's Sensei` is now also called All For One; `aiInstructions` > `generateNewNPC`).
- **Abilities:** `aiInstructions` > `generateLearnedAbilities` and `generateStory` add rules against invented costs and
  re-aimed copies of a known ability (still a known issue).
- **Portraits (`npcs`, every stage version):** Tsuyu Asui's book hand, Shoto Todoroki's casual build, Ochaco Uraraka's gym build.
- `Pack: load 51`, `76`-`78`: same content, reordered. `heroesVersion`/`compatibilityRevision`: Voyage v39 format.

## 12.15 — Portraits and Quirk rules (published 2026-12-15, draft 968)

A small follow-up to 12.14. Full list: [`releases/12.15.changes.md`](releases/12.15.changes.md).

- **npcs (20):** new school-uniform portraits for Shoto Todoroki, Hanta Sero, Toru Hagakure, Koji Koda and Mashirao
  Ojiro (each base record plus its Sports Festival, Summer Training and Provisional License versions).
- **traits (10):** Fire, Ice, Electricity, Explosion, Strength Boost, Hardening, Speed Boost and Healing Quirk, and
  Drawback: Recoil and Overheating get full rules (limits, technique costs, growth, failure, drawback stages, law).
  Copy the trait into your save to get the new rules for a character who already has it.
- **triggerDefinitions (6):** Pack: load 49-51 (the five new uniform portraits in the outfit packs) and 76-78 (unchanged content, reordered).

## 12.14 — Internship Week (published 2026-12-14, draft 967 = TEST build 1068 + longer USJ)

This release replaces the 12.11 notes (12.11 was never published) and covers everything since 12.08.

**Internship week.** "Skip to the internship week" moves the calendar to Monday, April 29 (`Clock: Skip unclear`). All
week the Class 1-A and 1-B students are away from U.A. on every path; after the Hosu Incident Tenya Iida is in the
Hospital Ward of Hosu General Hospital (`Internship Week: classmates away` 1-4, `... (note)`, `... (note) (Hosu)`).
"Monoma's Provocation" starts only on days 27-28 (`Side Event: starts 2`, `Side Resume: Monoma's Provocation`). The
player picks their own internship: skips stop when the offers go out, and a One For All successor is always offered
Gran Torino's (hero-name day plans, `worldLore` > `Internships and Work-Studies`).
**One For All.** Training with Gran Torino teaches Full Cowl 5% (`One For All: stage Full Cowl 5% (Gran Torino)`, Gran
Torino's record); Full Cowl 45% unlocks at the end of the Paranormal Liberation War (One For All stage triggers).
**Story and time.** The USJ is longer: no All Might for the first 12 turns of the attack, the Nomu pins Aizawa at turn 12, All Might arrives at 20, the roof at 25, the escape at 30 (`Canon Beat: USJ climax clock`, `narrativeEvents` > `The USJ Attack`, targetTurns 45). A League attack before the scheduled day counts as the USJ (`Canon: League attack before the USJ`,
`Portrait Swap: shota_aizawa_bandaged_after_usj`). Skip parsers ignore time phrases inside quoted speech (`Clock: Skip
Band`, `Clock: Skip Days`, `Clock: Skip waits for class exercises`, `Day Plan: after a skip`). After Hero Name Day any
other hero name in the summary is an old guess (`Hero Name: note`). The real Nemuri Kayama arrives at the USJ and
referees the Sports Festival (`narrativeEvents` > `The USJ Attack`, `The U.A. Sports Festival`).
**Places.** "Back to the dorm" lands in your own dorm lounge (`Travel: U.A. area`); Gym Gamma's pin moved (`locations` >
`Gym Gamma`); your own dorm room is quiet, visitors still knock (`Dorms: quiet own room`, `worldLore` > `Heights
Alliance Dorms`).
**Fights, bonds and the Battle Trial.** After the Sports Festival, hits and relationship changes land on the classmate
version in front of you (`Combat: stage version takes the hits`, `Bonds: stage version follows the relationship`). The
Battle Trial is a random lottery for both classes, five rounds, every student fights once, with a hidden way to pick
your teammates (`Battle Trial: lottery`, `Day Plan: day 3 [random]`, the round-end checks; the old fixed rounds stay in
the file but never run).
**Quirks.** Draconic fire breath counts as spent only after your own previous turn used it (`traits` > `Draconic
Quirk`, `Gifted: Draconic`).
**Portraits.** 530 portraits redrawn: `npcs` and `premadeCharacters` image links, plus the `Portrait Swap` and
`Wardrobe` triggers that name them.
**Trigger order.** Data loaders (`Pack: load`, `Event Lazy: load`) now run after every other trigger, and the Battle
Trial day plan runs first, so a slow loader can no longer stop the other scripts. In a save, the order of the
`triggerDefinitions` entries is the run order. `otherSettings` gained the engine default `alwaysRunNPCIntents: false`
(no change in play).
Full per-entry list: [`releases/12.14.changes.md`](releases/12.14.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 12 new, 214 changed (and a new order). | whole entries |
| `npcs` | 285 changed (portraits, Gran Torino). | field by field |
| `premadeCharacters` | 3 portraits. | field by field |
| `parties.narrativeEvents` | 2 changed (`The USJ Attack`, `The U.A. Sports Festival`). | whole entries |
| `worldLore` | 2 changed (`Heights Alliance Dorms`, `Internships and Work-Studies`). | whole entries |
| `traits` | 2 changed (`Draconic Quirk`, `Gifted: Draconic`). | whole entries |
| `locations` | 1 changed (`Gym Gamma` pin). | field by field |
| `otherSettings` | `alwaysRunNPCIntents: false` added. | field by field |

---

## 12.08 — A Living Class (published 2026-12-08, draft 961 = TEST build 1033)

The class feels alive: the First-Day Quirk Assessment plays as scenes, one event at a time, with your classmates
reacting (`Day Plan: Quirk test turns [1-A]`, `Canon Beat: The First-Day Quirk Assessment`). A new narrator note
(`Scene: Living Cast`) brings in quieter classmates on their own, spreads the spotlight to two people who haven't
spoken lately (Logs: `spotlight <name>, <name>`), and lets NPCs do small everyday things without asking your
permission. The whole class comes to the afternoon hero lesson wherever it is held: the narrator names the day's
training ground (`Clock: Show Time`), and classmates join you on any training ground (`School Day: class at the
player's spot part 1/2`). Record voices: Kirishima says "man" or "dude" at most once a scene, Bakugo's "extras" at
most once a scene, Aizawa varies his replies, and Mineta talks normally until there is real danger (one leer a
classmate shuts down). Nobody calls Iida "class rep" before the vote (`Tenya Iida`, `U.A. Courses`).
Rest: a night's sleep or the night catch-up restores a quarter of max health, and so does every skipped day
(`Clock: Sleep`, `Clock: Night Catch-up`, `Clock: Skip Days`, `Place Sync: skip landing`); an evening nap is never a
night. "A Place to Rest" keeps a Class 1-B player with their own class. All Might and Toshinori Yagi never share a
scene (`Record Guard: All Might`).
Villain play: an Independent Villain's story stays on the villain side (brokers, jobs, rivals, fences, the League's
year), police are someone to slip past, and canon events reach villains through the underworld (`Event Fold:
dispatcher 2/3`, `Side Event: starts 2`, `Debts and Triggers`, `The League's Year`, quest and encounter guidance).
Gear: each item tier now has a real bonus size (Quality +3 to +5 skill, never +1 on support gear) (`itemSettings`,
`ItemGenerationAndUsage`). One For All: NPC Izuku keeps his own portraits while you are the Successor (`Portrait Swap:
izuku_*`, `ep_izuku`, `Wardrobe: group 2`).
`Pack: load` / `Event Lazy: load` entries are the same data packs rebuilt around the new triggers.
Full per-entry list: [`releases/12.08.changes.md`](releases/12.08.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 1 new (`Scene: Living Cast`), 97 changed (Quirk test, clock and rest, lesson grounds, villain events, Izuku portraits, loaders). | whole entries |
| `npcs` | 14 changed (Kirishima, Bakugo and Mineta records; Shota Aizawa; Tenya Iida). | field by field |
| `parties.narrativeEvents` | 1 changed (`A Place to Rest`). | whole entries |
| `gameModes` | 2 changed (`Debts and Triggers`, `The League's Year`). | whole entries |
| `itemSettings` | item tier bonus sizes. | whole section |
| `storySettings` | quest guidance (Independent Villain). | whole section |
| `aiInstructions` | story, summary, encounter and item instructions. | whole section |
| `worldLore` | 1 changed (`U.A. Courses`). | whole entries |

---

## 12.06 — Your Own Story (published 2026-12-06, draft 960 = TEST build 1018)

One For All: Successor (the Dark Hero start, day 372): Izuku's own Smashes (Delaware, St. Louis, Manchester) no longer
unlock; you invent and name your own moves with Special Move Training, and a learned move keeps the name you give it
(`Special Moves: the player's name`). Full Cowl 30% comes at the war's dawn raids and 45% + Fa Jin and Gearshift when you
leave the hospital (`One For All: stage Full Cowl 30%`, `One For All: in the hospital`, `left the hospital`). Leaving
the hospital is your call: nobody stops, escorts or drives you back to U.A.; on the road skips land in the city, never
in the dorm, and nobody calls you to class. Izuku never appears in this start.
Skip clock (`Clock: native follow`, `Clock: Skip Days`, `Clock: Skip Band`): after a skip the header follows the time
the story states (a dated stamp, "nightfall", "just past midnight", a later "At 7:30 p.m." line); just past midnight
keeps the same day until dawn; "skip to the next morning" right after waking plays that morning; talk about a movie's
time jump never skips days. On exercise days the Quirk Assessment waits until 8 a.m., and the Battle Trial holds you
until your own round is over.
New Quirk: Black Hole (canon, Thirteen) with its drawback. Transformation Quirks show a `Transformed` card while the form
is active. Custom Drawback: the body cost follows Quirk Strain (nothing below 60%, clear from 60%, hard from 80%; a
note states the bar every turn), never the number of uses. Party members dress for where the party is (costume at
training grounds, casual in the dorm and city, uniform in class) (`Wardrobe: group 1-6`). Izuku wears his U.S.J.
outfit from the day after the Battle Trial until the USJ. NPCs the story sends away leave the scene (`Scene: who
left`); a place you only talk about is not a destination (`Travel: resolve place`). Walking Back with Iida and Uraraka
ends when you are already home; Bakugo at the Gate starts after the Battle Trial. Faculty: the timetable is your plan.
Narrator: livelier rooms, People First memory summaries; Aizawa's voice is steadier.
`Pack: load` / `Event Lazy: load` entries are the same data packs rebuilt around the new triggers.
Full per-entry list: [`releases/12.06.changes.md`](releases/12.06.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 13 new (One For All stages, transformation card, Black Hole drawback, `Scene: who left`, `Special Moves: the player's name`, `Pack: load 84-87`), 177 changed (clock, skips, Battle Trial, Wardrobe groups, `Quirk: Custom Drawback shown`, loaders). | whole entries |
| `abilities` | 12 new (Black Hole moves, Full Cowl 30%), 3 removed (Delaware / St. Louis / Manchester Smash), 1 changed. | whole entries |
| `traits` | 3 new (`Black Hole Quirk`, `One For All: Full Cowl 30%`, `Transformed`), 7 changed (`Drawback: Custom`, One For All stages, `Transformation`, `U.A. Faculty`). | whole entries |
| `npcs` | 5 changed (Izuku records: U.S.J. outfit; Shota Aizawa). | field by field |
| `parties.narrativeEvents` | 6 changed (One For All road events, Walking Back). | whole entries |
| `aiInstructions` | story, summary and learned-ability instructions. | whole section |
| `storyStarts` | `One For All: Successor`, `New on the Faculty`. | new game |
| `traitCategories`, `worldVoices` | Quirk Family list; Aizawa's voice. | whole entry |

**Custom Drawback still hurting at low Strain in an old save:** copy `Quirk: Custom Drawback shown` and the
`Drawback: Custom` trait. **Party members stuck in costumes:** copy the 12 `Wardrobe: group` entries.

---

## 12.04 — Your Class Shows Up (published 2026-12-04, draft 957 = TEST build 971)

Class Roll: on Voyage v38 an NPC joins the scene only when the story names them, so placed classmates could stay
unseen. Three new triggers (`Class Roll: classmates in the scene`, `more classmates 1`, `more classmates 2`) put every
classmate placed where a Class 1-A / 1-B player is into the scene (`npc-placement` `moveHere`, at most 10 effects per
trigger) and tell the narrator they are all present. Skips: on an exercise day a skip jumps to the Quirk Assessment or
Battle Trial; while it runs, the first skip waits and the second wraps it up (`Clock: Skip waits for class exercises`,
`Clock: Skip Days`, the 7 `Battle Trial: one round each` triggers stop after the wrap). Move-In Night opens at about
5 p.m. (`storyStarts`, `Clock: Start`). Canon heights, birthdays and roster numbers in each record's `hiddenInfo`
("Profile: ..."). One For All cover story in the `One For All Quirk` trait. Mei Hatsume's portrait redrawn.
`Pack: load` / `Event Lazy: load` entries are the same data packs rebuilt around the new triggers.
Full per-entry list: [`releases/12.04.changes.md`](releases/12.04.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 3 new (`Class Roll`), 81 changed (skip helpers, Battle Trial rounds, `Clock: Start`, `Pack: load`, `Event Lazy: load`). | whole entries |
| `npcs` | 239 changed: a "Profile:" line in `hiddenInfo`; Mei Hatsume's `portraitUrl`. | field by field |
| `storyStarts` | "Move-In Night at Heights Alliance": about 5 p.m. | new game |
| `traits` | "One For All Quirk": the "Superpower" cover story. | whole entry |

**Classmates missing from the scene in an old save:** copy the three `Class Roll` entries from
`entries/triggerDefinitions/` (in a save they live under `parties -> <party id> -> triggers`).

---

## 12.03.1 — Fixes (published 2026-12-03, draft 955)

Night clock: a same-date morning time line during the night is held once instead of turning the day (a second one in a
row, a next-date line, a dawn in the story or sleep still turn it); Night Catch-up never adds a day the time line
already turned. Class stage swaps: the classmates in the player's scene swap to their new stage record first, and a
student's old record that the story puts back into the scene is replaced by the current record in the same spot (it
used to be removed alone, so the story kept pulling it back). One For All mode: only Izuku's current stage record stays
placed at the Midoriya home. Narrator: a question or invite the player's next action does not answer is skipped.
Full per-entry list: [`releases/12.03.1.changes.md`](releases/12.03.1.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 24 changed: `Clock: Time Line`, `Clock: Time Cue`, `Clock: Night Catch-up`, the 15 `Stage Swap: N lane N`, `Record Guard: students (before the story)` and `(after the story)`, `One For All: Izuku elsewhere`; `Pack: load 72-74` (same data, new key order). | whole entries |
| `aiInstructions` | `generateStory`: the skipped-question rule. | whole entry |

**Old save with two copies of a classmate:** copy the 15 `Stage Swap` lanes and both `Record Guard: students` entries
from `entries/triggerDefinitions/` (in a save they live under `parties -> <party id> -> triggers`).

---

## 12.03 — One For All Mode (published 2026-12-03, draft 954)

One For All mode: the new character-creation step "One For All Successor" right after Path (trait "One For All
Quirk", Class 1-A, single player only; every Quirk Type, Family, Drawback, Strength and Inheritance option is excluded
once it is picked) with the new story start "One For All: Successor" (All Might's power is the PC's, Izuku stays
Quirkless and leaves the PC's year), its abilities, traits, lore and One For All copies of the Battle Trial triggers.
NPC intents are now combat and danger only (real Quirks, limits and tactics); everyday social life is written by the
narrator (`aiInstructions` and the five `gameModes`). A skipped or declined question or invite is dropped for the day
(the `Clock: Show Time` per-turn note and `generateStory`). The Quirk Assessment, Media Break-In and skip fixes, three
factions renamed, and the wardrobe: hero costumes only at authored hero-work places (agencies, USJ, training grounds,
missions); malls, train stations and any place the story makes up are casual. Voyage v38 id fixes: Faculty quest
offers and the three duplicate-name areas read their new ids correctly (`v38_alias` helpers in the triggers).
Appearance Builder takes up to 19 picks (Voyage caps character creation at 40 picks in total). Clock: "Fourteen days
pass" and "spend the next week" move the calendar; a story that reaches the skip date no longer undoes the skip.
Listing: new card description (260-character cap) and store page.
Full per-entry list: [`releases/12.03.changes.md`](releases/12.03.changes.md).

**Voyage v38:** the live world now runs on Voyage's new world format (v38.7, one `entities` table). This repository
keeps the 2.52 layout (`triggerDefinitions`, `parties[""]`); each entry's content is the same record the v38 world
holds under that name. Do not copy `heroesVersion` or `compatibilityRevision` into a save: Voyage sets them.
One For All mode needs a new game (new story start and character creation).

| Section | What changed | Copy |
|---|---|---|
| `storyStarts`, `traits`, `abilities`, `worldLore`, `traitCategories` | New: "One For All: Successor", the "One For All Successor" creation step, the One For All traits and abilities, the One For All lore. Quirk Type and Family traits excluded by One For All; Appearance Builder 19. | new game |
| `aiInstructions`, `gameModes` | Combat-only NPC intents; social life, invites and questions in the narrator's rules. | whole sections |
| `triggerDefinitions` | 37 new (One For All Battle Trial copies and One For All triggers), 260 changed (Clock, Campus Schedule, Wardrobe, Quirk Assessment, Quest Offer, Place Light, v38 id helpers). | whole entries |
| `npcs` | 192 changed (combat notes, emptied visual descriptions). | whole entries |
| `factions`, `locations`, `regions`, `parties.*` | Three factions renamed; place and event text. | whole entries |

**Outfits wrong in an old save:** copy the 12 `Wardrobe: group N` entries (with and without "(after the story)") from
`entries/triggerDefinitions/`.

---

## 11.28 — Outfits Fixed (published 2026-11-28, draft 901)

The portrait wardrobe rebuilt: the six "Wardrobe: group N" triggers no longer skip people their own record says are
dressed right (a stale record left people in the wrong clothes), write one record per person per pass (the engine
keeps at most 10 effects per trigger; four stage records per student used to hit that cap after about two people, so
most of a class never changed, e.g. gym icons all Move-In Night), and do a full pass on every move so people outside
the scene are dressed for their own place. New after-the-story copies run once the story has moved the party, so
outfits change on the arrival turn, and Campus Schedule copies run after a skip so everyone is placed first. Izuku's
base and Sports Festival records are elite tier (a strong NPC died instantly at 0 HP from his own Quirk). Outfit
traits no longer name wings, tails or extra arms (the narrator gave a player four arms).
Full per-entry list: [`releases/11.28.changes.md`](releases/11.28.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | Changed: Wardrobe: group 1-6. New: Wardrobe: group 1-6 (after the story), Campus Schedule: 1A-1 / 1A-2 / 1B-1 / 1B-2 / faculty-1 / faculty-2 / campus (after a skip). | whole entries |
| `npcs` | Izuku Midoriya, Izuku Midoriya (Sports Festival): tier elite. | the tier field only |
| `traits` | The 20 "Outfit - ..." appearance traits: one line reworded. | whole entries |

**Outfits stuck in an old save:** copy the 12 `Wardrobe: group N` entries (with and without "(after the story)") and
the 7 `Campus Schedule: ... (after a skip)` entries from `entries/triggerDefinitions/`.

---

## 11.27 — Unstable Quirks and Custom Drawbacks (published 2026-11-27, draft 895)

New Quirk Strength "Unstable Quirk" (Power +1, Quirk Output +15, Quirk Control -10; unrestrained uses overshoot, with a
per-turn narrator note) and "Drawback: Custom" for Custom Quirks (the Quirk paragraph's "Drawback:" line is the cost,
shown after every use). Knocked-out foes are taken away by police, medics or their own crew, or kept down when the
player restrains them, also when the engine tags them "Dead". Talk turns move the clock a few minutes and an ordered
silence jumps to the next beat. Mentioning a place in talk or plans no longer moves the party. Strangers learn the
player's name, Quirk and limits only from an introduction, a file or what they saw; calming and sleep Quirks are
registered Quirks, not crimes; a player is only called spent at low Stamina or high Strain; a rest order ends three
in-game days after it was given.
Full per-entry list: [`releases/11.27.changes.md`](releases/11.27.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `traits` | New: Unstable Quirk, Drawback: Custom. | new entries |
| `traitCategories` | Quirk Strength and Quirk Drawback list the new options. | whole entries |
| `aiInstructions` | generateStory Character Behavior (knowledge of the PC), generateActionInfo MHA Checks and Quirk Judgment (honest cost, mind-touching Quirks), summarization MHA Continuity Ledger (rest orders end). | whole entries |
| `triggerDefinitions` | New: Quirk: Unstable overshoot, Quirk: Custom Drawback shown. Changed: Combat: knocked-out foes taken away, Clock: Time Line Note, Travel: resolve place, Mechanics: Quirkless cleanup, and the Pack/Event loaders. | whole entries |

**Teleporting when you mention a place, in an old save:** copy `Travel: resolve place` from `entries/triggerDefinitions/`.
**Class time stuck at one minute per turn:** copy `Clock: Time Line Note`.

---

## 11.25.1 — Clubs! (published 2026-11-25, draft 881)

U.A. clubs on the canon cast: 11 clubs (Kendo/Itsuka Kendo, Light Music/Kyoka Jiro, Choir/Ibara Shiozaki, Robotics/Mei
Hatsume, Cooking/Rikido Sato, Tea Ceremony/Momo Yaoyorozu, Manga/Manga Fukidashi, Track and Field/Tenya Iida,
Swimming/Tsuyu Asui, Basketball/Tetsutetsu Tetsutetsu, Volleyball/Nejire Hado), each with a club trait card (+5 to its
skill), join and leave triggers (U.A. students, at most two clubs), a club-day reminder and practice that trains the
skill (+1 every third practice day) and the bond with the lead; 11 member-only club side events. The Wardrobe releases
a side-event outfit pause once that event is no longer active (portraits stuck in the wrong clothes). Canon students
and pros outside a fight are never dropped below half health or marked dead. New scripts are gated so they only run
with work.
Full per-entry list: [`releases/11.25.1.changes.md`](releases/11.25.1.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `traits` | 11 new club cards ("Club: Kendo" ...). | new entries |
| `worldLore` | New: U.A. Clubs. | new entry |
| `narrativeEvents` (parties) | 11 new club side events. | new entries |
| `triggerDefinitions` | New: Club: join / leave / practice day / practice, the health floor triggers, the club events' start/resume/lapse/cast triggers. Changed: Wardrobe groups 1-6 (stuck-outfit release), Training: progress shows, side-event dispatchers and loaders. | whole entries |

**Stuck portraits in an old save:** copy the six `Wardrobe: group N` entries from `entries/triggerDefinitions/`.

---

## 11.25 — Voices & Limits (published 2026-11-25, draft 870)

The Quirk Strain limit grows with level: 100 at level 1, +10 per level, at most 300. Every Strain threshold is a share
of the limit (Drawback from 60%, 50% Exceptional; active from 80%; gives out at the limit), a level-up no longer adds
Strain, and a missed roll below the limit misfires instead of giving out. Knocked-out villains and unnamed foes stop
the fight: restrained or questioned foes stay down in the player's hands, otherwise police or medics take them away
(villain players: their own people). Every Class 1-A/1-B student, pro, teacher and 31 side characters have rewritten
personalities (Wants/Fears, Early bond, Devoted bond, a speaking sample); all 16 story starts have new opening scenes
(10 with condensed quest guidance to fit the 8,000-character limit). Authored NPCs no longer carry visualDescription
(their portraits exist; looks stay in basicInfo). generateStory gains a Living Cast rule.
Full per-entry list: [`releases/11.25.changes.md`](releases/11.25.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `npcs` | 255 rewritten personalities; visualDescription emptied on all 299 authored records (12 gain an Appearance line in basicInfo). | whole entries |
| `storyStarts` | All 16 openings; quest guidance on 10. | whole entries |
| `resourceSettings` | Quirk Strain grows 10 per level; Strain and health rules in shares of the limit. | whole section |
| `traits` | Drawback texts in shares of the limit (17), All For One's Gift. | whole entries |
| `triggerDefinitions` | New: Combat: knocked-out foes taken away. Changed: Combat: turning points, Quirk: gives out at 100, Clock: Show Time, loaders. | whole entries |
| `aiInstructions` | Story (Living Cast), action, intents and item rules. | whole entries |

---

## 11.24 — Tougher Fights & Fixes (published 2026-11-24, draft 856)

Every NPC has about 55-60% more health (30 per level + 300 base) and stamina starts at 150 plus 5 per Endurance point,
grows 5 per level and recovers 8 per turn. Izuku's own One For All breaks are one minor injury at most and never mark
him dead. Tiny Quirk uses (a candle, a spark, a glow) cost no Strain. Robots, drones and machines break at 0 health.
Openings land in the right homeroom or course classroom; course classes hold their own students; the player's looks
never show up on classmates. Loss of Control runs wild at the limit before it gives out. Classmates left on the
Athletics Field go back to their school-uniform portraits. Skips to the camp, license exam or festivals move the
calendar with the story. Only one Midnight. Gelatinous Guardian no longer fixes the player's parents.
Full per-entry list: [`releases/11.24.changes.md`](releases/11.24.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `otherSettings` | NPC health per level and base. | whole section |
| `resourceSettings` | Stamina (150, +5 per level, 8 per turn) and the Health / Quirk Strain rules (trivial uses, NPC backlash). | whole section |
| `attributeSettings` | Endurance adds 5 stamina per point. | whole section |
| `triggerDefinitions` | New: Clock: Skip unclear. Changed: Clock: Show Time, Combat: turning points, Opening: place from narration, Quirk: gives out at 100, Wardrobe groups 1-6, loaders. | whole entries |
| `aiInstructions` | `generateActionInfo` (Strain costs), `generateNPCUpdates` (damage details), `generateNewNPC` (one Midnight). | whole entries |
| `traits` | Gelatinous Guardian Quirk. | whole entry |

---

## 11.22 — New Quirks & Fixes (published 2026-11-23, draft 831)

Seven new Quirk families (Chain, Ricochet, Smoke Body, Draconic and the fusions Blackflame, Sandstorm, Ironwood) with
their techniques. Students get a monthly allowance on the 1st by Upbringing, plus a new Struggling Family upbringing.
Civilians, sidekicks and pros have their own apartment ("I walk home"). Eri smiles after the School Festival. Private
moments stay private, reports hold only the player's words, and asking someone to do something leaves it to them.
Gym-uniform changes no longer empty the scene. The Quirk Assessment runs all eight of the player's events before the
ranking. Write Your Own openings land at the right place and time. Backstory generation no longer trips the blocked-words
filter; Quirk Strain only comes from Quirk use; looking at a menu never orders.
Full per-entry list: [`releases/11.22.changes.md`](releases/11.22.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `abilities` | 91 new techniques for the seven new Quirks. | new entries |
| `traits` / `traitCategories` | New Quirk families, Gifted variants and Struggling Family; Upbringing cards show the allowance; Drawback and course text. | whole entries |
| `triggerDefinitions` | New: Character: Eri grows, Money: Student Allowance, Opening: place from narration, Travel: my home. Changed: Quirk Assessment beat, Clock: Show Time and Clock: Start, changing rooms, loaders. | whole entries |
| `aiInstructions` | Story, action, opening, background, intents, items and learned-ability rules. | whole entries |
| `locations` | Musutafu Station District gains the area Your Apartment. | whole entry |
| `resourceSettings` | Quirk Strain rules. | whole section |

---

## 11.21.1 — Earned Reactions (published 2026-11-20, draft 797)

Reactions match the deed: ordinary acts (a nod, taking a seat, a decent drill) get ordinary reactions, never praise or
awe; strangers in the first days are curious or wary; praise is rare and earned.
Full per-entry list: [`releases/11.21.1.changes.md`](releases/11.21.1.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `aiInstructions` | `generateStory` (Character Behavior), `generateDialogue` (MHA Dialogue), `generateNPCIntents` (MHA Reading the Player). | whole entries |

---

## 11.21 — First Day Fixes (published 2026-11-20, draft 796)

First Day at U.A. opens on Day 2, Monday April 1, in the morning again (when the opening room was not reported on the
first turn, the clock fell back to move-in evening), and the clock start writes its day and band so the next turn can't
slip back to Day 1. The first-day scene in 1-A plays its canon beats: Bakugo sneers "Deku", Iida introduces himself to
Izuku and admits he misjudged him, Uraraka arrives last behind Izuku. Looking at, checking or opening an item in a shop
never buys it. A new ability needs a successful Special Move Training roll or the same new trick practiced on earlier
turns (a one-off improvised move no longer becomes an ability). The narrator's teasing example no longer pairs Jiro and
Denki. Place art points at the re-approved images.
Full per-entry list: [`releases/11.21.changes.md`](releases/11.21.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | Changed `Clock: Start` (only matters for a new game), `Clock: Show Time`, the eight `Items: shop [...]` triggers (one new condition each). The `Place Light:` and `Pack: load` changes are image links and re-packed data loaders: optional. | **Running save:** copy `Clock: Show Time` and the `Items: shop [...]` entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `aiInstructions` | `ItemGenerationAndUsage` (looking is not buying), `generateLearnedAbilities` (when to propose an ability), `generateStory` and `generateDialogue` (teasing line). | whole entries |
| `storyStarts` | `First Day at U.A.` (new games only). | not needed for a running save |

---

## 11.20 — Night Owls & Special Moves (published 2026-11-20, draft 789)

Special Moves work again: Voyage now files learned moves under the first tier, so every learned move is a Special Move
(+10, 2-turn cooldown; the `special` tier reads "Special Move ★"), Special Move Training creates
"Special Move: <name>" and recharges in 6 turns (was 30), and its card explains the 6-turn window between new moves.
The character creator's background explains the Quirk and leaves the Drawback to its trait (no invented costs), in
exactly five paragraphs with no headings. Clock: past midnight the date holds until sleep, dawn (5 a.m.) turns the day
for an all-nighter, one sleep is one day even after midnight, and naps or "before turning in" never move the day.
Skips wait during the Quirk Assessment and the player's own Battle Trial round and stop for the Media Break-In; skip to
a time shows that time. The Sports Festival runs on a schedule. Other courses go to their own homeroom; move-in night
names the player's room; Days 4-5 know whether the player fought in the Battle Trial. Narrator: vague errands never
buy anything, the player stays where a shift or errand ends, questions wait for the player's answer, paperwork never
makes a quest. Gear never changes a bar's maximum. Moving Day (An Ordinary Life) starts in the morning. Lighter
scripts on the heaviest turns (Dark Shadow, quest bonds, event cleanup).
Full per-entry list: [`releases/11.20.changes.md`](releases/11.20.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | Added 8 (`Battle Trial: done (Class 1-A/1-B)`, `Battle Trial: missed (Class 1-A/1-B)`, `Clock: Skip waits for class exercises` (place it right before `Clock: Skip Days`), `Dorms: the player's room on move-in night (Class 1-A/1-B)`, `Festival: the day's schedule`); changed `Bonds: quest rewards stay small`, `Clock: Calendar 1`, `Clock: Show Time`, `Clock: Skip Band`, `Clock: Skip Days`, `Clock: Sleep`, `Clock: Time Line`, `Clock: Time Line Note`, `Companion: Dark Shadow`, `Prune: done dispatcher 1/2`, `Prune: path dispatcher 1/2`, `Side Event: starts 1`, the three `Travel: my homeroom (...)`, `Year So Far`. The `Pack: load` / `Event Lazy: load` changes are only re-packed data loaders. | **Running save:** copy the named entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)); never re-add one-shot triggers your save already ran |
| `combatSettings` | Learned-move tiers: `technique` = "Special Move" (+10, cooldown 2), `special` = "Special Move ★" (+10, cooldown 2). Already-learned moves pick up the new values. | whole section |
| `abilities` | `Special Move Training`: cooldown 6, card text. | the `Special Move Training` entry |
| `aiInstructions` | `generateCharacterBackground` (two fields, five paragraphs, the Quirk paragraph explains the Quirk and adds no costs), `generateLearnedAbilities` (the Special Move rules now live in `custom`), `ItemGenerationAndUsage` (gear never changes a bar's maximum). | whole entries |
| `storySettings` | `questGenerationGuidance`: admin work never creates, advances or completes a quest. | whole section |
| `parties.quests` / `parties.questTriggers` | `First Patrol Report` fits a sidekick's first day. | the `First Patrol Report` entries (keep your quest status) |
| `npcs`, `locations`, `premadeCharacters` (and image links inside triggers) | Image links only: 514 images were re-approved under the production world for Voyage 2.60.3's publish check. Same pictures; the old links keep working. | **optional**: no need to copy into a running save |

## 11.18 — Friends Who Show Up (published 2026-11-18, draft 754)

Close friends come by once a day in free time (a knock or a text, never in class, fights or events). Heights Alliance
follows Aizawa's canon floor plan with door numbers for every student (Class 1-B's numbers are the world's own; canon
has no 1-B plan), and General Studies, Support and Management students live, cook and study in their own halls. Clock:
move-in night stays Sunday, one sleep = one day, a Write Your Own opening can name its start date, and the Battle Trial
hold lets go after three held turns. Training shows measurable results and every third counted day on a skill raises it
one level. Finished quests no longer leap a bond (the engine's +15 is trimmed to +4 / +1). New drawback: Emotional
Swing. New people's Quirks have limits instead of default pain. The narrator never plays the player character. Items
used up count once; quests close when really done; unnamed foes stay down. Smarter narration: the narrator style and
the story task's turn structure were merged with Kokey [BIFS]'s template (who is here, turn boundaries, character
behavior). Animals can die: a person at zero health is down, an animal at zero health is dead, and the knockout
safety no longer brings an animal foe back on 1 HP.
Full per-entry list: [`releases/11.18.changes.md`](releases/11.18.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | Added 19 (`Bonds: a close friend comes by`, `Bonds: quest rewards stay small`, `Clock: Battle Trial release`, `Clock: Your Own Start Date`, `Combat: animals stay dead` (place it right after `Combat: turning points`), `Combat: the downed stay down`, `Dorms: room map note`, the three `Housing: ... player's places`, `Scene: changing rooms keep sides`, `Scene: dorms keep their class`, `Training: progress shows`, the three `Travel: my homeroom (...)` and three `Travel: my kitchen (...)`); changed `Canon Beat: The First-Day Quirk Assessment`, `Clock: Date Sync`, `Clock: Show Time`, `Clock: Skip Days`, `Clock: Sleep`, `Clock: Start`, `Combat: turning points`, `Mechanics: Quirkless cleanup`, `Prune: path dispatcher 1/2`, `Travel: leave (U.A.)`. The `Pack: load` / `Event Lazy: load` changes are only re-packed data loaders. | **Running save:** copy the named entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)); never re-add one-shot triggers your save already ran |
| `narratorStyle` | Merged narrator style (Kokey [BIFS]'s template plus ours). | whole section |
| `aiInstructions` | 12 tasks: WORLD RULES (housing, Quirk limits) in all copies, `generateStory` (merged turn structure, who is here, turn boundaries, character behavior; Player Agency, dialogue order, no faux profundity), `generateNewNPC` / `generateNPCDetails` (limits, not default pain), `generateNPCUpdates` (quest-sized bond gains; zero health = dead for animals), `ItemGenerationAndUsage` (one use, one unit). | whole entries |
| `locations` | `U.A. Academy`: dorm areas (room numbers, wing maps, Dorm Rooms plan, Your Dorm Room), separate 1-A/1-B kitchens, new `Other Course Common Kitchen`. | the `U.A. Academy` entry |
| `npcTypes` | `Animal`: an animal brought to zero health dies. | the `Animal` entry |
| `traits`, `traitCategories` | Added `Drawback: Emotional Swing`; `Quirk Drawback` group lists it and notes which drawbacks are limits. | both entries |
| `parties.quests`, `parties.questTriggers` | `Giran's Supply Run`, `Paying the Broker`, `Power Loader's First Assignment` (completion), `The First Lecture` (Tuesday). | the quests' fields (keep status) and their quest triggers |
| `storySettings`, `storyStarts`, `worldLore` | Quest generation guidance (bond rewards); `Write Your Own` card (start date); `Heights Alliance Dorms` (room plan). | whole entries |

---

## 11.17 — Bonds That Feel Like Bonds (published 2026-11-17)

People at Close and above sometimes take the first step when they share a scene with you (a gym invite, a saved seat,
a rematch); Trusted ones confide, come looking when you are hurt and take your side. An invitation, challenge or
reminder you ignore or decline comes back at most once that day, never as an order. A knocked-out or downed foe stays
flat even when you order them up. Recovery Girl's Errand completes once her errands and patient are handled and she has
told you something her healing costs or cannot do. No new scores, stages or romance mechanics.
Full per-entry list: [`releases/11.17.changes.md`](releases/11.17.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `aiInstructions` | `generateNPCIntents` (MHA Initiative and Bonds: the FRIENDSHIP AND BONDS and ROMANCE parts, and the one-more-time rule). | whole `generateNPCIntents` entry |
| `triggerDefinitions` | `Combat: turning points` (downed and knocked-out foes stay flat when ordered up). The `Pack: load` / `Event Lazy: load` changes are only re-packed data loaders. | **Running save:** copy `Combat: turning points` into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `parties.quests`, `parties.questTriggers` | `Recovery Girl's Errand`: completion condition, objective and brief. | the quest's fields (keep its status) and its quest trigger |

---

## 11.16.1 — Patch: Training + Fair Fights (published 2026-11-16)

One training action is one drill or set unless the player asks for longer, and the body's toll follows Quirk Strain
(below 60, no broken bones from ordinary training): one line in `generateStory` > MHA Days and Parties. New characters
use the NPC health formula (health 200 at level 1, +20 per level; Endurance still adds on top); saves keep their own
maximum. Parting words ("See you later, Kirishima", "I'm heading off alone") take the named party members out of the
party, and a companion the story has not named for 5 turns goes their own way; a classmate in your room follows you only
when the story ties them to the move. A second stage-record guard runs right after the story, so "(Summer Training)"
copies never show for a turn. On move-in night the clock says Monday is the assessment and guidance only.
Full per-entry list: [`releases/11.16.1.changes.md`](releases/11.16.1.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | Added `Party: parting and quiet companions`, `Record Guard: students (after the story)`; changed `Clock: Show Time`, the six `Follow: ... (before the story)` scripts. The `Pack: load` / `Event Lazy: load` changes are only re-packed data loaders. | **Running save:** copy the named entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `aiInstructions` | `generateStory` (MHA Days and Parties: training pace and the Path line). | whole `generateStory` entry |
| `resourceSettings` | Health: initial 200, +20 per level. Affects new characters only. | whole section (optional for running saves) |

---

## 11.16 — Day One + Fight Polish (published 2026-11-16)

No Battle Trial on day one: on Monday April 1 the clock note says the timetable does not run yet (no costumes, Hero
Studies, Ground Beta or trial), both day-2 plans say so, and the Courtyard's bus line applies on lesson days only. A
downed fighter cannot stand, reach for a weapon or crawl off, and is released once treated (5+ health) so they can
rejoin the party; "fight ... with NAME" keeps an ally on your team (only spar/duel/bout wording makes an opponent). A
"Quirk: Given Out" trait makes every use fizzle while the Quirk is out, Strain gained while out is taken back, health
lost to your own Quirk outside fights is refunded, and four Drawbacks call the give-out "its one give-out injury".
Fights stop closing every exchange on the same look or stance.
Full per-entry list: [`releases/11.16.changes.md`](releases/11.16.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | `Clock: Show Time`, `Day Plan: day 2 [1-A]`, `Day Plan: day 2 [1-B]` (day one), `Combat: turning points`, `Combat: fight director`, `Combat: spar opponent leaves the party`, `Quirk: gives out at 100`, plus data loaders `Pack: load 72-74`. 10 changed. | **Running save:** copy the named entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `traits` | Added `Quirk: Given Out` (needed by the give-out trigger); `Drawback: Recoil`, `Overheating`, `Sensory Overload`, `Bodily Toll` reworded. | the added and modified entries |
| `resourceSettings` | Quirk Strain: nothing added while the Quirk is out; no health cost at 80+ or 100. | whole section |
| `locations` | U.A. Academy: the Courtyard's bus line (lesson days only). | field by field |

**Running saves already past Monday April 1** don't need the day-one changes.

---

## 11.15 — Polish + Izuku Fix (published 2026-11-15)

Downed fighters stay down (alive) until treated, and a downed party member leaves the party until they recover, which
ends the loop where Izuku was knocked out, revived at 1 health and knocked out again. A player's own self-breaking Quirk
costs Quirk Strain, never health; at 100 Strain it gives out once (one small injury, applied by a trigger) and fizzles
until Strain falls below 60. The USJ climax keeps canon timing; your own Battle Trial match plays over several turns,
round 5 ends, costumes show at Ground Beta; spars, referees and long fights read better; Dark Shadow stays with
Tokoyami; "skip to day 3" means the header's Day 3; healing works on titled names.
Full per-entry list: [`releases/11.15.changes.md`](releases/11.15.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 9 added: `Quirk: gives out at 100`, `Canon Beat: USJ climax clock`, `Clock: day numbers in the player's words`, six `Battle Trial: the player's match ...`. Changed: `Combat: turning points` (stays down, out of the party), `Combat: fight director`, `Combat: bout referee`, `Combat: healing scales`, `Battle Trial: round 5 ends ...`, `Companion: Dark Shadow`, `Clock: Skip Days`, `Day Plan: after a skip`, plus the data loaders (`Pack: load ...`, `Event Lazy: load ...`, `Prune: ...`, `Wardrobe: ...`). | **Remix:** replace the whole section. **Running save:** copy the added entries and `Combat: turning points` into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `resourceSettings` | Health is never deducted for the character's own Quirk; Strain is the Quirk's only cost. | whole section |
| `aiInstructions` | Drawback stages and Pushed Through in Action Resolution; a canon namesake's injuries never carry over; fight variety and referee pacing. | the modified entries |
| `parties.narrativeEvents`, `parties.quests`, `parties.questTriggers` | The USJ Attack beats; Battle Trial objective "with your team". | the modified entries |
| `npcs`, `storyStarts` | Vlad King referees quietly; the Sidekick start's commuter stays quiet. | the changed entries, field by field (never the whole section) |

**Running saves:** the Quirk fix needs both the new `resourceSettings` and the `Quirk: gives out at 100` trigger. A new
game is the clean way to get everything.

---

## 11.14 — PLUS ULTRA combat (published 2026-11-14)

A complete combat overhaul. Fights open on the ground and play out as wind-up, hit and cost; foes reach turning points
as they get hurt (Pressed, Last Stand, Down) and are knocked out, not killed, unless you clearly go for the kill; the
story follows you when you are badly hurt, go down and come back; a PLUS ULTRA limit break on the edge of a fight; an
optional Challenge setting (Story +8 or Plus Ultra -8, fights only); healing that scales in fights; Transformation
forms; teachers never attack students, sparring partners leave the party so their hits land, and referees stop bouts on
real health and stamina. Classes, conversations and everyday life are unchanged.
Full per-entry list: [`releases/11.14.changes.md`](releases/11.14.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | 11 added, all named `Combat: ...` (turning points, fight director, player badly hurt, spar opponent leaves the party, bout referee, Plus Ultra surge and aftermath, challenge in fights, healing scales, Quirk form on and upkeep), plus the changed data loaders (`Pack: load ...`, `Event Lazy: load ...`) and `Mechanics: player training safety net`. 11 added, 73 changed. | **Remix:** replace the whole section. **Running save:** copy the `Combat: ...` entries into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `traits` | 7 added: `PLUS ULTRA: Surge`, `PLUS ULTRA: Overexerted`, `Challenge: Story`, `Challenge: Plus Ultra`, their two `(in a fight)` twins, `Quirk Form: Active`. | the 7 added entries (needed by the triggers above) |
| `traitCategories` | New optional `Challenge` group before Appearance Builder (character creation only). | new games only |
| `npcs` | Rank modifiers for pros, villains and students (damage, damage reduction, success bonus); Vlad King lets fighters work between calls when he referees. | the changed entries, field by field (never the whole section) |
| `abilities` | Move tiers rescaled (Technique, Special, Ultimate bonuses). | whole section for a remix; optional in a save |
| `combatSettings`, `progressionSettings` | Ability tiers and cooldowns (Techniques none, Special 2, Ultimate 5), an ability point every level. | whole section |
| `aiInstructions`, `gameModes` | Combat narration ("Combat Is the Engine's", "MHA Fights on Screen"), the In Combat intent rules, the fight-only teacher ban. | the modified entries |
| `successLevelSettings` | Fight beats for each roll tier (Wipeout turns the tide, Go Beyond! close-up, PLUS ULTRA! highlight). | whole section |
| `characterArchetypes` | An "In a fight:" line for each of the 22 archetypes. | the modified entries |
| `resourceSettings`, `encounterElements`, `storyStarts`, `parties.narrativeEvents` | Health usage wording, encounter tuning, the Sidekick start's streamer talks less, the USJ Nomu beat. | the modified entries |

**Running saves:** the Challenge setting is chosen at character creation, so an existing save plays the standard game
unless you add a `Challenge: ...` trait yourself. Stage rank changes reach NPCs already met only when their records are
updated. A new game is the clean way to get everything.

---

## Repository fix (2026-11-14): updating NPCs in a save
A player's State Editor refused an update with `npcs > ... > status: Expecting string` and
`characterArchetypes > ...: Expecting string ... got {"file": ...}`. Two causes: a running save's NPCs carry a
`status` field and include the people the story created, so the whole `npcs` section must never be pasted into a
save (update NPCs field by field); and a `releases/*.hashes.json` fingerprint file was pasted as if it were a
section (those files now say "NOT game data"). No world content changed: release 11.13 is the same. See the new
table in [UPDATE_GUIDE.md](UPDATE_GUIDE.md#if-the-editor-says-state-edit-did-not-save).

## 11.13 — Dark Shadow, the lottery and tougher NPCs (published 2026-11-13)

Dark Shadow as his own character with his own art, a Battle Trial lottery that can give a fair 2v2, skips that never
replay an event you already played, NPCs with about 2.6x the health, a school timetable, upper-year generated students,
Quirk questions asked once, and changing rooms that stay separate.
Full per-entry list: [`releases/11.13.changes.md`](releases/11.13.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | **Battle Trial lottery** (`Battle Trial: lottery` and the `[2v2 ...]` round, rule and Day Plan variants), **skips never replay** (`Quest Close: ...`, 5 added), **Dark Shadow** (`Companion: Dark Shadow`, `Portrait Swap: Dark Shadow (...)`, `Wardrobe: group 1`-`6`), **changing rooms** (`Scene: changing rooms (...)`), the timetable and Quirk-question rules (`Clock: Show Time`), and the data loaders they read (`Pack: load ...`, `Event Lazy: load ...`). 41 added, 94 changed. | **Remix:** replace the whole section. **Running save:** copy the listed entries one by one into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `npcs` | **Dark Shadow** and his three stage records (`(Festival Arc)`, `(Summer Arc)`, `(License Arc)`). | the 4 added entries |
| `otherSettings` | NPC health: 20 per level + 180 (was 8 + 66). | whole section |
| `aiInstructions` | Generated people get a want, a concrete Quirk and a voice; generated Hero Course students are upper-years; never a second Dark Shadow (`generateNewNPC`). | 1 modified |
| `npcTypes` | Hero Course Student: generated ones are second- or third-years. | 1 modified |
| `worldLore` | The weekday timetable with times. | 1 modified |

**Running saves:** the lottery rolls on Day 2 or earlier, so a save already past that keeps the old 3v2. NPCs already
met keep their old health until the engine recalculates them; a new game is the clean way to get the new pools.

---

## 11.12 — Fixes and level caps (published 2026-11-12)

Level caps by time of year and much slower leveling, "I leave" that works, no duplicate heroes when the story uses a
real name, healed injuries that stay healed, items and bets that behave, and a Quirk Strain guard.
Full per-entry list: [`releases/11.12.changes.md`](releases/11.12.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | **Level caps** (`Mechanics: level cap ...`, 20 added: the caps per period, the Path flags), **leaving rooms** (`Travel: leave (U.A.)`, `Travel: leave (elsewhere)`), the Strain guard and room memory (`Clock: native sync`, `Clock: native follow`), the third skip ask and date fixes (`Clock: Skip Days`, `Clock: Date Sync`), healed injuries, declined bets and food offers (`Clock: Show Time`), and the calendar data they load (`Pack: load 72`-`74`). 22 added, 8 changed. | **Remix:** replace the whole section. **Running save:** copy the listed entries one by one into *parties → (your party) → triggers* ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)) |
| `npcs` | 33 heroes and villains get `properName` (their real name), so the story using it no longer creates a duplicate. | the 33 modified entries |
| `aiInstructions` | Two names for one person (`generateNewNPC`), items kept and crafting (`ItemGenerationAndUsage`), room contents, settled bets and healed injuries (`summarization`). | 3 modified |
| `progressionSettings`, `skillSettings` | Slower leveling: level 2 costs 1,000 XP (+300 per level), skills 100 + 40 per level, less XP per skill upgrade, new skill and new place. | whole section (each) |
| `resourceSettings` | One line in Quirk Strain's rules: a turn adds at most +25 (+37 Exceptional, +60 two Gifted). | whole section |

**Running saves:** the level caps also need storage `studentStage` (a save past the Sports Festival already has it).
The new XP curve applies to levels you gain from now on.

---

## 11.11 — Play the story (published 2026-11-11)

29 new canon moments, skips that stop for every canon event, a clock that follows the story's own time line,
Miss Midnight, private scenes that stay private, recovery that clears you, the Slipstream Fusion Quirk, and fixes.
Full per-entry list: [`releases/11.11.changes.md`](releases/11.11.changes.md).

| Section | What changed | Copy |
|---|---|---|
| `triggerDefinitions` | The skip, calendar and clock system (skips stop at canon events, the closing time line, Date Sync, waking at home), 29 new side-event starts and wraps, Miss Midnight, private sessions, Room King, wardrobe (Shinso). 63 added, 10 removed, 311 changed. | **Remix:** replace the whole section. **Running save:** copy the listed entries one by one into *parties → (your party) → triggers*, never the whole section (see [UPDATE_GUIDE.md](UPDATE_GUIDE.md)); with this many changes, a new game is easier |
| `parties.narrativeEvents` | 29 new canon moments (G1-G29) added; 15 events adjusted. | the 29 added + 15 modified entries |
| `npcs` | **Midnight is now "Nemuri Kayama"** (the old `Midnight` record is removed and a new one added: replace it, don't keep both). Shinso's looks, festival and camp stage records, Present Mic, Nezu, Recovery Girl. | 1 added, 1 removed, 9 modified |
| `traits` | Slipstream Fusion Quirk added; Class 1-A/1-B "Quirkless" wording; Path texts. | 1 added, 16 modified |
| `abilities` | The 11 Slipstream techniques. | 11 added |
| `aiInstructions` | Who knows what, recovery, day count, time pacing (`generateStory`, `generateNPCUpdates`, `summarization`, `generateActionInfo`, `generateLearnedAbilities`). | 5 modified |
| `worldLore`, `storyStarts`, `gameModes`, `locations`, `factions`, `npcTypes`, `traitCategories`, `worldVoices`, `parties.quests`, `parties.questTriggers` | Miss Midnight's name, schedule notes, U.A. and stadium details, the new Fusion family. | modified entries only |
| `attributeSettings` | Voyage's own format change (a stat modifier stored as a list; same values). | whole section |
| `compatibilityRevision` | Meta: Voyage layout revision. | **do not copy** |

**Best on a new game:** this update rebuilt the skip and clock triggers; a save in progress can take them entry by
entry ([UPDATE_GUIDE.md](UPDATE_GUIDE.md)), but canon moments whose day has already passed won't start.

---

## 11.02 — baseline (published 2026-11-05)

The first release in this repository: the full world as published in Patch 11.02. Every section is new
here; use it as the starting point for later updates.

Patch 11.02 highlights: the **One of the League** start, buyable outfits and exact shop prices, item
tiers, clock fixes (time no longer runs ahead, stated times move the header, Midnight the teacher isn't
the hour), the trigger-run Battle Trial with the Ground Beta Monitoring Room, training-ground entrances,
recovery within three days, and nobody dies at Hosu.

- Sections: all 51 (see [`SECTIONS.md`](SECTIONS.md)).
- Machine list: [`releases/11.02.changes.md`](releases/11.02.changes.md).
