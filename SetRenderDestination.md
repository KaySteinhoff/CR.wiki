## void SetRenderDestination( unsigned char *dest )

## Parameters

### dest

A pointer to the data of the image. The image has to have the same bit depth as defined in <a href="https://github.com/KaySteinhoff/CR/wiki/InitCR">InitCR</a>(CR_RGB 24 bit depth CR_RGBA 32 bit).<br>

## Example

```C
#include <cr.h>

int main(void)
{
    unsigned char *imageDest[32*32*4] = { 0 }; // We create a 32x32 image with a bit depth of 32 bits(CR_RGBA)

    /* Initalize CR, create the image */
    SetRenderDestination(imageDest);

    /* Render loop... */

    return 0;
}
```