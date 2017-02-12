Another fundamental programming concept is the concept of loops.
Up until now loops could only be created by using the [[command block modifier|Tutorial 1.2. Command block modifiers]] _repeat_. As a high level alternative MPL supports _while_ expressions. Currently there are 3 types of while loops:

**1. While loop**
```groovy
while: /testfor ...
repeat {
  /say I am beeing repeated
  /say me too!
}
```
**2. Do while loop**
```groovy
repeat {
  /say I am beeing repeated
  /say me too!
} do while: /testfor ...
```
**3. Infinite loop**
```groovy
repeat {
  /say I am beeing repeated
  /say me too!
}
```
Within the _repeat_ part you can use all familiar expressions.
On top of that there are the new commands _break_ and _continue_,
they behave just like in [Java](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/branch.html) and can be [[conditional or inverted|Tutorial 1.2. Command block modifiers]].
* _break_ will stop executing the loop and continue the program behind the loop.
* _continue_ will stop executing the loop, recheck the condition and then either restart the loop if the condition was successful or continue the program behind the loop if the condition failed.

You can even label loops to _break_ or _continue_ multiple nested loops at once.
To label a loop and use the label follow this syntax:
```groovy
outerLabel: while: /testfor ...
repeat {
  middleLabel: repeat {
    innerLabel: repeat {
      break outerLabel
      // continue outerLabel
    }
  } do while: /testfor ...
}
```
# Timing

A normal loop will run once per [game tick](http://minecraft.gamepedia.com/Tick#Game_tick) (20 times per second),
but certain expressions will slow down the clock.
Every expression that interrupts a normal execution flow will slow down the surrounding loop by at least one tick. If you use _waitfor_, _intercept_ or call a [[process|Tutorial 3. Processes]] in a loop, the iteration frequency is undefined as it might depend on external events.

Because both _break_ and _continue_ both can interrupt the normal execution flow, each uses up one tick even if not executed and the following loop will run once every 3 ticks:
```groovy
repeat {
  // The say command is always successful
  /say hi
  invert: break
  // The next command will always fail
  /testforblock ~ ~ ~ sandstone
  conditional: continue
}
```
The next tutorial will cover processes, which allow you to split your code into smaller parts to better organize it: [[Tutorial 3. Processes]].

# Maybe planned
```groovy
for current in @e[tag=param]
repeat (
  /execute @e[tag=current] ~ ~ ~ /say now it's my turn
  /say haha!
)
```