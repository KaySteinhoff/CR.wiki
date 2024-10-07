## unsigned char *RenderModel(<a href="https://github.com/KaySteinhoff/CR/wiki/vertex">vertex</a> *model,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;size_t vertexCount,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<a href="https://github.com/KaySteinhoff/CR/wiki/crTransform">crTransform</a> transform,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<a href="https://github.com/KaySteinhoff/CR/wiki/CR_RenderMode">CR_RenderMode</a> renderMode)

## Parameters

### model

A pointer to the verticies of the model that is to be rendered. To know how to define a <a href="https://github.com/KaySteinhoff/CR/wiki/vertex">vertex</a> please visit their documentation page.

### vertexCount

The number of verticies in the passed pointer. If it is less than the actual number of vertices, triangles will be missing. If this number is greater than the actual number of verticies, your program will probably crash.

### transform

The current transformation of the model. This includes position, rotation and scalation, all in world space.

### renderMode

The mode to be used when rendering. Used to support both RENDER_MODE_MESH and RENDER_MODE_TRIANGLE_STRIP but RENDER_MODE_TRIANGLE_STRIP was broken with the introduction of calculated normals. (Working on getting it going again) 