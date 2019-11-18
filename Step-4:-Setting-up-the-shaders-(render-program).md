# What is a shader?
A shader is a gpu-based program that paints each pixel on your screen in a color. The shader reads the position and the texture of the object and then decides which color to draw for a pixel.
The painting process is divided into two parts:
1. The vertex shader positions an object according to its matrix
2. The fragment shader then colorizes the object pixel by pixel.
The vertex shader comes first and then calls the fragment shader subsequently. The vertex shader may also pass data to the fragment shader.

## The renderer class
```
public sealed class Renderer
{
    // We need integers for storing the OpenGL IDs for the shader programs:
    // mProgramId = the ID for the combination of vertex and fragment shader
    // mShaderFragmentId = the ID for the fragment shader
    // mShaderVertexId = the ID for the vertex shader
    private int mProgramId = -1;
    private int mShaderFragmentId = -1;
    private int mShaderVertexId = -1;

    // These are integers that store the OpenGL IDs 
    // for the VBOs we created earlier (vertices, normals and UVs).
    // (when transferring large amounts of data, we use 'attributes')
    private int mAttribute_vpos = -1;
    private int mAttribute_vnormal = -1;
    private int mAttribute_vtexture = -1;

    // We also need to send the current model-view-projection 
    // matrix to the shader. Without it, it does not know where to
    // put each vertex on screen.
    private int mUniform_MVP = -1;

    // The texture also needs to be send to the gpu:
    private int mUniform_Texture = -1;
```

Now we need to initialize the shaders:
```
public Renderer()
{
    // Since both shader sources (.glsl files) are stored as an embedded resource,
    // we need to load them from inside our EXE file:
    Assembly assembly = Assembly.GetExecutingAssembly();
    string resourceNameVertexShader = "OpenGL2D.Shaders.shader_vertex.glsl";
    string resourceNameFragmentShader = "OpenGL2D.Shaders.shader_fragment.glsl";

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


    // If both shaders were be loaded correctly, their IDs are >= 0
    if (mShaderFragmentId >= 0 && mShaderVertexId >= 0)
    {
        // Tell the shaders which VBOs get transferred:
        // The names "aPosition", "aNormal" and "aTexture" are the parameters
        // in the vertex shader code (.glsl file).
        GL.BindAttribLocation(mProgramId, 0, "aPosition");
        GL.BindAttribLocation(mProgramId, 1, "aNormal");
        GL.BindAttribLocation(mProgramId, 2, "aTexture");

        // Since fragment shaders can paint multiple outputs (multiple screens)
        // simultaneously, we need to tell the fragment shader that whatever
        // it writes to a variable called "color" is the value that is drawn to
        // the pixel:
        GL.BindFragDataLocation(mProgramId, 0, "color");
        GL.LinkProgram(mProgramId);
    }
    else
    {
        throw new Exception("Creating and linking shaders failed.");
    }

    // After the shader code has been compiled, we need the IDs of each parameter
    // in the compiled shader program (because we need to send our data to it every frame):
    mUniform_MVP = GL.GetUniformLocation(mProgramId, "uMVP");
    mUniform_Texture = GL.GetUniformLocation(mProgramId, "uTexture"); 

    // If you have only one render program in your application,
    // you can tell OpenGL to use it right away:
    GL.UseProgram(mProgramId);
}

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
```

After setting up the renderer, we need to tell OpenGL to use this render program for draw calls:

`GL.UseProgram(mProgramId);`

This could happen in the main window class' OnLoad() method. Or you could do it right in the constructor method of your renderer. It is up to you where you put it. 

***

After everything has been initialized you only need to have a method called "Draw" that you can call as often as you want.
We pass the object that we want to be drawn (an instance of our geometry class), the view-projection matrix and the model matrix:
```
internal void Draw(GeoQuad quad, Matrix4 viewprojection, Matrix4 model)
{
    // Combine model and view-projection matrix to the model-view-projection matrix:
    Matrix4 modelviewprojection = model * viewprojection;
    // Send the matrix to the shader (parameter id is 'mUniform_MVP'):
    GL.UniformMatrix4(mUniform_MVP, false, ref modelviewprojection);

    // Activate the first texture unit (because we only have one texture on this object):
    GL.ActiveTexture(TextureUnit.Texture0);
    // Tell OpenGL to use the texture id from our object for this texture unit:
    GL.BindTexture(TextureTarget.Texture2D, quad.mTextureHandle);
    // Tell OpenGL to send the texture to the parameter id 
    // 'mUniform_Texture' to texture unit #0:
    GL.Uniform1(mUniform_Texture, 0);

    // Bind the VAO of our geometry class. All VBOs will get bound as well.
    GL.BindVertexArray(GeoQuad.VAO);
    // Tell OpenGL to actually draw the object (6 vertices):
    GL.DrawArrays(PrimitiveType.Triangles, 0, 6);

    // Unbind the VAO and texture unit:
    GL.BindVertexArray(0);
    GL.BindTexture(TextureTarget.Texture2D, 0);
}
```