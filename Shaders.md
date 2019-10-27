There are wrapper classes to make the creation of shaders for OpenGL easier,
but you will still have to write them in GLSL.

To create a usable ShaderProgram you will need to create a `ShaderProgram`, attach ´Shader´s and, when all your shaders are attached, link the program.

A single Shader requires the `PATH` to the Source Code and the Type of shader you want to create.

**Types:**
- `VERTEX_SHADER`
- `FRAGMENT_SHADER`
- `COMPUTE_SHADER`
- `GEOMETRY_SHADER`

**Example:**
```java
ShaderProgram program = new ShaderProgram();
program.attachShader(new Shader("shaders/vertexShaderSource.vs", Shader.VERTEX_SHADER));
program.attachShader(new Shader("shaders/fragmentShaderSource.fs", Shader.FRAGMENT_SHADER));
program.linkShader();
```

**Note:** The file extension doesn't matter, but it is nice to keep them uniform.

To then use the Shader and load values to it you must first call
```java
program.use();
```
and then load the values.