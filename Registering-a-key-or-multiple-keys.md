In order to perform a kombo, you must at least register a single '[key power](https://github.com/eggohito/origins-kombo/wiki/Key-powers)' in the origin JSON.

[Key powers](https://github.com/eggohito/origins-kombo/wiki/Key-powers) are pre-made powers used for appending the respective keybind string to the player's PlayerDB entry, which is then used for checking certain key combination patterns. You can add [key powers](https://github.com/eggohito/origins-kombo/wiki/Key-powers) into an origin JSON's `powers` string array field to register them.

In this example origin JSON, we'll be registering multiple key powers: `origins-kombo:key/attack`, `origins-kombo:key/use`, `origins-kombo:key/jump`, `origins-kombo:key/sneak`, `origins-kombo:key/left` and `origins-kombo:key/right`.

```json
{
    "powers": [
        "origins-kombo:internal",

        "origins-kombo:key/attack",
        "origins-kombo:key/use",
        "origins-kombo:key/jump",
        "origins-kombo:key/sneak",
        "origins-kombo:key/left",
        "origins-kombo:key/right"
    ],
    "icon": {
        "item": "minecraft:white_wool"
    },
    "name": "Test Origin",
    "description": "An origin for testing example kombos.\n"
}
```