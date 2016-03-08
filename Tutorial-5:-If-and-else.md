# Tutorial 5: If and else

Checking for certain conditions is fundamental for any programming language. So far we can do this with the [[commandblock modifier|Tutorial 2: Commandblock modifier]] **conditional** and **invert**. For more convenience MPL also supports **if-** and **else-declarations**, here is an example:
```
if: /testfor
then (
/say hi
) else (
/say hi
)
```
The main advantage of **if** over the modifier is that several commands can savely depend on one condition.
If you use a series of conditional commands you are at the risk of failing due to side effects.
