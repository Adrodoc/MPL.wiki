# Tutorial 5: If and else

Checking for certain conditions is fundamental for any programming language. So far we can do this with the [[commandblock modifier|Tutorial 2: Commandblock modifier]] **conditional** and **invert**. For more convenience MPL also supports **if-** and **else-declarations**. The syntax looks like this:
```
if: /testfor
then (
/say then part
/multiple commands are allowed here
) else (
/say else part
/multiple commands are allowed here
)
```
The main advantage of **if** over the modifier is that several commands can savely depend on one condition. If you use a series of conditional commands you are at the risk of failing due to side effects.
To better understand this risk look at the following script:
```
install (
/scoreboard objectives add ZombieKills stat.kill.zombie
)

uninstall (
/scoreboard objectives remove ZombieKills
)

process startZombieGame (
/say starting new zombie Challenge
/execute @a ~ ~ ~ summon Zombie
start testForWinner
)

repeat process testForWinner (

)

