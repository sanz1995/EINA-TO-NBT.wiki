Esta aplicación sólo se ha probado sobre máquinas linux.

### Pre-requisitos

Para ejecutar la aplicación en una máquina linux, es necesario:

*  mono

### Instalación

Para instalar la aplicación deben instalarse primero la librería de Substrate mediante:

    xbuild Substrate.csproj

Posteriormente hay que hacer lo mismo con la aplicación en sí:

    xbuild EINA_TO_NBT.csproj

El comando anterior dejará un ejecutable dentro de la carpeta bin.

### Ejecución

Para ejecutar la aplicación hay que ejecutar:

    mono bin/EINA_TO_NBT.exe src dest

Donde:

**src** = Ruta del fichero que describe el mundo a generar (con el formato de https://github.com/sanz1995/EINA-TO-VOXELS)

**dest** = Ruta en la que se guardaran los ficheros de salida. Estos ficheros pueden ser utilizados directamente desde Minecraft.