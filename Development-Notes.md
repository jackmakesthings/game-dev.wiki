## Background
return False is being built in Godot Engine. It's architected as a series of small component systems, each encapsulated as a script and/or scene base, that assemble to create the full game.

## Components & Systems
### Base
* Root: `game`
* Base script: `./main.gd`
* Base scene: `./main.tscn`

### Environment
* Root: `game/systems/environment`
* Input (click-to-walk) controller: `./_Environment.gd`
* Template/example scene: `./_Environment.tscn`

### Character
* Root: `game/systems/character`
* Motion controller: `./_Walker.gd`, extended in the instance scene by `Player.gd`
* Working player sprites: `./IsometricWalker.tres`
* Complete scene: `./Player.tscn`

### NPC
* Root: `game/systems/npc`
* Base class: `./_NPC.gd`
* Template/example scene: `./_NPC.tscn`
* Helpers:
  * Global NPC manager - `./NPC.Manager.gd` & `./NPC.Manager.tscn`

### Quests & Dialogue Data
* Root: `game/systems/quests`
* Base class: `./_Quest.gd`
  * Source data used to generate quests lives in `game/data`
* Child 'branch' class: `./_Quest.Branch.gd`
  * Each quest, on init, will create one of these per involved NPC
* Helpers:
  * Global quest manager - `./Quest.Manager.gd` & `./Quest.Manager.tscn`
* Other files:
  * `OLD_Quest.gd` - previous implementation, preserved for now as a reference

### Puzzles
* Root: `game/systems/puzzles`
* Current implementations:
  * BitGrid

### Inventory
* Root: `game/systems/inventory`
* Base class: `./Inventory.gd`
* Item class: `./_Item.gd`
* Notes: autoloaded at `/root/inventory`

### Upgrades
* Root: `game/systems/upgrades`
* Base class: `./Upgrades.gd`
* Example scene: `/.Upgrades.test.tscn`

### Misc.
* Utility methods: `game/scripts/Utils.gd` (autoloaded at `/root/utils`)

### UI
Note: most of the UI isn't migrated to the new project yet, or is pending design updates; current versions live in `tutorial-draft/active-partials`.

* Dialogue (fka "message-ui")
* Popup/inline (part of message-ui)
* Log (journal)
* Inventory
* Message inbox/outbox
* Chips (currency) - see Upgrades
* Upgrades & stats - see Upgrades
* Game menus