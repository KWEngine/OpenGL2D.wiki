# What is OpenTK?
OpenTK is a package that allows us to use OpenGL commands in C#. It is a wrapper library that also provides a lot of math functions needed for graphics. You probably won't need any other libraries if you use OpenTK.
OpenTK also offers game loop mechanics that work quite well.

# Installation
1. Create a Visual Studio console app (.NET Framework or .NET Core - I used .NET Framework). Then add the NuGet package of OpenTK to your project.
2. Create a new class (for example: MainWindow) and let it be a subclass of OpenTK's GameWindow class (you will need to add 'using OpenTK;').
3. Switch your application from "console" to "windows" afterwards.

# Setup of the main window
```csharp
using System;
using System.Diagnostics;
using OpenTK;
using OpenTK.Graphics;
using OpenTK.Graphics.OpenGL4;
using OpenTK.Input;
using System.Windows.Forms;

public sealed class MainWindow : GameWindow
    {
        private Matrix4 _viewMatrix = new Matrix4();
        private Matrix4 _projectionMatrix = new Matrix4();
        private Matrix4 _viewProjectionMatrix = new Matrix4();

        private static MainWindow S_WINDOW;
        private int _defaultTextureId = -1;
        
        //You will create this class later:
        //private Renderer _renderProgram;

        // You will need a default texture for every object that has not been assigned one, yet.
        // An OpenGL texture is nothing more than an integer id.
        // Every new texture gets a different id. You setup a texture once and it will be in memory
        // until you explicitely delete it.
        public int DefaultTexture
        {
            get
            {
                return _defaultTextureId;
            }
        }

        // This is for referencing the main window from everywhere in your project
        public static MainWindow Window
        {
            get
            {
                return S_WINDOW;
            }
        }

        public MainWindow(int width, int height)
            : base(width,
                height,
                GraphicsMode.Default,
                "OpenGL2D Setup", 
                GameWindowFlags.Default,
                DisplayDevice.Default,
                4, 
                3,
                GraphicsContextFlags.ForwardCompatible)
        {
            Title += " (Version: " + GL.GetString(StringName.Version) + ")";
            S_WINDOW = this;

            X = Screen.PrimaryScreen.WorkingArea.Width / 2 - Width / 2;
            Y = Screen.PrimaryScreen.WorkingArea.Height / 2 - Height / 2;
        }

        protected override void OnUpdateFrame(FrameEventArgs e)
        {
            if (!Focused)
                return;

            KeyboardState keyboardState = Keyboard.GetState();
            MouseState mouseState = Mouse.GetState();

            if (keyboardState.IsKeyDown(Key.Escape))
            {
                Exit();
            }

            // Here you must do:
            // 1. Update the positions of your objects according to keyboard and mouse inputs
        }

        protected override void OnRenderFrame(FrameEventArgs e)
        {
            // Here you must do:
            // 1. Bind the correct framebuffer (the image that gets displayed on screen)
            // 2. Clear the previous image from last render
            // 3. Update your view matrix (camera) if the camera has moved
            // 4. Update/create a view-projection matrix (a mix of view and projection matrix)
            // 5. Draw every object in your game world in a loop
            
            // 6. Swap the default framebuffer's front and back buffer:
            //    (the front buffer is displayed while the back buffer is drawn and vice versa)
            SwapBuffers();
        }

        protected override void OnLoad(EventArgs e)
        {
            base.OnLoad(e);

            // Here you must do:
            // 1. Initialize shader programs
            // 2. Initialize basic geometry data (like the quads for 2d objects)
            // 3. Initialize camera (view matrix)
            // 4. Initialize screen (projection matrix)
            // 5. Call basic GL commands (default bgcolor, enable alpha channels, disable depth buffer, etc.)
        }

        protected override void OnResize(EventArgs e)
        {
            // This will update the projection matrix to fit the new screen width and height:
            _projectionMatrix = Matrix4.CreateOrthographicOffCenter(0, Width, Height,0, 0.1f, 1f);
        }
```