Contenidos:
* [Desactivar experiencias del consumidor de Windows](#desactivar-experiencias-del-consumidor-de-windows)
* [Consultar las imágenes contenidas en un archivo WIM](#consultar-las-imágenes-contenidas-en-el-archivo-wim)
* [Eliminar imágenes de un archivo WIM](#eliminar-imágenes-de-un-archivo-wim)
* [Recursos](#recursos)

***

## Desactivar experiencias del consumidor de Windows
Desactivando experiencias del consumidor de Windows evitamos que tras el priemr inicio de sesión en el sistema se instalen aplicaciones recomendadas por Microsoft sin internvención del usuario (Photoshop Elements, etc.).
### Usando el editor de políticas de grupo
Configuración del equipo, Plantillas administrativas, Componentes de Windows, Contenido en la nube.
* Desactivar experiencias de consumidor de Microsoft: Habilitado.

También es recomendable deshabilitar las recomendaciones de Windows.
Configuración del equipo, Plantillas administrativas, Componentes de Windows, Contenido en la nube.
* No mostrar recomendaciones de Windows: Habilitado.

### Usando el registro de Windows
```
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\CloudContent" /v "DisableSoftLanding"  /t REG_DWORD /d 1 /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\CloudContent" /v "DisableWindowsConsumerFeatures"  /t REG_DWORD /d 1 /f
```

## Consultar las imágenes contenidas en un archivo WIM
Los archivos WIM pueden contener varias imágenes correspondientes a distintas versiones de Windows. Es decir, un archivo install.wim puede contener Windows 10 Education, Windows 10 Enterprise y Windows 10 Pro, además de las correspondientes versiones N, que se diferencian de las normales en que no incorporan Windows Media para cumpir con un imperativo de la Unión europea.
Suponiendo que tenemos montada la ISO de Windows en la unidad E:, podemos consultar las imagenes que incorpora el archivo install.wim.
### Utilizando Dism.exe
```
dism /Get-ImageInfo /ImageFile:E:\sources\install.wim
```
Y nos mostraría, algo similar a esto:
```
Herramienta Administración y mantenimiento de imágenes de implementación
Versión: 10.0.16299.15

Detalles de la imagen : E:\sources\install.wim

Índice: 1
Nombre: Windows 10 Education
Descripción: Windows 10 Education
Tamaño: 15.871.905.410 bytes

Índice: 2
Nombre: Windows 10 Education N
Descripción: Windows 10 Education N
Tamaño: 14.798.503.250 bytes

Índice: 3
Nombre: Windows 10 Enterprise
Descripción: Windows 10 Enterprise
Tamaño: 15.893.845.826 bytes

Índice: 4
Nombre: Windows 10 Enterprise N
Descripción: Windows 10 Enterprise N
Tamaño: 14.818.669.312 bytes

Índice: 5
Nombre: Windows 10 Pro
Descripción: Windows 10 Pro
Tamaño: 15.872.570.560 bytes

Índice: 6
Nombre: Windows 10 Pro N
Descripción: Windows 10 Pro N
Tamaño: 14.799.276.440 bytes

La operación se completó correctamente.
```
### Utilizando PowerShell
```powershell
Get-WindowsImage -ImagePath E:\sources\install.wim
```
## Eliminar imágenes de un archivo WIM
Los archivos WIM pueden contener varias imágenes (varias versiones de Windows o varias plataformas). Si tenemos un archivo install.wim que contiene varias versiones de Windows y queremos eliminar una o varias de estas, haremos lo siguiente:
Partimos de que tenemos el archivo install.wim en la carpeta C:\Lab\Images. Dicho archivo contiene 3 imágenes:
### Utilizando Dism.exe
```
Índice: 1
Nombre: Windows 10 Enterprise
Descripción: Windows 10 Enterprise
Tamaño: 15.893.845.826 bytes

Índice: 2
Nombre: Windows 10 Pro
Descripción: Windows 10 Pro
Tamaño: 15.872.570.560 bytes

Índice: 3
Nombre: Windows 10 Education
Descripción: Windows 10 Pro N
Tamaño: 14.799.276.440 bytes
```
Queremos dejar solo la de Windows 10 Enterprise.
Eliminamos la imagen de índice número 2.
```
Dism.exe /Delete-Image /ImageFile:C:\Lab\images\install.wim /Index:2
```
Al eliminar la imagen número 2, la que antes era la imagen número 3 pasa a ser la 2, por lo que el comando a usar para eliminar la imagen es el mismo de antes. 
### Utilizando PowerShell
```powershell
Remove-WindowsImage -ImagePath "C:\Lab\images\install.wim" -Index 2 -CheckIntegrity
```
## Recursos
### Microsoft TechNet:
* [Opciones de línea de comandos de administración de imágenes de DISM](https://technet.microsoft.com/es-es/library/hh825258.aspx)
* [Reg.exe](https://technet.microsoft.com/es-es/library/cc732643(v=ws.11).aspx)
### Microsoft Docs:
* [Get-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Get-WindowsImage)
* [Remove-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Remove-WindowsImage)