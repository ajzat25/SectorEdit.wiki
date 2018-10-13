# Rendering Overview: Two Modes
The engine has two modes:
* CPU accelerated / Wall Clipped
* Standard

### Overview: CPU accelerated
In the CPU accelerated mode the engine uses a technique called portal rendering, however it's implementation is unusual and designed to supplement the GPU's capabilities.

### Overview: Standard
In standard mode the engine uses uses portals to keep track of what sectors are partially visible, however it does not reduce geometry within sectors. This mode should only be used when there is a CPU bottleneck, or a GPU bus bottleneck on maps with high levels of detail. **This page will not cover the standard mode.**

# A Special Implementation of Portal Rendering
SectorEdit does portal rendering differently that most programs, in fact, it's implementation can be compared to ray-casting. Rather than creating render portals in screen space, render portals are created in world space as **clippingSpaces**. These clipping spaces are volumes projected from the camera, through each portal. This, in effect, defines the volume that a ray-caster's rays would pass through without the expensive process of preforming a ray-cast each from.

### Why Portal Rendering?
Portal Rendering solves two of the most difficult problems in 3d graphics at once:
1. Render order:
    * Because the 3d space is projected onto a 2d plane it is important to know which shapes are visible, and which shapes are occluded by others.
    * OpenGl has already solved this with a depth-buffer, making this a non-problem
2. Culling invisible geometry:
    * The real reason portal rendering is used, is because it efficiently renders only what is necessary, and doesn't waist time futility rendering shapes that will be occluded by others.

## Space Partitioning
Before Runtime the map is subdivided into convex **Sectors**. Sectors are groups of **Faces**, and **Portals**. Faces are the visible walls in any given sector, and Portals are the Edges of the sector with no face. All Portals contain a polygon, and a reference to a sector on the other side of the portal (a value for an opposite portal is also stored to prevent infinite sector loops). When the partitioned map's sectors are connected they form a mesh that connects each sector to its adjacent sectors, via the linking of portals, this is called the **Sector Mesh**, and It has some useful properties that will speed up rendering, and physics calculations. Note that all Faces, and Portals must also be convex, as a sutherland-hodgeman clipping algorithm is used.

## Rendering!
The rendering process is recursive, and is started by:
1. Creating a initial clipping space that contains the camera entire view
2. Calling the **SectorShader** on the sector containing the camera, using the previously mentioned clipping space.

It is finished by:

3. Translating the finished triangle buffer (and texture buffer) to openGL.

### SectorShader
The SectorShader does two things:
1. Call the FaceShader on all Faces in the sector (Passing the parent portals clippingSpace)
2. Call the PortalShader on all Portals in the sector, except the portal from which the sector has been drawn from. (Passing the parent portals clippingSpace)

### FaceShader
The Face shader draws one face, into a clipping space.
1. Clip the Face to the near plane
2. Clip that to the parent portals clipping space. (This step is skipped if CPU acceleration is disabled)
3. If there are not enough remaining points to make a triangle: stop processing this face
4. Inject Texture Coordinates (See Texture Injection)
5. Triangulate the polygon, and add the result to the triangle stack. A Visualization of triangulation can be [seen here](https://youtu.be/O8af9gzHoMU).

### PortalShader
The Portal shader is where the recursive part of the rendering takes place.
1. Clip the Portal's polygon to the special near plane for portals (this near plane is slightly behind the player)
2. Clip that to the Parents clippingSpace
3. If there are not enough remaining points to make a triangle: stop processing this portal
4. Create a new clipping space using the clipped polygon, and the position of the camera
5. Call the sectorShader on the sector referenced by the portal, passing it the new clipping space

### Texture Injection
Because walls are clipped before rendering the texture coordinates are generated based on the new coordinates of the clipped polygon. The steps:
1. Transform the polygon to lay on the U,V plane such that Z=0 for all coplanar points
   * This Transformation is quite simple to perform, however it requires some pre-calculation:
     1. Find the "right vector" of the plane:
        * For planes who's normal is not parallel to the X,Y plane: 
           * The cross product of a vector pointing up (0,0,1), and the normal vector of the plane: `right = (0,0,1) X Normal`
        * For planes who's normal vector is parallel to the X,Y Plane: 
           * A fixed value of (0,1,0) is used
     2. Find to transformation vector for U, and V axis
        * `U Transform = (Right Vector)`
        * `V Transform = (Right Vector) X (Plane Normal)` (Where X is a cross product)
   * The U,V plane coordinate can now be computed with two dot products:
        * `U = (U Transfrom)dot(3d Point)`
        * `V = (V Transfrom)dot(3d Point)`

2. Apply a set of 2d transformations to each point
  * This consists of a shift (add a vector), stretch (multiply a vector), and rotation
     *This rotation can be pre-calculated by storing Sin, and Cos values

3. Attach resulting 2d coordinates to 3d inputs

## ClippingSpace
A ClippingSpace is a set of planes, that define a volume. A point is defined as this volume if it lays on the same  side of each plane as the plane's normal.
There are two types of clipping spaces:
* Perspective Clipping Space:
  * Perspective Clipping space's are used for render portals, and can be created from a 3d polygon, and a single point where all of the planes intersect. If the point chosen to create the Clipping Space from is the camera, then any polygon clipped into that clipping space, when viewed from the camera's position, will appear to be clipped to the polygon it was created from.
* Orthographic Clipping Space:
  * An Orthographic Clipping Space is used for physics, and are similar to perspective clipping spaces, however; unlike a perspective clipping space the planes never meet at a single point. This type of clipping space can be created from a polygon and it's normal vector, such that all of the planes in the clipping space are parallel to the normal vector. This provides a simple test to determine if a point is inside a 3d polygon.

### Triangle Stack
The triangle stack is simple: a list of triangles, and their textures. At the end of every frame the texture stack is drawn texture by texture with OpenGL. A Visualization of triangulation can be [seen here](https://youtu.be/O8af9gzHoMU).

### Sector Traversal

### Ray Tests

# Physics
-- a collision affecting one point affects the entire box + recursion

## Box collider
