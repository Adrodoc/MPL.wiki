In MPL there are 4 types of variables:
* Integer
* Selector
* String
* Value

Currently only string variables are useful, uses for the other 3 types are planned.

# String Variables
String variables are used to tackle the problem of having to copy and paste the same code over and over again. This is especially useful for frequently used selectors, execute commands and constants.

A string variable can be declared like this:
```groovy
String myVariable = "We can now use variables!"
```
Once declared it my be inserted into a command:
```groovy
impulse: /say ${myVariable} Isn't that awesome?
```
This will print:
```
We can now use variables! Isn't that awesome?
```

You can also use a variable defined in a different file. All you have to do is [[import that file|Tutorial 4. Packages]].
A variable declared in the current file will always be used over an imported variable, but you can get around that by using the qualified variable name. The qualified name of a variable is the file name (without extension) and variable name seperated by a dot.

main.mpl:
```groovy
import "other.mpl"

String myVariable = "We can now use variables!"
impulse: /say ${other.myVariable} Isn't that awesome?
```
other.mpl
```groovy
String myVariable = "We can even use variables from other files!"
```
This will print:
```
We can even use variables from other files! Isn't that awesome?
```
