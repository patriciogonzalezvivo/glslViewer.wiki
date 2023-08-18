
Beside the defines you can pass as an argument using `-D[define]` you can relay on the following native defines automatically generated for you. Remember you can always use the `defines` commands to have a sense of all the active define flags, their values on each shader/subshader

![](https://github.com/patriciogonzalezvivo/glslViewer/blob/main/.github/images/defines.png)

* `GLSLVIEWER <GLSLVIEWER_VERSION_WOUT_DOTS>`: you can use it to tell your shader it's being render in GlslViewer.

## Platform defines
 
* `PLATFORM_OSX`: added only on MacOS/OSX platforms.

* `PLATFORM_RPI`: added only on RaspberryPi devices.

* `PLATFORM_LINUX`: added only in i86 and 64bit Linux platforms.

* `PLATFORM_WEBGL`: added only on WASM or WebGL platforms.

## Buffers and DoubleBuffers
The following defines fork and reuse the same shader program in different buffers

![](https://github.com/patriciogonzalezvivo/glslViewer/blob/main/.github/images/buffers.gif)

* `BUFFER_[NUMBER]`: added extra buffer passes through branching subshader. Each time you add a `uniform sampler2D u_buffer[NUMBER];`, glslViewer will run another version of the same shader code but with the `#define BUFFER_[NUMBER]` on top and save the content into `u_buffer[NUMBER]` texture buffer. This way you can code different passes with a single source file. Please take a look to [this examples](https://github.com/patriciogonzalezvivo/glslViewer/tree/master/examples/2D/01_buffers) to see how this works.
![B_Mt](https://user-images.githubusercontent.com/346914/198334848-42a4f4ba-cf5e-4fb5-a017-da18c0b8dc6b.svg)

* `DOUBLE_BUFFER_[NUMBER]`: added extra double buffer (for PingPong passes) through branching subshader. Each time you add a `uniform sampler2D u_doubleBuffer[NUMBER];`, glslViewer will run another version of the same shader code but with the `#define DOUBLE_BUFFER_[NUMBER]` on top and save the content into `u_buffer[NUMBER]` texture buffer. This way you can code different Ping-Pong passes with a single source file. Please take a look to [this examples](https://github.com/patriciogonzalezvivo/glslViewer/tree/master/examples/2D/02_double_buffers) to see how this works.
![D_Mt](https://user-images.githubusercontent.com/346914/198334801-76edcf24-519b-4b50-8bdf-4e3f01d42ccd.svg)

* `CONVOLUTION_PYRAMID_[NUMBER]`: perform [Convolution Pyramids](http://leibniz.cs.huji.ac.il/tr/1289.pdf) to the content of a buffer where the result will be stored as `uniform sampler2D u_pyramid[NUMBER]`. Please take a look to [this examples](https://github.com/patriciogonzalezvivo/glslViewer/tree/master/examples/2D/03_convolution_pyramids) to see how this works. For advance use is possible to overwrite the up/down scaling shaders using `#ifdef CONVOLUTION_PYRAMID_ALGORITHM` and the uniforms:

```glsl
uniform sampler2D   u_convolutionPyramidTex0;
uniform sampler2D   u_convolutionPyramidTex1;
uniform bool        u_convolutionPyramidUpscaling;
```

## Render Passes on 3D scenes
The following defines fork and reuse the same shader program in different passes
![Fork](https://user-images.githubusercontent.com/346914/198335029-7c71c3dc-5b58-4f91-8cef-7d9732c4d7a1.svg)

* `BACKGROUND`: added a background subshader when rendering a 3D geometry.
![Bg_Mt](https://user-images.githubusercontent.com/346914/198333499-abdbd9ac-dd78-4602-be8b-8636c32651c9.svg)

* `FLOOR`: add a floor geometry and fork the behavior of the shader to render the floor using it
![Mt_Fl](https://user-images.githubusercontent.com/346914/198334346-8bafc77f-6203-495f-b85e-50efa9ebb03e.svg)

* `POSTPROCESSING`: added a post-processing pass where the main scene have been render to `uniform sampler2D u_scene;` and `uniform sampler2D u_sceneDepth;`.
![Bg_Mt_Pp](https://user-images.githubusercontent.com/346914/198334417-48758f24-4e63-4732-8529-bf0e3dae0050.svg)

## Geometry defines

* `MODEL_NAME_<NAME>`: only OBJ file import a name. Default is `MODEL_NAME_MESH`

* `MODEL_VERTEX_COLOR`: if the model have a vertex color attribute will be follow by the name of the attribute (Default: `a_color`)

* `MODEL_VERTEX_NORMAL: if the model have a vertex normal attribute will be follow by the name of the attribute (Default: `a_normal`)

* `MODEL_VERTEX_TEXCOORD`: if the model have a vertex normal attribute will be follow by the name of the attribute (Default: `a_texcoord`)

* `MODEL_VERTEX_TANGENT`: if the model have a vertex normal attribute will be follow by the name of the attribute (Default: `a_tangent`)

## Material defines

* `MATERIAL_NAME_[NAME]`: only OBJ file import a name. Default is `MATERIAL_NAME_DEFAULT`

* `MATERIAL_ILLUM`: integer between 0 to 10. Specs from [here](http://www.fileformat.info/format/material/) 

````
    0 Color on and Ambient off
    1 Color on and Ambient on
    2 Highlight on
    3 Reflection on and Ray trace on
    4 Transparency: Glass on

    Reflection: Ray trace on
    5 Reflection: Fresnel on and Ray trace on
    6 Transparency: Refraction on

    Reflection: Fresnel off and Ray trace on
    7 Transparency: Refraction on

    Reflection: Fresnel on and Ray trace on
    8 Reflection on and Ray trace off
    9 Transparency: Glass on

    Reflection: Ray trace off
    10 Casts shadows onto invisible surfaces
````

* `MATERIAL_AMBIENT`: the  color as `vec3`

* `MATERIAL_AMBIENTMAP`: the name of a `sampler2D`

* `MATERIAL_BASECOLOR`: a color as `vec3`

* `MATERIAL_BASECOLORMAP`: the name of a `sampler2D`

* `MATERIAL_SPECULAR`: a color as `vec3`

* `MATERIAL_SPECULARMAP`: the name of a `sampler2D`

* `MATERIAL_ROUGHNESS`: a normalize float value

* `MATERIAL_ROUGHNESSMAP`: the name of a `sampler2D`

* `MATERIAL_METALLIC`: a normalize float value

* `MATERIAL_METALLICMAP`: the name of a `sampler2D`

* `MATERIAL_SHININESS`: a scallar factor for speculars

* `MATERIAL_SHEEN`: a normalize float value

* `MATERIAL_SHEENMAP`: the name of a `sampler2D`

* `MATERIAL_SPECULAR_HIGHLIGHTMAP`: the name of a `sampler2D`

* `MATERIAL_REFLECTIONMAP`: the name of a `sampler2D`

* `MATERIAL_CLEARCOAT_THICKNESS`: a normalize float value

* `MATERIAL_CLEARCOAT_ROUGHNESS`: a normalize float value

* `MATERIAL_ANISOTROPY`: a normalize float value

* `MATERIAL_ANISOTROPY_ROTATION`: float value

* `MATERIAL_EMISSIVE`: a color as `vec3`

* `MATERIAL_EMISSIVEMAP`: the name of a `sampler2D`

* `MATERIAL_NORMALMAP`: the name of a `sampler2D`

* `MATERIAL_BUMPMAP`: the name of a `sampler2D`

* `MATERIAL_DISPLACEMENTMAP`: the name of a `sampler2D`

* `MATERIAL_ALPHAMAP`: the name of a `sampler2D`

* `MATERIAL_TRANSMITTANCE`: a color as `vec3`

* `MATERIAL_DISSOLVE`: a normalize float value

* `MATERIAL_IOR`: a normalize float value
