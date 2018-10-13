Maps in SectorEdit are actually short programs that load the map data into the engine, and they are written in the SectorEdit Map Assembler Language (SEMA).

## Structure of File
 * `;` = start command
 * `[` = begin block
 * `]` = end block
 * `!` = end command

Example:
`;[command][value 1][value 2]!`

Anything outside of a [block] will ignored, and file should end with `;[eof]!`

## Syntax
Command | Usage | Number of Blocks | Block Values
--------|-------|------------------|--------------
`apt` | Loads a map vertex into the sector-mesh | 3 | 1:x, 2:y, 3:z
`eof` | Signals the end of the map, and pushes the map buffer into the engine | 0 | na
`push_sector` | Pushes the sector buffer to the map buffer, and resets it | 0 | na


### Face Loading

Command | Usage | Number of Blocks | Block Values
--------|-------|------------------|--------------
`awpt` | Adds a indexed vertex to the face buffer | any | indexed reference to map vertices
`wtex` | Sets the face buffer's texture | 1 | texture id
`wlin` | Sets the stretch transformation vector for texture injection | 2 | 1:x, 2:y
`wshf` | Sets the shift transformation vector for texture injection | 2 | 1:x, 2:y
`wrot` | Sets the rotation transformation for texture injection | 1 | angle (in degrees)
`norender` | Sets the flag to disable rendering of the face | 0 | na
`nophysics` | Sets the flag to disable physics on the face | 0 | na
`push_wall` | Pushes the wall buffer to the sector buffer, and resets it | 0 | na


### Portal Loading

Command | Usage | Number of Blocks | Block Values
--------|-------|------------------|--------------
`appt` | Adds a indexed vertex to the portal buffer | any | indexed reference to map vertices
`pref` | Sets the reference values of the portal buffer | 2 | 1:sector id, 2: portal id
`push_portal` | Pushes the portal buffer to the sector buffer, and resets it | 0 | na
