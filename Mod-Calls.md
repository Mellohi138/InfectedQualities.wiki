A page dedicated for all the calls in the mod. This page has nothing to do with you if you're not a modder.

Make sure to match what the mod call requests, if it wants an `ushort` and you assign an `int` it's not going to recognize it and throw an exception.

***

`Mod.Call("ZoneCorruptJungle", player);` --> Checks if the player is inside a `InfectedQualities.Content.Biomes.CorruptJungle` biome, returning a `bool`.

`player` is the `Terraria.Player` thats going to be checked to see if it's in the biome.

`returns false` if the infected biome config is disabled

***

`Mod.Call("ZoneCrimsonJungle", player);` --> Checks if the player is inside a `InfectedQualities.Content.Biomes.CrimsonJungle` biome, returning a `bool`.

`player` is the `Terraria.Player` thats going to be checked to see if it's in the biome.

`returns false` if the infected biome config is disabled

***

`Mod.Call("ZoneHallowedJungle", player);` --> Checks if the player is inside a `InfectedQualities.Content.Biomes.HallowedJungle` biome, returning a `bool`.

`player` is the `Terraria.Player` thats going to be checked to see if it's in the biome.

`returns false` if the infected biome config is disabled

***

`Mod.Call("SetWallBiomeSightColor", type, color);` --> Assigns a biome sight color to a specific wall.

`type` is the wallType of the wall as `int`

`color` is the `Microsoft.XNA.Color` you want to assign

***

`Mod.Call("SetDemonAltarBlock", altar, type)`; --> Adds a specfic modded altar to spawn in an infected block upon getting destroyed.

`altar` is the tileType of the infected altar as `int`

`type` is the tileType of the stone block you want to spawn in as `ushort`