This page contains a listing of the built-in types in SSL as of the latest released version. Until user-defined types are introduced, these remain the only types available to SSL programs.

In general, types are split up into 2 groups: value types and handle (opaque) types. Value types consist of raw data, and include types like scalars, vectors, and matrices. Handle types are all integers, which act like pointers to resources on the graphics hardware, and include textures, images, and buffers.

There is additionally a `void` type, which is a special indicator of "no type". Objects cannot be a `void`. This type is used purely to indicate that an operation (like a function) does not produce a value.

Current version: **0.1.0**

## Value Types

The value types are collections of raw data. Unlike the handle types, they have complex rules about casting, conversions, and operations that can be applied to them. All value types are made up of multiple scalar types, and the main difference between them is how the scalar types that make them up are stored, and how they can be combined and manipulated.

#### Scalar Types

These are the base types that make up all value types. They are singular values. Until other sizes are introduced, all scalar types in SSL (including booleans) are 32 bits wide. They are:

* `bool` - A boolean type (`true` or `false`). These must be converted to/from 32-bit integers when communicating between the CPU and GPU.
* `int` - A signed integer type.
* `uint` - An unsigned integer type.
* `float` - Single-precision IEEE floating point type.

#### Vector Types

These are combinations of 2, 3, or 4 scalars into a group. The vector components are functionally independent of each other, but are often used in unison to convey multi-dimensional or otherwise complex data. They are most often used to represent coordinates in n-dimensional space. Their keywords are straightforward, and formed using the heuristic `<prefix>+vec+<size>`, where the prefix gives the component scalar type, and the size is one of 2, 3, or 4 and gives the number of components.

The full set of vector types is:

* `bvec2`/`bvec3`/`bvec4` - A vector where the components are booleans.
* `ivec2`/`ivec3`/`ivec4` - A vector where the components are signed integers.
* `uvec2`/`uvec3`/`uvec4` - A vector where the components are unsigned integers.
* `vec2`/`vec3`/`vec4` - A vector where the components are single-precision floating points (note that this is the only vector type without a prefix).

Vectors can be accessed using array indexers, such as `vec2 v; v[0] = 4.0;`. The indexer selects the component of the vector to access, and must be in the range of the number of components in the vector.

Additionally, vectors can be accessed using swizzles. Swizzles are single characters that map to one of the vector components. The valid swizzles are `xyzw` (position), `rgba` (color), and `stpq` (texture coordinates). There can be between 1 and 4 swizzle characters, but they all must be from the same set. The number of characters present gives the number of components in the resulting type. They can also be reordered or even repeated.

Examples: 

* `vec4 v; vec3 v2 = v.xyz;` - the vector `v2` contains the first three components of `v`
* `vec4 v; vec2 v2 = v.wz;` - the vector `v2` contains the last two components of `v`, but in reverse order

#### Matrix Types

Matrix types are collections of scalars into a two-dimensional grid. They are probably the most useful mathematical structure in computer science (and other fields, such as physics), but are a bit complex to describe in detail here. They are most often used to describe spatial transformations that can be applied to vectors to manipulate them.

Unlike GLSL, SSL only supports square vectors (for now). Their "size" refers to their dimensionality along one axis, not the total number of components that comprise them. Matrices of size `n` are designed to operate on vectors of the same size `n`. There are only 3 types of matrices now, all with `float` components:

* `mat2` - A 2x2 matrix, with 4 total components.
* `mat3` - A 3x3 matrix, with 9 total components.
* `mat4` - A 4x4 matrix, with 16 total components.

Individual components of matrices can be accessed using the mutli-dimensional array indexer `[x, y]`. For matrices, the x gives the column number, and y gives the row number.

## Handle (Opaque) Types

These types are simply renamed integers, where the integer gives the abstract "location" of a graphics resource on the hardware. These are used to refer to large collections of data or objects, such as images, textures, or buffers. Traditionally, they are called "opaque" types, but "handle" types seem to be a more accurate and direct term.

Unlike value types, these do not have any operations or casting that can be applied to them. One handle type can never be turned into another type, which makes working with them very straightforward.

Many of these types contain "texel" data. A texel is just an abstraction of the concept of a "pixel". A texel is any collection of values (almost always representing a color) that are assigned to a certain point in space. The traditional idea of a "pixel" is really just a texel in 2D space. A 3D texel is often called a "voxel" (although this term is somewhat loosely used for other things as well). There doesn't appear to be an official or widely used term for a 1D texel - they are usually just called texels or pixels.

#### Texture Types

These are read-only collections of sampled texel data. A "sampled" texel is one that is combined with its neighbors in one of a few special ways in order to achieve a special effect. Often this effect is to make textures look a lot more smooth by blending nearby texels with each other to achieve a more visually appealing result. These are what are used to put textures onto the surface of game objects, for example.

A tricky thing to remember is that textures are not accessed using their size, instead they use "normalized" coordinates. In Vulkan, the top-left of the texture is always (0, 0), and the bottom right is always (1, 1), no matter the number of texels in the texture.

In Vulkan, these are called combined image-samplers. SSL does not support separate image and sampler objects. They must always be provided to the shader as a combined object. This was done partially to simplify the SSL language, but also because combined image-samplers provide a speed boost (sometimes significant) on certain hardware over separate objects.

* `tex1D` - A collection of 1D texels.
* `tex2D` - A collection of 2D texels. This is the traditional idea of an "image" or "texture" that most people would be familiar with.
* `tex3D` - A collection of 3D texels. Defines a 3D "space of color", somewhat like the inside of a paint can with a bunch of paints swirled around in it.
* `texCube` - A collection of 6 2D surfaces. Often used to create skyboxes.
* `tex1DArray` - An array of multiple 1D textures.
* `tex2DArray` - An array of multiple 2D textures. May seem initially similar to a `tex3D`, but there are differences in how these are accessed and sampled by the hardware.

When accessing these textures, you will need to supply the correct number of coordinates to uniquely select a single texel. For `tex1D`, `tex2D`, and `tex3D`, the same number of coordinates as there are dimensions in the image is needed. For the other textures, an extra coordinate is needed to select the array index or cube map face. For example, `tex1DArray` needs 2 coordinates, the first to chose the texel to access in the texture, and the second to select which texture in the array to use.

#### Images

Images are nearly identical to textures, except their texels are not sampled. Additionally, you can both read from and write to images in shaders, unlike the read-only textures. 

This distinction may seem small at first, but it allows images to be used for things that textures could not do. These can be used to *very* quickly generate texel data on the hardware to be passed back to the CPU, or for general lookup of extra image data that may be used outside of merely coloring a game object. An interesting use for these is to pre-calculate the results of an expensive function, and then pass those results to be looked up quickly on the graphics hardware, instead of having to re-run the function every time.

Another important difference is that images are accessed by *non-normalized* texture coordinates. Instead of having the coordinates (0, 0) to (1, 1), images have the coordinates (0, 0) to (x, y), where (x, y) is the size of the image in texels.

* `image1D` - A collection of 1D texels.
* `image2D` - A collection of 2D texels.
* `image3D` - A collection of 3D texels.
* `image1DArray` - A collection of multiple 1D images.
* `image2DArray` - A collection of multiple 2D images.

Images must be accessed with the correct number of coordinates, with the same rules as textures. However, because they use non-normalized coordinates, the coordinates passed *must* be integers instead of floating point numbers.

Additionally, images must have a texel format specified for them. Unlike textures, which opaquely load 4-component colors, images have structured load/stores, so the program needs to know what memory format the texels are in. This is given with the keyword for the type, followed by angled brackets and a format specifier. 

The valid format specifiers are: `f4`, `u4`, `i4`, `f2`, `u2`, `i2`, `f1`, `u1`, and `i1`. These specifiers give the type and channel count for each texel.

Examples: `image2D<f4>` is a 2D image where each texel is four floating point numbers, `image1DArray<i1>` is an array of 1D images whose texels are single signed integers.

#### Subpass Inputs

A subpass input is a new concept in Vulkan. They are collections of texel data that were produced by the fragment shader in a previous subpass, that are strongly optimized for repeated access in other subpasses. Because all sibling subpasses in Vulkan have the exact same render targets, each fragment is guaranteed to map to the same texel every time. Therefore, subpass inputs allow *very* fast loads and stores to the same texel within the fragment shader.

This optimization allows for impressive speed increases on most hardware, particularly the tiled renderers found in mobile and handheld devices. These are used now to implement some post-processing affects, but to also speed up lighting effects in deferred rendering pipelines.

The subpass input type has the keyword `subpassInput`. 

It must additionally have an integer constant associated with it in the form `subpassInput<n>`, where `n` is an integer literal. This gives the attachment index of the subpass input, which is important to select the resource in the current Vulkan framebuffer to use as the source of the attachment texel data.