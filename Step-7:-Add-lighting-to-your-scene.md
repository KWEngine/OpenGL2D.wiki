Lighting a scene in OpenGL actually is pretty straightforward and a lot easier than you might think. Today's games use a technique called "deferred lighting" to increase the number of lights without impairing render time. This technique has its drawbacks, but is dramatically faster than the technique that I am about to show here. So, be sure not to use more than a few lights (1-4) simultaneously in order to prevent your fps from dropping.

# So, how does light affect a scene?
For calculating light you need two vectors:
1. the surface normal vector (N in the picture)
2. the vector (L in the picture) that points from that surface to the light source 

The angle between these two vectors and the distance from the current pixel to the light give us the final illumination value we need:
* the wider the angle, the darker the pixel and
* the greater the distance to the light, the darker the pixel.

## How to get the surface normal vector?
Every surface (like a rectangle quad) has vertices and for every vertex there is a normal vector stored in a separate VBO (you already set this up before). If you have a rectangle like the one in the picture down below, each of its vertices also has a normal vector pointing "upwards": away from the surface (vector n in the picture was put in the middle of the rectangle to better show what is going on here). 

![angle between vectors](https://www.kwengine.de/img/tutorial_github_lighting_angle.png)

### How to get vector l (pixel to light)?
Since the surface (or vertex) normals are already sent to the shader (attribute "aNormal" in the vertex shader), we need to create a vector L that points from the current pixel to the light.

**First**, we need to calculate where the current pixel is in world space. We already multiply the aPosition vec3 with the model-view-projection matrix, but with this we only get where the pixel is according to the camera. But we need to get the pixel's _absolute position in the game world_, **not** in relation to the camera.


**In the vertex shader:**
* Make two new uniforms (**mat4 uM**, **mat4 uN**) because we need to send two more matrices to the vertex shader
* Make two new out variables -> **out vec3 vPosition;** and **out vec3 vNormal;**

The uM is the model matrix (the one BEFORE it gets multiplied with the view and/or projection matrix). You need to make sure that your C# renderer class sends it to the shader.
If you multiply the **aPosition** vec3 with the model matrix, you get its absolute position in the game world. 

The uN is the normal matrix, which is the inverse transpose of the model matrix. You need to update it every time you update the model matrix in C#:

```
Matrix4 normalMatrix;
Matrix4.Transpose(ref yourModelMatrix, out normalMatrix);
normalMatrix.Invert();
```

Be sure to send this matrix to your vertex shader, too.

Then, again in your vertex shader, do:

```
vPosition = (uM * vec4(aPosition, 1.0)).xyz; // we only need the vec3 part
vNormal = normalize((uN * vec4(aNormal, 0.0)).xyz); // normalize means: reduce vector length to 1
```

**In the fragment shader, do:**
* add two new inputs: **in vec3 vPosition**, **in vec3 vNormal**
* add one new uniform: **uniform vec3 lightPos**
* add another uniform: **uniform vec4 lightColor;**
* add another uniform: **uniform vec4 ambientLight**

Be sure to pass one Vector3 and two Vector4 C# objects to your fragment shader. The "lightColor" Vector4 is red, green, blue, intensity (all from 0 to 1) and the "ambientLight" Vector4 is your ambient light color and intensity (this is for those parts of your scene where the light source is too far away to affect it - without it, everything not lit by your light will be pitch black).

**In the fragment shader's main(), do:**

```
vec3 pixelToLight = lightPos - vPosition; // this gets us a vector that points from the pixel to the light
float distanceSquared = dot(pixelToLight, pixelToLight); // multiplying the vector by itself gives us its length²
pixelToLight = normalize(pixelToLight);

// dot(normalized vector, normalized vector) results in a value between -1 and +1.
// IF the value is < 0, then the angle between these vectors is LARGER than 90°
// and the light does not illuminate the pixel. 
// the max() function keeps the value to at least 0.0.
//
// "100.0 / distanceSquared" will create the light falloff.
// 100.0 is an example value. 1.0 will reduce the light distance and 1000.0 will increase it.
float lightIntensity = max(dot(pixelToLight, vNormal), 0.0) * 100.0 / distanceSquared; 

// use the ambient light and add the calculated light source intensity for that pixel:
vec3 finalIllumination = ambientLight.rgb * ambientLight.w + lightIntensity * lightColor.w * lightColor.rgb;

// assuming that color already has the texture information stored:
color = color * vec4(finalIllumination, 1.0);
``` 

Et voilà, you got yourself a working light source. If you need more light sources, pass an array of the lights' positions and colors to your shader and loop over all lights.
Please note that your light should be **above** the other elements. A good idea would be something like (64|64|5). The z location needs to be >0!

## Additional information: the dot product dot():
![dot product](https://www.kwengine.de/img/tutorial_github_lighting_dotProduct.png)

You can multiply vectors in multiple ways:

_- You multiply each component: x * x, y * y and z * z_

and put the individual results back in a new vector.
In your shader, this would be **vec3 output = input1 * input2**.

_- You calculate the dot product, which is a number - not a vector._

The dot product gives us information about the **angle** between the two vectors. For example, if the dot product is 0, the vectors are perpendicular (angle is 90°). If the value is > 0, the angle is < 90°. 

In your shader this would be **float output = dot(input1, input2)**.

In order for the dot product function to work properly, you need to normalize both vectors before using it. 