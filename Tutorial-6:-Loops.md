# Tutorial 6: Loops
# This is not yet implemented!

Up until now the only way to create a loop in MPL was to define a repeating [process](https://github.com/Adrodoc55/MPL/wiki/Tutorial-4%3A-Processes).

```python
while: /testfor
repeat (
  /say I am beeing repeated
  /say me too!
)
```

```python
repeat (
  /say I am beeing repeated
  /say me too!
)
do while: /testfor
```

```python
repeat (
  /say I am beeing repeated
  /say me too!
)
```

Maybe:

```python
for current in @e[tag=param]
repeat (
  /execute @e[tag=current] ~ ~ ~ /say now it's my turn
  /say haha!
)
```