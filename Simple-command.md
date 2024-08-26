## SIMPLE COMMAND
The simplest command is "kill", it does not require anything.

It will look something like this:

        Incidents-execute:
          - "kill"
Is it interesting? I don't think, let's summon lightning on the player
To summon an entity, you need the command "summon"

It will look something like this:

        Incidents-execute:
          - "summon (the entity we want to summon)"
To summon lightning, we need to know its **[EntityType](https://jd.bukkit.org/org/bukkit/entity/EntityType.html)**

The lightning **[EntityType](https://jd.bukkit.org/org/bukkit/entity/EntityType.html)** is equal to **[LIGHTNING](https://jd.bukkit.org/org/bukkit/entity/EntityType.html#LIGHTNING)**

Therefore, our team will now look like this

        Incidents-execute:
          - "summon LIGHTNING"
Ready! If we choose our incident, the player will be struck by lightning!

Oops, the player does not die, especially for these cases, there is an function "setHealth"

        Incidents-execute:
          - "summon LIGHTNING setHealth value"
This function gives the player a certain amount of health, to specify how much to restrain the player, you just need to write a number after this function

An example again

        Incidents-execute:
          - "summon LIGHTNING setHealth 1"
Ready, if this incident happens, then the player will be given one heart, and then he will be struck by lightning! And he will 100% die
