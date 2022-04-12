[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

What is GlslViewer?

It's an efficient, robust and flexible GLSL sandbox for working on 2D and 3D shaders. 

![](https://github.com/patriciogonzalezvivo/glslViewer/blob/main/.github/images/model.gif)

According the [Model/View/Control paradigm](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), glslViewer is just an OpenGL Sandbox **Viewer** where you load you **model** compose: 

- [one fragment shader](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#1-loading-a-single-fragment-shader)
- [a pair of fragment and vertex shader with one geometry](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#2-loading-geometry-and-a-vertex-shader) (optional)
- [images](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#3-loading-textures) which they could be 3D CubeMaps or Skyboxes.
- [videos/audio](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Audio-and-Video-Textures) (optional)

And which you can **control**:

- [Uniforms values](https://github.com/patriciogonzalezvivo/glslViewer/wiki/GlslViewer-UNIFORMS)
- [Defines flags](https://github.com/patriciogonzalezvivo/glslViewer/wiki/GlslViewer-DEFINES)
- Debug views, like showing the buffers, textures, histogram, X/Y/Z axis, lights, etc
 
Through two types of command interfaces:

- [console IN](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#console-in-commands)
- [OSC](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#osc-commands)

This means GlslViewer is designed to play well with others. Is meant to be use in an ecosystem of applications. You use your favorite code editor to write your shaders. Your image/video/audio editors to create media files and your favorite 3D tool to create your 3D assets. GlslViewer is the sandbox where you can load them (and reload them on the fly when they change) to keep iterating your glsl shaders on it.


Similarly you can change the `uniforms`, `define` flags, camera position, blending mode, light colors, light position, etc through commands over console IN (and POSIX pipes) or through OSC network protocol. Programs like: [ORCA](https://github.com/hundredrabbits/Orca), [Ossia](https://ossia.io/), [TouchOSC](https://hexler.net/touchosc) or [MidiGyver](https://github.com/patriciogonzalezvivo/MidiGyver).

**Note 1**: At the Top/Right corner on your browser you will find the Index of the Wiki. 
**Note 2**: if you are more of a visual learner here are some videos to watch.

[![Watch the video](https://img.youtube.com/vi/8qyFLgl0_FI/maxresdefault.jpg)](https://www.youtube.com/watch?v=8qyFLgl0_FI)
[![Watch the video](https://img.youtube.com/vi/okZ5dOrxgZ8/maxresdefault.jpg)](https://www.youtube.com/watch?v=okZ5dOrxgZ8)

