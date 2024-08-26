## All commands and its functions
### 1. kill
This is a simple killing of a player. Does not accept anything

       "kill"
### 2. explosion
Create an explosion. Accepts the force of the explosion as an integer in {value}

       "explosion modify {value}"
### 3. summon
Summon a creature in the player's place. Accepts (EntityType), and can also accept (function).

       "summon {EntityType}"
       "summon {EntityType} {function}"
### 4. execute
Write a command on behalf of the player. Accepts (MinecraftCommand).WARNING - The command is made on behalf of the player, therefore the player must have sufficient rights

       "execute {Minecraft Command}"
### 5. teleport
Teleports the player to the cordinates of the world. Accepts (Name world) and (cordinates(XYZ))
_# Get the name of the world (/getWorldName)_

       "teleport {World Name} {x} {y} {z}"


P.S Placeholder -> { }

P.S Commands, modifiers, functions will be supplemented over time when I get my hands on them and come up with them