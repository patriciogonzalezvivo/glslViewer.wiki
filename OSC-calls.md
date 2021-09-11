OSC on glslViewer is just like the command IN (through the console).
You run glslViewer opening a OSC port... let's say 8000

```
glslViewer you.frag -p 8000
```

and all events are converted to the CSV console in. For example:

```
/myValue 0.5
```

is converted to:

```
myValue,0.5
```

How it works? The `/` on your path (except the first one) get converted to `_` and the empty spaces (' ') between values get converted into ','. The result is a CSV command line that is interpreted as regular [console command](https://github.com/patriciogonzalezvivo/glslViewer/wiki/Using-GlslViewer#console-in-commands). 

So if you want to set the value of a `uniform float u_value` you can send an OSC calls that looks like

```
/u/value 0.5
``

or

``
/u_value 0.5
```

Let's say you have a `uniform vec3 u_color` then you send the following OSC calls:

```
/u/color 1.0 0.0 1.0
/u_color 1.0 0.0 1.0
```

the console in automatically convert it into `u_color,1.0,0.0,1.0` and pass it as a `vec3` to the shader.

 
Play around sending the following commands over OSC and se how they are converted to console commands.

```
/camera/position 0.0 0.0 10.0 -> camera_position,0.0,0.0,10.0
/camera_position 0.0 0.0 10.0 -> camera_position,0.0,0.0,10.0
/textures on -> textures,on
/histogram,on -> histogram,on
/debug off -> debug,off
/define,SOME_DEFINE 5 -> define,SOME_DEFINE,5
/define SOME_DEFINE 5 -> define,SOME_DEFINE,5
...
etc
```