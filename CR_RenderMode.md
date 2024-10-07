## CR_RenderMode

```C
typedef enum
{
    RENDER_MODE_MESH,
    RENDER_MODE_TRIANGLE_STRIP
}CR_RenderMode;
```

## Explanation

Defines how the vertices of the passed model are to be used. When redering using RENDER_MODE_MESH cr walks through the model in steps of 3, treating the current three verticies as one triangle.

When using RENDER_MODE_TRIANGLE_STRIP cr grabs the first two verticies and moves a "window" over the model pointer incrementing the "window" start by one each time.

```
// RENDER_MODE_TRIANGLE_STRIP
1. [v1, v2, v3, v4]
    ^       ^
2. [v1, v2, v3, v4]
        ^       ^

// RENDER_MODE_MESH
1. [v1, v2, v3, v4, v5, v6]
    ^       ^
2. [v1, v2, v3, v4, v5, v6]
                ^       ^
```