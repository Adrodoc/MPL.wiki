Next we will take a look at events wich can be used for inter-process communication and waiting for user input.
Events are also the underlying mechanism that is used when calling a process.

There are two relevant keywords: _waitfor_ and _notify_.
Similar to _start_ and _stop_, both _waitfor_ and _notify_ can have the modifier _conditional_ or _invert_ for extra control over the execution flow.
With _waitfor_ you can wait for an event or process and with _notify_ you can fire an event to continue the execution. Here is a small example:
```groovy
// start with: /execute @e[name=sendMessage] ~ ~ ~ setblock ~ ~ ~ redstone_block
impulse process sendMessage {
  /say Are you sure you want to do this?
  waitfor myevent
  /say hello!
}

// start with: /execute @e[name=continueSending] ~ ~ ~ setblock ~ ~ ~ redstone_block
impulse process continueSending {
  notify myevent
}
```

When you [[start|Tutorial-3.1.-Remote-processes#starting-and-stopping]] the process `sendMessage`, the message "hello!" is not actually printed until you also start the process `continueSending`.

You can also manually notify a waiting process.
If you compile your program with the compiler option [[transmitter|Using-MPL-from-the-command-line#-c----option]] you can do this by placing a redstone block:

`/execute @e[name=myevent_NOTIFY] ~ ~ ~ setblock ~ ~ ~ redstone_block`

If you are not using that compiler option you need to set the appropriate command block to be [[always active|Tutorial 1.2. Command block modifiers]]:

`/execute @e[name=myevent_NOTIFY] ~ ~ ~ blockdata ~ ~ ~ {auto:1}` 

All _impulse_ processes automatically notify before they finish, so you can use _waitfor_ for processes. In fact starting and then waiting for a process is identical to [[calling|Tutorial-3.1.-Remote-processes#timing]] a process:

```groovy
install {
  start main
}

impulse process main {
  /say starting program
  start other
  waitfor other
  /say I am the main process
}

impulse process other {
  /say I am the other process
}
```
The output should look like the same as when calling the other process:
```
starting program
I am the other process
I am the main process
```

You can also omit the event name of _waitfor_. In that case it will use the process name of the last _start_.

# Conditional waiting

If the condition of a conditional _waitfor_ is not met, the program will just continue instead of waiting for the other process. Here is an example program:

```groovy
// Tag yourself as the winner: /scoreboard players tag @p add winner
// Remove winner tag from yourself: /scoreboard players tag @p remove winner

// start with: /execute @e[name=main] ~ ~ ~ /setblock ~ ~ ~ redstone_block
impulse process main {
  /say starting program
  /testfor @p[tag=winner]
  conditional: start calculateWinningScore
  conditional: waitfor
  /say code after waitfor
  /say main process finished
}

impulse process calculateWinningScore {
  /say starting calculation
  // Imagine a complicated calculation here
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

If you don't want the code after a conditional _waitfor_ to be reached, when the condition is not met, you have to move that code into the other process:
```groovy
impulse process main {
  /say starting program
  /testfor @p[tag=winner]
  conditional: start calculateWinningScore
  conditional: waitfor
  /say main process finished
}

impulse process calculateWinningScore {
  /say starting calculation
  // Imagine a complicated calculation here
  /say code that should not be reached
}
```