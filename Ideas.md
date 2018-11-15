# General stuff
So basically what I was thinking was having a tile-based map (but not tile-based movement). Was thinking about some aesthetics like this:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0e/Warrek%E2%80%99s_Nest.jpg/1024px-Warrek%E2%80%99s_Nest.jpg)
Because we are programmers, not artists lol.

Making it a bullet hell game similar to Realm of the Mad God, this somewhat simplifies fighting mechanics because it is only bullets.


There are two kinds of levels, caves and dungeons.
# Caves
Caves are where the player starts, these will likely be larger than dungeons and have a variety of different tier monsters within. Some monsters will drop portals to a dungeon. Caves will use cellular automata to generate a somewhat organic feeling environment similar to [this](http://roguebasin.roguelikedevelopment.org/index.php?title=Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels). Different regions will spawn different monsters, getting more difficult as the player goes further into the cave.

# Dungeons
Dungeons are a lot more structured, there will be a few different dungeon types, each with different theme and generation settings. The generation will be similar to [this](http://donjon.bin.sh/d20/dungeon/). There'll be a boss in each dungeon that'll drop maad loot for the good kids. The different dungeons will have different difficulties. The final boss of the dungeon will drop a portal back to a cave. Not sure whether it'll be the original cave or a new one?

# Monsters
There'll be a few types of monsters, mostly just different types of shots and damage etc. Loot drops will be random and items based on the difficulty.

# Items
I reckon just a couple of main item types: Weapon, Ability, Armour and Potions. Weapon and Armour are self explanatory. The Ability will be based on the players class (if we go with classes) other wise there'll be a range of abilities to choose from (maybe like 3?), they require MP to use. Potions can be used for HP/MP boosts. Weapons, Abilities and Armour will be equip-able and give bonuses. Weapons will have an accuracy.

# Stats
Base player stats: Attack, Speed, Vitality, Wisdom. Attack gives extra damage, speed is movement speed. Vitality is HP regen speed and Wisdom MP regen speed.

Weapon stats: accuracy and firerate (as well as damage)

Armour: gives defence

### Stat increases
Each mob is given a "primary stat" (for example a speedy mob would have speed as its primary stat) as well as a tier. When it is killed by the player, the player's stat that corresponds to the primary stat will increase. The increase is dependant on the number of mobs they've killed of that tier before. This means that killing easy mobs will give diminishing returns after lots of kills.

formula something like: y = -m*e^(-r*x) + m

where:
* m is maxValue (y approaches m as x approaches infinity)
* r is rate, describes how quickly y approaches m
* x is the number of kills of a certain type of monster
