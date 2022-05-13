# Oscdimg
La herramienta Oscdimg está incluida en Windows ADK.

* [Descarga e instalación del Windows ADK](https://docs.microsoft.com/es-es/windows-hardware/get-started/adk-install)

Se halla en el directorio `C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\Oscdimg`.

# Ejemplo de creación de una ISO con arranque múltiple para BIOS y UEFI para un Windows PE
```dosbatch
oscdimg.exe -m -h "-lEtiqueta_De_Volumen" -u2 -udfver102  -bootdata:2#p0,e,b"C:\BootFiles\etfsboot.com"#pEF,e,b"C:\BootFiles\efisys.bin" "C:\WinPE\Mount" "C:\WinPE\Output\New_WinPE.iso"
```
# Ejemplo de creación de una ISO con arranque múltiple para BIOS y UEFI para un Windows 10

```dosbatch
oscdimg.exe -m -h "-lCCCOMA_X64FRE_ES-ES_DV9" -u2 -udfver102  -bootdata:2#p0,e,b"C:\Win10\ISO\Boot\etfsboot.com"#pEF,e,b"C:\Win10\ISO\efi\microsoft\Boot\efisys.bin" "C:\Win10\ISO" "C:\Win10\New_Win10.iso"
```

## Explicación de parámetros

| Parámetro                     | Descripción                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| -m                            | Ignora el límite de tamaño máximo de una imagen.             |
| -h                            | Incluye archivos y directorios ocultos en la ruta de origen de la imagen. |
| -l                            | Especifica la etiqueta del volumen. No se deben usar espacios. <br />Ejemplo: -lEtiqueta_De_Volumen |
| -u2                           | Produce una imagen que contiene solo el sistema de archivos UDF. |
| -udfver102                    | Especifica sistema de archivos UDF versión 1.02              |
| -bootdata                     | Especifica una imagen de arranque múltiple, seguida del número de entradas de arranque. No se deben usar espacios.<br />Ejemplo: <br />-bootdata:2#p0,e,b"C:\BootFiles\etfsboot.com"#pEF,e,b"C:\BootFiles\efisys.bin"<br />El primer 2 indica el número de entradas que siguen a continuación. |
| C:\WinPE\Mount                | Directorio con los archivos a copiar en la imagen ISO.       |
| C:\WinPE\Output\New_WinPE.iso | Ruta completa al archivo ISO que se va a generar.            |

# Crear un backup de una memoria USB en una imagen ISO
```dosbatch
oscdimg -m "-lMemoria_USB" -u2 -udfver102 E:\ D:\Memoria_USB_Bak.iso
```
## Explicación de parámetros

| Parámetro                     | Descripción                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| -m                            | Ignora el límite de tamaño máximo de una imagen.             |
| -l                            | Especifica la etiqueta del volumen. No se deben usar espacios. <br />Ejemplo: -lEtiqueta_De_Volumen |
| -u2                           | Produce una imagen que contiene solo el sistema de archivos UDF. |
| -udfver102                    | Especifica sistema de archivos UDF versión 1.02              |
| E:\                | Directorio con los archivos a copiar en la imagen ISO.       |
| D:\Memoria_USB_Bak.iso | Ruta completa al archivo ISO que se va a generar.            |

# Referencia
## Microsoft Docs
* [Oscdimg Command-Line Options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/oscdimg-command-line-options)