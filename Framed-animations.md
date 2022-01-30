# Introduction

![Framed image animation](https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/frames.png)

Sometimes an image says more than 1000 words. As you can see above, an animated model based on frames is just a rendering of this model in a given position, based on an index changing in time. It's the exact same technique used since as very long time - in fact since the first video games were created - to animate [2d sprites](https://thatgamesguy.co.uk/cpp-game-dev-11/), but applied to 3d models.

The only complexity to achieve this kind of animations is to understand how the model file is structured, in other words where the data are located. Because once read into memory, all you have to do is to draw each geometry in the correct order and at the correct speed.

# Evolution of the Quake models

## Quake I

The [first Quake engine](https://en.wikipedia.org/wiki/Quake_(video_game)) was created in the middle of the 90's. At that time, the computers were very less powerful than today, and creating a video game in a full 3d environment, including the character models, was a real challenge. However this is the feat achieved by [John Carmack](https://en.wikipedia.org/wiki/John_Carmack), which was the first developer to create a full 3d game engine, even for the models.

To keep a good performance, a very few part of the calculation could be grant to the models animations, and the simplest way to achieve a such task was to calculate the geometry of each model position, to load them in the memory, and to render a given position based on an index evolving in time.

However this had a cost: the more complex was a model, the more memory it occupied, the more time it took to be rendered, and of course the more heavy the file was. For that reason, a such model was generally limited to a very few amount of polygons (until 2048 max), and a very limited number of frames (until 256 max).

Basically, the Quake models are binary files, divided in 2 main parts, which are the header and the data. The header is a kind of summary which will points on were important data starts. If you need further information, the [following article](http://tfc.duke.free.fr/coding/mdl-specs-en.html), on which I based myself to write my own source code, describes in details how a Quake model file is built.

## Quake II

With the [second version of the Quake engine](https://en.wikipedia.org/wiki/Quake_II), several improvements were added on the original model files, although the basic idea remained the same. First, an OpenGL command system was added, allowing to organize the geometry in different manners (i.e by triangles, by triangle strip, or by triangle fan). Also, the textures and the normal's table were extracted from the model itself, and were provided instead in separate files, alongside with the model file. Finally, a small script file describing animations was added.

The Quake II (.md2) model support was not implemented in the CompactStar engine, because it was out of the scope of a such project, which had to be kept as simple as possible. However if you're interested, an implementation of a such reader is available [here](https://github.com/Jeanmilost/Demos/tree/master/Embarcadero/OpenGL/MD2%20reader).

Also, as for the Quake models, a very interesting article describing in details the Quake II format, as well as a step by step explanation about how to write a such model reader, is available [here](http://tfc.duke.free.fr/old/models/md2.htm).

## Quake III

In the [3rd version of the Quake engine](https://en.wikipedia.org/wiki/Quake_III_Arena), the models design began to take a new direction. Mainly, an extremely basic concept of skeleton has appeared. Indeed, the models were divided in different sub-geometries, instead of one unique geometry as in the previous model files, and bones have appeared to connect them together. This way, such models were kind of hybrids, or rather precursors, of the next generation of models animations techniques which started to appear at this time.

Also, a Quake III model is no longer an unique file as in Quake I, or even a small group of files as in Quake II, but rather a kind of packed folder containing several files required for different purposes. First of all, each sub-geometry is now contained in its own .md3 file. Each of them is associated with a .skin file, which describes the resources required for each sub-geometry (e.g textures), and how it is linked with other sub-geometries. Shader files were also added, to describe how a given geometry may be rendered, and a configuration file describes the animation for each geometry. The remaining files are the texture images and other required resources.

As for the Quake II model, the CompactStar engine doesn't implement the support of the Quake III models. However if you're interested, an implementation of a such reader is available [here](https://github.com/Jeanmilost/Demos/tree/master/Embarcadero/OpenGL/MD3%20reader).

## Since Quake IV and beyond

The new engine written by ID Software for Doom 3 and Quake IV was a new, completely rewritten version of the Quake III engine. This time it was written in c++.

Work in progress...