#### Noor
Noor is an experimental CUDA/GPU Monte-Carlo pathtracer.  It started (Noor 1.0) as part of a final class project (real-time Whitted raytracer) in 2009 and was recently 
resurrected as a pathtracer to assist me (I am dyslexic) in learning and reinforcing the ideas and the topics covered in the PBRT book.  Although Noor, in its current state, is a powerful renderer, it's still an experimental one and it's a work in progress.  I keep breaking, fixing, and rewriting its code on a daily basis.  So please keep that in mind if you decide to download the [source code.](https://github.com/Ardook/noor)
 
#### Development environment:
* Windows 10 64 bit 
* Visual Studio 2015 with Visual Assist 
* Nvidia CUDA ToolKit 9.1 and Nsight for Visual Studio 
* C++ (11 & 14)
* Autodesk Maya
* Gimp 

#### Acceleration Data Structures:
* BVH
* SBVH (removed)

#### Instancing:
* Multi-level BVH tree construction and traversal
* Support for large scenes with complex instancing of geometry

#### Primitives:
* Triangles
* Implicit surfaces like quads, disks, spheres, and cylinders (mesh lights)

#### Supported model/scene file formats:
* Alias Wavefront OBJ
* Autodesk FBX
   * Custom materials, lights, and cameras using MEL scripts

#### Supported image formats:
* JPG, jpg, TGA, BMP, PSD, GIF, HDR, PIC [(Sean Barrett)](https://github.com/nothings/stb). 
* EXR [(Syoyo Fujita)](https://github.com/syoyo/tinyexr).

#### Supported lights:
* Environment lighting (HDR and physical sky)
* Distant lights
* Area lights
* Point lights
* Spot lights
* Mesh area lights (quad, sphere, and disk)
* Infinite/environment light with importance sampling
* Physical sun/sky (Hosek) with importance sampling  
   * Cuda port of the Hosek & Wilkie implementation [(Hosek & Wilkie Sun & Sky Model)](http://cgg.mff.cuni.cz/projects/SkylightModelling/)

#### Texture:
* HDR and LDR
* Mipmapping
* Point, bi-linear, tri-linear, EWA (anisotropic) sampling
* Realtime Cuda image resizer and mipmap generator

#### Camera:
* Perspective with depth of field
* Orthographic
* Environment (360 degrees)

#### Work in Progress:
* Multi-GPU
* Bidirectional path tracing
* Volume path tracing
* Subsurface scattering
* Multi-threaded BVH build
* Maya plugin

#### Resources and Credits: 
* PBRT (super bible of ray tracing)
* Mitsuba
* Nvidia Optix: excellent resource on the GPU side of things
* Solid Angle Arnold Renderer: ground truth
* Octane Renderer: ground truth
* Shader ball/knob License: CC BY 3.0 © Yasutoshi Mori
   * Removed the equations
   * Removed the backdrop
   * Removed all the textures
   * Only the knob is used
* HDRI 
   * Outdoor scenes [hdriheaven.com](https://hdriheaven.com)
   * Indoor scenes courtesy of Bernhard Vogl (used in Mitsuba also)
* Art assets
   * Train, cabin (only the cabin), and museum are from [3drender.com lighting challenge](http://www.3drender.com/challenges/)
   * The trees in the cabin scene are from [ORCA: Open Research Content Archive](https://developer.nvidia.com/orca/speedtree)
* PBR textures
   * [textures.com](https://textures.com)
   * [source allegorithmic](https://source.allegorithmic.com/)
* All the rest of the assets are created by me using Autodesk Maya
##### ScreenShots:
[Noor github pages for screenshots](https://ardook.github.io/noor/)

