Beeing able to create a single program chain is cool, but it doesn't get us very far.
Usually programs consist of multiple different parts. Each can perform a special task and they work together to achieve the final goal.
Many languages call these parts functions or methods.
In MPL they are called _processes_.

In MPL there are two different types of _processes_:
* [[remote|Tutorial 3.1. Remote processes]]
* [[inline|Tutorial 3.2. Inline processes]]

A _process_ can be defined like this:
```groovy
impulse process impulseProcess {
  /say I am an impulse process
}

repeat process repeatProcess {
  /say I am an repeat process
}

process inlineProcess {
  /say I am an inline process
}
```

First let's take a closer look at [[Tutorial 3.1. Remote processes]].
