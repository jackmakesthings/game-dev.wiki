## Background
return False is being built in Godot Engine. It's architected as a series of small component systems, each encapsulated as a script and/or scene base, that assemble to create the full game.

## Components & Systems
### Base
### Environment
* Root: `game/systems/environment`
* Input (click-to-walk) controller: `./_Environment.gd`
* Template/example scene: `./_Environment.tscn`

### Character
* Root: `game/systems/character`
* Motion controller: `./_Walker.gd`
* Working player sprites: Not migrated yet; see `tutorial-draft/active-partials/player`

### NPC
* Not migrated yet; see `tutorial-draft/active-partials/npcs`

### Quests & Dialogues
* Not migrated yet; see `tutorial-draft/active-partials/quest-mgmt`

### Inventory
* Root: `game/systems/inventory`
* Base class: `./Inventory.gd`
* Item class: `./_Item.gd`
* Notes: autoloaded at `/root/inventory`

### Upgrades
### Misc.
* Utility methods: `game/scripts/Utils.gd` (autoloaded at `/root/utils`)

### UI
Note: none of the UI is migrated to the new project yet; current versions live in `tutorial-draft/active-partials`.

* Dialogue (fka "message-ui")
* Popup/inline (part of message-ui)
* Log (journal)
* Inventory
* Message inbox/outbox
* Chips (currency)
* Upgrades & stats
* Game menus