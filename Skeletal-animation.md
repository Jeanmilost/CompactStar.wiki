# Introduction

<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/RiggedModel.png" align="left"/>A skeletal animation, also called rigging, is a technique consisting to animate a model by linking a skeleton, which is in fact a matrix hierarchy (in this context a matrix is named a bone), to a vertex buffer. Basically a such animation contains 3 important concepts: A **skeleton**, **weights** and a **vertex buffer**.

The skeletal animations appeared soon in the 3d engines development. One of the first game supporting a such technique was [Half Life](https://en.wikipedia.org/wiki/Half-Life_(video_game)), indeed the [GoldSrc engine](https://en.wikipedia.org/wiki/GoldSrc), which was a highly modified version of the both Quake I and Quake II engines, contained several important improvements, among others the facial and skeletal animations for the models.

Today a huge number of popular model files, proprietary or open-source, embed data for skeletal animations, among others the most widely used, as e.g:
- The [Autodesk Filmbox](https://www.autodesk.com/products/fbx/overview) (.fbx) format
- The [Collada](http://www.opencollada.org/) (.dae) format
- The [DirectX](https://www.microsoft.com/en-us/download/details.aspx?id=6812) (.x) format
- The [Quake 4](http://tfc.duke.free.fr/coding/md5-specs-en.html) (.md5) format

Many of these file formats provide their own SDK. However the CompactStar engine contains a standalone (but very basic and incomplete) reader for the DirectX and Collada file formats. The reason was because I needed to remain as independent as possible from third-party SDKs (because the CompactStar Engine may be used in very small embedded compilers like the [Mobile C Compiler](https://apps.apple.com/us/app/mobile-c-c-c-compiler/id1090924591)), and because I was interested to learn how these animation systems were working.

**Note** that I also wrote several c++ demos, containing a standalone reader, for the following formats: [DirectX](https://github.com/Jeanmilost/Demos/tree/master/Visual%20Studio/OpenGL/X), [Filmbox](https://github.com/Jeanmilost/Demos/tree/master/Visual%20Studio/OpenGL/FBX) and [MakeHuman](https://github.com/Jeanmilost/MakeHuman).

# Basic concepts
A skeletal animation depends on 3 basic concepts: a skeleton, a vertex buffer, and the weights which are linking the skeleton and the vertex buffer together.

## The skeleton
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/Skeleton.png" align="left"/>A skeleton is a hierarchy of bones. In this context, what is named a bone is simply a 4x4 matrix, which contains a local transformation to apply to a group of vertices in the vertex buffer. When a transformation should be applied, a final matrix is calculated, based on the current bone, its hierarchy, and a special matrix called the invert bind matrix, which should be used to put the bone in the local weight space.

All the model animations are performed through the skeleton. Commonly the animation data contain the state of each bone linked to a time key. This is why skeletal animations allow a great flexibility, once implemented, because create a new animation and rig it to the skeleton is a very easy task, and requires much less resources than a [frame animation](https://github.com/Jeanmilost/CompactStar/wiki/Frame-animation).

A such animation may also be interpolated, in this case, it's enough to mix the matrices of the 2 closest time keys to get the intermediate one.

## The vertex buffer
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/T-Pose.png" align="left"/>The vertex buffer contains the model geometry. It is represented in a default pose, commonly a so called T-Pose.

The content of the vertex buffer itself depends on the model format, each file type provides its own standard. Normally the skeleton and the weights are applied only to the vertices, the other values aren't modified.

As for the frame animations and their [interpolations](https://github.com/Jeanmilost/CompactStar/wiki/Frame-animation#about-the-interpolation), a good 3d engine should apply the mathematics relatives to the skeletal animation on the GPU side, in other words in a Shader program. However the CompactStar Engine applies these calculation on the CPU side, because this code is first of all experimental (i.e. targeted to learn something), and I wanted to keep it as simple and understandable as possible.

## The weights
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/BonesAndWeights.png" align="left"/>Work in progress...