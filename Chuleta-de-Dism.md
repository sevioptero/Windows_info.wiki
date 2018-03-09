Contenido:
* [Capturar la partición de Windows](#capturar-la-partición-de-windows-en-formato-wim)
* [Aplicar una imagen en formato WIM a una partición](aplicar-una-imagen-en-formato-wim-a-una-partición)
* [Recursos](#recursos)

***

# Capturar la partición de Windows en formato WIM
Captura una imagen de una unidad en un archivo .wim nuevo. Los directorios capturados incluyen todas las subcarpetas y los datos. No puedes capturar un directorio vacío. Un directorio debe contener como mínimo un archivo. La imagen se comprime con la máxima compresión (si no se indica esta opción se comprimirá con la compresión rápida).
```Batchfile
Dism /Capture-Image /ImageFile:"D:\Windows10.wim" /CaptureDir:C:\ /Name:Windows_10 /Compress:max
```
# Aplicar una imagen en formato WIM a una partición
Aplica una imagen de Windows (.WIM) a una partición.
Asumimos que la imagen está en R:\.
```Batchfile
Dism /Apply-Image /ImageFile:R:\Windows10.wim /Index:1 /ApplyDir:C:\
```
Una vez aplicada debemos configurarla para que pueda iniciar Windows desde ella.
```Batchfile
bcdboot.exe C:\Windows
```

# Recursos
## MSDN
* [DISM: administración y mantenimiento de imágenes de implementación](https://msdn.microsoft.com/es-es/library/windows/hardware/dn898558(v=vs.85).aspx)