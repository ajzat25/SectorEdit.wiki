# Overview: Modes
The engine has two modes:
* CPU accelerated / Wall Clipped
* Standard

## Overview: CPU accelerated
In the CPU accelerated mode the engine uses a technique called portal rendering, however it's implementation is unusual and designed to supplement the GPU's capabilities.

## Overview: Standard
In standard mode the engine uses uses portals to keep track of what sectors are partially visible, however it does not reduce geometry within sectors. This mode should only be used when there is a CPU bottleneck, or a GPU bus bottleneck on maps with high levels of detail. **This page will not cover the standard mode.**

***

# Space Partitioning
Before Runtime the map is subdivided into convex **Sectors**. Sectors are groups of **Faces**, and **Portals**. Faces are the visible walls in any given sector, and Portals are the Edges of the sector with no face. All Portals contain a polygon, and a reference to a sector on the other side of the portal (a value for an opposite portal is also stored to prevent infinite sector loops). When the partitioned map's sectors are connected they form a mesh that connects each sector to its adjacent sectors, this is called the **Sector Mesh**, and It has some usefull properties that will speed up rendering, and physics calculations.

# Rendering!
The rendering process is recursive, and is started by:
1. Creating a initial clipping space that contains the camera entire view
2. Calling the **SectorShader** on the sector containing the camera, using the previously mentioned clipping space.

**Note:** The triangle buffer, and texture buffer are also cleared before rendering.

# SectorShader
The SectorShader does two things:
1. Call the FaceShader on all Faces in the sector (Passing the parent portals clippingSpace)
2. Call the PortalShader on all Portals in the sector, except the portal from which the sector has been drawn from. (Passing the parent portals clippingSpace)

# FaceShader