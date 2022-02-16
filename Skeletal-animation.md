# Introduction

<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/RiggedModel.png" align="left"/>
A skeletal animation, also called rigging, is a technique consisting to animate a model by linking a skeleton, which is in fact a matrix hierarchy (in this context a matrix is named a bone), to a vertex buffer. Basically a such animation contains 3 important concepts: A <b>skeleton</b>, <b>weights</b> and a <b>vertex buffer</b>.
<br/><br/>
Initially the skeletal animations started to be implemented with the second generation of 3d engines. One of the first game supporting a such technique was <a href="https://en.wikipedia.org/wiki/Half-Life_(video_game)">Half Life</a>, indeed the <a href="https://en.wikipedia.org/wiki/GoldSrc">GoldSrc engine</a> was a highly modified version of the Quake I and Quake II engines, in which several important improvements were added, among others the facial and skeletal animations for the models.
<br/><br/>
Today a huge number of popular model files include a rigging system, it's the case among others for the <a href="https://www.autodesk.com/products/fbx/overview">Autodesk Filmbox</a> (.fbx) format, the <a href="http://www.opencollada.org/">Collada</a> (.dae), the <a href="https://www.microsoft.com/en-us/download/details.aspx?id=6812">DirectX</a> (.x), and so on. Many of these file formats provide their own SDKs.

# The skeleton

A skeleton is a hierarchy of bones. A bone itself is simply a matrix, which contains a local transformation to apply to a group of vertices in the vertex buffer.

Work in progress...