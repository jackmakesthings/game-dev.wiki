The current "dialogue" system is actually several components working together:
* `game/systems/quests` (using JSON data from `game/data/`) creates dialogue branches (think of a branch as a "topic" or "conversation") and assigns them to NPCs
* `game/system/npc` handles responding when someone clicks on an NPC - that NPC will direct the Player to walk over, wait for them to get close enough to talk to, direct them to turn and face the NPC if needed, and then trigger and oversee the subsequent interactions with the UI
* `game/systems/dialogue` (aka `MessageUI`) is the actual UI component

[Here's the event flow when a dialogue is initiated with an NPC.](https://drive.google.com/file/d/0B8Vut7UEOMmeYjBNUGFaZFdxc00/view?usp=sharing)

The easiest way to see this in action is just to run the game (normal main-scene play, not an individual edited scene) and click on the Trace-lookalike NPC. You should see the white Player sprite walk over and start a conversation. Also, most of the files involved in all this are fairly well documented inline, so reading those comments should help answer any questions.