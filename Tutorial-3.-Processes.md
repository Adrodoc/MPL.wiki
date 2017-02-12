# Tutorial 3: Processes

Beeing able to create a single program chain is cool, but it doesn't get us very far.
Usually programs consist of multiple different parts where each can perform a special task and they work together to achive the final goal.
Many languages call these parts functions or methods.
In MPL one is called a _process_.
In MPL there are two different types of processes:

* [[remote|Tutorial 3.1. Remote processes]]
* [[inline|Tutorial 3.2. Inline processes]]

A process can be defined like this:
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
