Tutorial 4: Processes

Beeing able to create a single program chain is cool, but it doesn't get us very far. Usually programs consist of multiple different parts where each can perform a special task and they work together to achive the final goal.
Many Languages call these parts functions or methods. In MPL one is called a **process**.

Each MPL process relates to a command chain in Minecraft. Therefor a process can either be **impulse** or **repeat**. The special thing about a process in contrast to the simple scripts we had before is that a process can be called remotely both by the player and by other commandblocks.

The following script defines 2 processes which can calculate 5 to the power of 3
```
install (
/scoreboard objectives add POW dummy
/scoreboard objectives setdisplay sidebar POW
)

uninstall (
/scoreboard objectives remove POW
)

process testPow (
/scoreboard players set base POW 5
/scoreboard players set exponent POW 3
/scoreboard players set result POW 1
start pow
)

repeat process pow (
/scoreboard players operation result POW *= base POW
/scoreboard players remove exponent POW 1
# This should test for 0 0 once this bug is fixed: https://bugs.mojang.com/browse/MC-97060
/scoreboard players test exponent POW 1 1
conditional: stop
)
```
Once we install the program we can start the process **testPow** by executing the following command:
`/execute @e[name=testPow] ~ ~ ~ /setblock ~ ~ ~ redstone_block`

WIP ...