The built-in variables are used to communicate state and values to and from the graphics hardware and pipeline controller.

Unlike in GLSL, where the built-in variables begin with the slightly confusing `gl_`, the built-ins in SSL start with the much more explicit `$` character. Additionally, user variables cannot start with `$` ever, so there will never be any confusion between what is a built-in and what isn't. For those coming from GLSL, these will map almost directly to the GLSL built-ins with the same base names.

All built-ins are either read-only or write-only. Ones that communicate state from the hardware will always be read-only, and ones that communicate state out to the hardware will always be write-only. Additionally, some variables must be assigned to before their stage exits, or an error is thrown. These will be given bold descriptions below.

### Vertex Stage

| Name | Type | Readonly/Writeonly | Description |
|:-:|:-:|:-:|-|
| `$VertexIndex` | `int` | **R** | The index of this vertex into the total number of vertices being drawn in the current draw call. |
| `$InstanceIndex` | `int` | **R** | The index of this instance into the total number of instances being drawn in the current draw call. |
| `$Position` | `vec4` | **W** | **The output position of the current vertex. Usually in clip (screen) space.** |
| `$PointSize` | `float` | **W** | The raster size of this vertex, in fragments. Only valid for point primitives. |

The `$Position` variable is the most important for the vertex stage, as it is used to actually position the vertex onto the screen to be rasterized and shown.

### Fragment Stage

| Name | Type | Readonly/Writeonly | Description |
|:-:|:-:|:-:|-|
| `$FragCoord` | `vec4` | **R** | The coordinate of the current fragment in the current render target. The `.xy` values give the pixel coordinate of the fragment (top-left origin), and are not normalized. The `.z` value gives the depth of the fragment in the view space. The `.w` value gives the inverse of the clip space depth (usually a copy of the `$Position.w` value). |
| `$FrontFacing` | `bool` | **R** | If this fragment is facing forward (towards the viewer) given the current primitive winding settings. |
| `$PointCoord` | `vec2` | **R** | The normalized coordinates of the sample within a point primitive. |
| `$SampleId` | `int` | **R** | The index of the current sample being processed, if the render target is multi-sampled. If this variable is used, then the entire shader is evaluated per-sample instead of per-fragment. |
| `$NumSamples` | `int` | **R** | The number of samples in the current render target, if the render target is multi-sampled. |
| `$SamplePosition` | `vec2` | **R** | Gives the location of the current fragment within the sample, if the render target is multi-sampled. If this variable is used, then the entire shader is evaluated per-sample instead of per-fragment. |
| `$FragDepth` | `float` | **W** | Allows the depth of the fragment in clip space to be overwritten. |