Maps in SectorEdit are actually short programs that load the map data into the engine, and they are written in the SectorEdit Map Assembler Language.

### Commands
Command | Usage | Number of Blocks | Block Values
--------|-------|------------------|--------------
apt | Loads a map vertex into the sector-mesh | 3 | 1:x, 2:y, 3:z
awpt | Adds a indexed vertex to the face buffer | any | n: indexed reference to map vertices
wtex | Sets the face buffer's texture | 1 | 1: texture id