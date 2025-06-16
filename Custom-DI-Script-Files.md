DI makes use of multiple custom script files to make adding new content faster for both myself and for modders.

Here, I'll show off all of the current files and a brief description of what they do, in alphabetical order.

For more info, look inside the script files themselves for a tutorial.

### DICREDIT.txt
- Used to generate the game's credits screen. 
- Can generate titles, subtitles, and credit lines, with support for LANGUAGE.txt.
- Can also render custom images at any position or size.
### DIEVENT.txt
- Used to add random events to the game.
- Random Events are level specific.
- Supports events created in either ZScript or ACS.
- Can specify a chance of occurring and a minimum wave requirement.
- If multiple events succeed in a single wave, only 1 event will be chosen.
### DIGAME.txt
- Used to add content to the New Game Menu.
- Can add in Players, Levels, or Difficulty Modifiers.
- Players and Levels **MUST** match the order that they appear in MAPINFO.txt, **or the game will crash.**
- Supports unlock CVAR's.
### DIKILL.txt
- Used to add weapon-based unlocks to the game. (AKA get X kills with this weapon to unlock Y item)
- Specify the name of the weapon, the minimum number of kills, and the CVAR to unlock.
- Currently, every weapon in the game has it's own unique unlock at 256 kills.
### DIQUEST.txt
- Used to add new Side Quest Objectives or Debuffs (primarily used in Level 2).
- Objectives/Debuffs can optionally be limited to a specific level.
- Can also set a minimum wave requirement, and a random chance for the item to not be added to the pool.
### DISCORE.txt
- Used to add score-based unlocks to the game.
- Specify a level (optional), a player (optional), and the minimum score required to unlock a specific CVAR.
- Currently, every character has an unlock tied to getting 10k points in each each level in the game.
### DISHOP.txt
- Used for many things, but primarily used to add new items to the shop pools.
- Each shop chooses from 1 item pool to get items from.
- Items can be added to multiple pools at once.
- Every item has their own price, spawn chance, and unlock CVAR attached to it. Can be different between different pools.
- Can also create groups consisting of multiple item pools.
- Also used by the Passive Item HUD and the Catalogue Menu to know which passive items to display.
- This means in order for a new passive item to work properly ingame, it needs to be added to DISHOP in some way.
### DISWAG.txt
- This one is simple. It specifies a specific unlock CVAR, and the minimum swag level required for it.
- Reaching the minimum level is not a guarantee to unlock the item, as only 1 random item is unlocked per level.
### DIUNLOCK.txt
- Used to add new items to the unlock menu.
- Not a requirement to make an item appear as an unlock popup.
- Requires the item's unlock CVAR (the boolean to set to true when the item unlocks).
- Also needs the class name of the item, and which of the 3 unlock categories to place it inside (weapon, passive, other).
- Can grab a 2nd CVAR to check the progress of the unlock.
- Can specify an ID for the unlock to sort the item in the menu easier.
- Has custom support for DIKILL-based unlocks.
- Also has support for default items. Default Items appear in the unlock menu but cannot be toggled like regular unlocks.
### DIUPDATE.txt
- Not recommended for modder use.
- Used to reset specific CVAR's when updating to a new version of the game.
- Capable of editing engine-level CVAR's.
### DIWAVE.txt
- Used to add waves to the levels of the game.
- Each level has it's own waves. The waves consist of a list of commands, ran in order.
- Supports the following commands:
> - Cap: Soft limit on how many enemies can be alive at the same time.
> - Time: Tic-based delay on each enemy spawn.
> - Rate: Max amount of enemies that are spawned when the "Time" setting runs out.
> - Spawn: Adds new enemies to the current batch. Can specify quantity and a custom spawner to use (useful for unique enemies like turrets or bosses).
> - Wait: Will not load the next lines of commands until the specified number of enemies are killed.
> - Script: Runs an ACS script.
- Also has another set of commands for the game's "Endless Mode", which triggers upon completing the final wave.
> - MultCap: Multiplies the Cap values of all future waves.
> - MultRate: Multiples the Rate values of all future waves.
> - MultSpawn: Multiples the Spawn values of all future waves.
> - MultHealth: Multiplies the starting health of all future enemies.
> - MultDamage: Multiplies the damage that all future enemies can deal.
> - MultSpeed: Mutliplies the movement and projectile speed of all future enemies.
> - MultPrice: Multiplies the prices of all shop items.
> - EndScript: Runs an ACS script upon completing the final wave.
> - Spawn: Same as the one above, but only applies to the very first batch of enemies each wave.
- There are also 2 versions of Endless Mode. "Restart" will start back at the very first wave. "Repeat" will rewind back a specific number of waves.