# What is geometry data?
Geometry data is needed because OpenGL renders nothing but geometry (triangles, quads, etc.).
For a 2d engine, we only need quads. So we put two triangles next to each other in order to form a quad.

_If you stay 2d, you will only need a quad class (i.e. Quad.cs). If you want to use 3d geometry, you will end up with a class for each geometry type (sphere, cone, etc)._

## The vertices array
Each triangle is made from three vertices. Each vertex has three coordinates (x, y and z, with z always being set to 0).
You have to list the vertices in a counter-clockwise order - this is important! 

![Vertex example](https://www.kwengine.de/img/vertex_triangle.png)

See float[] VERTICES (the order in the picture is **not** the same as in the float[]).
## The UVs array
The UVs array contains the texture coordinates for the two triangles. It tells OpenGL how to span a texture across the two triangles. 
## The normals array
Normals are only needed if you want to implement lighting in your game. It is highly recommended to implement them right at the start.
**What is a normal?** A normal is a direction arrow that stands upright on a triangle. Since our triangle's vertices are all on the same level, their normals all point into the same direction: towards the z-axis and thus out of your screen towards you.

![Normal example](http://www.c-jump.com/bcc/common/Talk3/OpenGL/Wk03_shader_intro/const_images/triangle_normals2.png)

```
internal class GeoQuad
{
    private static readonly float[] VERTICES = {
        // first triangle (to the left of the second triangle)
        -0.5f, +0.5f, +0.0f, // left-top vertex
        -0.5f, -0.5f, +0.0f, // left bottom vertex
        +0.5f, -0.5f, +0.0f, // right bottom vertex
        //second triangle (to the right of the first)
        +0.5f, -0.5f, +0.0f, // right-bottom vertex
        +0.5f, +0.5f, +0.0f, // right-top vertex
        -0.5f, +0.5f, +0.0f  // left-top vertex
    };

    internal readonly static float[] UVS = {
        0, 1, // first triangle
        0, 0, // first triangle
        1, 0, // first triangle
        1, 0, // second triangle
        1, 1, // second triangle
        0, 1  // second triangle
    };

    private static readonly float[] NORMALS = {
        0, 0, 1, // normal for vertex #0
        0, 0, 1, // normal for vertex #1
        0, 0, 1, // normal for vertex #2
        0, 0, 1, // normal for vertex #3
        0, 0, 1, // normal for vertex #4
        0, 0, 1  // normal for vertex #5
    };
}
```

Now that we initialized all arrays, it is time to set the data up so that OpenGL can use it.
```
    public static int VAO = -1;
    private static int VBOVertex = -1;
    private static int VBONormal = -1;
    private static int VBOTexture = -1;
```
For our quad we need to set up a VAO and several VBOs. A VAO (vertex array object) is a container that links to all related VBOs (vertex buffer objects). Technically a VBO is nothing but an array that is set up especially for OpenGL.

```
// Make sure this method gets called only once!
private static void InitialiseStatic()
{
    // Generate a new VAO object in OpenGL (this generates an integer id):
    VAO = GL.GenVertexArray();
    // Tell OpenGL that all of the following commands are for this VAO:
    GL.BindVertexArray(VAO);

    // Generate a VBO for our vertices array:
    VBOVertex = GL.GenBuffer();
    
    // Tell OpenGL that the following commands are for this new VBO:
    GL.BindBuffer(BufferTarget.ArrayBuffer, VBOVertex);
    
    // Copy the data from the VERTICES[] to the VBO:
    GL.BufferData(BufferTarget.ArrayBuffer, VERTICES.Length * 4, VERTICES, BufferUsageHint.StaticDraw);

    // Tell OpenGL what kind of data is in the array:
    // Parameter values mean:
    // 0 = this is the first VBO in the VAO
    // 3 = three floats form a vertex (x,y,z = 3)
    // VertexAttribPointerType.Float = the data is 32bit float
    // false = the data is not normalized (not that important here)
    // 0 = stride (how much space is between each information in the array - default: 0)
    // 0 = offset (where does the data start?)
    GL.VertexAttribPointer(0, 3, VertexAttribPointerType.Float, false, 0, 0);

    // After transferring the data, we tell OpenGL that the first VBO in the VAO
    // is always transferred to the graphics card when we draw the VAO data.
    GL.EnableVertexAttribArray(0);

    // When we're done, we unbind the VBO because we do not want later commands to affect this VBO.
    GL.BindBuffer(BufferTarget.ArrayBuffer, 0);


    // Here:
    // Repeat for other VBOs: 
    // Normals, UVs...

    // After all VBOs are set up: Unbind the VAO!
    GL.BindVertexArray(0);
}
```

That's pretty much it for the geometry part. You could add more VBOs for tangents and bitangents - but they are only needed if you want to implement normal mapping. We'll skip this for now.

Next step is to setup the shader programs!
