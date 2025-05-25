# What's different from a retail Crystal ROM?
> [!WARNING]
> Due to the numerous fixes, optimizations and changes I made, **this ROM is <ins>no longer compatible</ins> with standard Crystal**.
>
> This means that **at best** stuff like Pokémon, items or moves just appear and behave differently, and at worst that the game will crash, glitch or corrupt your save.
>
> Unless it's for testing, please avoid:
> - playing a save from this ROM with vanilla Crystal, or viceversa;
>   - playing old saves with a newer ROM is also **unsupported** if either version is marked on GitHub as "_Pre-release_";
> - trading or link battling with a vanilla Gold/Silver/Crystal ROM.
>
> Time Capsule with a Red/Blue/Yellow vanilla ROM is **untested**. Expect glitches.
---
> [!NOTE]
> The following list is updated to the [v0.13.1](https://github.com/fp555/pokecrystal/releases/tag/v0.13.1) release

## Bugfixes

<details>
<summary>These are known bugs and glitches in the original game, things that clearly do not work as intended, or that only work in most circumstances but fail or crash in some corner cases:
</summary>

- Perish Song and Spikes can leave a Pokémon with 0 HP and not faint;
- Berserk Gene's confusion lasts for 256 turns or the previous Pokémon's confusion count;
- Thick Club and Light Ball can make (Special) Attack wrap around above 1024;
- Confusion damage is affected by type-boosting items and Explosion/Self-Destruct doubling;
- Metal Powder can increase damage taken with boosted (Special) Defense;
- Reflect and Light Screen can make (Special) Defense wrap around above 1024;
- Moves with 100% secondary effect chance will not trigger it in 1/256 uses;
- Belly Drum sharply boosts Attack even with less than 50% HP;
- Moves that lower Defense can do so after breaking a Substitute;
- Counter and Mirror Coat still work if the opponent uses an item;
- A Disabled but PP Up-enhanced move may not trigger Struggle;
- A Pokémon that fainted from Pursuit will have its old status condition when revived;
- Lock-On and Mind Reader don't always bypass Fly and Dig;
- Beat Up can desync link battles;
- Beat Up works incorrectly with only 1 Pokémon in party;
- Beat Up may fail to rise Substitute;
- Beat Up may trigger King's Rock even if it failed;
- Present damage is incorrect in link battles;
- Return and Frustration deal no damage when the user's happiness is low/high;
- Dragon Scale boosts Dragon-type moves instead of Dragon Fang;
- Switching out or against a Pokémon with less than 4 max HP freezes the game;
- Moves that do damage and increase your stats do not increase them after a KO;
- HP bar animation is slow for high HP;
- HP bar animation off-by-one for low HP;
- A transformed Pokémon can use Sketch and learn otherwise unattainable moves;
- Catching a transformed Pokémon always catches a Ditto;
- Experience underflow for level 1 Pokémon with Medium-Slow growth rate (level 1 Pokémon have now 0 XP);
- The Dude's catching tutorial may crash the game if his Poké Ball can't be used (if both party and PC box are full);
- BRN/PSN/PAR do not affect catch rate;
- Moon Ball boosts catch rate of Pokémon that evolve with Burn Heal instead of Moon Stone;
- Love Ball boosts catch rate for the wrong gender;
- Fast Ball only boosts catch rate for 3 Pokémon;
- Heavy Ball uses wrong weight value for Kadabra, Tauros and Sunflora
- PRZ and BRN stat reduction don't apply to switched Pokémon;
- Glacier Badge may not boost Special Defense;
- "Smart" AI encourages Mean Look if its own Pokémon is badly poisoned;
- "Smart" AI discourages Conversion2 after the first turn;
- "Smart" AI does not encourage Solar Beam, Flame Wheel or Moonlight during Sunny Day;
- AI does not discourage Future Sight when it's already been used;
- AI makes a false assumption about CheckTypeMatchup;
- AI use of Full Heal or Full Restore does not cure Nightmare or confusion status;
- AI might use its base reward value as an item;
- Wild Pokémon can always Teleport regardless of level difference;
- `RIVAL2` has lower DVs than `RIVAL1`;
- `HELD_CATCH_CHANCE` has no effect;
- Credit sequence changes move selection menu behavior;
- LoadMetatiles wraps around past 128 blocks;
- Surfing directly across a map connection does not load the new map;
- Swimming NPCs aren't limited by their movement radius;
- You can fish on top of NPCs;
- Pokémon deposited in the Day-Care might lose experience;
- Ellipsis character `...` is displayed too high in battle;
- Wrong roof color for Ruins of Alph research center;
- Hatching Unown eggs don't show the right letter;
- Using a Park Ball in non-Contest battles has a corrupt animation;
- Battle transition fail to account for the enemy's level;
- Some trainer NPCs have inconsistent overworld sprites;
- Slot machine payout sound effects cut each other out;
- Team Rocket battle music is not used for Scientists and Executives;
- No bump noise if standing on tile `$3E`;
- Playing Entei's Pokédex cry can distort Raikou's and Suicune's;
- 5-digits EXP gain is printed incorrectly;
- Only the first 3 evolution entries can have stone compatibility reported correctly;
- `EVOLVE_STAT` can break stone compatibility reporting;
- A "HOF Master!" title for 200-time Famers is defined but inaccessible;
- Clair can give TM24 twice;
- Daisy's grooming doesn't always increase happiness;
- Magikarps in Lake of Rage are shorter instead of longer;
- Magikarp length limits have a unit conversion error;
- Magikarp length can be miscalculated;
- `CheckOwnMon` only checks the first 5 letters of OT names;
- `CheckOwnMonAnywhere` does not check the Day-Care;
- The unused `phonecall` script command may crash;
- `ScriptCall` can overflow `wScriptStack` and crash;
- `LoadSpriteGFX` does not limit the capacity of `UsedSprites`;
- `ChooseWildEncounter` doesn't really validate the wild Pokémon species;
- `TryObjectEvent` arbitrary code execution;
- `ReadObjectEvent` overflows into `wObjectMasks`;
- `ClearWRAM` only clears bank 1;
- `BattleAnimCmd_ClearObjs` only clears the first 6 objects;
- Options menu fails to clear joypad state on initialization;
- Tackle is missing part of its attack animation;
- `SFX_RUN` does not play correctly when a wild Pokémon flees from battle;
- Wrong grammar for `TWINS` trainer class;
- Slowpoke's Well stones use the wrong corner tile;
- Missing pixel in Beauty's overworld sprite;
- Messed up Link Receptionist's overworld sprite;
</details>

## Gameplay changes
These are gameplay aspects that worked correctly but I altered based on personal preferences.

- [List of Pokémon-related changes](https://github.com/fp555/pokecrystal/wiki/Pok%C3%A9mon-changes)
- [List of moves-related changes](https://github.com/fp555/pokecrystal/wiki/Moves-changes)
<details><summary>Other gameplay changes:</summary>

- Clock reset function is triggered with `DOWN + B + SELECT` at the title screen;
- Removed password requirement for clock reset function;
- The animation of the healing machine is faster;
- A Pokémon is shiny if **all** its DVs are 14 or better;
  - Shiny Pokémon are therefore 1/4096 chance;
  - Red Gyrados DVs are now `EEEE` (all 14s);
- Steel-type and Poison-type Pokémon cannot be poisoned;
- Fire-type Pokémon cannot be burned;
- Ice-type Pokémon cannot be frozen;
- The in-battle warning noise for low health now stops after 4 beeps;
- Pokémon received from the Time Capsule always have a Gold Berry;
- Removed the 25% failure chance for AI status moves;
- Removed the gym badge boosts;
- Each move is marked as physical, special, or status, regardless of type (Gen4+ Physical/Special split);
- The Lottery Corner generates a new Lucky Number daily instead of weekly;
- Level 100 Pokémon no longer steal experience in battle (even with Exp. Share), but they can still gain Stat. Exp;
- Mom saves money by default without asking (you can still ask her to stop saving money);
- The Guide Gent tutorial automatically starts when arriving in Cherrygrove City for the first time;
- No Pokémon evolves by trade anymore;
- Berries have their Gen 3+ names;
- Revamped all random encounters and swarms;
  - Pokémon levels are randomized and can be up to +2 levels from base, both on water and in grass;
  - Removed a lot of "illegal" wild Pokémon (evolved forms at a lower level than their natural evolution);
  - Swarming Pokémon now have 100% encounter rate;
- Revamped the Pokémon summary pages;
  - OT name and ID n. are moved from the blue page to the pink page;
  - The blue page now shows Stat Exp. for all stats;
  - The blue page now shows the Pokémon's Nature (PLACEHOLDER, not yet impemented);
- Updated almost all move descriptions;
</details>

## New features
<details>
<summary>These are gameplay aspects that are either implemented from scratch or just enabled from code/data that was already in the base game:</summary>

- Added new `INSTANT` text scrolling speed in game options;
- After beating the Elite 4 for the first time, a nurse in the Goldenrod Pokémon Center will give you a **GS Ball**;
- Overworld tiles are animated while textboxes are open;
- Holding `B` on Cycling Road stops riding downhill;
- Added a third trainer card page for Kanto badges;
- Applied a color palette to badges on the trainer card;
- Restored the tops of gym leaders heads on the trainer card;
- Chris and Kris use a new, unique sprite while surfing;
- Print loss text when you lose a trainer battle (if a trainer has it defined);
- Some overworld events now splash a Pokédex entry;
- Color party menu icons by species and by shininess;
- New battle transition for Rocket trainers;
- Rematchable trainers now automatically offer their phone number after defeating them;
- Added a X SPCL.DEF item to boost special defense;
- Added holding an item as an evolution method;
- Added unique party menu icons for each Pokémon, colored according to species and shininess;
- TMs and HMs now show their move name when receiving or buying;
- New sprites for Jynx (front/back, normal/shiny), Beauty, Medium, Sage and SwimmerF;
- Added `%` character to the ingame font;
- Restored japanese version of the Sonicboom animation;
</details>

## Other changes
<details>
<summary>These are mainly related to code quality and optimization of internal routines:</summary>

- Removed lots and lots of unreferenced/dead code and unused/dummy data;
- Various micro-optimizations for many internal game routines;
- Expanded tilesets from 192 to 255 tiles;
- Pic banks are no longer offset by `PICS_FIX`;
- `PokemonPicPointers` and `UnownPicPointers` are no longer enforced to start at the same address;
- Footprints are no longer stored split into top and bottom half;
- No more special behavior for music tracks with IDs `$64` and `$80`;
- `GetForestTreeFrames` is way more efficient;
- The overworld scripting engine no longer assumes less than 128 banks;
- Pokédex entry banks are no longer derived from their species IDs;
- Improved the outdoor sprite system;
- Improved the event initialization system;
- Removed the redundant japanese move grammar table;
- Simplified the command queue system;
- The saving process is significantly faster;
- Removed multiple copies of sine/cosine code scattered around;
- Tiles can have different attributes in different blocks;
  - Maps are no longer compatible with *Polished Map*, *Polished Map++* must be used;
- Simplified the Dragon Fang event;
- Refactored the trainer type system;
- Tweaked the enemy trainer AI;
- Removed copies of `ClearBox` and `FillBoxWithByte`;
- Simplified `Script_random`;
- Removed some DMG/SGB-only code (leftovers from Gold/Silver);
</details>