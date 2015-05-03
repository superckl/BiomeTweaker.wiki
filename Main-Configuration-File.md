BiomeTweaker ships with a blank configuration that looks like [this](https://github.com/superckl/BiomeTweaker/blob/master/src/main/resources/BiomeTweaker.cfg). When first run, BiomeTweaker will copy this file to "config/BiomeTweaker/BiomeTweaker.cfg". Most of the options have comments that explain them, so I will only briefly explain some other information here.

First, you can configure how BiomeTweaker will generate it's status report. By default, it creates a separate file for each registered biomes. If the "separate files" option is set to false, only one large file will be generated that contains information on all registered biomes. This doesn't effect how BiomeTweaker operates; it's because [Eyamaz said so](https://twitter.com/Eyamaz/status/580052160055902208).

Second, you can specify where BiomeTweaker should look for scripts. This takes the form of a Json array. An example is

    "include":["ExampleTweaks.cfg", "TestTweaks.cfg", "THisISSTIllfinE.what"]

This tells BiomeTweaker that it should look for scripts named "ExampleTweaks.cfg", "TestTweaks.cfg", and "THisISSTIllfinE.what" in the config folder. If such a file does not exist, it will be created. **The scripts are loaded and run in the order you specify here.**
