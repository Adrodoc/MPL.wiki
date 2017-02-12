# Tutorial 3.3: Events

This is already implemented, please bug the developer to write some documentation.

<!---
we will take a look at events wich can be used for inter-process communication and waiting for user input.)

Similar to _start_ and _stop_, both _waitfor_ and _notify_ can have the modifier _conditional_ or _invert_ for extra control over the execution flow.

If the condition of a conditional waitfor is not met, the program will just continue instead of waiting for the other process. Here is an example program:

```groovy
// Tag yourself as the winner: /scoreboard players tag @p add winner
// Remove winner tag from yourself: /scoreboard players tag @p remove winner
// Start main: /execute @e[name=main] ~ ~ ~ /setblock ~ ~ ~ redstone_block

process main {
  /say starting program
  /testfor @p[tag=winner]
  conditional: start calculateWinningScore
  conditional: waitfor
  /say code after waitfor
  /say main process finished
}

process calculateWinningScore {
  /say starting calculation
  // Imagine a complicated calculation here
  notify
}
```
If there is a player with the tag winner the output is:
```
starting program
starting calculation
code after waitfor
main process finished
```
If there is no winner it is:
```
starting program
code after waitfor
main process finished
```
In both cases the code after _waitfor_ is reached.

If you don't want the code after a conditional waitfor to be reached, when the condition is not met, you have to move that code into the other process:
```groovy
process main {
  /say starting program
  /testfor @p[tag=winner]
  conditional: start calculateWinningScore
  conditional: waitfor
  /say main process finished
}

process calculateWinningScore {
  /say starting calculation
  // Imagine a complicated calculation here
  /say code after waitfor
  notify
}
```
-->