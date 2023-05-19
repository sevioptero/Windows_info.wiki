# Creación de un Windows PE con PowerShell y controladores personalizados

Contenido
* [Creación de un Windows PE](#creación-de-un-windows-pe)
* [Cómo añadir controladores de dispositivo adicionales](#cómo-añadir-controladores-de-dispositivo-adicionales)
* [Cómo establecer el idioma a español](#cómo-establecer-el-idioma-a-español)
* [Añadir soporte para PowerShell y otros componentes opcionales](#añadir-soporte-para-powershell-y-otros-componentes-opcionales)
* [Añadir otras herramientas útiles](#añadir-otras-herramientas-útiles)
* [Posibles problemas](#posibles-problemas)
* [Generar el medio de instalación en formato ISO](#generar-el-medio-de-instalación-en-formato-iso)
* [Generar el medio de instalación en un pendrive](#generar-el-medio-de-instalación-en-un-pendrive)
* [Versiones de NDIS a usar según la versión de Windows](#versiones-de-ndis-a-usar-según-la-versión-de-windows)
* [Referencias](#referencias)

***

## Creación de un Windows PE
1. Descargar e instalar el **Windows Assessment and Deployment Kit (ADK)** para Windows 10 y el **Windows PE add-on for the ADK**. 

   * Descarga: [Download and install the Windows ADK](https://docs.microsoft.com/es-es/windows-hardware/get-started/adk-install) 

1. Iniciamos como **Administrador** el programa **Deployment and Imaging Tools** o **Entorno de herramientas de implementación y creación de imágenes**.
1. Creamos el conjunto de archivos de Windows PE:
   * WinPE es la carpeta en la que se van a copiar los archivos de Windows PE.
   ```Batchfile
   CopyPE AMD64 WinPE
   ```
1. Si queremos, podemos comprobar la imagen de inicio:
   ```Batchfile
   Dism /Get-ImageInfo /ImageFile:WinPE\media\sources\boot.wim
   ```

1. También podemos ver más información, como la versión:
   ```Batchfile
   Dism /Get-WimInfo /WimFile:WinPE\media\sources\boot.wim /index:1
   ```

## Cómo añadir controladores de dispositivo adicionales
1. Montamos la imagen de inicio:
   ```Batchfile
   Dism /Mount-Image /ImageFile:"WinPE\media\sources\boot.wim" /index:1 /MountDir:"WinPE\mount"
   ```
1. Situamos los controladores en una carpeta (p.e. WinPE\Drivers).
1. Agregamos el controlador de dispositivo (p.e. ixn65x64.inf).
   ```Batchfile
   Dism /Add-Driver /Image:"WinPE\mount" /Driver:"WinPE\Drivers\ixn65x64.inf"
   ```
1. También podemos añadir todos los controladores de una carpeta de una sola vez:
   ```Batchfile
   Dism /Add-Driver /Image:"WinPE\mount" /Driver:WinPE\Drivers
   ```
1. Comprobamos que los controladores se han agregado a la imagen:
   ```Batchfile
   Dism /Get-Drivers /Image:"WinPE\mount"
   ```
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   ```Batchfile
   Dism /Unmount-Image /MountDir:"WinPE\mount" /commit
   ```

## Cómo establecer el idioma a español
1. Montamos la imagen de inicio:
   ```Batchfile
   Dism /Mount-Image /ImageFile:"WinPE\media\sources\boot.wim" /index:1 /MountDir:"WinPE\mount"
   ```
1. Ejecutamos los siguientes comandos:
   ```Batchfile
   Dism /image:WinPE\mount /Set-SysLocale:es-ES
   Dism /image:WinPE\mount /Set-UserLocale:es-ES
   Dism /image:WinPE\mount /Set-InputLocale:es-ES
   ```
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   ```Batchfile
   Dism /Unmount-Image /MountDir:"WinPE\mount" /commit
   ```

## Añadir soporte para PowerShell y otros componentes opcionales
1. Ejecutamos los siguientes comandos:
   ```powershell
   $PEDir = "WinPE"
   $PackagesDir = "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs"

   Mount-WindowsImage -ImagePath $PEDir\media\sources\boot.wim -Index 1 -Path $PEDir\mount
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-WMI.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-WMI_es-es.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-NetFX.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-NetFX_es-es.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-Scripting.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-Scripting_es-es.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-PowerShell.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-PowerShell_es-es.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-StorageWMI.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-StorageWMI_es-es.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\WinPE-DismCmdlets.cab
   Add-WindowsPackage -Path $PEDir\mount -PackagePath $PackagesDir\es-es\WinPE-DismCmdlets_es-es.cab
   Dismount-WindowsImage -Path $PEDir\mount -Save
   pause
   ```
1. Iniciamos PowerShell con el siguiente comando:
   ```Batchfile
   X:\Windows\system32\WindowsPowerShell\v1.0\powershell
   ```

## Añadir otras herramientas útiles
1. Montamos la imagen de inicio:
   ```Batchfile
   Dism /Mount-Image /ImageFile:"WinPE\media\sources\boot.wim" /index:1 /MountDir:"WinPE\mount"
   ```
1. Añadimos dism.exe y imageX.exe.
   ```Batchfile
   xcopy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\DISM" WinPE\mount\DISM /E /I
   ```
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   ```Batchfile
   Dism /Unmount-Image /MountDir:"WinPE\mount" /commit
   ```

## Posibles problemas
Si al desmontar la imagen da error, eliminamos manualmente el contenido del directorio Mount y ejecutamos el siguiente comando:
   ```Batchfile
   Dism /CleanUp-Wim
   ```

## Generar el medio de instalación en formato ISO
1. Ejecutamos el comando:
   ```Batchfile
   MakeWinPEMedia /ISO C:\MyWinPE C:\MyWinPE\MyWinPE.iso
   ```

## Generar el medio de instalación en un pendrive
1. Ejecutamos el comando:
   ```Batchfile
   MakeWinPEMedia /UFD C:\MyWinPE E:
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
* [WinPE Optional Components (OC) Reference](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/winpe-add-packages--optional-components-reference)
* [Wpeinit and Startnet.cmd: Using WinPE Startup Scripts](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/wpeinit-and-startnetcmd-using-winpe-startup-scripts)
* [Windows Network Drivers -A WinPE, NDIS and OS Version Graphical Overview](https://www.symantec.com/connect/articles/windows-network-drivers-winpe-ndis-and-os-version-graphical-overview)
* [Update Windows installation media with Dynamic Update](https://learn.microsoft.com/en-us/windows/deployment/update/media-dynamic-update)

## SCConfigMgr
* [Build a WinPE with wireless support](https://www.scconfigmgr.com/2018/03/06/build-a-winpe-with-wireless-support/)

## Syst & Deploy
* [Add keyboard shortcuts in Windows PE](http://www.systanddeploy.com/2019/12/add-keyboard-shortcuts-in-windows-pe.html)

## Deployment Research
* [A Good ISO File is a Quiet ISO File](https://deploymentresearch.com/a-good-iso-file-is-a-quiet-iso-file/)
* [Adding Useful Tools to Your WinPE Boot Image](https://deploymentresearch.com/adding-useful-tools-to-your-winpe-boot-image/)
* [Adding PowerShell 7 to WinPE](https://www.deploymentresearch.com/adding-powershell-7-to-winpe/)

## Out of Office Hours
* [Windows PE startup, revisited](https://oofhours.com/2020/12/03/windows-pe-startup-revisited/)

## OSDeploy
* [WinPE PowerShell Gallery](https://www.osdeploy.com/blog/2021/winpe-powershell-gallery)