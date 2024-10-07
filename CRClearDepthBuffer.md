## void CRClearDepthBuffer(void)

## Parameters

---

## Example

```C
#include <cr.h>

int main(void)
{
    while(windowOpen)
    {
        CRClearDepthBuffer(); // Needs to be called before or after the scene gets/was rendered
    }
    return 0;
}
```