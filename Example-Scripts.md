## Crimson Biome (Sort of)

Covered in the following Youtube video:

https://youtu.be/4EMEa07yKqw

## Turning Taiga Into Nether

Take the following script

    taigaBiome = forBiomes(5)
    taigaBiome.removeAllSpawns("CREATURE")
    taigaBiome.removeAllSpawns("WATER_CREATURE")
    taigaBiome.removeAllSpawns("CAVE_CREATURE")
    taigaBiome.removeAllSpawns("MONSTER")
    taigaBiome.addSpawn("net.minecraft.entity.monster.EntityGhast", "MONSTER", 50, 4, 4)
    taigaBiome.addSpawn("net.minecraft.entity.monster.EntityPigZombie", "MONSTER", 100, 4, 4)
    taigaBiome.addSpawn("net.minecraft.entity.monster.EntityMagmaCube", "MONSTER", 1, 4, 4)
    taigaBiome.set("temperature", 2.0)
    taigaBiome.set("topBlock", "fillerBlock", "minecraft:netherrack")
    taigaBiome.set("enableRain", false)

which has the following result:
![](https://i.imgur.com/nYE9bmC.png)

As you can see, we've essentially turned the Taiga into an overworld nether. The values I used in the script are taken from BiomeTweaker's output for the Hell biome. Essentially, I remove all the regular spawns from Taiga, and insert values from the Hell biome. Notice that tress and grass did not generate, because netherrack is not a valid material to plant them on.