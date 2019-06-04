This page provides an overview for writing SSL programs. It does not go into deep detail with the syntax, as outside of the SSL-specific structures and keywords, programs are nearly identical to GLSL.

This document is structured in the order that SSL programs are written in, starting with the metadata statements, then the variables, then the functions:

```
version x.y.z;
... other metadata statements

... variable blocks

... functions

... stage functions
```

The SSL compiler supports ASCII-encoded files only. Unicode files are invalid and cannot be parsed.

Once the shader is written, see the [[SSLC Command Line]] page for instructions on building the source code.

Current SSL Version: **0.1.0**

## Metadata Statements
Metadata statements are used to describe the shader program as a whole, such as applying compiler rules and program-wide settings. Metadata statements must be the first statements in the program source. Currently, there is only one metadata statement, used to control the minimum compiler version for the source.

### Version Statement
The version statement takes the format `version x.y.z;`, where x, y, and z are positive integers in the range [0, 255]. All three integers must be present, and the version statement ***must be the first line of the program, even before any comments***. Additionally, the targeted version must be a valid version of the tool.

The provided version gives the minimum compiler version required to compile the source code. This is effectively as soft limit that selects the minimum feature set available to the program, as compilers less than the given version will error out when attempting to compile the file.

The version statement is optional. If it is not specified, then the version `0.1.0` is used implicitly.

## Variable Blocks
Variable blocks are used to declare program variables that are used to pass information into and out of the shader to/from the pipeline, as well as pass values between shader stages. They must all be specified before functions are defined.

### Constants
Constants are values that contain the same values throughout the entire shader program. They can be accessed by all shader stages and functions. Their default values are specified at their declaration point, and can be changed by the user program when creating a pipeline if they are defined as specialization constants. They must be scalar types, and cannot be arrays. They take the form:

`const(index)? type name = value;` - where the presence of the optional index will make the constant a specialization constant.

A few examples:

* `const float ALPHA = 0.5;` - an internal constant 32-bit floating point value with the value 0.5
* `const(0) float ALPHA = 0.1;` - same as above, but with a default value of 0.1, and it is bound to the specialization constant index 0

### Uniforms
Uniforms are values that are constant across all shader invocations, but can change between draw commands (unlike constants which have the same value always, no matter what). They are used to pass things such as camera matrices, world transformations, and lighting information, which will be the same for all vertices in the same draw call. 

They always start with the keyword `uniform`, followed by an integer in parenthesis giving the binding location of the uniform or uniform block. All uniform names must be unique. All binding locations must also be unique, but do not have to be contiguous. Non-contiguous uniform bindings are valid (unless the command line flag `-fcu` is present), but will hurt the performance of the shader. They can be both scalar and handle types, but how they are declared will change based on their type (see [[Types and Casting]]).

**Note: For Vulkan, all uniforms use `set = 0`, and change their binding index.**

Uniforms can be accessed in the shader stage functions, but cannot be accessed in non-stage functions.

#### Value Type Uniforms
Value type uniforms must be in uniform blocks, which are collections of one or more value types that are stored contiguously in memory, and are tightly packed. They can be arrays (*warning: uniform arrays are still a little buggy as of the current version*). They are declared as such:

```
uniform(0) block
{
    float time;
    mat4 mvp;
    vec3 light;
};
```

The above declares a uniform block that contains a float called "time" at offset 0, a 4x4 matrix called "mvp" at offset 4, and a vec3 called "light" at offset 68. It has the uniform binding location 0.

### Handle Type Uniforms
Handle type uniforms must be declared by themselves, and each given a unique uniform location. They cannot be arrays. They are declared as such:

```
uniform(1) tex2D texture;
uniform(2) image2D<f4> image;
uniform(3) subpassInput<0> spinput;
```

The above declares three handle type uniforms: a 2D texture called "texture", an `f4` 2D storage image called "image", and a subpass input called "spinput". Because their uniform binding locations don't include zero, they could be used with the uniform block example given above with no issues.