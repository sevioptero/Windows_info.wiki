Contenido:
* [Crear un pendrive para instalar Windows desde él](#crear-un-pendrive-para-instalar-windows-desde-él)
* [Reducir el tamaño de una partición/volumen](#reducir-el-tamaño-de-una-particiónvolumen)
* [Aumentar el tamaño de una partición/volumen](#aumentar-el-tamaño-de-una-particiónvolumen)
* [Convertir un disco duro MBR a GPT](#convertir-un-disco-duro-mbr-a-gpt)
* [Referencia](#referencia)

***

# Crear un pendrive para instalar Windows desde él
1. Iniciamos Diskpart
   ```batch
   Diskpart.exe
   ```
1. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos crear el medio de instalación. Para este ejemplo será el disco 1.
   ```
   list disk
   ```
1. Seleccionamos el disco 1.
   ```
   select disk 1
   ```
1. Eliminamos todas las particiones del disco.
   ```
   clean
   ```
1. Creamos una partición primaria.
   ```
   create partition primary
   ```
1. Activamos la partición.
   ```
   active
   ```
1. Formateamos la partición.
   ```
   format fs=fat32 quick label=Win10Pro
   ```
1. Asignamos una letra a la partición.
   ```
   assign
   ```
1. Salimos de diskpart
   ```
   exit
   ```
1. El último paso sería copiar los archivos de la ISO de Windows al pendrive.

# Reducir el tamaño de una partición/volumen
1. Iniciamos Diskpart
   ```batch
   Diskpart.exe
   ```
1. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos reducir el volumen. Para este ejemplo será el disco 1.
   ```
   list disk
   ```
1. Seleccionamos el disco 1.
   ```
   select disk 1
   ```
1. Muestra un listado de los volúmenes del sistema.
   ```
   list volume
   ```
1. Seleccionamos el volumen 1 (el que vamos a reducir).
   ```
   select volume 1
   ```
1. Averiguamos el número máximo de bytes en que se puede reducir el volumen.
   ```
   shrink querymax
   ```
1. Reducimos el volumen en 9000 MB
   ```
   shrink desired=9000
   ```
1. Salimos de Diskpart.
   ```
   exit
   ```

# Aumentar el tamaño de una partición/volumen
1. Iniciamos Diskpart
   ```
   Diskpart.exe
   ```
1. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos reducir el volumen. Para este ejemplo será el disco 1.
   ```
   list disk
   ```
1. Seleccionamos el disco 1.
   ```
   select disk 1
   ```
1. Muestra un listado de los volúmenes del sistema.
   ```
   list volume
   ```
1. Seleccionamos el volumen 1 (el que vamos a extender).
   ```
   select volume 1
   ```
1. Extendemos el volumen en 5000 MB. Si no se especifica *size* se extiende a todo el espacio disponible.
   ```
   extend size=5000
   ```
1. Salimos de Diskpart.
   ```
   exit
   ```

# Convertir un disco duro MBR a GPT
1. Iniciamos Diskpart
   ```batch
   diskpart.exe
   ```
1. Listamos los discos que hay instalados. Nos quedamos con el número del disco que queremos convertir. Para este ejemplo será el disco 1.
   ```
   list disk
   ```
1. Seleccionamos el disco 1.
   ```
   select disk 1
   ```
1. Convertirmos el disco
   ```
   convert gpt
   ```
1. Salimos
   ```
   exit
   ```

# Referencia
## Microsoft Docs:
* [DiskPart command-line options](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-vista/cc766465(v=ws.10))
* [Windows commands - Diskpart](https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/diskpart)
* [Diskpart Scripts and Examples](https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/diskpart-scripts-and-examples)
* [UEFI/GPT-based hard drive partitions](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions)
* [PARTITION_INFORMATION_GPT structure](https://docs.microsoft.com/es-es/windows/win32/api/winioctl/ns-winioctl-partition_information_gpt)
* [Sample: Configure BIOS/MBR-Based Hard Disk Partitions by Using Windows PE and DiskPart](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh825677(v=win.10))
* [Sample: Configure UEFI/GPT-Based Hard Drive Partitions by Using Windows PE and DiskPart](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh825686(v=win.10))

