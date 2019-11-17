# What is geometry data?
Geometry data is needed because OpenGL renders nothing but geometry (triangles, quads, etc.).
For a 2d engine, we only need quads. So we put two triangles next to each other in order to form a quad.
## The vertices array
Each triangle is made from three vertices. Each vertex has three coordinates (x, y and z, with z always being set to 0).
You have to list the vertices in a counter-clockwise order - this is important! 

![Vertex example](https://www.kwengine.de/img/vertex_triangle.png)

See float[] VERTICES (the order in the picture is **not** the same as in the float[]).
## The UVs array
The UVs array contains the texture coordinates for the two triangles. It tells OpenGL how to span a texture across the two triangles. 
## The normals array
Normals are only needed if you want to implement lighting in your game. It is highly recommended to implement them right at the start.
**What is a normal?** A normal is a direction arrow that stands upright on a triangle.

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