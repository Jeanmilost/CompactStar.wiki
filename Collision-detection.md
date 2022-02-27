# Introduction
In a 3d engine, the collision detection techniques are a very broad subject, which covers a range from the simple bounding box collisions to [Binary Space Partitioning (BSP) trees](https://en.wikipedia.org/wiki/Binary_space_partitioning), passing by the polygon intersection techniques.

As CompactStar is a tiny engine, I experienced some that were useful to me, but by far not all of them. 

However I'll expose below the common techniques I know and I implemented in the CompactStar source code.

# Bounding boxes
The bounding boxes are the simpler and faster way to evaluate a collision. The principle consists in enclosing a complex mesh in a mathematical shape, which encompasses approximately, but as much as possible, the shape of the mesh. The closer the shape is to the mesh, the more precise the detection will be.

Of course, a such test is not enough to resolve a complex collision detection system, however it's a very important technique, because due to its speed, it is commonly used as a preliminary test to determine if a further and more precise collision detection is required on the involved meshes.

The bounding box collision detection tests are often simple algorithms to apply, so I'll quickly expose below the most common I used in the CompactStar engine.

## Box-box collision
The box-box collision is simply an extension of the rectangle to rectangle algorithm, but including the 3rd dimension. It consists to calculate if the space of the first box intersects the space of the second.

```c
return !(pBox1->m_Min.m_X <= pBox2->m_Max.m_X &&
         pBox1->m_Max.m_X >= pBox2->m_Min.m_X &&
         pBox1->m_Min.m_Y <= pBox2->m_Max.m_Y &&
         pBox1->m_Max.m_Y >= pBox2->m_Min.m_Y &&
         pBox1->m_Min.m_Z <= pBox2->m_Max.m_Z &&
         pBox1->m_Max.m_Z >= pBox2->m_Min.m_Z);
```

## Sphere-sphere collision
The sphere-sphere collision is the simplest algorithm of all. It simply enough to calculate the distance between the 2 sphere centers. If this distance is lower than the sum of the both sphere radius, then the spheres are in collision.

```c
CSR_Vector3 dist;
float       length;

// get the figures to check
const CSR_Sphere* pSphere1 = (CSR_Sphere*)pFirst;
const CSR_Sphere* pSphere2 = (CSR_Sphere*)pSecond;

// calculate the distance between the both sphere centers
dist.m_X = fabs(pSphere1->m_Center.m_X - pSphere2->m_Center.m_X);
dist.m_Y = fabs(pSphere1->m_Center.m_Y - pSphere2->m_Center.m_Y);
dist.m_Z = fabs(pSphere1->m_Center.m_Z - pSphere2->m_Center.m_Z);

// calculate the length between the both sphere centers
csrVec3Length(&dist, &length);

// the spheres are in collision if the length between their centers is lower than or equal to
// the sum of the both sphere radius
return (length <= (pSphere1->m_Radius + pSphere2->m_Radius));
```

# Polygon intersection
![Ray polygon collision](https://github.com/Jeanmilost/CompactStar/blob/master/Common/Images/Wiki/3DColPolyRay.svg)

Work in progress...