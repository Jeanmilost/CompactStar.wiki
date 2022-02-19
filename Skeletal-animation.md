# Introduction

<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/RiggedModel.png" align="left"/>
A skeletal animation, also called rigging, is a technique consisting to animate a model by linking a skeleton, which is in fact a matrix hierarchy (in this context a matrix is named a bone), to a vertex buffer. Basically a such animation contains 3 important concepts: A <b>skeleton</b>, <b>weights</b> and a <b>vertex buffer</b>.
<br/><br/>
The skeletal animations appeared soon in the 3d engines development. One of the first game supporting a such technique was <a href="https://en.wikipedia.org/wiki/Half-Life_(video_game)">Half Life</a>, indeed the <a href="https://en.wikipedia.org/wiki/GoldSrc">GoldSrc engine</a>, which was a highly modified version of the both Quake I and Quake II engines, contained several important improvements, among others the facial and skeletal animations for the models.
<br/><br/>
Today a huge number of popular model files, proprietary or open-source, embed data for skeletal animations, among others the most widely used, as e.g:
<ul>
    <li>The <a href="https://www.autodesk.com/products/fbx/overview">Autodesk Filmbox</a> (.fbx) format</li>
    <li>The <a href="http://www.opencollada.org/">Collada</a> (.dae) format</li>
    <li> The <a href="https://www.microsoft.com/en-us/download/details.aspx?id=6812">DirectX</a> (.x) format</li>
    <li> The <a href="http://tfc.duke.free.fr/coding/md5-specs-en.html">Quake 4 (.md5)</a> format</li>
</ul>

Many of these file formats provide their own SDK. However the CompactStar engine contains a standalone (but very basic and incomplete) reader for the DirectX and Collada file formats. The reason was because I needed to remain as independent as possible from third-party SDKs (because the CompactStar Engine may be used in very small embedded compilers like the [Mobile C Compiler](https://apps.apple.com/us/app/mobile-c-c-c-compiler/id1090924591)), and because I was interested to learn how these animation systems were working.
<br/><br/>
<b>Note</b> that I also wrote several c++ demos, containing a standalone reader, for the following formats: [DirectX](https://github.com/Jeanmilost/Demos/tree/master/Visual%20Studio/OpenGL/X), [Filmbox](https://github.com/Jeanmilost/Demos/tree/master/Visual%20Studio/OpenGL/FBX) and [MakeHuman](https://github.com/Jeanmilost/MakeHuman).

# Basic concepts

A skeletal animation depends on 3 basic concepts: a skeleton, a vertex buffer, and the weights which are linking the skeleton and the vertex buffer together.

## The skeleton
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/Skeleton.png" align="left"/>
A skeleton is a hierarchy of bones. In this context, what is named a bone is simply a 4x4 matrix, which contains a local transformation to apply to a group of vertices in the vertex buffer. When a transformation should be applied, a final matrix is calculated, based on the current bone, its hierarchy, and a special matrix called the invert bind matrix, which should be used to put the bone in the local weight space.
<br/><br/>
All the model animations are performed through the skeleton. Commonly the animation data contain the state of each bone linked to a time key. This is why skeletal animations allow a great flexibility, once implemented, because create a new animation and rig it to the skeleton is a very easy task, and requires much less resources than a <a href="https://github.com/Jeanmilost/CompactStar/wiki/Frame-animation">frame animation</a>.
<br/><br/>
A such animation may also be interpolated, in this case, it's enough to mix the matrices of the 2 closest time keys to get the intermediate one.
<br/><br/>

## The vertex buffer
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/T-Pose.png" align="left"/>
The vertex buffer is the vertex list representing the model geometry.
<br/><br/>
<br/><br/>
<br/><br/>
<br/><br/>

## The weights
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/BonesAndWeights.png" align="left"/>
<br/><br/>
<br/><br/>
<br/><br/>
<br/><br/>
<br/><br/>
<br/><br/>

Work in progress...