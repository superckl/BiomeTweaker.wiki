Below is a quick reference for possible script object and commands.

# Objects

* [forBiomes(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forbiomes) - Creates an object representing biomes of the specified IDs.

* [forAllBiomes()](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forallbiomes) - Creates an object representing all registered biomes.

* [forAllBiomesExcept(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forallbiomesexcept) - Creates an object representing all biomes except the ids specified.

* [forBiomesOfTypes(String ... types)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forbiomesoftypes) - Creates an object representing biomes registered as one or more of the specified types.

* [intersectionOf(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#intersectionof) - Creates an object representing all IDs shared by the passed objects.

* [subtractFrom(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#subtractfrom) - Creates an object representing the first object passed with all subsequent objects subtracted from it.

* [forBiomesWithPropertyRange(String property, int min, int max)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forbiomeswithpropertyrange) - Creates an object representing all biomes the specified property that falls in the given range.

* [newOreDecoration()](https://github.com/superckl/BiomeTweaker/wiki/Custom-Decorations#neworedecoration) - Creates a new ore decoration for customization.

* [newTreeDecoration()](https://github.com/superckl/BiomeTweaker/wiki/Custom-Decorations#newtreedecoration) - Creates a new tree decoration for customization.

* [newClusterDecoration()](https://github.com/superckl/BiomeTweaker/wiki/Custom-Decorations#newclusterdecoration) - Creates a new cluster decoration for customization.

# Commands

* [createBiome(String name, String biomeToCopy (optional))](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#createbiome) - Used to create biomes.

* [remove()](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#remove) - Used to remove the biomes from world generation.

* [addToGeneration(String type, int weight)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addtogeneration) - Used to add biomes to world generation.

* [addFlower(Block block, int weight)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addflower--removeflower) - Used to add a flower to Forge's registry for a biome.

* [removeFlower(Block block)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addflower--removeflower) - Used to remove a flower from Forge's registry for a biome.

* [set(String fields, Object value)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#set) - Used to set various properties of biomes. The type of "value" depends on the field being set.

* [inheritProperties(String biomeToInheritFrom, String ... properties)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#inheritproperties) - Used to cause a biome to inherit properties from another biome.

* [addSpawn(String entityClass, String type, int weight, int minCount, int maxCount)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addspawn) - Used to add an entity to a biome's possible spawn list.

* [removeSpawn(String entityClass, String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removespawn) - Used to remove an entity from a biome's possible spawn list.

* [removeAllSpawns(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removeallspawns) - Used to remove all possible spawns from a biome's possible spawn list.

* [setScriptStage(String stage)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setstage-or-setscriptstage) - **Only works with the 'Tweaker' object.** Used to set tweak application stage.

* [setPlacementStage(String stage)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setscriptstage) - **Only works with the 'Tweaker' object.** Used to set the placement stage.

* [setWorld(int dimensionID)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setworld) - **Only works with the 'Tweaker' object.** Used to set the placement world.

* [setAverageBiomeSize(int size)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setaveragebiomesize) - Used to set the average size of biomes.

* [removeDecoration(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removedecoration) - Used to remove decoration from a biome.

* [removeFeature(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removefeature) - Used to remove a feature from a biome.

* [removeOre(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removeore) - Used to remove an ore from a biome.

* [addDicType(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#adddictype) - Used to add a type to the BiomeDictionary.

* [removeDicType(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removedictype) - Used to remove a type from the BiomeDictionary.

* [registerGenBlockRep(int weight (optional), Block blockToReplace, Block blockToPut)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#registergenblockrep) - Used to replace blocks at generation.

* [registerGenBiomeRep(int biome)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#registergenbiomerep) - Used to replace biomes at generation.

* [addActualFillerBlock(Block block)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addactualfillerblock) - Used to add blocks to be considered instead of stone when placing top and filler blocks.