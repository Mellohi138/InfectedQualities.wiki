Here in lies features that I personally thought was cool, but could have had issues fitting in with the rest of the game, so I disabled them and made them optional in the config file.

### Chasm Purifyer
After the wall of flesh is defeated, and before the hardmode evils and hallow start to generate, a new world generator is activated where it purifies the entire world from the surface to the top of the underworld. This results in the corruption and crimson chasms to be cleansed, but the evil biomes still remaining in that V-shape.

### Disabling Infection Spreading
A pretty self-explanatory feature, evil biome spreading completely stops, no exceptions. If a mod that adds spreading is coded right, it should be compatible with this feature.

### NPCs Being Able to Live in Evil Biomes
A bizzare, but useful feature. This basically disables the system npcs use to determine if they are inside an evil biome when looking for a house. This results in NPCs being able to live inside evil biomes with low happiness.

### Demon Altar Infection Spawning
The notorious feature that was removed in 1.4.4, where breaking an altar would result in a 66% chance to spawn an infected stone in a random spot in the world. Since this mod has features that make the evil biomes more tolerable, this should be a lesser threat.
Other mods can also add their altar and evil block to spawn in using `Mod.Call("SetDemonAltarBlock", altarTileID, stoneTileID)`;