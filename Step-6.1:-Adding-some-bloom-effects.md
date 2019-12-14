This step is optional, but you may come to the point where you want to add some post-processing effects. And then you will have to deal with custom framebuffer objects anyway.

## What is a framebuffer object?
A framebuffer object is a container for information. Each framebuffer has a unique ID and the default framebuffer (i.e. your screen) has the ID 0 (integer).
That's why somewhere in your initialization code you'll want to call `GL.BindFramebuffer(FramebufferTarget.Framebuffer, 0);` to tell OpenGL that every subsequent draw call will be drawn to the screen.
A framebuffer may contain even more information:
* depth information (which object is in front or behind other objects?)
* multiple samples for each pixel (for anti-aliasing)
* attached output textures

## What has a framebuffer object got to do with bloom / glow effects?
OpenGL draws geometry objects (i.e. quads) exactly where you put them via model matrices. But a bloom / glow effect needs to be painted outside of these objects because the glow shines far beyond the original object's bounds.
So, in order to get the desired effect we need to think a bit outside the box for a moment.
1. Instead of rendering directly to the screen, we render the scene to a custom framebuffer. This framebuffer consists of two textures: one for the scene and on the second one we mark every pixel that needs to be blurred with a color. This color will be the bloom color, so we need to pass it to our shader as a uniform variable in order for each object to be able to have a different bloom color.
2. We then take the second texture (the bloom texture) and blur it so that the marked pixels become softened. 
3. After the blur filter has been applied, we then combine the first texture (with the original scene) with the blurred second texture and achieve the desired result. We then render this result to the default framebuffer - your screen.

## Setting up the framebuffers
We will set up four framebuffers. 
1. _framebufferIdMain is the multisample framebuffer with two color attachments (textures): _framebufferTextureMain and _framebufferTextureBloom
2. _framebufferIdMainDownsampled is used to downsample the multisample framebuffer into the final anti-aliased framebuffer. It also consists of two textures: _framebufferTextureMainDownsampled and _framebufferTextureMainDownsampled 
3. The last two framebuffer objects are _framebufferIdBloom1 and _framebufferIdBloom2. Each has its own texture applied (_framebufferTextureBloom1 and _framebufferTextureBloom2). We need two bloom buffers because the blur filter is applied at least twice: one pass horizontally and one pass vertically.

Please notice:
It is possible to blur in one pass, but then you would need n² blur operations instead of 2n blur operations. Example:
If your scene had 16 pixels, you would need 16² = 256 blur operations with one pass. Or you could blur one pass horizontally (1*n = 16 blur operations) and one pass vertically (1*n = 16 blur operations) and achieve the same result with 2*n = 32 blur operations. Now imagine the performance difference when your scene has 2 million pixels...

Anyway, here is the code for initializing the framebuffer objects (which should be put into your window class):
```
private int _framebufferIdMain = -1;
private int _framebufferIdMainDownsampled = -1;
private int _framebufferIdBloom1 = -1;
private int _framebufferIdBloom2 = -1;

private int _framebufferTextureMain = -1;
private int _framebufferTextureMainDownsampled = -1;
private int _framebufferTextureBloom = -1;
private int _framebufferTextureBloom1 = -1;
private int _framebufferTextureBloom2 = -1;
private int _framebufferTextureMainDownsampled = -1;

private void InitializeFramebuffers(int fsaa)
{
	DeleteFramebuffers();

	// Sometimes, frame buffer initialization fails
	// if the window gets resized too often.
	// I found no better way around this:
	Thread.Sleep(250);

	InitFramebufferMain(fsaa);
	InitFramebufferMainDownsampled();
	InitFramebufferBloom();
}

private void DeleteFramebuffers()
{
	GL.DeleteTextures(6, new int[] { _framebufferTextureMain, _framebufferTextureMainDownsampled, _framebufferTextureBloom, _framebufferTextureBloom1, _framebufferTextureBloom2, _framebufferTextureBloomDownsampled });
	GL.DeleteFramebuffers(4, new int[] { _framebufferIdMain, _framebufferIdMainDownsampled, _framebufferIdBloom1, _framebufferIdBloom2 });
}

private void InitFramebufferMain(int fsaa)
{
	int framebufferId = -1;
	int renderedTexture = -1;
	int renderedTextureAttachment = -1;
	int renderbufferFSAA = -1;
	int renderbufferFSAA2 = -1;

	framebufferId = GL.GenFramebuffer();
	GL.BindFramebuffer(FramebufferTarget.Framebuffer, framebufferId);

	renderedTexture = GL.GenTexture();
	renderedTextureAttachment = GL.GenTexture();


	GL.DrawBuffers(2, new DrawBuffersEnum[2] { DrawBuffersEnum.ColorAttachment0, DrawBuffersEnum.ColorAttachment1 });

	GL.BindTexture(TextureTarget.Texture2D, renderedTexture);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba8,
		Width, Height, 0, PixelFormat.Bgra, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);

	
	renderbufferFSAA = GL.GenRenderbuffer();
	GL.BindRenderbuffer(RenderbufferTarget.Renderbuffer, renderbufferFSAA);
	GL.RenderbufferStorageMultisample(RenderbufferTarget.Renderbuffer, fsaa, RenderbufferStorage.Rgba8, Width, Height);
	GL.FramebufferRenderbuffer(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment0, RenderbufferTarget.Renderbuffer, renderbufferFSAA);

	GL.BindTexture(TextureTarget.Texture2D, renderedTextureAttachment);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba8,
		Width, Height, 0, PixelFormat.Bgra, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);

	renderbufferFSAA2 = GL.GenRenderbuffer();
	GL.BindRenderbuffer(RenderbufferTarget.Renderbuffer, renderbufferFSAA2);
	GL.RenderbufferStorageMultisample(RenderbufferTarget.Renderbuffer, fsaa, RenderbufferStorage.Rgba8, Width, Height);
	GL.FramebufferRenderbuffer(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment1, RenderbufferTarget.Renderbuffer, renderbufferFSAA2);

	FramebufferErrorCode code = GL.CheckFramebufferStatus(FramebufferTarget.Framebuffer);
	if (code != FramebufferErrorCode.FramebufferComplete)
	{
		throw new Exception("GL_FRAMEBUFFER_COMPLETE failed. Cannot use FrameBuffer object.");
	}
	else
	{
		_framebufferIdMain = framebufferId;
		_framebufferTextureMain = renderedTexture;
		_framebufferTextureBloom = renderedTextureAttachment;
	}
	GL.BindTexture(TextureTarget.Texture2D, 0);
}

private void InitFramebufferMainDownsampled()
{
	int framebufferId = -1;
	int renderedTexture = -1;
	int renderedTextureAttachment = -1;

	framebufferId = GL.GenFramebuffer();
	GL.BindFramebuffer(FramebufferTarget.Framebuffer, framebufferId);

	renderedTexture = GL.GenTexture();
	renderedTextureAttachment = GL.GenTexture();

	GL.BindTexture(TextureTarget.Texture2D, renderedTexture);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba8,
		Width, Height, 0, PixelFormat.Bgra, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapS, (float)TextureParameterName.ClampToEdge);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapT, (float)TextureParameterName.ClampToEdge);


	GL.BindTexture(TextureTarget.Texture2D, renderedTextureAttachment);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba8,
		Width, Height, 0, PixelFormat.Bgra, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapS, (float)TextureParameterName.ClampToEdge);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapT, (float)TextureParameterName.ClampToEdge);

	GL.DrawBuffers(2, new DrawBuffersEnum[2] { DrawBuffersEnum.ColorAttachment0, DrawBuffersEnum.ColorAttachment1 });
	GL.FramebufferTexture(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment0, renderedTexture, 0);
	GL.FramebufferTexture(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment1, renderedTextureAttachment, 0);

	FramebufferErrorCode code = GL.CheckFramebufferStatus(FramebufferTarget.Framebuffer);
	if (code != FramebufferErrorCode.FramebufferComplete)
	{
		throw new Exception("GL_FRAMEBUFFER_COMPLETE failed. Cannot use FrameBuffer object.");
	}
	else
	{
		_framebufferIdMainDownsampled = framebufferId;
		_framebufferTextureMainDownsampled = renderedTexture;
		_framebufferTextureBloomDownsampled = renderedTextureAttachment;
	}


}
private void InitFramebufferBloom()
{
	int framebufferTempId = -1;
	int renderedTextureTemp = -1;

	// =========== TEMP #1 ===========
	framebufferTempId = GL.GenFramebuffer();
	GL.BindFramebuffer(FramebufferTarget.Framebuffer, framebufferTempId);

	renderedTextureTemp = GL.GenTexture();
	GL.BindTexture(TextureTarget.Texture2D, renderedTextureTemp);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba,
		Width, Height, 0, PixelFormat.Bgra, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapS, (float)TextureParameterName.ClampToEdge);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapT, (float)TextureParameterName.ClampToEdge);

	GL.FramebufferTexture(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment0, renderedTextureTemp, 0);
	GL.DrawBuffer(DrawBufferMode.ColorAttachment0);
	FramebufferErrorCode code = GL.CheckFramebufferStatus(FramebufferTarget.Framebuffer);
	if (code != FramebufferErrorCode.FramebufferComplete)
	{
		throw new Exception("GL_FRAMEBUFFER_COMPLETE failed. Cannot use FrameBuffer object.");
	}
	else
	{
		_framebufferIdBloom1 = framebufferTempId;
		_framebufferTextureBloom1 = renderedTextureTemp;
	}

	// =========== TEMP 2 ===========
	int framebufferId = GL.GenFramebuffer();
	GL.BindFramebuffer(FramebufferTarget.Framebuffer, framebufferId);

	int renderedTextureTemp2 = GL.GenTexture();
	GL.BindTexture(TextureTarget.Texture2D, renderedTextureTemp2);
	GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba,
		Width, Height, 0, PixelFormat.Rgba, PixelType.UnsignedByte, IntPtr.Zero);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (float)TextureMinFilter.Nearest);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapS, (float)TextureParameterName.ClampToEdge);
	GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapT, (float)TextureParameterName.ClampToEdge);

	GL.FramebufferTexture(FramebufferTarget.Framebuffer, FramebufferAttachment.ColorAttachment0, renderedTextureTemp2, 0);
	GL.DrawBuffer(DrawBufferMode.ColorAttachment0);
	code = GL.CheckFramebufferStatus(FramebufferTarget.Framebuffer);
	if (code != FramebufferErrorCode.FramebufferComplete)
	{
		throw new Exception("GL_FRAMEBUFFER_COMPLETE failed. Cannot use FrameBuffer object.");
	}
	else
	{
		_framebufferIdBloom2 = framebufferId;
		_framebufferTextureBloom2 = renderedTextureTemp2;
	}
}

private void DownsampleFramebuffer()
{
    GL.BindFramebuffer(FramebufferTarget.ReadFramebuffer, _framebufferIdMain);
    GL.BindFramebuffer(FramebufferTarget.DrawFramebuffer, _framebufferIdMainDownsampled);

    GL.ReadBuffer(ReadBufferMode.ColorAttachment0);
    GL.DrawBuffer(DrawBufferMode.ColorAttachment0);
    GL.BlitFramebuffer(0, 0, Width, Height, 0, 0, Width, Height, ClearBufferMask.ColorBufferBit, BlitFramebufferFilter.Linear);

    GL.ReadBuffer(ReadBufferMode.ColorAttachment1);
    GL.DrawBuffer(DrawBufferMode.ColorAttachment1);
    GL.BlitFramebuffer(0, 0, Width, Height, 0, 0, Width, Height, ClearBufferMask.ColorBufferBit, BlitFramebufferFilter.Linear);
}
```
I will not go into any details here because basically you could google each GL command yourself to find out what it does. These commands setup the framebuffers, tell them which textures are attached to them and if they are multisample framebuffers or single sample framebuffers.

Right now, your application does not use them, but we will get to that point later in the next step. (work in progress)