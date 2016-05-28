# Tutorial 5: If and else

Checking for certain conditions is fundamental for any programming language. So far we can do this with the [[commandblock modifier|Tutorial 2: Commandblock modifier]] **conditional** and **invert**. For more convenience MPL also supports **if-** and **else-statements**. The syntax looks like this:
```python
if: /testfor
then {
  /say then part
  /multiple commands are allowed here
} else {
  /say else part
  /multiple commands are allowed here
}
```
You can invert the condition like this:
```python
if not: /testfor
then {
  ...
}
```
The then and else parts may contain any expressions like **start**, **stop** and **while**. Nested if statements are also allowed.

## The difference between if and multiple conditionals
The main advantage of **if** over the **conditional** and **invert** modifier is that several commands can savely depend on one condition. If you use a series of conditional commands you are at the risk of failing due to side effects.
To better understand this risk look at the following program:
```python
install {
  /scoreboard objectives add ZombieKills stat.killEntity.Zombie
}

uninstall {
  /scoreboard objectives remove ZombieKills
}

# start: /execute @e[name=startZombieGame] ~ ~ ~ setblock ~ ~ ~ redstone_block
process startZombieGame {
  /say starting new zombie challenge
  /execute @a ~ ~ ~ summon Zombie
  /scoreboard players reset @a ZombieKills
  start testForWinner
  waitfor
  /say the winner is @p[score_ZombieKills_min=1]
}

repeat process testForWinner {
  /testfor @p[score_ZombieKills_min=1]
  conditional: /kill @e[type=Zombie]
  # if no zombies were killed by the previous command, this process will not stop
  conditional: notify
  conditional: stop
}
```
This program will start a game with the goal to kill a zombie. After printing out a start message the program summons a zombie at every player. The player that kills it's zombie the fastest wins. This program works fine in multiplayer, but it does not work in singleplayer. The problem is, that the command `/kill @e[type=Zombie]`, which is supposed to clean up the zombies of the loosing players, fails if there is no zombie left. In singleplayer only one zombie is summoned, so once the player kills it to win the game the kill command will fail and the two following conditional commands will not be executed.
When using **if** this does not happen, because every command in the **then** part only depends on the condition, not on the previous command. You can still make the commands in a then block **conditional** or **invert** if you want that behaviour.

The correct way to implement the `testForWinner` process looks like this:
```python
repeat process testForWinner {
  if: /testfor @p[score_ZombieKills_min=1]
  then {
    /kill @e[type=Zombie]
    notify
    stop
  }
}
```
By the way, the following implementation behaves exactly like the original **incorrect** one:
```python
repeat process testForWinner {
  if: /testfor @p[score_ZombieKills_min=1]
  then {
    /kill @e[type=Zombie]
    conditional: notify
    conditional: stop
  }
}
```
# WIP...