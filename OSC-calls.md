OSC on glslViewer is just like the command IN (through the console).
You run glslViewer opening a OSC port... let's say 8000

```
glslViewer you.frag -p 8000
```

and all events are converted to the CSV console in. For example:

```
/myValue,0.5
```

is converted to:

```
myValue,0.5
```

Of your path have multiple folder the `/` get converted to `_` and then interpreted as regular commands. So if you want to set the value of a `uniform float u_value` you send OSC calls to

```
/u/value,0.5
```

Let's say you have a `vec3` value call `u_color` then you send the following OSC call:

```
/u/color,1.0,0.0,1.0
```

the console in automatically convert it into u_color,1.0,0.0,1.0 and pass it as a `vec3` to the shader. 
Using the same principles you can set other parameters of glslViewer.

```
/camera/position/0.0,0.0,10.0 -> camera_position,0.0,0.0,10.0
/define/SOME_DEFINE/5 -> define,SOME_DEFINE,5
/textures/on -> textures,on
/histogram/on -> histogram,on
/debug/off -> debug,off
...
etc
```