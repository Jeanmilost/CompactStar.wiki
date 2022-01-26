# Introduction

![Framed image animation](https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/frames.png)

Sometimes an image says more than 1000 words. As you can see above, an animated model based on frames is just a rendering of this model in a given position, based on an index changing in time. It's the exact same technique used since as very long time - in fact since the first video games were created - to animate [2d sprites](https://thatgamesguy.co.uk/cpp-game-dev-11/), but applied to 3d models.

The only complexity to achieve this kind of animations is to understand how the model file is structured, in other words where the data are located. Because once read into memory, all you have to do is to draw each geometry in the correct order and at the correct speed.

# Evolution of the Quake models

The first Quake engine was created in the middle of the 90's. At that time, the computers were very less powerful than today, and creating a video game in a full 3d environment, including the character models, was a real challenge. However this is the feat achieved by [John Carmack](https://twitter.com/ID_AA_Carmack), which was the first developer to create a full 3d game engine, even for the models.

To keep a good performance, a very few part of the calculation could be grant to the models animations, and the simplest way to achieve a such task was to calculate the geometry of each model position, to load them in the memory, and to render a given position based on an index evolving in time.

However this had a cost: the more complex was a model, the more memory it occupied, the more time it took to be rendered, and of course the more heavy the file was. For that reason, a such model was generally limited to a very few amount of polygons (generally until 3000), and a very limited number of frames (generally until 256). This limitation is beside probably one of the cause of the old-school aspect of these models.

Work in progress...