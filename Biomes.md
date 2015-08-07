### Properties
- `name` The ASCI name of the biome
- `color` The four-byte RGBA structure for the biome colour
- `temperature` The temperature which this biome is during flat weather
- `rainfall` The precipitation of the biome (how humid and how often it rains)
- `y_min` & `y_max` The absolute minimum height this biome can generate the surface to, and the absolute maximum height this biome can generate the surface to.
- `worldgen` A pointer to the WorldGenerator instance that uses this biome.

### Methods
- `simulateChunk(Chunk *)` Simulate the biome's lifespan in this chunk for this tick. This causes plants and crops to grow and die over their lifespans, wild mobs to spawn and be born if a mob is 'pregnant' and also processes various other 'ecosystem' features.
- `calcLight(Chunk *)` _[Placeholder]_ Calculate the lighting for the chunk based on Biome parameters.
- `generate(Chunk *, Perlin *)` Generate the chunk's surface using the supplied Perlin parameters
- `decorate(Chunk *)` Decorate the surface of the chunk with biome-specific decorations such as flowers, stones, etc.

### Dev-notes
Maybe we should move the internal implementations of the individual Biome instance and place them in dynamic libraries for Windows (DLL) and Linux (SO), this would work better towards the 'plugin' based system, but requires the mod maker/plugin maker to supply platform specific implementations. **-Rexhunter99**