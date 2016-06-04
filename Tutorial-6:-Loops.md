# Tutorial 6: Loops

Another fundamental programming concept is the concept of loops.
Up until now loops could only be created by using the [[commandblock modifier|Tutorial 2: Commandblock modifier]] _repeat_ or by using a _repeat_ [[process|Tutorial 4: Processes]]. As a high level alternative MPL supports _while_ expressions. Currently there are 3 types of while loops:

1.: Normal while loop
```python
while: /testfor
repeat {
  /say I am beeing repeated
  /say me too!
}
```
2.: Do while loop
```python
repeat {
  /say I am beeing repeated
  /say me too!
} do while: /testfor
```
3.: Infinite loop
```python
repeat {
  /say I am beeing repeated
  /say me too!
}
```
Within the repeat part you can use all familiar expressions.
On top of that there are the new commands _break_ and _continue_,
they behave just like in Java and can be _conditional_ or _invert_.
_break_ will stop executing the loop and continue the program behind the loop.
_continue_ will stop executing the loop, recheck the condition and then either restart the loop if the condition was successful or continue the program behind the loop if the condition failed.

You can even label loops to _break_ or _continue_ multiple nested loops at once.
To label a loop and use the label follow this syntax:
```python
outerLabel: while: /testfor
repeat {
  middleLabel: repeat {
    innerLabel: repeat {
      break outerLabel
      // continue outerLabel
    }
  } do while: /testfor
}
```
## Timing

A normal loop will run once per game tick (20 times per second),
but certain expressions will slow down the clock.
Every expression that interrupts a normal execution flow will slow down the surrounding loop by at least one tick. If you use _waitfor_ or _intercept_ in a loop, the iteration frequency is undefined.
Because _break_ and _continue_ use up one tick the following loop will run once every 3 Ticks:
```python
repeat {
  /say hi
  invert: break
  /this is an invalid command
  conditional: continue
}
```

Maybe planned:

```python
for current in @e[tag=param]
repeat (
  /execute @e[tag=current] ~ ~ ~ /say now it's my turn
  /say haha!
)
```