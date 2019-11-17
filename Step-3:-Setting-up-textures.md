# How to load a texture in OpenGL
Textures in OpenGL are (like everything else) integer ids. You never use the texture name, you always use its OpenGL id.
The following method loads a texture from your hard drive and returns the OpenGL id for it.

_**Remember:** you have to call GL.DeleteTexture(...) if you want to delete it from OpenGL's memory. Also, if you already loaded the texture, OpenGL still will load it again. So you have to take care of preventing your application to load the same texture over and over again. If you have an OpenGL id for it, just reuse the id._

```
class HelperTexture
{
    public static int LoadTextureFromDisk(string imagefile, out int width, out int height)
    {
        int texID = -1;

        if (!File.Exists(imagefile))
            throw new Exception("Could not locate texture file: " + imagefile);
        
        using (Stream s = File.Open(imagefile, FileMode.Open))
        {
            // Load the image file into c# memory:
            Bitmap image = new Bitmap(s);
            BitmapData data = null;

            // Generate a new OpenGL texture id:
            texID = GL.GenTexture();

            // Tell OpenGL that the next commands are related to this new texture id:            
            GL.BindTexture(TextureTarget.Texture2D, texID);
            

            // If the texture has alpha channel (like png), use 32bpp:
            if (image.PixelFormat == System.Drawing.Imaging.PixelFormat.Format32bppArgb)
            {
                data = image.LockBits(new Rectangle(0, 0, image.Width, image.Height), ImageLockMode.ReadOnly, System.Drawing.Imaging.PixelFormat.Format32bppArgb);
                GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba, data.Width, data.Height, 0,
                 OpenTK.Graphics.OpenGL4.PixelFormat.Bgra, PixelType.UnsignedByte, data.Scan0);

            }
            else
            {
                data = image.LockBits(new Rectangle(0, 0, image.Width, image.Height), ImageLockMode.ReadOnly, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
                GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgb, data.Width, data.Height, 0,
                 OpenTK.Graphics.OpenGL4.PixelFormat.Bgr, PixelType.UnsignedByte, data.Scan0);
            }

            // There are output parameters that store the image's width and height.
            // This is optional.
            width = image.Width;
            height = image.Height;

            // Tell OpenGL how to filter this texture:
            GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMinFilter, (int)TextureMinFilter.LinearMipmapLinear);
            GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureMagFilter, (int)TextureMagFilter.Linear);
            GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapS, (int)TextureWrapMode.Repeat);
            GL.TexParameter(TextureTarget.Texture2D, TextureParameterName.TextureWrapT, (int)TextureWrapMode.Repeat);
            
            // Tell OpenGL to generate multiple sizes of the texture:
            GL.GenerateMipmap(GenerateMipmapTarget.Texture2D);

            // This texture is done, so we can unbind its id:
            GL.BindTexture(TextureTarget.Texture2D, 0);

            // Release the image from C# memory:
            image.UnlockBits(data);
            image.Dispose();
        }

        return texID;
    }
}
```
