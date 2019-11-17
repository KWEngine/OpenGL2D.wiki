# Vertex shader code (shader_vertex.glsl)
```
#version 330
// Inputs:
in		vec3 aPosition;
in		vec3 aNormal;
in		vec2 aTexture;

// Outputs (will get passed to the fragment shader):
out		vec2 vTexture;

// Uniform variables (single objects):
uniform mat4 uMVP;

void main()
{
	vTexture = aTexture;
	gl_Position = uMVP * vec4(aPosition, 1.0);
}
```

# Fragment shader code (shader_fragment.glsl)
```
#version 330
// Inputs (taken from the vertex shader's outputs:):
in		vec2 vTexture;

// Uniforms (here only for the texture id):
uniform sampler2D uTexture;

// Output color variable (r,g,b,a, thus 4-component-vector):
out vec4 color;

void main()
{
	color = texture(uTexture, vTexture);
}
```

And that is it. The "aNormal" attribute from the vertex shader is being ignored for now. Later, it might be used for lighting calculations.

Congratulation, you made it through this tutorial!
