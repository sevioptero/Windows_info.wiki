Contenido:
* [Capturar la partición de Windows](#capturar-la-partición-de-windows-en-formato-wim)
* [Recursos](#recursos)

***
# Capturar la partición de Windows en formato WIM
Captura una imagen de una unidad en un archivo .wim nuevo. Los directorios capturados incluyen todas las subcarpetas y los datos. No puedes capturar un directorio vacío. Un directorio debe contener como mínimo un archivo. La imagen se comprime con la máxima compresión (si no se indica esta opción se comprimirá con la compresión rápida).
```Batchfile
Dism /Capture-Image /ImageFile:"D:\Windows10.wim" /CaptureDir:C:\ /Name:Windows_10 /Compress:max
```

# Recursos
## MSDN
* [DISM: administración y mantenimiento de imágenes de implementación](https://msdn.microsoft.com/es-es/library/windows/hardware/dn898558(v=vs.85).aspx)