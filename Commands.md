## All commands and its functions
1. This is a simple killing of a player -> `kill`

       "kill"
2. Create an explosion -> `explosion`.   The required modifier is the force of the explosion `modify` after which the value is indicated in numbers

       "explosion modify 10"
3. Summon a creature in the player's place -> `summon`.   The mandatory modifier is [EntityType](https://jd.bukkit.org/org/bukkit/entity/EntityType.html). After which it is possible to use the function `setHealth value` "value" is replaced according to your taste

       "summon CREEPER setHealth 2"
4. Write a command on behalf of the player -> `execute`. WARNING - The command is made on behalf of the player, therefore the player must have sufficient rights

       "execute kick @s"


P.S Commands, modifiers, functions will be supplemented over time when I get my hands on them and come up with them