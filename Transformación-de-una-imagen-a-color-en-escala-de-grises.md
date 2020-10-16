### Cosas en común
Las librerías que se van a usar para implementar los dos métodos son las siguientes:
```c
#include <stdio.h>
#include <stdlib.h>
#include "omp.h"
```
Se utiliza la siguiente parte del código para definir el número de threads que se van a usar gracias a la librería de OpenMP
```c
#define NUM_THREADS 100
```

```c
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");
outputImage = fopen("img2_dd.bmp","wb");
unsigned char r, g, b, pixel;
for(int i=0; i<54; i++) {
   fputc(fgetc(image), outputImage);
}
```

### Sin usar MALLOC
```c
#pragma omp for
for(int i = 0; i < 927361; i++){
	b = fgetc(image);
	g = fgetc(image);
	r = fgetc(image);
	i++;
	pixel = 0.21*r + 0.72*g + 0.07*b;
	fputc(pixel, outputImage);
	fputc(pixel, outputImage);
	fputc(pixel, outputImage);
}
```

### Usando MALLOC
```c
unsigned char* color;
unsigned char* gris;

color = (unsigned char*)malloc(927361*3*sizeof(unsigned char));
gris = (unsigned char*)malloc(927361*3*sizeof(unsigned char));

for(int i = 0; i < 927361*3; i+=3){
        *(color + i) = fgetc(image);
	*(color + i+1) = fgetc(image);
	*(color + i+2) = fgetc(image);
}    
#pragma omp for
	for(int i = 54; i < 927361*3; i+=3){
                r = *(color + i);
		g = *(color + i+1);
		b = *(color + i+2);
		unsigned char pixel = 0.21*r + 0.72*g + 0.07*b;
		*(gris+i) = pixel;
		*(gris+i+1) = pixel;
		*(gris+i+2) = pixel;
	}
    for (int i = 54; i < 927361*3; i++)
    {
    	fputc(*(gris+i), outputImage);
    }
    free(color);
    free(gris);
```

Después de usar o no MALLOC, al final del código van las siguientes líneas de código:
```c
fclose(image);
fclose(outputImage);
return 0;
```

### Resultados
Imagen original que será procesada 
![Imagen original](https://github.com/rhm02/TE3061/blob/master/sample.bmp)

Imagen procesada utilizando malloc
![Procesamiento de imagen utilizando malloc](https://github.com/rhm02/TE3061/blob/master/img2_dd.bmp)

Imagen procesada sin utilizar malloc
![](https://github.com/rhm02/TE3061/blob/master/img3_dd.bmp)

Como se puede notar, las dos imágenes procesadas son iguales. Esto es porque los dos procedimientos funcionan correctamente y los threads no tienen problemas de sincronización, por lo que la imagen se ve bien. Si los threads llegaran a tener problemas de sincronización, cada hilo agarraría pixeles sin estar acomodados y la imagen resultante sería algo similar a:

![](https://github.com/rhm02/TE3061/blob/master/img4_dd.bmp)

Lo que sucede en la imagen anterior es que cada hilo va agarrando pixeles de la imagen original y los va transformando a escala de grises pero sin tomarle importancia al orden necesario que requiere, para evitar esas líneas y que la imagen se esté distorsionando.