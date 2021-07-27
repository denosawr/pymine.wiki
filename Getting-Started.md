After installing Pymine and connecting the server (right-click the Pymine Server icon in the taskbar tray), open up a new file in Thonny and type:

```py
from pymine import *
```

Now, you'll be able to use all the commands. A list of blocks is available at `blocks.` (such as `blocks.diamond_block`), and a list of mobs is available at `entities.` (such as `entities.zombie`).

For instance, to summon a mob, we first consult the [Minecraft Wiki page](https://minecraft.fandom.com/wiki/Commands/summon); under Bedrock Edition, it lists the command syntax as:

```
summon <entityType: EntityType> [spawnPos: x y z]
```

Therefore, the first parameter of `summon` must be an entity (mob), and the second must be a position for the entity. Converted to Python, it would look like this:

```py
summon(entities.zombie, "~ ~ ~")
```

(in Minecraft, ~ is the relative coordinate, meaning that it represents the location of the player. Coordinates are given as a set of x y z values.)

Check the [examples page](https://github.com/denosawr/pymine/tree/master/examples) for examples of working programs.