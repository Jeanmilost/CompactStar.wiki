# Software rasterizer
The CompactStar engine contains a little and very basic software rasterizer, mainly based on the excellent [Rasterization: a pratical Implementation](https://www.scratchapixel.com/lessons/3d-basic-rendering/rasterization-practical-implementation) article, published on the [scratchapixel](https://www.scratchapixel.com/) website.

I also based my work on the [tinyrenderer](https://github.com/ssloy/tinyrenderer) project provided by [ssltoy](https://github.com/ssloy).

As the above articles will describe the rasterization process infinitely better than what I can do, I not pretend to detail how a raster works, I'll let you read the provided documentation instead, if you want. I'll instead explain how the raster is implemented in CompactStar.

First of all, you will find the software raster code in the [CSR_SoftwareRaster.c](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_SoftwareRaster.c) and [CSR_SoftwareRaster.h](https://github.com/Jeanmilost/CompactStar/blob/master/SDK/CSR_SoftwareRaster.h) files.

## Basic overview
The software rasterizer provided in CompactStar is able to render a small 3D scene, provided as input, in a RGB pixel buffer, provided as output. It supports the surface culling, and provides a z-buffer, as well as a very little external interaction on the Shader stage, through 2 callback functions.

Work in progress...