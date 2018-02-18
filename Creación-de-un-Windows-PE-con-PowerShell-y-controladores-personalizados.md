# Creación de un Windows PE con PowerShell y controladores personalizados

Contenido
* [Creación de un Windows PE](#creación-de-un-windows-pe)
* [Cómo añadir controladores de dispositivo adicionales](#cómo-añadir-controladores-de-dispositivo-adicionales)
* [Cómo establecer el idioma a español](#cómo-establecer-el-idioma-a-español)
* [Añadir soporte para PowerShell](#añadir-soporte-para-powershell)
* [Añadir otras herramientas útiles](#añadir-otras-herramientas-útiles)
* [Posibles problemas](#posibles-problemas)
* [Generar el medio de instalación en formato ISO](#generar-el-medio-de-instalación-en-formato-iso)
* [Generar el medio de instalación en un pendrive](#generar-el-medio-de-instalación-en-un-pendrive)
* [Versiones de NDIS a usar según la versión de Windows](#versiones-de-ndis-a-usar-según-la-versión-de-windows)
* [Referencias](#referencias)

***

## Creación de un Windows PE
1. Descargar e instalar el **Windows Assessment and Deployment Kit (ADK)** para Windows 10. 
	* Descarga: https://developer.microsoft.com/es-es/windows/hardware/windows-assessment-deployment-kit 
2. Se necesita seleccionar las siguientes opciones: 
	* Entorno de preinstalación de Windows (Windows PE).
	* Herramientas de implementación.
3. Iniciamos como **Administrador** el programa **Deployment and Imaging Tools** o **Entorno de herramientas de implementación y creación de imágenes**.
4. Creamos el conjunto de archivos de Windows PE:
	* C:\WinPE es la carpeta en la que se van a copiar los archivos de Windows PE.
```Batchfile
CopyPE AMD64 C:\WinPE
```
5. Si queremos, podemos comprobar la imagen de inicio:
```Batchfile
Dism /Get-ImageInfo /ImageFile:C:\WinPE\media\sources\boot.wim
```

## Cómo añadir controladores de dispositivo adicionales
1. Montamos la imagen de inicio:
```Batchfile
Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /index:1 /MountDir:"C:\WinPE\mount"
```
2. Situamos los controladores en una carpeta (p.e. C:\WinPE\Drivers).
3. Agregamos el controlador de dispositivo (p.e. ixn65x64.inf).
```Batchfile
Dism /Add-Driver /Image:"C:\WinPE\mount" /Driver:"C:\WinPE\Drivers\ixn65x64.inf"
```
4. Comprobamos que los controladores se han agregado a la imagen:
```Batchfile
Dism /Get-Drivers /Image:"C:\WinPE\mount"
```
5. Repetimos el proceso con el resto de controladores que queramos añadir.
6. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
```Batchfile
Dism /Unmount-Image /MountDir:"C:\WinPE\mount" /commit
```

## Cómo establecer el idioma a español
1. Montamos la imagen de inicio:
```Batchfile
Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /index:1 /MountDir:"C:\WinPE\mount"
```
2. Ejecutamos los siguientes comandos:
```Batchfile
Dism /image:C:\winpe\mount /Set-SysLocale:es-ES
Dism /image:C:\winpe\mount /Set-UserLocale:es-ES
Dism /image:C:\winpe\mount /Set-InputLocale:es-ES
```
3. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
```Batchfile
Dism /Unmount-Image /MountDir:"C:\WinPE\mount" /commit
```

## Añadir soporte para PowerShell
1. Ejecutamos los siguientes comandos:
```Batchfile
Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /Index:1 /MountDir:"C:\WinPE\mount"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-WMI.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-WMI_en-us.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-NetFX.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-NetFX_en-us.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-Scripting.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-Scripting_en-us.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-PowerShell.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-PowerShell_en-us.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-StorageWMI.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-StorageWMI_en-us.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\WinPE-DismCmdlets.cab"
Dism /Add-Package /Image:"C:\WinPE\mount" /PackagePath:"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs\en-us\WinPE-DismCmdlets_en-us.cab"
Dism /Unmount-Image /MountDir:C:\WinPE\mount /Commit
```
2. Iniciamos PowerShell con el siguiente comando:
```Batchfile
X:\Windows\system32\WindowsPowerShell\v1.0\powershell
```

## Añadir otras herramientas útiles
1. Montamos la imagen de inicio:
```Batchfile
Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /index:1 /MountDir:"C:\WinPE\mount"
```
2. Añadimos dism.exe y imageX.exe.
```Batchfile
copy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\dism.exe" C:\WinPE\mount\Windows\System32
copy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\ImageX.exe" C:\WinPE\mount\Windows\System32
copy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\DISM\en-US" C:\WinPE\mount\Windows\System32
copy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\DISM\es-ES" C:\WinPE\mount\Windows\System32
```
3. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
```Batchfile
Dism /Unmount-Image /MountDir:"C:\WinPE\mount" /commit
```

## Posibles problemas
Si al desmontar la imagen da error, ejecutamos el siguiente comando:
```Batchfile
Dism /CleanUp-Wim
```

## Generar el medio de instalación en formato ISO
1. Ejecutamos el comando:
```Batchfile
MakeWinPEMedia /ISO C:\WinPE C:\WinPE\WinPE.iso
```

## Generar el medio de instalación en un pendrive
1. Ejecutamos el comando:
```Batchfile
MakeWinPEMedia /UFD C:\WinPE E:
```

## Versiones de NDIS a usar según la versión de Windows
Versión Windows | Versión NDIS
--------------- | ------------
Windows 10 / Windows 2016 | 6.5
Windows 8.1 / Windows 2012 R2 | 6.4
Windows 8 / Windows 2012 | 6.3
Windows 7, Windows 7 SP1 | 6.2
Windows 2008 R2, Windows 2008 R2 SP1 | 6.2
Windows Vista SP1, Windows Vista SP2 | 6.1
Windows 2008, Windows 2008 SP1, Windows 2008 SP2 | 6.1
Windows Vista | 6.0

## Referencias
### Microsoft Docs
* [Windows PE (WinPE)](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/winpe-intro)
* [Windows Network Drivers -A WinPE, NDIS and OS Version Graphical Overview](https://www.symantec.com/connect/articles/windows-network-drivers-winpe-ndis-and-os-version-graphical-overview)