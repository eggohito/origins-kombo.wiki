## Welcome to the origins-kombo wiki!

This wiki should contain all the information you need to know about the `origins-kombo` datapack library.

If you need an example as a reference, you can visit the [`1.17.x/example`](https://github.com/eggohito/origins-kombo/tree/1.17.x/example) branch.

<br>

> ### ℹ️ **Note:** this wiki is currently work-in-progress!

## General Information

* 'Kombo' stands for 'key combination'
* You can enable 'kombo mode' by pressing either the primary or secondary ability key once.
* While in 'kombo mode', you can press the <u>**primary**</u> ability key to force-cast a kombo and the <u>**secondary**</u> ability key to cancel the kombo casting entirely.
* The kombo system has some variables that can be adjusted freely:
    * `o-k.combo.max` - scoreboard objective; stores how many key presses a player can do while in their 'kombo mode'. Defaults to `4`.
    * `o-k.timeout.max` - scoreboard objective; stores how long 'kombo mode' will last before timing out in ticks. Defaults to `40`.
    * `o-k.cooldown.max` - scoreboard objective; stores how long the player is restricted from doing another kombo in ticks. Defaults to `100`.
