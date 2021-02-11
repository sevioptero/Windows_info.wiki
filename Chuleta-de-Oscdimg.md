# Ejemplo de creación de un archivo con arranque múltiple para BIOS y UEFI

```dosbatch
oscdimg.exe -m -h "-lEtiqueta_De_Volumen" -u2 -udfver102  -bootdata:2#p0,e,b"C:\BootFiles\etfsboot.com"#pEF,e,b"C:\BootFiles\efisys.bin" "C:\WinPE\Mount" "C:\WinPE\Output\New_WinPE.iso"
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



# Referencia
## Microsoft Docs
* [Oscdimg Command-Line Options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/oscdimg-command-line-options)