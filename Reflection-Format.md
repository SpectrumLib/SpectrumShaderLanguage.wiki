This page documents the binary reflection file format for the most current version of the tool. The file is encoded in little-endian format, but this does not matter (yet), as there are no components in the binary format that are larger than a byte.

The binary format is very space efficient, representing all values as single bytes, and including only enough information to accurately (and quickly) reconstruct shader data. The code used to write the reflection information is found in [ReflectionWriter.cs](https://github.com/SpectrumLib/SpectrumShaderLanguage/blob/master/Reflection/ReflectionWriter.cs), and the reference implementation in C# for loading reflection info from a binary file is found in [ReflectionReader.cs](https://github.com/SpectrumLib/SpectrumShaderLanguage/blob/master/Reflection/ReflectionReader.cs).

***Note:*** All strings in this format are encoded as an 8-bit integer length, followed by that many bytes of ASCII-encoded characters. All values are unsigned integers, unless otherwise stated.

Current version: **0.1.0**

### Header

The header gives the magic number and version of the library that the file was generated with. It will always be 10 bytes to maintain backward compatibility with all versions.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 4 | The magic number `SSLR`, encoded in ASCII, to check the file type. |
| 4 | 3 | The `Major.Minor.Revision` version of the tool that generated the file, given in order as 8-bit integers. |
| 7 | 3 | The `Major.Minor.Revision` version of the minimum SSL version of the shader source. |

### Shader Info

This is the overall shader information. Currently it only has one entry.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 1 | A set of flags representing the stages present in the shader. The flag values can be found [here](https://github.com/SpectrumLib/SpectrumShaderLanguage/blob/master/Reflection/ShaderStages.cs). |

### Uniforms

These are the shader uniforms. Members inside uniform blocks are all listed independently. The blocks they belong to can be reconstructed using their binding location and type (all value types will be inside of blocks). The uniform entries are sorted first by their binding location, and then by their offset.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 1 | The number of uniforms in the shader. |
| 1 | 1 | If the uniforms are contiguous (`0x01` = true, `0x00` = false). |
| 2 | 1 | The number of uniform blocks in the shader. |
| 3 | n | A list of the binding locations for each block in the shader. |
| +1 | ... | The uniform entries, described below. |

The format of each uniform entry is:

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | n | The name of the uniform as a string. |
| n+1 | 1 | The type of the uniform (shader type values can be found [here](https://github.com/SpectrumLib/SpectrumShaderLanguage/blob/master/Reflection/ShaderType.cs)). |
| +2 | 1 | The size of the uniform array. If the uniform is not an array, this will be `0x00`. |
| +3 | 1 | Extra type info. For subpass inputs, this is the input attachment index. For storage images, this is the texel format (these values found [here](https://github.com/SpectrumLib/SpectrumShaderLanguage/blob/master/Reflection/ImageFormat.cs)). If there is no extra info, this will be `0xFF`. |
| +4 | 1 | The binding location of the uniform. This is also the block index for value types. |
| +5 | 1 | The index of the uniform into its block. If this uniform is not in a block, this will be `0x00`. Note that this is not the offset of the uniform (in bytes). That must be calculated. |

### Attributes

These are the input vertex attributes used to pass data into the shader.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 1 | The number of attributes in the shader. |
| 1 | ... | The attribute entries, described below. |

The format of each attribute entry is:

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | n | The name of the attribute as a string. |
| n+1 | 1 | The type of the attribute. |
| +2 | 1 | The size of the attribute array. If the attribute is not an array, this will be `0x00`. |
| +3 | 1 | The binding location of the attribute. |

### Outputs

These are the outputs from the fragment shader - the images that are bound to the framebuffer for the current render pass. These are given in order, and do not have a binding location associated with them.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 1 | The number of outputs in the shader. |
| 1 | ... | The output entries, described below. |

The format of each output entry is:

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | n | The name of the output as a string. |
| n+1 | 1 | The type of the attribute. |

### Specialization Constants

These are the specialization constants in the program. These are constant values that can be specified when a shader program is created at runtime.

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | 1 | The number of specialization constants in the shader. |
| 1 | ... | The spec constant entries, described below. |

The format of each spec constant entry is:

| Start Byte | Size | Description |
|:-:|:-:|---|
| 0 | n | The name of the spec constant as a string. |
| n+1 | 1 | The type of the spec constant. |
| +2 | 1 | The constant index of the spec constant. |