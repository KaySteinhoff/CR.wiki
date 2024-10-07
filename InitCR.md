## <a href="https://github.com/KaySteinhoff/CR/wiki/bool">bool</a> InitCR (unsigned int width,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;unsigned int height,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<a href="https://github.com/KaySteinhoff/CR/wiki/CR_RENDER_BUFFER_TYPE">CR_RENDER_BUFFER_TYPE</a> bufferType,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;float fov,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;float nearPlane,<br>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;float farPlane)

## Parameters

### width

The width of the rendered image(the viewport if you will) as an integer. unsigned to prevent negative values.

### heigth

The height of the rendered image(the viewport if you will) as an integer. unsigned to prevent negative values.

### bufferType

A enum value from the <a href="https://github.com/KaySteinhoff/CR/wiki/CR_RENDER_BUFFER_TYPE">CR_RENDER_BUFFER_TYPE</a> enum to indicate the bit depth of the render target (24 or 32 bit)

### fov

The field of view in degrees. Used to create the projection matrix.

### nearPlane

The near plane(the closest point to the camera for a vertex), normally set to a value near or below 0.1.

### farPlane

The furthest point a vertex can be from the camera and still be rendered. Normally set to 1000 or above.

## Example

```C
#include <stdio.h>
#include <cr.h>

int main(void)
{
    if(!InitCR(800, 600, CR_RGBA, 90, 0.1, 1000))
    {
        printf("Failed to initialize cr!\n");
        return -1;
    }
    return 0;
}
```