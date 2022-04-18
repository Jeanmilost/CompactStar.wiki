# The software rasterizer
The CompactStar engine contains a little and very basic software rasterizer, mainly based on the excellent [Rasterization: a pratical Implementation](https://www.scratchapixel.com/lessons/3d-basic-rendering/rasterization-practical-implementation) article, published on the [scratchapixel](https://www.scratchapixel.com/) website.

I also based my work on the [tinyrenderer](https://github.com/ssloy/tinyrenderer) project provided by [ssltoy](https://github.com/ssloy).

As the above articles will describe the rasterization process infinitely better than what I can do, I not pretend to detail how a raster works, I'll let you read the provided documentation instead, if you want. I'll instead explain how the raster is implemented in CompactStar.

First of all, you will find the software raster code in the [CSR_SoftwareRaster.c](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_SoftwareRaster.c) and [CSR_SoftwareRaster.h](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_SoftwareRaster.h) files.

## Basic overview
The software rasterizer provided in CompactStar is able to render a small 3D model, provided as input, in a RGB pixel buffer, provided as output. It supports the surface culling, and provides a z-buffer, as well as a very little external interaction on the Shader stage, through 2 callback functions.

## The start point
The rasterizer task starts when the `csrRasterDraw()` function is called. This function will iterate through all the polygons contained in the model (the so called "outer loop" in the above mentioned documentation), and will apply the rasterization on each polygon (the so called "inner loop").

## The transformation to the raster space
The next step consists of transforming the polygon vertices in the raster space, which is a 2D image. This task is performed in the below function:

```c
void csrRasterRasterizeVertex(const CSR_Vector3* pInVertex,
                              const CSR_Matrix4* pMatrix,
                              const CSR_Rect*    pScreenRect,
                                    float        zNear,
                                    float        imageWidth,
                                    float        imageHeight,
                                    CSR_Vector3* pOutVertex)
{
    CSR_Vector3 vertexCamera;
    CSR_Vector2 vertexScreen;
    CSR_Vector2 vertexNDC;
    float       subRightLeft;
    float       addRightLeft;
    float       subTopBottom;
    float       addTopBottom;

    // validate the input
    if (!pInVertex || !pMatrix || !pScreenRect || !pOutVertex)
        return;

    // transform the input vertex into the camera space
    csrMat4Transform(pMatrix, pInVertex, &vertexCamera);

    // transfrom the camera vertex to a point in the screen space
    vertexScreen.m_X = (zNear * vertexCamera.m_X) / -vertexCamera.m_Z;
    vertexScreen.m_Y = (zNear * vertexCamera.m_Y) / -vertexCamera.m_Z;

    subRightLeft = pScreenRect->m_Max.m_X - pScreenRect->m_Min.m_X;
    addRightLeft = pScreenRect->m_Max.m_X + pScreenRect->m_Min.m_X;
    subTopBottom = pScreenRect->m_Min.m_Y - pScreenRect->m_Max.m_Y;
    addTopBottom = pScreenRect->m_Min.m_Y + pScreenRect->m_Max.m_Y;

    // convert point from screen space to Normalized Device Coordinates (NDC) space (in range [-1, 1])
    vertexNDC.m_X = ((2.0f * vertexScreen.m_X) / subRightLeft) - (addRightLeft / subRightLeft);
    vertexNDC.m_Y = ((2.0f * vertexScreen.m_Y) / subTopBottom) - (addTopBottom / subTopBottom);

    // convert to raster space. NOTE in raster space y is down, so the direction is inverted
    pOutVertex->m_X = (vertexNDC.m_X + 1.0f) / 2.0f * imageWidth;
    pOutVertex->m_Y = (1.0f - vertexNDC.m_Y) / 2.0f * imageHeight;
    pOutVertex->m_Z = -vertexCamera.m_Z;
}
```

## The visibility test
Once rasterized, the polygon visibility is tested. 2 tests are performed:
- The vertex culling, to determine if the polygon should be rejected due to its orientation
- The bounding test, to determine if the polygon is out of the raster space

### The vertex culling
This test is performed in the `csrRasterDrawPolygon()` function. The main idea is to calculate the dot product between the camera direction and the polygon normal. Depending on the resulting angle and the type of culling to apply, the polygon will be kept or rejected. The code performing this task is the following:

```c
// check if the polygon is culled and determine the culling mode to use (0 = CW, 1 = CCW, 2 = both)
switch (cullingType)
{
    case CSR_CT_None:
        // both faces are accepted
        cullingType = 2;
        cullingMode = 0;
        break;

    case CSR_CT_Front:
    case CSR_CT_Back:
    {
        CSR_Plane   polygonPlane;
        CSR_Vector3 polygonNormal;
        CSR_Vector3 cullingNormal;
        float       cullingDot;

        // calculate the rasterized polygon plane
        csrPlaneFromPoints(&rasterPoly.m_Vertex[0],
                           &rasterPoly.m_Vertex[1],
                           &rasterPoly.m_Vertex[2],
                           &polygonPlane);

        // calculate the rasterized polygon surface normal
        polygonNormal.m_X = polygonPlane.m_A;
        polygonNormal.m_Y = polygonPlane.m_B;
        polygonNormal.m_Z = polygonPlane.m_C;

        // get the culling normal
        cullingNormal.m_X =  0.0f;
        cullingNormal.m_Y =  0.0f;
        cullingNormal.m_Z = -1.0f;

        // calculate the dot product between the culling and the polygon normal
        csrVec3Dot(&polygonNormal, &cullingNormal, &cullingDot);

        switch (cullingFace)
        {
            case CSR_CF_CW:
                // is polygon rejected?
                if (cullingDot <= 0.0f)
                    return 1;

                // apply a clockwise culling
                cullingMode = 0;
                break;

            case CSR_CF_CCW:
                // is polygon rejected?
                if (cullingDot >= 0.0f)
                    return 1;

                // apply a counter-clockwise culling
                cullingMode = 1;
                break;

            // error
            default:
                return 1;
        }

        break;
    }

    case CSR_CT_Both:
    default:
        // both faces are rejected
        return 1;
}
```

### The bounding test
This test is performed in the `csrRasterDrawPolygon()` function. It simply consists to calculate the polygon bounding box, and to use it to test if the polygon is still in the raster space after the rasterization. If the polygon is out of bounds, it is rejected. This is achieved by the following code:

```c
// calculate the polygon bounding rect
csrRasterFindMin(rasterPoly.m_Vertex[0].m_X, rasterPoly.m_Vertex[1].m_X, rasterPoly.m_Vertex[2].m_X, &xMin);
csrRasterFindMin(rasterPoly.m_Vertex[0].m_Y, rasterPoly.m_Vertex[1].m_Y, rasterPoly.m_Vertex[2].m_Y, &yMin);
csrRasterFindMax(rasterPoly.m_Vertex[0].m_X, rasterPoly.m_Vertex[1].m_X, rasterPoly.m_Vertex[2].m_X, &xMax);
csrRasterFindMax(rasterPoly.m_Vertex[0].m_Y, rasterPoly.m_Vertex[1].m_Y, rasterPoly.m_Vertex[2].m_Y, &yMax);

// is the polygon out of screen?
if (xMin > (float)(pFB->m_Width  - 1) || xMax < 0.0f ||
    yMin > (float)(pFB->m_Height - 1) || yMax < 0.0f)
    return 1;
```

Work in progress...