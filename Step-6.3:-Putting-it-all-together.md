We now have a new Renderer (RendererBloom.cs) and new shaders (shader_vertex_bloom.glsl and shader_fragment_bloom.glsl).
We also added a massive amount of code lines to our MainWindow class (the whole framebuffer initialization stuff).
But right now, all these methods and classes do not get called...yet.

## Changes to the MainWindow field list
Add three more fields:
```
private GeoQuad _quadBloom;
private RendererBloom _renderProgramBloom;
private Matrix4 _modelViewProjectionMatrixBloom = new Matrix4();
```

## Changes to the MainWindow OnLoad method
Put the following lines at the end of your OnLoad method:
```
_renderProgramBloom = new RendererBloom();
_quadBloom = new GeoQuad();
```

## Changes to the MainWindow OnResize method
Add the following lines to your OnResize method:
```
_modelViewProjectionMatrixBloom = 
                  Matrix4.CreateScale(Width, Height, 1) 
                * Matrix4.LookAt(0, 0, 1, 0, 0, 0, 0, 1, 0)
                * Matrix4.CreateOrthographic(Width, Height, 0.1f, 100f);

// Initialize frame buffers with 1x Anti-Aliasing
// (<2 == no FSAA, you have to use 2 or 4 or 8 if you want FSAA)
InitializeFramebuffers(0);
```
Every time the window gets resized, the framebuffers and their textures need to be resized as well. Also, the model-view-projection matrix for our bloom quad needs to be updated.

## Add new method ApplyBloom()
The bloom magic is packed into a method called ApplyBloom(). Basically, we're playing ping-pong with the bloom framebuffers here.
1. We bind the bloom framebuffer #1 and let it blur the image horizontally to the bloom texture #1. 
2. We then bind the bloom framebuffer #2 and let it blur the image from bloom texture #1 vertically into bloom texture #2.
3. We then bind bloom framebuffer #1 and let it blur the bloom texture #2 horizontally into bloom texture #1 again.
4. We then bind the bloom framebuffer #2 and let it blur the bloom texture #1 together with the scene texture to final output.
_This loop may run 2 times or 6 times or 8 times or any multiple of 2. But your fps will drop significantly if you do it more than 4 times._

```
private void ApplyBloom()
{
    GL.UseProgram(_renderProgramBloom.GetProgramId());

    int loopCount = 4; // must 2, 4, 6 or 8, but 4 may suffice
    int sourceTex; // this is the texture that the bloom will be read from
    for(int i = 0; i < loopCount; i++)
    {
        if(i % 2 == 0)
        {
            GL.BindFramebuffer(FramebufferTarget.Framebuffer, _framebufferIdBloom1);
            if (i == 0)
                sourceTex = _framebufferTextureBloomDownsampled;
            else
                sourceTex = _framebufferTextureBloom2;
        }
        else
        {
            sourceTex = _framebufferTextureBloom1;
            if (i == loopCount - 1)
                // choose screen as output when it's the final iteration:
                GL.BindFramebuffer(FramebufferTarget.Framebuffer, 0); 
            else
                GL.BindFramebuffer(FramebufferTarget.Framebuffer, _framebufferIdBloom2);
        }

        _renderProgramBloom.DrawBloom(
            _quadBloom, 
            ref _modelViewProjectionMatrixBloom, 
            i % 2 == 0, // true if horizontal, false if vertical blur should be applied
            i == loopCount - 1, // true if it's the last iteration and the scene image should be rendered to the quad as well
            Width, 
            Height,
            _framebufferTextureMainDownsampled, // source texture for scene
            sourceTex); // source texture for bloom (varies from iteration to iteration)
    }

    GL.UseProgram(0); // unload bloom shader program
}
```

## Changes to the MainWindow OnRenderFrame method

```
protected override void OnRenderFrame(FrameEventArgs e)
{
    // Bind the main framebuffer instead of framebuffer #0:
    GL.BindFramebuffer(FramebufferTarget.Framebuffer, _framebufferIdMain);
    // Clear the framebuffer's colors and depth infos:
    GL.Clear(ClearBufferMask.ColorBufferBit | ClearBufferMask.DepthBufferBit);

    _viewProjectionMatrix = _viewMatrix * _projectionMatrix;

    // Render the scene with the standard shader program.
    // This is important, because we now switch back and forth
    // between the normal render program and the bloom program:
    GL.UseProgram(_renderProgram.GetProgramId());

    // Render things as usual:
    if (_currentWorld != null)
    {
        foreach (Actor a in _currentWorld.GetCurrentObjects())
        {
            a.Draw();
        }
    }

    // Now do post-processing with bloom shader program.
    // First, scale the multisample image down to the screen size:
    DownsampleFramebuffer();

    // Then do the bloom ping pong loop:
    ApplyBloom();

    // Switch front and back buffers:
    SwapBuffers();
}
```

## Changes to the normal render program
In order to blur anything we need to tell the normal shader program, that certain objects shall be painted to the bloom texture in a specific color. Thus we need to change the Renderer.cs class:

Add a new field:
```
private int mUniform_Bloom = -1;
```

Then add the following (second line) under the existing first:
```
GL.BindFragDataLocation(mProgramId, 0, "color"); // scene goes to texture #0
GL.BindFragDataLocation(mProgramId, 1, "bloom"); // bloom goes to texture #1
```

Then create a uniform variable and get its location in the shader:
```
mUniform_Bloom = GL.GetUniformLocation(mProgramId, "uBloom");
```

### Changes to the normal fragment shader
```
// tells the shader which color needs to go to the bloom texture:
uniform vec4 uBloom; // THIS is new

// the output variables (rgba)
out vec4 color; 
out vec4 bloom; // THIS is new


void main()
{
    // texture() determines which part of the texture must
    // be painted on the current pixel:
    color = texture(uTexture, vTexture);

    // draw the bloom color to the second texture output:
    bloom = vec4(uBloom.xyz, color.w * uBloom.w);
}
```

## Changes to the Renderer Draw method
The Draw method now takes a fifth parameter: a Vector4 instance (RGBA) of the bloom color. I stored this color in my Actor class, but you may put it where you want to. You just need to pass it to the Draw method at some point.

```
internal void Draw(GeoQuad quad, ref Matrix4 vp, ref Matrix4 normalMatrix, ref Matrix4 modelMatrix, ref Vector4 bloom)
{
    Matrix4 mvp = modelMatrix * vp;
    GL.UniformMatrix4(mUniform_MVP, false, ref mvp);
    GL.UniformMatrix4(mUniform_NormalMatrix, false, ref normalMatrix);
    GL.UniformMatrix4(mUniform_ModelMatrix, false, ref modelMatrix);

    GL.ActiveTexture(TextureUnit.Texture0);
    GL.BindTexture(TextureTarget.Texture2D, quad.mTextureHandle);
    GL.Uniform1(mUniform_Texture, 0);

    // THIS is new!
    // Transfer the Vector4 instance to the shader's uBloom variable:
    GL.Uniform4(mUniform_Bloom, ref bloom); 

    GL.BindVertexArray(GeoQuad.VAO);
    GL.DrawArrays(PrimitiveType.Triangles, 0, 6);

    GL.BindVertexArray(0);
    GL.BindTexture(TextureTarget.Texture2D, 0);
}
```

# Done.
There are several things that could use some optimization, though:
1. The downsampled framebuffer could be using a much smaller bloom texture (like half the width and half the height of the original screen size). This way, the bloom effect will speed up dramatically and the user might not notice the difference in the final blurred image. Ask me if you want to do that, but you might need to change quite some lines for it.
2. Right now, the bloom does not care which object is in front of which because it does not store depth information. So, even if the bloom object is behind another object, its bloom will still be on top of the front object. You would need to add a depth texture that stores depth information to the main frame buffer and then read from this texture during the bloom rendering.
Step #1 will increase fps dramatically, step #2 will increase the overall visual quality of your scene.