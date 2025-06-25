The `config.lua` file allows you to customize certain aspects of the resource.

  * **`Config.Debugging`**: (boolean) If set to `true`, enables debug messages in the server console.
  * **`Config.HireRadius`**: (number) Defines the maximum distance (in units) a player can be from the boss to be eligible for hiring.

```lua
Config = {}

Config.Debugging = true
Config.HireRadius = 20.0
```