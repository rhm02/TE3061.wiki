### Cosas en común para los dos métodos
Las librerías que se van a usar para implementar los dos métodos son las siguientes:
```c
#include <stdio.h>
#include <omp.h>
```
Se utiliza la siguiente parte del código para definir el número de threads que se van a usar gracias a la librería de OpenMP
```c
#define NUM_THREADS 10
```
En la línea de código de MatrixFile se abre o se crea el archivo "mulmetodo.txt", se hace uso del número entero "n" con valor de 5 con el que se va a llenar la de 5x5.
Se declaran las matrices de tipo flotante mat[n][n] y c[n][n].
Las variables t1, t2 y tiempo se crean de tipo doble para poder medir el tiempo que cada método toma en hacer el cálculo de la multiplicación de matrices.
La línea de código número 7 se puede utilizar gracias a la librería de OpenMP y sirve para poder medir el tiempo inicial de medida.
```c
FILE* MatrixFile;
MatrixFile = fopen("mulmetodo.txt","w");
int n=5;
float mat[n][n];
float c[n][n];
double t1,t2,tiempo;
t1 = omp_get_wtime();
```

En la siguiente parte del código se llena la matriz de nxn
```c
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
      mat[i][j] = j;
    }
}
```

### Método unrolled
```c
for (int i = 0; i < n; i+=2) {
    for (int j = 0; j < n; j++) {
      c[i][j]=0;
      for (int k = 0; k < n; k++){
      	c[i][j] = c[i][j] + mat[i][k]*mat[k][j];
      }
    }
    for (int j = 0; j < n; j++) {
      c[i+1][j]=0;
      for (int k = 0; k < n; k++){
      	c[i+1][j] = c[i+1][j] + mat[i+1][k]*mat[k][j];
      }
    }
}
```

### Método unrolled y jammed

En la siguiente parte del código se aplica el método de **unrolled and jammed**
```c
for (int i = 0; i < n; i+=2) {
    for (int j = 0; j < n; j++) {
      c[i][j]=0;
      c[i+1][j]=0;
      for (int k = 0; k < n; k++){
      	c[i][j] = c[i][j] + mat[i][k]*mat[k][j];
      	c[i+1][j] = c[i+1][j] + mat[i+1][k]*mat[k][j];
      }
    }
}
```
Después de usar el método que se prefiera, se procede a las siguientes líneas del código:
```c
t2 = omp_get_wtime();
tiempo = t2-t1;
printf("Tomo: %lf segundos\n", tiempo);

for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
    	fprintf(MatrixFile, "%f\t", c[i][j]);
    }
}
fclose(MatrixFile);
```
La primer línea del código, en donde se utiliza la variable t2, es necesaria para poder calcular el tiempo total que tardó el método en rellenar la matriz y en hacer la multiplicación.
El ciclo for de la línea 5 y línea 6 sirven para llenar la matriz resultante y con el `fprintf(MatrixFile, "%f\t", c[i][j]);` se escribe en el archivo txt al que se hizo referencia al principio del código.
La última línea de código cierra el archivo txt que haya sido creado o abierto al inicio del código.

### Bonus
Las siguientes líneas de código son para poder paralelizar el método de multiplicación de matrices normal, es decir, sin ningún método de los anteriores vistos:
```c
#pragma omp parallel
{
	#pragma omp for
	{
		for (int i = 0; i < n; i++) {
		    for (int j = 0; j < n; j++) {
		      	c[i][j]=0;
			for (int k = 0; k < n; k++){
		      	     c[i][j] = c[i][j] + mat[i][k]*mat[k][j];
		        }
		    }
		}
	}
}
```
La ventaja de poder paralelizar cualquier código es la rapidez con la que se ejecuta el código, normalmente, el tiempo se ve reflejado siempre y cuando el código realmente demande bastantes recursos de la computadora.
En este caso, para la multiplicación de dos matrices de nxn, tendría que ser una n lo suficientemente grande para poder observar ese tiempo menor.

A continuación se muestran los tiempos de cada código para una matriz de n = 1000

Método unrolled and jammed: 5.281011 segundos

Método unrolled: 6.076497 segundos

Paralelizado: 2.769223 segundos


[Transformación de una imagen a color en escala de grises](https://github.com/rhm02/TE3061/wiki/Transformación-de-una-imagen-a-color-en-escala-de-grises)