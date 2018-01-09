BiomeTweaker 3.0 introduced the ability for you to create your own decoration for your biomes. This is done in a similar manner to tweaking biomes. To get started, you'll want to decide when you want your decoration to generate. This is done with the `setPlacementStage` command. A typical value would be "POST_ORES", and **you must set this yourself, it is not the default. Your decorations will not generate on the default stage "BIOME_BLOCKS"** See the `setPlacementStage` command documentation for more information. You can also set the world that decoration will generate in. See the `setWorld` command for more information.

https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setplacementstage
https://github.com/superckl/BiomeTweaker/wiki/Basic-Script-Commands#setworld

Example:

    Tweaker.setPlacementStage("POST_ORES")
    #Ore script here

Now you'll want to create a new decoration.

# Creating a New Decoration

There are current three types of custom decorations available in BiomeTweaker. Since there are nearly completely customizable, they cover all of possible use cases. You create new decorations in the same way you specify biome objects. All commands to create new decorations take no arguments.

## newOreDecoration

As you may imagine, this creates a new ore decoration. It will generate in a similar manner to coal and iron.

Example:

    oreDec = newOreDecoration()

## newTreeDecoration

This creates a new tree decoration. It will generate in a similar manner to oak trees.

Example:

    oreDec = newTreeDecoration()

## newClusterDecoration

This one is a little less straightforward. It will generate in a similar manner to flowers, melon, and pumpkin.

Example:

    oreDec = newClusterDecoration()

## newSplotchDecoration

This decoration mimics your usual clay placement. It generate flat splotches of the desired block.

Example:

    splotchDec = newSplotchDecoration();

# Customizing Your New Decoration

You can customize your decoration in the same way tweak biomes. All decorations share a few customization options, but each decoration has their own unique set of options.

## All Decorations

All decoration admit the `count` and `block` options.

### setCount

The command lets you set how many of this decoration you want to generate in a chunk. It defaults to 10, but typical values differ for each decoration.

Example:

    oreDec.setCount(20)

### setBlock

The command lets you set a decorations main block. For ores and clusters, it's simply the block that generates. For trees, it will be the trunk. It defaults to stone, but typical values differ for each decoration.

Example:

    oreDec.setBlock("minecraft:iron_ore")

## Ore Decorations

Ore decorations admit three more options. These allow you to customize the options you typically think of when you imagine ores.

### setSize

This command lets you set the amount of ore blocks that will generate per vein. This is not a rigid value, more like a recommendation. Defaults to 9.

Example:

    oreDec.setSize(10)

### setHeights

This command lets you set the the minimum and maximum y-value that this ore will generate at. Defaults to [0, 128].

Example:

    oreDec.setHeights(0, 32)

### addBlockToReplace

This command lets you add a block that the ore should replace. Defaults to stone.

Example:

    oreDec.addBlockToReplace("minecraft:dirt")

## Tree Decorations

Tree decorations admit eight more options. These allow you to customize the options you typically think of when you imagine trees.

### setHeight

This command lets you set the how tall the tree will be. This is not a rigid value, more like a recommendation. Defaults to 4.

Example:

    treeDec.setHeight(6)

### setHeightVariation

This command lets you set the maximum amount of variation in the tree's height. Defaults to 3.

Example:

    treeDec.setHeightVariation(2)

### setLeafBlock

This command lets you set the block that will generate as leaves. Defaults to regular oak leaves.

Example:

    treeDec.setLeafBlock("minecraft:web")

### setLeafHeight

This command lets you set how tall the leaves should be on this tree. I would recommend only using even values, otherwise leaves look a bit wonky. Defaults to 4.

Example:

    treeDec.setLeafHeight(6)

### addSoilBlock

This command lets you set the blocks that this tree can generate on. Defaults to nothing, which requires `checkCanGrow` to grow.

Example:

    treeDec.addSoilBlock("minecraft:stone")

### setCheckCanGrow

This command lets you set if the tree will check that saplings can grow on block below it. If false, you must also add a soil block for the tree to generate. Defaults to true.

Example:

    treeDec.setCheckCanGrow(false)

### setGrowVines

This command lets you set if the tree will generate hanging vines. Defaults to false.

Example:

    treeDec.setGrowVines(true)

### setVineBlock

This command lets you set the block that will generate as vines. Defaults to regular vines.

Example:

    treeDec.setVineBlock("minecraft:ice")

## Cluster Decorations

Cluster decorations admit three more options. These allow you to customize the options you typically think of when you imagine clusters.

### setRadius

This command lets you set the radius over which this cluster can generate. Higher values will cause more spread out generation (flowers). Smaller values will cause the blocks to be clustered together (pumpkin). Defaults to 8

Example:

    clusterDec.setRadius(20)

### setHeight

This command lets you set the the range y-values that this cluster will generate over. High values will cause the decoration to be able generate on steeply sloping cliffs. Defaults to 4.

Example:

    clusterDec.setHeight(2)

### addSoilBlock

This command lets you set the blocks that this cluster can generate on. Defaults to nothing, which allows the cluster to generate on anything except air.

Example:

    clusterDec.addSoilBlock("minecraft:grass")

## Splotch Decorations

Ore decorations admit three more options. These allow you to customize the options you typically think of when you imagine ores.

### setSize

This command lets you set the rough radius of blocks that will generate per splotch. This is not a rigid value, more like a recommendation. Defaults to 4.

Example:

    splotchDec.setSize(5)

### setRequiresBaseBlock

This command lets you set if the splotch needs a base block. This is the block that must be present for the splotch to generate. For example, clay has water as a base block (you only find clay near water). If set to false, the splotch decoration can generate anywhere it finds blocks it can replace. Defaults to true.

Example:

    splotchDec.setRequiresBaseBlock(false)

### addBaseBlock

This command lets you add a base block for the splotch decoration. See the previous command for an explanation of base blocks. This does nothing if you set requires base block to false. Defaults to nothing.

Example:

    splotchDec.addBaseBlock("minecraft:grass")

### addBlockToReplace

This command lets you add a block that the splotch should replace. Defaults to nothing.

Example:

    splotchDec.addBlockToReplace("minecraft:dirt")