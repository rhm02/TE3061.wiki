### Bienvenido al TE3061 wiki!
Para poder instalar OpenMP en macOS Catalina, se necesita tener instalado Homebrew. Homebrew es un gestor de paquetería que simplifica la instalación y gestión de programas para los sistemas operativos macOS y Linux. Para instalar Homebrew se necesita abrir una nueva ventana de terminal y copiar el siguiente código: 

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

La línea de código anterior va a ir mostrando paso a paso el proceso de instalación, de igual forma irá notificando qué es lo que se estará haciendo y siempre esperará una confirmación del usuario en cada paso para poder seguir con todo el proceso de instalación.

Con Homebrew instalado, se necesita abrir una nueva ventana de terminal y copiar el siguiente código:

`brew install libomp`

La línea de código anterior va a instalar la librería de OpenMP de una manera sencilla, de hecho, agregando esa línea de código instalará todos los archivos que sean necesarios para poder utilizar OpenMP.
Si por alguna razón ya no queremos la librería de OpenMP en el sistema operativo, se puede copar el siguiente código:

`brew unlink libomp`

Y lo que hará es eliminar todos los archivos de OpenMP que hayan sido instalados mediante Homebrew.

Una vez instalado OpenMP en el sistema operativo, ya se puede hacer uso de la librería para compilar cualquier código que haga uso de la misma mediante el siguiente código:

`clang -Xpreprocessor -fopenmp -lomp file.c -o xxx`

En la línea de código anterior es necesario cambiar el nombre de _file.c_ por el nombre de tu programa junto con la extensión apropiada y _xxx_ es el nombre que se le dará al archivo para poder observar la salida.

Para poder observar la salida del programa es mediante la siguiente línea de código:

`./xxx`

Lo que hace la línea de código anterior es correr el programa cambiando _xxx_ por el nombre que hayas puesto cuando se compiló el programa.

Con la librería de OpenMP instalada, ya se puede comenzar a hacer el programa de multiplicación de matrices:
[Multiplicación de matrices](https://github.com/rhm02/TE3061/wiki/Multiplicación-de-matrices)