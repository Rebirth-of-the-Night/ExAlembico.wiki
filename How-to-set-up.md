Welcome to the ExAlembico wiki!

First, you will want to set up your heat levels. Alembics can support recipes up to 15 heat levels, but they are only relevant if defined.

There's two ways to access heat levels: setting up fuel heat levels for the heater, or setting a blockstate to act as a heat level. Both through zen scripts.

Remember your relevant imports:
```
import crafttweaker.item.IItemStack;
import mods.exalembico.ExAlembico;
import mods.exalembico.Alembic;
import mods.exalembico.Heater;
```
Defining coal to act as heat levels 1 and 2 for 80 seconds:

`Heater.addHeaterRecipe(<minecraft:coal>, 1600, 1, 2);`
This will allow users to choose between heat levels 1 or 2 within the GUI of the heater, depending on what the alembic recipe requires.
Please note that by default, only fire levels 1, 2, and 3 have flame models in the heather. More on how to modify the appearance of the heater at the end.

 

Defining a Ex Sartagine's lit hearth to act as heat level 1:
```
ExAlembico.registerHeatSourceBlock(<blockstate:exsartagine:hearth:facing=north,heated=true>, 1);
ExAlembico.registerHeatSourceBlock(<blockstate:exsartagine:hearth:facing=east,heated=true>, 1);
ExAlembico.registerHeatSourceBlock(<blockstate:exsartagine:hearth:facing=west,heated=true>, 1);
ExAlembico.registerHeatSourceBlock(<blockstate:exsartagine:hearth:facing=south,heated=true>, 1);
```
If you deem it necessary, by adding a "true" at the end, the alembic will render supporting legs below itself to rest over whatever block you define, like so:

```ExAlembico.registerHeatSourceBlock(<blockstate:mod:id=state>, 1, true);```

You can repeat this method with a different heat level so that the blockstate acts as both of them. Note that if you have alembic recipes whose only difference is the heat level, using this method could render one of them inaccessible (untested interaction) 

 

Now that you have your levels set up, you can add actual alembic recipes. All methods are defined [[here](https://github.com/Rebirth-of-the-Night/ExAlembico/blob/1.12.2/crafttweaker.md)], but here are a few vanilla examples:

 

This recipe takes 16 ticks, requires heat level 1, and turns ice into 1000mb of water, with a 25% chance of giving a gold nugget.
```
Alembic.beginAlembicRecipe(16)
  .setHeatLevels(1) 
  .setLeftInputItems(<minecraft:ice>)
  .setRightOutputFluid(<liquid:water> * 1000)
  .setBonusOutputItem(<minecraft:gold_nugget>, 0.25)
  .addToAlembic();
```
This recipe takes 24 ticks, requires heat level 4, 6, or 15, and turns any iron ingot plus glowstone into a gold ingot. (notice the orange arrow in JEI).
```
Alembic.beginAlembicRecipe(24)
  .setHeatLevels(4, 6, 15)
  .setLeftInputItems(<ore:ingotIron>, <ore:dustGlowstone>)
  .setRightOutputItem(<minecraft:gold_ingot>)
  .addToAlembic();
```
This recipe takes 24 ticks, requires heat level 2 or 9, and requires glowstone dust in the input slot, 1000mb of lava, and a glowstone block in the output slot; turning into redstone dust, 1000mb of water, and a redstone block. All in their respective slots (notice the orange and blue arrows in JEI). This is the most complex type of recipe that the mod allows.
```
Alembic.beginAlembicRecipe(24)
  .setHeatLevelRange(2, 9)
  .setLeftInputItems(<ore:dustGlowstone>)
  .setLeftOutputItems(<minecraft:redstone>)
  .setLeftInputFluid(<liquid:lava> * 1000)
  .setLeftOutputFluid(<liquid:water> * 1000)
  .setRightOutputItem(<ore:blockRedstone>)
  .setRightInputItem(<minecraft:glowstone>)
  .addToNetherAlembic();
```