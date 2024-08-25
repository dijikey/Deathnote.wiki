## EZ COMMAND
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
