BiomeTweaker's script environment is meant to emulate a highly-restricted object oriented language. To begin writing a script, we will want to first define an object.

# Defining an Object

The equals ('=') operator is used to define objects. The name of the object goes to the left of the equals sign, and whatever it is being assigned to goes on the right. e.g.

    myObject = forAllBiomes()

There are several possible assignments, outlined below. Each assignment may or may not take a certain number arguments to determine what exactly it is assigning.

## forBiomes

'forBiomes' does what you might expect it to do. This assignment requires at least one positive integer argument, but may take as many as you want. These arguments are the biome IDs for the biomes you want the object to represent. Take, for example, the following assignment

    myBiomes = forBiomes(0, 20, 26, 156)

This assignment tells the object 'myBiomes' that it is representing four biomes. In a Vanilla environment, these IDs correspond to Ocean, Extreme Hills Edge, Cold Beach, and Birch Hills Forest M, respectively. Now, whenever you refer to the object myBiomes, BiomeTweaker will know you are really referring to those biomes.