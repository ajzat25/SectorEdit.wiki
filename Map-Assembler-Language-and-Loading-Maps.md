Maps in SectorEdit are actually short programs that load the map data into the engine, and they are written in the **SectorEdit** map **Assembler** language (SEA).

## Structure of File
 * `;` = start command
 * `[` = begin block
 * `]` = end block
 * `!` = end command

Example:
`;[command][value 1][value 2]!`

Anything outside of a [block] will ignored, and file should end with `;[eof]!`

Below is a diagram of the buffers used to load the map:

```
+-----------------------------+
|                  Map Buffer |
| +----------+                |
| | Vertices |                |
| +----------+                |
| +-------------------------+ |
| |           Sector Buffer | |
| | +-------------+         | |
| | | Face buffer |         | |
| | +-------------+         | |
| | +---------------+       | |
| | | Portal buffer |       | |
| | +---------------+       | |
| +-------------------------+ |
+-----------------------------+
```
Pushing a buffer will attach a copy of it to it's parent (eg: pushing the face buffer adds a copy of the face buffer to the current sector buffer). Additionally pushing the Map buffer will finish loading the map, and is accomplished with a `eof`.

## Syntax
Command | Usage | Number of Blocks | Block Values
--------|-------|------------------|--------------
`apt` | Loads a map vertex into the sector-mesh | 3 | 1:x, 2:y, 3:z
`eof` | Signals the end of the map, and pushes the map buffer into the engine | 0 | na
`push_sector` | Pushes the sector buffer to the map buffer, and resets it | 0 | na
`atx` | Add a texture to be loaded | 1 | path to texture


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

# Example Map
```
devmap1, by Andrew Johnson 2018 (SectorEdit18 v0.4b, sea v0.1);

[atx][assets/texture/dev/256.png]!;
[atx][assets/texture/dev/128.png]!;
[atx][assets/texture/dev/512.png]!;

[apt] [-4]  [-4] [0]  !;
[apt] [15]  [-4] [0]  !;
[apt] [8]   [4]  [0]  !;
[apt] [-4]  [4]  [0]  !;
[apt] [-4]  [-4] [4]  !;
[apt] [15]  [-4] [4]  !;
[apt] [8]   [4]  [8]  !;
[apt] [-4]  [4]  [8]  !;
[apt] [-2]  [4]  [1]  !;
[apt] [2]   [4]  [1]  !;
[apt] [2]   [8]  [1]  !;
[apt] [-2]  [8]  [1]  !;
[apt] [-2]  [4]  [6]  !;
[apt] [2]   [4]  [6]  !;
[apt] [2]   [8]  [6]  !;
[apt] [-2]  [8]  [6]  !;
[apt] [-25] [14] [0]  !;
[apt] [6]   [14] [0]  !;
[apt] [6]   [8]  [0]  !;
[apt] [-25] [8]  [0]  !;
[apt] [-25] [14] [8]  !;
[apt] [6]   [14] [1]  !;
[apt] [6]   [8]  [1]  !;
[apt] [-25] [8]  [8]  !;
[apt] [6]   [14] [8]  !;
[apt] [6]   [8]  [8]  !;
[apt] [8]   [14] [2]  !;
[apt] [8]   [8]  [2]  !;
[apt] [8]   [14] [8]  !;
[apt] [8]   [8]  [8]  !;
[apt] [14]  [14] [2]  !;
[apt] [14]  [8]  [2]  !;
[apt] [14]  [14] [8]  !;
[apt] [14]  [8]  [8]  !;
[apt] [9]   [9]  [2]  !;
[apt] [9]   [13] [2]  !;
[apt] [13]  [9]  [2]  !;
[apt] [13]  [13] [2]  !;
[apt] [9]   [9] [-8]  !;
[apt] [9]   [13][-8]  !;
[apt] [13]  [9] [-8]  !;
[apt] [13]  [13][-8]  !;
[apt] [9]   [9] [-4]  !;
[apt] [9]   [13][-4]  !;
[awpt] [7] [4] [0] [3]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [4] [5] [1] [0]  !; [wtex][2]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [5] [6] [2] [1]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [7] [6] [5] [4]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][52]!;[push_wall]!;
[awpt] [0] [1] [2] [3]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [6] [7] [12][13] !; [wtex][2]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [7] [3] [8] [12] !; [wtex][2]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [6] [13][9] [2]  !; [wtex][2]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [9] [8] [3] [2]  !; [wtex][2]!; [wlin][2][2]!; [wshf][0][1]!; [wrot][0]!; [push_wall]!;
[appt] [12][13][9] [8]  !; [pref][1][0]!; [push_portal]!;
[push_sector]!;
[awpt] [14] [10] [9]  [13]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [8]  [11] [15] [12]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [15] [14] [13] [12]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [8]  [9]  [10] [11]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[appt] [8]  [9]  [13] [12]  !; [pref][0][0]!; [push_portal]!;
[appt] [15] [14] [10] [11]  !; [pref][2][0]!; [push_portal]!;
[push_sector]!;
[awpt] [19] [18] [17]  [16]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [20] [24] [25]  [23]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [24] [20] [16]  [17]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [22] [21] [17]  [18]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [19] [16] [20]  [23]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [18] [19] [11]  [10]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [14] [15] [23]  [25]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [18] [10] [14]  [25]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][1]!; [wrot][0]!; [push_wall]!;
[awpt] [11] [19] [23]  [15]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[appt] [11] [10] [14]  [15]  !; [pref][1][1]!; [push_portal]!;
[appt] [24] [25] [22]  [21]  !; [pref][3][0]!; [push_portal]!;
[push_sector]!;
[awpt] [21] [22] [27]  [26]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [25] [24] [28]  [29]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [24] [21] [26]  [28]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [29] [27] [22]  [25]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[appt] [21] [22] [25]  [24]  !; [pref][2][1]!; [push_portal]!;
[appt] [28] [29] [27]  [26]  !; [pref][4][0]!; [push_portal]!;
[push_sector]!;
[awpt] [30] [31] [33]  [32]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [27] [29] [33]  [31]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][1]!; [wrot][0]!; [push_wall]!;
[awpt] [30] [32] [28]  [26]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][1]!; [wrot][0]!; [push_wall]!;
[awpt] [32] [33] [29]  [28]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [26] [27] [34]  [35]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [35] [37] [30]  [26]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [27] [31] [36]  [34]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [37] [36] [31]  [30]  !; [wtex][0]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[appt] [26] [27] [29]  [28]  !; [pref][3][1]!; [push_portal]!;
[appt] [34] [35] [37]  [36]  !; [pref][5][0]!; [push_portal]!;
[push_sector]!;
[awpt] [40] [41] [39]  [38]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [42] [43] [35]  [34]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [41] [40] [36]  [37]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [34] [36] [40]  [38]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[awpt] [39] [41] [37]  [35]  !; [wtex][1]!; [wlin][2][2]!; [wshf][0][0]!; [wrot][0]!; [push_wall]!;
[appt] [36] [37] [35]  [34]  !; [pref][4][1]!; [push_portal]!;
[push_sector]!;
[eof]!
```
