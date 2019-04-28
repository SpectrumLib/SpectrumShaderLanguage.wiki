GLSL is a powerful and industry tested language for programming graphics pipelines, but there are some issues with it that prevented it from being usable with the [Spectrum](https://github.com/SpectrumLib/Spectrum) content pipeline. Namely:

* No standard process for getting accurate reflection information for GLSL at compile-time or run-time
* Shader stages must be specified in their own files
* A massive number of types (and even more with common extensions) to manually support and work with

Additionally, there are more general complaints with GLSL as a language:

* Needlessly verbose (`layout(...)` everything)
* Error-prone manual assignment of binding locations
  * Mismatched binding points for inter-stage variables
  * Overlapping binding points *or* poor binding point packing
* Strange alignment and packing of types and storage buffers
* Built-in variables use the prefix `gl_`
  * Admittedly, this is more of an annoyance, but it is one of a few examples showing that GLSL was designed for a different project, and hastily pushed into the missing hole of an "official" shader language for Vulkan
* Poor documentation for Vulkan-specific GLSL outside of the specification docs

Because of these issues, the developers of Spectrum decided to make a much simpler alternative to GLSL. In order to simplify the process, the SSL environment does not generate the final SPIR-V bytecode itself, but instead generates compliant GLSL code (a process called [transpiling](https://en.wikipedia.org/wiki/Source-to-source_compiler)) and uses the tools in the Vulkan SDK to finish the compilation process. This makes SSL more of an "interface", of sorts, that hides the complexity of GLSL and its environment, while providing access to its power.

Because SSL is designed to be more simple than GLSL, there is the cost of advanced shading features and tricks that will not be implemented. All new additions to the language will be accepted only if they follow the idea of simplicity. However, SSL still supports most common shading effects.

Major differences between SSL and GLSL:

* Reduced set of types: 
  * 32-bit integer and floating point values only (other sizes are planned)
  * No user-defined compound types (will be implemented for buffers)
  * Reduced set of texture and image types
  * No separate samplers and image, only combined image-samplers 
* All stages are defined in the same file
* Built-in variables start with `$`
* Implicit binding location assignment and resolution by the compiler
* Simplified and explicit syntax for shader inputs, uniforms, outputs, and internal values

Additionally, the SSL compiler can produce reflection information about the shaders at compile time, in both human-readable text and binary formats. The binary format is very simple and easily parseable, described in this wiki, and there exists a reference implementation in C# for loading the reflection file.