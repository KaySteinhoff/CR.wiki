## uint32_t CRFRAGMENTPROC(int x,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; int y,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; float u,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; float v,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; float w)

## Parameters

### x

The current x coordinate on the render image(__!not the texture!__).

### y

The current y coordinate on the render image(__!not the texture!__).

### u

The current u value for the pixel.

### v

The current v value for the pixel.

### w

The current w value for the pixel.

## Example

```C
#include <cr.h>

size_t fragement(int x, int y, float u, float v, float w)
{
    /* This fragment "shader" makes the edges white(not a wireframe shader) */
    if(u < 0.025 || u > 0.975 || v < 0.025 || v > 0.975)
        return 0xffffffff;
    return 0xff000000;
}

int main(void)
{
    while(windowOpen)
    {
        /* Do stuff... */
        RenderMode(model, numVerts, RENDER_MODE_MESH, fragment); // Only this model is being rendered with this fragment shader, meaning you can use the same 3d model with different shaders
        /* Do more stuff... */
    }
}
```

