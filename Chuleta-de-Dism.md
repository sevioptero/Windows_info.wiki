Contenido:
* [Capturar la partición de Windows](#capturar-la-partición-de-windows-en-formato-wim)
* [Aplicar una imagen en formato WIM a una partición](#aplicar-una-imagen-en-formato-wim-a-una-partición)
* [Capturar una unidad en formato FFU](#capturar-una-unidad-en-formato-ffu)
* [Aplicar una imagen en formato FFU a una unidad](#aplicar-una-imagen-en-formato-ffu-a-una-unidad)
* [Exportar a un archivo la definición de las asociaciones de archivo por defecto](#exportar-a-un-archivo-la-definición-de-las-asociaciones-de-archivo-por-defecto)
* [Importar desde un archivo la definición de las asociaciones de archivo por defecto](#importar-desde-un-archivo-la-definición-de-las-asociaciones-de-archivo-por-defecto)
* [Desinstalar una actualización](#desinstalar-una-actualización)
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
# Capturar una unidad en formato FFU
Captura la unidad 0, con todas sus particiones, en el archivo de imagen Windows10.ffu.
Para saber el número de disco, en Diskpart, usamos la orden list disk.
```Batchfile
Dism /Capture-ffu /Imagefile=W:\Windows10.ffu /Capturedrive=\\.\PhysicalDrive0 /name:Windows10 /description:”Windows 10 FFU”
```
# Aplicar una imagen en formato FFU a una unidad
Aplica una imagen FFU a una unidad de disco duro. Este debe ser de tamaño igual o mayor que el de la unidad original.
```Batchfile
Dism /Apply-ffu /ImageFile=W:\Windows10.ffu /ApplyDrive:\\.\PhysicalDrive0
```
# Exportar a un archivo la definición de las asociaciones de archivo por defecto
Tras establecer manualmente las asociaciones de archivo que queremos (por ejemplo, que los archivos PDF se abran con Adobe Reader, etc.) exportamos a un archivo la definición de las asociaciones por defecto.
```Batchfile
Dism /Online /Export-DefaultAppAssociations:D:\AppAssoc.xml
```
# Importar desde un archivo la definición de las asociaciones de archivo por defecto
Cuando estemos preparando un master, podemos configurar la asociación de extensiones por defecto importando el archivo generado en el paso anterior.
```Batchfile
Dism /Online /Import-DefaultAppAssociations:D:\AppAssoc.xml
```

# Desinstalar una actualización
Iniciamos desde una ISO de Windows 10. Cuando aparece el programa de instalación pulsamos [Mayúsculas]+[F10] y se abre el Símbolo del sistema.
Listamos los paquetes instalados:
```dosbatch
dism.exe /Image:c: /Get-Packages /Format:table
```
Buscamos el paquete que queremos desinstalar y copiamos su nombre (columna Identidad del paquete).
Procedemos a desinstalar el paquete:
```dosbatch
dism.exe /Image:c: /Remove-Package /PackageName:Package_for_KB4589208~*
```
Tras reiniciar el paquete ya no estará instalado.


# Recursos
## Microsoft Docs
* [WIM vs. VHD vs. FFU: comparing image file formats](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/wim-vs-ffu-image-file-formats)
* [Capture and apply Windows Full Flash Update (FFU) images](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/deploy-windows-using-full-flash-update--ffu)
* [Capture and apply Windows, system, and recovery partitions](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/capture-and-apply-windows-system-and-recovery-partitions)
* [Windows 10 DISM Command-Line Options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/deployment-image-servicing-and-management--dism--command-line-options)
* [Windows Full Flash Update (FFU) images](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/deploy-windows-using-full-flash-update--ffu)
* [Export or Import Default Application Associations](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/export-or-import-default-application-associations)
* [DISM Reserved Storage Command-line Options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/dism-storage-reserve)


## MSDN
* [DISM: administración y mantenimiento de imágenes de implementación](https://msdn.microsoft.com/es-es/library/windows/hardware/dn898558(v=vs.85).aspx)

## Win10-guru
* [Windows FFU image – Faster capture & deployment](https://win10.guru/windows-ffu-image-faster-capture-deployment/)
* [USB install media with WIM file larger than 4GB](https://win10.guru/usb-install-media-with-larger-than-4gb-wim-file/)
* [Multiple Windows 10 versions and editions in one WIM file](https://win10.guru/multiple-windows-10-versions-and-editions-in-one-wim-file/)

## TenForums
* [DISM - Create Bootable ISO with Multiple Windows 10 Images](https://www.tenforums.com/tutorials/133098-dism-create-bootable-iso-multiple-windows-10-images.html)
* [DISM - Split install.wim file](https://www.tenforums.com/tutorials/103340-dism-split-install-wim-file.html)
* [DISM - Clone and Deploy using FFU Image](https://www.tenforums.com/tutorials/133132-dism-clone-deploy-using-ffu-image.html)

## Dism++
* [Dism++](https://www.chuyu.me/es/)