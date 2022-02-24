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
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/Skeleton.png" align="left"/>A skeleton is a hierarchy of bones. In this context, what is named a bone is simply a 4x4 matrix, which contains a local transformation to apply to a group of vertices in the vertex buffer. When a transformation should be applied, a final matrix is calculated, based on the current bone, its hierarchy, and a special matrix called the bind pose matrix, which should be used to put the bone in the local weight space.

All the model animations are performed through the skeleton. Commonly the animation data contain the state of each bone linked to a time key. This is why skeletal animations allow a great flexibility, once implemented, because create a new animation and rig it to the skeleton is a very easy task, and requires much less resources than a [frame animation](https://github.com/Jeanmilost/CompactStar/wiki/Frame-animation).

A such animation may also be interpolated, in this case, it's enough to mix the matrices of the 2 closest time keys to get the intermediate one.

## The vertex buffer
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/T-Pose.png" align="left"/>The vertex buffer contains the model geometry. It is represented in a default pose, commonly a so called T-Pose.

The content of the vertex buffer itself depends on the model format, each file type provides its own standard. Normally the skeleton and the weights are applied only to the vertices, the other values aren't modified.

As for the frame animations and their [interpolations](https://github.com/Jeanmilost/CompactStar/wiki/Frame-animation#about-the-interpolation), a good 3d engine should apply the mathematics relatives to the skeletal animation on the GPU side, in other words in a Shader program. However the CompactStar Engine applies these calculation on the CPU side, because this code is first of all experimental (i.e. targeted to learn something), and I wanted to keep it as simple and understandable as possible.

Although I will not further develop this last point, there are several documents available on the web about how to implement a such Shader program, like [this one](https://www.khronos.org/opengl/wiki/Skeletal_Animation), [this one](https://wickedengine.net/2017/09/09/skinning-in-compute-shader/), or [this one](http://voxels.blogspot.com/2014/03/skinned-skeletal-animation-tutorial.html).

## The weights
<img src="https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/BonesAndWeights.png" align="left"/>The weights are a kind of relation between the bones and the vertices. They may be described as the force of influence that a bone has on a vertex. The higher the weight value, the more the vertex is influenced by the bone. I represented a such relation in blue on the left image.

A bone may own several weights, and a vertex may have several weights influencing it.

The weights are also commonly associated with a special matrix called the bind pose matrix. It is used to transform the position, orientation and scale of a bone relative to its parent bone or relative to the model space.

Here is a [document](https://digitalrune.github.io/DigitalRune-Documentation/html/47e63a0f-e347-43fa-802e-bff707e804b6.htm) describing the concepts associated to the skeletal animation, and their descriptions. Also this other [document](https://veeenu.github.io/blog/implementing-skeletal-animation/) describes in details the basis to implement a skeletal animation.

# How the skeletal animations are implemented in CompactStar
The CompactStar Engine contains a very basic reader for the DirectX (.x) and the Collada (.dae) model formats. I'll not describe in details how these formats are built, but their source code is contained in the [CSR_X.c](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_X.c) and the [CSR_X.h](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_X.h) files for the DirectX format, and the [CSR_Collada.c](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_Collada.c) and [CSR_Collada.h](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_Collada.h) for the Collada format. As for the Quake model format, these readers populate a data structure which may be interpreted and rendered by the engine.

These data structures also contain some common structures, which are implemented in the [CSR_Model.c](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_Model.c) and the [CSR_Model.h](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_Model.h) files.

## The DirectX model
Take a look to the `CSR_X` structure:
```c
/**
* DirectX (.x) model
*@note Each mesh is connected to its own weights count and skeleton, sorted in the same order in each list
*/
typedef struct
{
    CSR_Mesh*               m_pMesh;               // meshes composing the model
    size_t                  m_MeshCount;           // mesh item count
    CSR_Skin_Weights_Group* m_pMeshWeights;        // mesh skin weights, in the same order as meshes
    size_t                  m_MeshWeightsCount;    // mesh skin weights item count
    CSR_Bone_Mesh_Binding*  m_pMeshToBoneDict;     // mesh to bone dictionary
    size_t                  m_MeshToBoneDictCount; // mesh to bone dictionary item count
    CSR_Bone*               m_pSkeleton;           // model skeleton
    CSR_AnimationSet_Bone*  m_pAnimationSet;       // set of animations to apply to bones
    size_t                  m_AnimationSetCount;   // animation set count
    int                     m_MeshOnly;            // if activated, only the mesh will be drawn. All other data will be ignored
    int                     m_PoseOnly;            // if activated, the model will take the default pose but will not be animated
} CSR_X;
```

The `m_pMesh` member contains a collection of geometries, which represent the model in its default position, and the associated `m_MeshCount` contains the number of items in the collection. The `m_pMeshWeights` member is the collection of weights associated to each mesh in the `m_pMesh` member, and the associated `m_MeshWeightsCount` contains the number of items in the collection, which should be equal to the `m_MeshCount` member. The `m_pMeshToBoneDict` member is a collection containing a dictionary of binding between a mesh and its associated bones, and the associated `m_MeshToBoneDictCount` contains the number of items in the collection.

The `m_pSkeleton` member is a binary tree containing the skeleton itself. Each node in the tree is a bone.

The `m_pAnimationSet` member contains a collection of matrices to apply to the bones in order to animate them, associated with time keys, and the associated `m_AnimationSetCount` contains the number of items in the collection.

And finally, the `m_MeshOnly` and `m_PoseOnly` indicate whether the reader should read only the geometry or the default pose, including the skeleton, but without the animations.

## The Collada model
Take a look to the `CSR_Collada` structure:
```c
/**
* Collada (.dae) model
*/
typedef struct
{
    CSR_Mesh*               m_pMesh;               // meshes composing the model
    size_t                  m_MeshCount;           // mesh item count
    CSR_Skin_Weights_Group* m_pMeshWeights;        // mesh skin weights, in the same order as meshes
    size_t                  m_MeshWeightsCount;    // mesh skin weights item count
    CSR_Bone_Mesh_Binding*  m_pMeshToBoneDict;     // mesh to bone dictionary
    size_t                  m_MeshToBoneDictCount; // mesh to bone dictionary item count
    CSR_Skeleton*           m_pSkeletons;          // model skeletons
    size_t                  m_SkeletonCount;       // skeleton count
    CSR_AnimationSet_Bone*  m_pAnimationSet;       // set of animations to apply to bones
    size_t                  m_AnimationSetCount;   // animation set count
    int                     m_MeshOnly;            // if activated, only the mesh will be drawn. All other data will be ignored
    int                     m_PoseOnly;            // if activated, the model will take the default pose but will not be animated
} CSR_Collada;
```

The `m_pMesh` member contains a collection of geometries, which represent the model in its default position, and the associated `m_MeshCount` contains the number of items in the collection. The `m_pMeshWeights` member is the collection of weights associated to each mesh in the `m_pMesh` member, and the associated `m_MeshWeightsCount` contains the number of items in the collection, which should be equal to the `m_MeshCount` member. The `m_pMeshToBoneDict` member is a collection containing a dictionary of binding between a mesh and its associated bones, and the associated `m_MeshToBoneDictCount` contains the number of items in the collection.

The `m_pSkeleton` member is a binary tree containing the skeleton itself. Each node in the tree is a bone.

The `m_pAnimationSet` member contains a collection of matrices to apply to the bones in order to animate them, associated with time keys, and the associated `m_AnimationSetCount` contains the number of items in the collection.

And finally, the `m_MeshOnly` and `m_PoseOnly` indicate whether the reader should read only the geometry or the default pose, including the skeleton, but without the animations.

## The common structures

Work in progress...