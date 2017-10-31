Contenido:
* [Crear un pendrive para instalar Windows desde él](#crear-un-pendrive-para-instalar-windows-desde-él)
* [Reducir el tamaño de una partición/volumen](#reducir-el-tamaño-de-una-particiónvolumen)
* [Aumentar el tamaño de una partición/volumen](#aumentar-el-tamaño-de-una-particiónvolumen)
* [Referencia](#referencia)

***

## Crear un pendrive para instalar Windows desde él
1. Iniciamos Diskpart
```
Diskpart.exe
```
2. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos crear el medio de instalación. Para este ejemplo será el disco 1.
```
list disk
```
3. Seleccionamos el disco 1.
```
select disk 1
```
4. Eliminamos todas las particiones del disco.
```
clean
```
5. Creamos una partición primaria.
```
create partition primary
```
6. Activamos la partición.
```
active
```
7. Formateamos la partición.
```
format fs=fat32 quick label=Win10Pro
```
8. Asignamos una letra a la partición.
```
assign
```
9. Salimos de diskpart
```
exit
```
El último paso sería copiar los archivos de la ISO de Windows al pendrive.

## Reducir el tamaño de una partición/volumen
1. Iniciamos Diskpart
```
Diskpart.exe
```
2. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos reducir el volumen. Para este ejemplo será el disco 1.
```
list disk
```
3. Seleccionamos el disco 1.
```
select disk 1
```
4. Muestra un listado de los volúmenes del sistema.
```
list volume
```
5. Seleccionamos el volumen 1 (el que vamos a reducir).
```
select volume 1
```
6. Averiguamos el número máximo de bytes en que se puede reducir el volumen.
```
shrink querymax
```
7. Reducimos el volumen en 9000 MB
```
shrink desired=9000
```
8. Salimos de Diskpart.
```
exit
```

## Aumentar el tamaño de una partición/volumen
1. Iniciamos Diskpart
```
Diskpart.exe
```
2. Listamos los discos que hay instalados. Nos quedamos con el número del disco en el que queremos reducir el volumen. Para este ejemplo será el disco 1.
```
list disk
```
3. Seleccionamos el disco 1.
```
select disk 1
```
4. Muestra un listado de los volúmenes del sistema.
```
list volume
```
5. Seleccionamos el volumen 1 (el que vamos a extender).
```
select volume 1
```
6. Extendemos el volumen en 5000 MB. Si no se especifica *size* se extiende a todo el espacio disponible.
```
extend size=5000
```
7. Salimos de Diskpart.
```
exit
```

## Referencia
### Microsoft TechNet:
* [Opciones de línea de comandos de DiskPart](https://technet.microsoft.com/es-es/library/cc766465(v=ws.10).aspx)
### Microsoft Docs:
* [Diskpart Scripts and Examples](https://docs.microsoft.com/es-es/windows-server/administration/windows-commands/diskpart-scripts-and-examples)

