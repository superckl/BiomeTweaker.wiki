Here are some basic facts about biomes that may be useful when using BiomeTweaker:

* Biome IDs are always non-negative. This means if you provide a negative ID, bad things will happen (except for -1, for reasons. Still, only use non-negative ones).

* Minecraft keeps all registered biomes in a fixed size array (256). Even if you specify BiomeTweaker should remove a biome, it will still be present in that array. It is only removed from the [BiomeManager](https://github.com/MinecraftForge/MinecraftForge/blob/master/src/main/java/net/minecraftforge/common/BiomeManager.java). This causes it to not appear in world generation, but other mods can still retrieve references to it. Completely removing a biome causes bad things to happen.