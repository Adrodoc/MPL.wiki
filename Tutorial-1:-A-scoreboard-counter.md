# Tutorial 1: A scoreboard counter

For our first application we will create a counter. It should count the positive integers from 1 to 9.
We will use a dummy scoreboard COUNTER to increment the number every tick and display it. For information on Minecraft's scoreboard system visit the [Minecraft Wiki](http://minecraft.gamepedia.com/Scoreboard).

This is our MPL-Code:
```python
/scoreboard players add @a COUNTER 1
/scoreboard players set @a[score_COUNTER_min=10] COUNTER 1
```

To compile the code press on the commandblock button or on the menuitem "Compile to one Command" in the File menu.
You can then copy the text of the dialog via CTRL+C and paste it into a commandblock in Minecraft.
Once you activate the commandblock all other commandblocks will be created.

![](http://i.imgur.com/xfWTleS.png)

We still need to setup the scoreboard, so we can actually use the counter. For this we run the commands:
* /scoreboard objectives add COUNTER dummy
* /scoreboard objectives setdisplay sidebar COUNTER

Now we can change the first generated commandblock to be **repeat** and **needs redstone** and supply it with a redstone signal. Voila we have a counter.

Continue with [[Tutorial 2: Commandblock modifier]].