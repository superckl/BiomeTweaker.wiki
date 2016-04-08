Below is a quick reference for possible script object and commands.

# Objects

* [forBiomes(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forbiomes) - Creates an object representing biomes of the specified IDs.

* [forAllBiomes()](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forallbiomes) - Creates an object representing all registered biomes.

* [forAllBiomesExcept(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forallbiomesexcept) - Creates an object representing all biomes except the ids specified.

* [forBiomesOfTypes(String ... types)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#forbiomesoftypes) - Creates an object representing biomes registered as one or more of the specified types.

* [intersectionOf(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#intersectionof) - Creates an object representing all IDs shared by the passed objects.

* [subtractFrom(int ... biomeIDs)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#subtractfrom) - Creates an object representing the first object passed with all subsequent objects subtracted from it.

# Commands

* [create(String, type, int weight)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#create) - Used to create biomes.

* [remove()](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#remove) - Used to remove the biomes from world generation.

* [addToGeneration(String type, int weight)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addtogeneration) - Used to add biomes to world generation.

* [addFlower(String block, int metadata, int weight)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addflower--removeflower) - Used to add a flower to Forge's registry for a biome.

* [removeFlower(String block, int metadata)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addflower--removeflower) - Used to remove a flower from Forge's registry for a biome.

* [set(String fields, Object value)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#set) - Used to set various properties of biomes. The type of "value" depends on the field being set.

* [addSpawn(String entityClass, String type, int weight, int minCount, int maxCount)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addspawn) - Used to add an entity to a biome's possible spawn list.

* [removeSpawn(String entityClass, String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removespawn) - Used to remove an entity from a biome's possible spawn list.

* [removeAllSpawns(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removeallspawns) - Used to remove all possible spawns from a biome's possible spawn list.

* [setStage(String stage)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setstage) - **Only works with the 'Tweaker' object.** Used to set tweak application stage.

* [setAverageBiomeSize(int size)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setaveragebiomesize) - Used to set the average size of biomes.

* [removeDecoration(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removedecoration) - Used to remove decoration from a biome.

* [addDicType(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#adddictype) - Used to add a type to the BiomeDictionary.

* [removeDicType(String type)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#removedictype) - Used to remove a type from the BiomeDictionary.

* [registerGenBlockRep(int weight (optional), String blockToReplace, int metadata (optional), String blockToPut, int metadata (optional))](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#registergenblockrep) - Used to replace blocks at generation.

* [registerGenBiomeRep(int biome)](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#registergenbiomerep) - Used to replace biomes at generation.

* [addActualFillerBlock(String block, int metadata (optional))](https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#addactualfillerblock) - Used to add blocks to be considered instead of stone when placing top and filler blocks.