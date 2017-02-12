Checking for certain conditions is fundamental for any programming language. So far we can do this with the [[command block modifiers|Tutorial 1.2. Command block modifiers]] _conditional_ and _invert_. For more convenience MPL also supports _if_- and _else_-expressions. The syntax looks like this:
```groovy
if: /testfor ...
then {
  /say then part
  /multiple commands are allowed here
} else {
  /say else part
  /multiple commands are allowed here
}
```
You can invert the condition like this:
```groovy
if not: /testfor ...
then {
  // ...
}
```
The _then_ and _else_ parts may contain any expressions like _start_, _stop_ and _while_. Nested _if_ statements are allowed too.

# The difference between if and multiple conditionals
The main advantage of _if_ over the _conditional_ and _invert_ modifiers is that several commands can savely depend on one condition. If you use a series of conditional commands you are at the risk of failing due to side effects.
To better understand this risk look at the following program:
```groovy
install {
  /scoreboard objectives add ZombieKills stat.killEntity.Zombie
}

uninstall {
  /scoreboard objectives remove ZombieKills
}

// start: /execute @e[name=startZombieGame] ~ ~ ~ setblock ~ ~ ~ redstone_block
impulse process startZombieGame {
  /say starting new zombie challenge
  /execute @a ~ ~ ~ summon Zombie
  /scoreboard players reset @a ZombieKills
  testForWinner()
  /say the winner is @p[score_ZombieKills_min=1]
}

repeat process testForWinner {
  /testfor @p[score_ZombieKills_min=1]
  conditional: /kill @e[type=Zombie]
  // if no zombies were killed by the previous command, this process will not stop
  conditional: notify testForWinner
  conditional: stop
}
```
This program will start a game with the goal to kill a zombie. After printing out a start message the program summons a zombie at every player. The player that kills it's zombie the fastest wins. This program works fine in multiplayer, but it does not work in singleplayer. The problem is, that the command `/kill @e[type=Zombie]`, which is supposed to clean up the zombies of the loosing players, fails if there is no zombie left. In singleplayer only one zombie is summoned, so once the player kills it to win the game the kill command will fail and the two following conditional commands will not be executed.
When using an _if_ expression this does not happen, because every command in the _then_ part only depends on the condition, not on the previous command. You can still make the commands in the _then_ part _conditional_ or _invert_ if you want that behaviour.

The correct way to implement the `testForWinner` process looks like this:
```groovy
repeat process testForWinner {
  if: /testfor @p[score_ZombieKills_min=1]
  then {
    /kill @e[type=Zombie]
    notify testForWinner
    stop
  }
}
```
By the way, the following implementation behaves exactly like the original **incorrect** one:
```groovy
repeat process testForWinner {
  if: /testfor @p[score_ZombieKills_min=1]
  then {
    /kill @e[type=Zombie]
    conditional: notify testForWinner
    conditional: stop
  }
}
```
Now that we know all about _if_ expressions it's time to look at another fundamental language feature. Continue with [[Tutorial 2.2. Loops]].