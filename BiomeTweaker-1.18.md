With the port to Minecraft 1.18, many features no longer exist or their syntax has changed. Below is a list of commands currently supported by BiomeTweaker for MC 1.18. A few other notable changes are given below as well.

* The only command is now `\biometweaker output` which generates the output files in `config/biometweaker/output`. **Output files are no longer generated on startup.**
* The way Minecraft handles biomes has changed massively, so the way BT approaches tweaking biomes has changed. There are likely bugs and unforeseen scenarios. Please report them!
* A lot of this is accomplishable through resource packs. BiomeTweaker simply allows you to do these tweaks more easily.
* Advanced block and replacement usage should be the same as MC 1.12.
* BiomeTweakerCore is no longer required.
* There will be no method to create biomes through BT. This is much more easily accomplished through a data pack.

# Defining an Object

This should function the same as it did in MC 1.12, excepting that custom decorations have been removed.

# Operating on Objects

Below is a list of commands that exist in BT for MC 1.18

## set

This is the same syntax as in MC 1.12, but the various properties you can set have changed. This command takes two arguments. The first argument is a String to determine what value is set, and the second is what to set that value to. The type for the second argument depends on the first argument. Possible first argument are given below.

* **"temperature"** - Sets the base temperature of a biome. Takes a float value.

* **"temperatureModifier"** - Sets the modifier used to calculate height-based temperature. Valid values are `"NONE"` and `"FROZEN"`.

* **"precipitation"** - Sets the type of precipitation in the biome. Setting this to snow is is not enough to make it snow, it also must be sufficiently cold (<0.15). Valid values are `"NONE"`, `"RAIN"`, and `"SNOW"`.

* **"downfall"** - Sets the downfall of the biome. Takes a float value.

* **"grassColor"** - Sets the grass color of the biome. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"foliageColor"** - Sets the foliage color of the biome. This is for things like leaves. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"waterColor"** - Sets the water color of the biome. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"waterFogColor"** - Sets the fog color you see underwater. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"fogColor"** - Sets the fog color you see above water. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"skyColor"** - Sets the color of the sky. Takes a hexadecimal color code in the form `0xRRGGBB` or as a converted integer.

* **"spawnProbability"** - Sets the probability of spawning mobs in this biome. Takes a float value.

* **"category"** - Sets the category of this biome. This is used for determining various aesthetic things and a few minor functional things. Look through the biome output files for the various values this accepts. An example is `"TAIGA"`.

## addSpawn

This commands is used to add Entity spawns to  a biome. It four arguments. First the category for this spawn which can be any valid mob category. Look through the entity output files to see the valid values for this. An example is `"MONSTER"`. Second is the resource location of the entity you wish to spawn. Third is the minimum group size (integer), and fourth is the maximum group size (integer). You can alternatively specially "ALL" for the category to add this spawn to all categories.

Example:

    taigaBiome.addSpawn("MONSTER", "minecraft:zombie", 1, 5)

## removeSpawn

Used to remove an entity from a biome's spawn list. It takes a String argument for the mob category and a resource location for the entity. See the `addSpawn` command for possible mob categories. You can specify "ALL" for either or both the category and entity.

Example:

    hellBiome.removeSpawn("MONSTER", "minecraft:spider")

## setSpawnCost

Sets the spawn cost of entity. This determines how many entities can spawn in a biome by subtracting from the biome's 'energy'. Takes an entity resource location, a float for the per-entity spawn cost, and a float that determines the maximum spawn cost.

Example:

    hellBiome.setSpawnCost("minecraft:spider", 1.5, 6)

## removeFeature

This is used to remove features from a biome such as ores, trees, and chorus plants. Takes a decoration stage argument, for example, "UNDERGROUND_ORES", and a feature resource location. All features can be found in the feature output. You can alternatively specify "ALL" for either or both the stage and feature.
Decoration stages (in order):
```
RAW_GENERATION, LAKES, LOCAL_MODIFICATIONS, UNDERGROUND_STRUCTURES, SURFACE_STRUCTURES, STRONGHOLDS, UNDERGROUND_ORES, UNDERGROUND_DECORATION, FLUID_SPRINGS, VEGETAL_DECORATION, TOP_LAYER_MODIFICATION
```

Example:

    nether.removeFeature("UNDERGROUND_ORES", "minecraft:amethyst_geode")

## removeCarver

This is used to remove carvers from a biome such as caves and canyons. Takes a carving stage argument, for example, "AIR", and a feature resource location. All carvers can be found in the carver output. You can alternatively specify "ALL" for either or both the stage and carver.
Carving stages (in order):
```
AIR, LIQUID
```

Example:

    nether.removeCarver("AIR", "minecraft:cave")

## addDicTypes

Used to add a type to the BiomeDictionary for a biome. This is mainly used by other mods to keep tabs on biomes. You can specify what you want, but the default values can be found [here] (excepting custom values)(https://github.com/MinecraftForge/MinecraftForge/blob/master/src/main/java/net/minecraftforge/common/BiomeDictionary.java).

Example:

    taigaBiome.addDicTypes("BEACH")

## createDicType

Used to create a biome dictionary type. Takes a string name and a variable number of string names of subtypes. Subtypes must already exist in the biome dictionary.

Example:

    taigaBiome.createDicType("TROPICAL", "BEACH", "JUNGLE")

## registerGenBlockRep

A very powerful command that allows you to register replacements for any block present after early generation. With vanilla generation, the only blocks present are stone and water (lava in the nether, endstone in the end). This takes two required arguments and one optional arguments. First, optionally, a weight. If there are multiple replacements registered for the same block, you can specify a selection weight here. If none is specified, it will default to 1. Second, the block that should be replaced. Third, the block to replace with. See [the page on block replacement](https://github.com/superckl/BiomeTweaker/wiki/On-the-Topic-of-Block-Replacement) for more advanced uses of this command. 

Example

    taigaBiome.registerGenBlockRep("minecraft:stone", "minecraft:andesite")
    taigaBiome.registerGenBlockRep(4, "minecraft:stone", "minecraft:sandstone")

## setStage or setScriptStage

**This command only works with the `Tweaker` object.** Used to tell BiomeTweaker what stage of the FML lifecycle to apply tweaks. Any script lines appearing after this one and before the next `setStage` will be applied on the specified stage. This resets to "FINISHED_LOAD" for every script file. Takes a String argument. Valid stages are given [here](https://github.com/superckl/BiomeTweaker/blob/1.18/src/main/java/me/superckl/api/superscript/ApplicationStage.java#L6).

Example:

    Tweaker.setScriptStage("SETUP")

## setPlacementStage

**This command only works with the `Tweaker` object.** This is a very powerful command that lets you control when block replacement and decoration placement is done. Any script lines appearing after this one and before the next `setPlacementStage` will apply during the specified stage. Valid stages can be found [here](https://github.com/superckl/BiomeTweaker/blob/1.18/src/main/java/me/superckl/biometweaker/common/world/gen/PlacementStage.java). The order in which they occur is.
```
PRE_SURFACE -> POST_SURFACE -> PRE_CARVERS -> POST_CARVERS -> PRE_LIQUID_CARVERS -> POST_LIQUID_CARVERS -> PRE_DECORATE -> POST_DECORATE
```

See the [page on block replacement](https://github.com/superckl/BiomeTweaker/wiki/On-the-Topic-of-Block-Replacement) for more information of the block placement cycle. This resets to "PRE_SURFACE" for every script file.

**Please note that heavy duty replacements may cause a noticeable slow down in generation times.**

Example:

    Tweaker.setPlacementStage("POST_DECORATE")

## setWorld

**This command only works with the `Tweaker` object.** This is a very powerful command that lets you control what world block replacement and decoration placement is done in. Any script lines appearing after this one and before the next `setWorld` will be done in the specified world. Takes a resource location for a level. By default, there is no world selected, so tweaks are applied to all worlds. This resets to all worlds for every script file, or you can reset it yourself by passing no arguments to the command. You can find a list of all known levels in the output files.

Example:

    Tweaker.setWorld("minecraft:the_nether")

# Example Scripts

## Radioactive Plains

This is a somewhat contrived example to show off the various features in BiomeTweaker. Say we wanted to make the plains look "radioactive". This would affect the various colors in the biomes, say turning the sky and water red, the leaves blue, and the grass yellow. The fog in the distance looks green due to he residual radioactivity. Furthermore, a lot more caves have formed and some of the stone has turned into ancient debris! Furthermore, the nuclear fallout has made it very cold and it now snows in the plains.

To begin, create a blank script file `config/biometweaker/scripts/radioactive_plains.cfg`. We can then create the object representing the plains biome in our script:
```
plains = forBiomes("minecraft:plains")
```
Now, we set the various colors and temperature using the set command:
```
plains.set("precipitation", "snow") #Make it snow if cold enough
plains.set("waterColor", 0xFF0000) #red water
plains.set("skyColor", 0xFF0000) #red sky
plains.set("fogColor", 0x00FF00) #green fog
plains.set("grassColor", 0xFFFF00) #yellow grass
plains.set("foliageColor", 0x0000FF) #blue foliage (leaves)
plains.set("temperature", 0) #cold temperature
```

To make caves more common, we first remove the existing caves:
```
plains.removeCarver("AIR", "minecraft:cave")
plains.removeCarver("AIR", "minecraft:cave_extra_underground")
```
You can find these entries in the output file for the plains biome so you know what to remove. We then need to add caves back in, but more commonly. Following the carver specification, we create a carver json file `config/biometweaker/carvers/too_many_caves.cfg` given [here](https://gist.github.com/superckl/f6b26f9a6a0dd2d709949f490e01cb34) and register and add it to our plains biomes:
```
Tweaker.registerCarver("too_many_caves")
plains.addCarver("AIR", "biometweaker:too_many_caves")
```

Finally, we need to make ancient debris generate in stone. We can do this by making a custom ore as described in the feature documentation. The configured feature `config/biometweaker/feature/config/ancient_debris_huge.json` and placed feature `config/biometweaker/feature/netherite_common.json` are given [here](https://gist.github.com/superckl/bb6d650a6339a691be1dafd97ac6a8e9) and were created by modifying existing ore features from the output files. We then register them and add them to the biome:
```
Tweaker.registerFeature("netherite_common")
plains.addFeature("UNDERGROUND_ORES", "biometweaker:netherite_common")
```

The result is as desired; you can see the colors are as we have set them, there are multiple cave openings in view with ancient debris spawning in them.
![2022-04-04_01 34 12](https://user-images.githubusercontent.com/2230216/161491058-3868d383-9aac-4252-a012-12b107ea47a8.png)
