# How it works
## Overview: Modes
The engine has two modes:
* CPU accelerated / Wall Clipped
* Standard

## Overview: CPU accelerated
In the CPU accelerated mode the engine uses a technique called portal rendering, however it's implementation is unusual and designed to supplement the GPU's capabilities.

## Overview: Standard
In standard mode the engine uses uses portals to keep track of what sectors are partially visible, however it does not reduce geometry within sectors. This mode should only be used when there is a CPU bottleneck, or a GPU bus bottleneck on maps with high levels of detail.

## Space Partitioning
Before Runtime the map is subdivided into **Sectors**, Sectors are groups of **Faces**, and **Portals**
