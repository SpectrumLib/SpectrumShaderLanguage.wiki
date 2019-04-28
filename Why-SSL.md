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

Because of these issues, the developers of Spectrum decided to make a much simpler alternative to GLSL. In order to simplify the process, the SSL environment does not generate the final SPIR-V bytecode itself, but instead generates compliant GLSL code (a process called [transpiling](https://en.wikipedia.org/wiki/Source-to-source_compiler)) and uses the tools in the Vulkan SDK to finish the compilation process. This makes SSL more of an "interface", of sorts, that hides the complexity of GLSL while providing access to its power.