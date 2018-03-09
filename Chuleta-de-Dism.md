Contenido:
* [Capturar la partición de Windows](#capturar-la-partición-de-windows)
* [Recursos](#recursos)

***
# Capturar la partición de Windows
Crea una imagen de C:\ con todos sus archivos y subdirectorios en formato WIM y la guarda en D:\ con el nombre de archivo Windows10.wim.
```Batchfile
Dism /Capture-Image /ImageFile:"D:\Windows10.wim" /CaptureDir:C:\ /Name:Windows_10
```

# Recursos
## Microsoft MSDN
* [DISM: administración y mantenimiento de imágenes de implementación](https://msdn.microsoft.com/es-es/library/windows/hardware/dn898558(v=vs.85).aspx)