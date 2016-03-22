# Tutorial 2: Commandblock modifier
In the first Tutorial we learned how to compile and import an application into Minecraft, but we had do manually adjust a few things because we didn't use any MPL-specific Syntax.
Now we will cover commandblock modifier that specify whether an _impulse_, _chain_ or _repeat_ commandblock will be generated and whether or not it is _conditional_ or _needs redstone_. For information on commandblock modifier in  Minecraft visit the [Minecraft Wiki](http://minecraft.gamepedia.com/Command_Block#Modification).

Every command can have 3 modifier in the following order:
* Mode: can be one of **impulse**, **chain** or **repeat**
* Conditional: can be one of **always active**, **conditional** or **invert**
* Redstone: can be one of **needs redstone** or **always active**

With this we can now ajust our counter of the first tutorial, so we don't have to set the the first command to be repeating:
```python
repeat: /scoreboard players add @a COUNTER 1
/scoreboard players set @a[score_COUNTER_min=10] COUNTER 1
```

Here is another example that will print "sandstone" whenever a player steps on sandstone. Otherwise it will print "not sandstone":
```python
repeat, always active: /execute @a ~ ~ ~ /testforblock ~ ~-1 ~ sandstone
conditional: /say sandstone
invert: /say not sandstone
```

Note that:
* The default _mode_ value is **chain**
* The default _conditional_ value is **always active** and
* The default _redstone_ value is **always active** for **chain** commands and **needs redstone** for **impulse** and **repeat**.

The invert modifier works exactly like a conditional command, but reversed. It will always activate when the previous command did not succeed. Since the _/say_ command is always successful when the condition is met, the invert of the last example depends on the _/execute ... /testfor_ command.
