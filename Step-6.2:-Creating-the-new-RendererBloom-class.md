## Why do we need another renderer?
OpenGL renders geometry and nothing but geometry. So, if we want to blur a scene, we need to put its texture on a quad and render this quad.
For this we only need the quad's vertices, texture coordinates and a custom model-view-projection matrix that always renders the quad in full screen size.

### The new renderer class
```
public sealed class RendererBloom
{
	private int mProgramId = -1;
	private int mShaderFragmentId = -1;
	private int mShaderVertexId = -1;

	private int mAttribute_vpos = -1;
	private int mAttribute_vtexture = -1;

	private int mUniform_MVP = -1;
	private int mUniform_TextureBloom = -1;
	private int mUniform_TextureScene = -1;
	private int mUniform_Merge = -1;
	private int mUniform_Horizontal = -1;
	private int mUniform_Resolution = -1;

	public RendererBloom()
	{
		Assembly assembly = Assembly.GetExecutingAssembly();
		
		// We need to create two new glsl files as well:
		string resourceNameVertexShader = "OpenGL2D.Shaders.shader_vertex_bloom.glsl";
		string resourceNameFragmentShader = "OpenGL2D.Shaders.shader_fragment_bloom.glsl";

		mProgramId = GL.CreateProgram();
		using (Stream s = assembly.GetManifestResourceStream(resourceNameVertexShader))
		{
			mShaderVertexId = LoadShader(s, ShaderType.VertexShader, mProgramId);
			Console.WriteLine(GL.GetShaderInfoLog(mShaderVertexId));
		}
		using (Stream s = assembly.GetManifestResourceStream(resourceNameFragmentShader))
		{
			mShaderFragmentId = LoadShader(s, ShaderType.FragmentShader, mProgramId);
			Console.WriteLine(GL.GetShaderInfoLog(mShaderFragmentId));
		}

		if (mShaderFragmentId >= 0 && mShaderVertexId >= 0)
		{
			GL.BindAttribLocation(mProgramId, 0, "aPosition");
			GL.BindAttribLocation(mProgramId, 2, "aTexture");
			
			// the blur filter only needs one output
			GL.BindFragDataLocation(mProgramId, 0, "color"); 

			GL.LinkProgram(mProgramId);
		}
		else
		{
			throw new Exception("Creating and linking shaders failed.");
		}

		mAttribute_vpos = GL.GetAttribLocation(mProgramId, "aPosition");
		mAttribute_vtexture = GL.GetAttribLocation(mProgramId, "aTexture");

		mUniform_MVP = GL.GetUniformLocation(mProgramId, "uMVP");
		mUniform_TextureScene = GL.GetUniformLocation(mProgramId, "uTextureScene");
		mUniform_TextureBloom = GL.GetUniformLocation(mProgramId, "uTextureBloom");
		mUniform_Merge = GL.GetUniformLocation(mProgramId, "uMerge");
		mUniform_Horizontal = GL.GetUniformLocation(mProgramId, "uHorizontal");
		mUniform_Resolution = GL.GetUniformLocation(mProgramId, "uResolution");
	}

	// This method is redundant and could be moved to a base class (like RendererGeneric.cs)
	// with both Renderer.cs and RendererBloom.cs being subclasses.
	private int LoadShader(Stream pFileStream, ShaderType pType, int pProgram)
	{
		int address = GL.CreateShader(pType);
		using (StreamReader sr = new StreamReader(pFileStream))
		{
			GL.ShaderSource(address, sr.ReadToEnd());
		}
		GL.CompileShader(address);
		GL.AttachShader(pProgram, address);
		return address;
	}

	public int GetProgramId()
	{
		return mProgramId;
	}

	
	internal void DrawBloom(GeoQuad quad, ref Matrix4 mvp, bool bloomDirectionHorizontal, bool merge, int width, int height, int sceneTexture, int bloomTexture)
	{
		GL.UniformMatrix4(mUniform_MVP, false, ref mvp);

		GL.ActiveTexture(TextureUnit.Texture0);
		GL.BindTexture(TextureTarget.Texture2D, bloomTexture);
		GL.Uniform1(mUniform_TextureBloom, 0);

		if (merge)
		{
			GL.ActiveTexture(TextureUnit.Texture1);
			GL.BindTexture(TextureTarget.Texture2D, sceneTexture);
			GL.Uniform1(mUniform_TextureScene, 1);

			GL.Uniform1(mUniform_Merge, 1);
		}
		else
		{
			GL.Uniform1(mUniform_Merge, 0);
		}
		
		GL.Uniform1(mUniform_Horizontal, bloomDirectionHorizontal ? 1 : 0);
		GL.Uniform2(mUniform_Resolution, (float)width, (float)height);

		GL.BindVertexArray(GeoQuad.VAO);
		GL.DrawArrays(PrimitiveType.Triangles, 0, 6);

		GL.BindVertexArray(0);
		GL.BindTexture(TextureTarget.Texture2D, 0);
	}
}
```

### The bloom's vertex and fragment shaders
Create two new glsl files (shader_vertex_bloom.glsl and shader_fragment_bloom.glsl) with the following content:

**Vertex:**
```
#version 430
in		vec3 aPosition;
in		vec2 aTexture;

out		vec2 vTexture;

uniform mat4 uMVP;

void main()
{
	vTexture = aTexture;
	gl_Position = uMVP * vec4(aPosition, 1.0);
}
```
**Fragment:**
```
#version 430
in		vec2 vTexture;

uniform sampler2D uTextureScene;
uniform sampler2D uTextureBloom;
uniform int uMerge;
uniform int uHorizontal;

// This uniform is not used yet, but you could pass the screen's resolution
// to automatically calculate the bloomSizeFactor variable (down below):
uniform vec2 uResolution; 

out		vec4 color;

float weight[11] = float[] (0.4, 0.2, 0.10, 0.075, 0.05, 0.03, 0.01 , 0.0075, 0.005, 0.0025, 0.001 );
vec2 tex_offset = vec2(1.0, 1.0);

float bloomSizeFactor = 0.00075; // the bigger, the wider the bloom
float multiplier = 1.0; // the bigger, the stronger the bloom

void main()
{
    // Start with using 40% of the bloom color for the center:
    vec3 result = texture(uTextureBloom, vTexture).rgb * weight[0];
    
    // Blur horizontally
    if(uHorizontal > 0)
    {
        for(int i = 1; i < 11; i++)
        {
            result += texture(uTextureBloom, vTexture + vec2(tex_offset.x * (float(i) * (bloomSizeFactor * float(i))), 0.0)).rgb * (weight[i] * multiplier);
            result += texture(uTextureBloom, vTexture - vec2(tex_offset.x * (float(i) * (bloomSizeFactor * float(i))), 0.0)).rgb * (weight[i] * multiplier);
        }
        color.x = result.x;
        color.y = result.y;
        color.z = result.z;
        color.w = 1.0;
    }
    else // blur vertically
    {
        for(int i = 1; i < 11; i++)
        {
            result += texture(uTextureBloom, vTexture + vec2(0.0, tex_offset.y * (float(i) * (bloomSizeFactor * float(i))))).rgb * (weight[i] * multiplier);
            result += texture(uTextureBloom, vTexture - vec2(0.0, tex_offset.y * (float(i) * (bloomSizeFactor * float(i))))).rgb * (weight[i] * multiplier);
        }	
        // if uMerge equals 1, add the original texture to the blurred texture
        // because this is the last blur pass:
        if(uMerge > 0){
            result += texture(uTextureScene, vTexture).rgb;
        }

        color.x = result.x;
        color.y = result.y;
        color.z = result.z;
        color.w = 1.0;
    }
}
```

In the next step, we'll be putting everything together.