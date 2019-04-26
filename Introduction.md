This page introduces how to write general SSL programs. There are examples and explanations to get started with SSL, and some brief notes for those familiar with GLSL. Many of the advanced shader effects found for GLSL can be translated to SSL without too much difficulty.

If you have never written a shader program before, it is best to follow a tutorial for Vulkan for OpenGL that introduces the concept of a shader program using GLSL. Because SSL is designed to hide many of the specific details of shader programs that GLSL makes you face in all of their horrible glory, using SSL to learn about programming a graphics card is probably not the best way to start. We would recommend [learnopengl.com](https://learnopengl.com/) or [vulkan-tutorial.com](https://vulkan-tutorial.com/), the OpenGL one in particular if you are new to graphics in general. Vulkan is powerful and fast, but is prone to throwing unsuspecting newcomers in the deep-end of the pool (while laughing).

#### Changes from GLSL
For those familiar with GLSL, here are the major changes you will need to be aware of:

* All code for a shader is now included in the same file, instead of a different file for each stage
* The syntax describing shader inputs, uniforms, internals, and outputs is now greatly simplified and very explicit
* Built-in variables are still used to communicate with the pipeline state, but start with `$` instead of `gl_`
* No more `layout(...)` statements, binding points are assigned by the shader automatically
* Some built-in functions are missing (but most of the common ones for GLSL 450 are present)
* Some built-in functions have been renamed to be more explicit about their effects
* The set of types available to SSL is *much* smaller than GLSL:
  * No double precision floating points (for now, this is a planned feature)
  * No non-32-bit integer types (8- and 16-bit integers may be added in the future)
  * No non-square matrices (only `mat2`, `mat3`, and `mat4` available)
  * No separate textures and samplers (only combined image-samplers, this is by design)
  * No storage buffers for general type access (this is a planned feature)
  * No custom `struct` types (unsure about if we will implement this)
  * No multi-sample textures or images (for now)
* No tessellation or geometry stages (planned)

Note that, particularly for these early versions, SSL will not be a replacement for all GLSL. Those familiar with GLSL may find a few limitations that prevent them from implementing more advanced shader techniques. We are always open to feature suggestions, but one should keep in mind that SSL is designed to be simpler than GLSL and will stay that way, even if it sacrifices advanced features. However, SSL should suffice for most scenarios that GLSL already covers, including deferred shading and the like.

## SSL Introduction

Like other programmable graphics pipelines, SSL has the concepts of inputs, outputs, and internal values, as well as multiple shader stages that manipulate the graphics data in specific ways.
