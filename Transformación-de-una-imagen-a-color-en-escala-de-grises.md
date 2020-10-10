### Cosas en común
Las librerías que se van a usar para implementar los dos métodos son las siguientes:
```c
#include <stdio.h>
#include <stdlib.h>
#include "omp.h"
```

```c
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");
outputImage = fopen("img2_dd.bmp","wb");
unsigned char r, g, b, pixel;
omp_set_num_threads(100);
for(int i=0; i<54; i++) {
   fputc(fgetc(image), outputImage);
}
```

### Sin usar MALLOC

### Usando MALLOC