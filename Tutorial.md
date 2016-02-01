# Tutorial
The best way to learn MPL is to open it up and try the examples for yourself.

To get started for the tutorial you should:
* Download the latest Version of MPL
* Start the Program by double click the Jar-File
* Open your target Minecraft world
* Make sure commandblocks are enabled in your world

To prevent the Minecraft chat from being spammed and to improve performance,
the first thing you should do is to execute the following two commands in Minecraft:
* /gamerule commandBlockOutput false
* /gamerule logAdminCommands false

## Tutorial 1 - A scoreboard counter
Ok let's get started with MPL shall we?

For our first application we will create a counter. It should count the positive integers from 1 to 9.
We will use a scoreboard COUNTER to increment the number every tick and display it.

This is our MPL-Code:
```
/scoreboard players add @a COUNTER 1
/scoreboard players set @a[score_COUNTER_min=10] COUNTER 1
```

To compile the code press on the commandblock button or on the menuitem "Compile to one Command" in the File menu.
You can then copy the text of the dialog via CTRL+C and paste it into a commandblock in Minecraft.
Once you activate the commandblock all other commandblocks will be created.

![](http://i.imgur.com/xfWTleS.png)

We still need to setup the scoreboard, so we can actually use the function. For this we run the commands:
* /scoreboard objectives add COUNTER dummy
* /scoreboard objectives setdisplay sidebar COUNTER

Now we can change the first generated commandblock to be **Repeat** and **Needs Redstone** and supply it with a redstone signal. Voila we have a counter.

## Tutorial 2 - Commandblock modifier
In the first Tutorial we learned how to compile and import an application into Minecraft, but we had do manually adjust a few things because we didn't use any MPL-specific Syntax.
Now we will cover commandblock modifier that specify whether a an _impulse_, _chain_ or _repeat_ commandblock will be generated and whether or not it is _conditional_ or _needs redstone_.

Every command can have 3 modifier in the following order:
* Mode: can be one of **impulse**, **chain** or **repeat**
* Conditional: can be one of **always active**, **conditional** or **invert**
* Redstone: can be one of **needs redstone** or **always active**

This example will print "sandstone" whenever a player steps on sandstone, otherwise it will print "not sandstone":
```
repeat, always active: /execute @a ~ ~ ~ /testforblock ~ ~-1 ~ sandstone
conditional: /say sandstone
invert: /say not sandstone
```

Note that:
* The default _mode_ value is **chain**
* The default _conditional_ value is **always active** and
* The default _redstone_ value it **always active** for **chain** commands and **needs redstone** for **impulse** and **repeat**.

The invert modifier works exactly like a conditional command, but reversed. It will always activate when the previous command did not succeed. Since the _/say_ command is always successful when the condition is met, the invert of the last example depends on the _/execute ... /testfor_ command.

