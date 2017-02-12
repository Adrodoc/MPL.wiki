# Tutorial 1.2: Command block modifiers
In the first tutorial we learned how to compile and import an application into Minecraft, but we had to manually adjust a few things because we didn't use any MPL-specific syntax.
Now we will cover command block modifiers that specify whether an _impulse_, _chain_ or _repeat_ command block will be generated and whether or not it is _conditional_ or _needs redstone_. For information on command block modifiers in  Minecraft visit the [Minecraft Wiki](http://minecraft.gamepedia.com/Command_Block#Modification).

Every command can have 3 modifiers in the following order:
* _mode_: can be **impulse**, **chain** or **repeat**
* _conditional_: can be **unconditional**, **conditional** or **invert**
* _redstone_: can be **needs redstone** or **always active**

With this we can now adjust our counter of the first tutorial, so we don't have to manually set the the first command to be repeating:
```groovy
repeat: /scoreboard players add @a COUNTER 1
/scoreboard players set @a[score_COUNTER_min=10] COUNTER 1
```

Here is another example that will print "sandstone" whenever a player steps on sandstone. Otherwise it will print "not sandstone":
```groovy
repeat, always active: /execute @a ~ ~ ~ /testforblock ~ ~-1 ~ sandstone
conditional: /say sandstone
invert: /say not sandstone
```

Note that:
* The default _mode_ value is **chain**
* The default _conditional_ value is **unconditional**
* The default _redstone_ value is **always active** for **chain** commands and **needs redstone** for **impulse** and **repeat**

The invert modifier works exactly like a conditional command, but in reverse. It will only activate when the previous command did not succeed. Because the _/say_ command is always successful when it is executed, the invert of the last example depends on the `/execute ... /testfor` command.

Our counter from the first tutorial is still not complete. In [[Tutorial 1.3. Installation]] we will learn how to automatically create the scoreboards for our program.