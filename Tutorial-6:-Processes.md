# Tutorial 6: Processes

Beeing able to create a single program chain is cool, but it doesn't get us very far. Usually programs consist of multiple different parts where each can perform a special task and they work together to achive the final goal.
Many languages call these parts functions or methods. In MPL one is called a _process_.
In MPL there are two different types of processes: `remote` and `inline`.

## Remote Process

Each remote process relates to a command chain in Minecraft. Therefor a remote process can either be _impulse_ or _repeat_. The special thing about remote processes in contrast to the simple scripts we had before is that they can be called remotely both by the player and by other command blocks.

The following program defines 2 remote processes which can calculate 5 to the power of 3
```groovy
install {
  /scoreboard objectives add POW dummy
  /scoreboard objectives setdisplay sidebar POW
}

uninstall {
  /scoreboard objectives remove POW
}

impulse process testPow {
  /scoreboard players set base POW 5
  /scoreboard players set exponent POW 3
  /scoreboard players set result POW 1
  start pow
}

repeat process pow {
  /scoreboard players operation result POW *= base POW
  /scoreboard players remove exponent POW 1
  // This should test for 0 0 once this bug is fixed: https://bugs.mojang.com/browse/MC-97060
  /scoreboard players test exponent POW * 1
  conditional: stop
}
```
Once we install the program we can start the process `testPow` by executing the following command:
`/execute @e[name=testPow] ~ ~ ~ setblock ~ ~ ~ redstone_block`.
In the sidebar you should now be able to see the correct result of 125.

You can also manually play around with the scoreboard values and call the process `pow` to calculate different results. To call the process `pow` use this command: `/execute @e[name=pow] ~ ~ ~ setblock ~ ~ ~ redstone_block`

***

The keyword _start_ (`start myProcess`) is used to start a process, it can only have a _conditional_ modifier (_conditional_ or _invert_).

The keyword _stop_ is the counterpart of start and is used to stop a _repeat_ process. Like _start_, _stop_ can have a process identifier (`stop myProcess`). If no identifier is specified, it stops the current process. _Stop_ can have the same modifier as _start_.

## Timing and Synchronisation

When calling _start_ for another process it does not start that process immediately. Instead the other process is started 1 [game tick](http://minecraft.gamepedia.com/Tick#Game_tick) later. To illustrate this you can try out the following program:
```groovy
// start the main process with: /execute @e[name=main] ~ ~ ~ setblock ~ ~ ~ redstone_block
impulse process main {
  /say starting program
  start other
  /say I am the main process
}

impulse process other {
  /say I am the other process
}
```
You should see the following output:
```
starting program
I am the main process
I am the other process
```
This is because the process "main" finished execution in the first game tick and then in the second game tick the other process is started. If you want to wait for another process, for instance because you want to use a result of a calculation you can use the keyword _waitfor_:
```groovy
// start the main process with: /execute @e[name=main] ~ ~ ~ setblock ~ ~ ~ redstone_block
process main {
  /say starting program
  start other
  waitfor
  /say I am the main process
}

process other {
  /say I am the other process
  notify
}
```
Now the output should look different:
```
starting program
I am the other process
I am the main process
```
Do you notice how the two lines in the output are swapped? This program now takes 3 game ticks to run:

1. The main process is started and then stops itself to wait for the other process
2. Now the other process is started, finishes and tells the main process to continue with execution (via the keyword _notify_)
3. The main process continues and the whole program comes to an end

As you can see, _waitfor_ actually just waits for the other process to execute _notify_. It is eqivalent to writing `waitfor notify other`. 
You can also wait for a process to be started via `waitfor other`. Instead of starting and waiting for the other process you can call it: `other()` wich is equivalent to `start other waitfor`.

***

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