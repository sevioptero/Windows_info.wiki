# Creación de un Windows PE con PowerShell y controladores personalizados (con PowerShell)

Contenido
* [Creación de un Windows PE](#creación-de-un-windows-pe)
* [Cómo aplicar actualizaciones a la imagen de Windows](#cómo-aplicar-actualizaciones-a-la-imagen-de-windows)
* [Cómo añadir controladores de dispositivo adicionales](#cómo-añadir-controladores-de-dispositivo-adicionales)
* [Cómo establecer el idioma a español](#cómo-establecer-el-idioma-a-español)
* [Añadir soporte para PowerShell y otros componentes opcionales](#añadir-soporte-para-powershell-y-otros-componentes-opcionales)
* [Añadir Dism e ImageX](#añadir-dism-e-imagex)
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
   CopyPE AMD64 C:\WinPE
   ```
1. Si queremos, podemos comprobar la imagen de inicio desde una consola de PowerShell:
   ```powershell
   Get-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim"
   ```

1. También podemos ver más información, como la versión:
   ```Batchfile
   Dism /Get-WimInfo /WimFile:C:\WinPE\media\sources\boot.wim /index:1
   ```

## Cómo aplicar actualizaciones a la imagen de Windows
Primero se aplica la última [SSU](https://docs.microsoft.com/es-es/windows/deployment/update/servicing-stack-updates) y después la última LCU (Latest cumulative Update). Después de aplicar la SSU hay que desmontar y aplicar los cambios en la imagen.

Podemos ver cuál es la última actualización de Windows en el [Historial de actualizaciones de Windows 10, versión 2004](https://support.microsoft.com/es-es/topic/historial-de-actualizaciones-de-windows-10-24ea91f4-36e7-d8fd-0ddb-d79d9d0cdbda), donde también se indicará si se debe instalar una SSU previamente como prerequisito.

1. Montamos la imagen de inicio:
   ```powershell
   Mount-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim" -Path "C:\WinPE\mount" -Index 1
   ```
1. Aplicamos la última SSU:
   ```powershell
   Add-WindowsPackage -Path C:\WinPE\mount\ -PackagePath C:\WinPE-Res\Updates\SSU\windows10.0-kb4598481-x64_749fe79fd2e31b145de37c2f9ebf4f711d174dc2.msu
   ```
1. Desmontamos confirmando los cambios.
   ```powershell
   Dismount-WindowsImage -Path "C:\WinPE\mount" -Save
   ```
1. Volvemos a montar la imagen:
   ```powershell
   Mount-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim" -Path "C:\WinPE\mount" -Index 1
   ```
1. Aplicamos una LCU prerequisito de la última LCU:
   ```powershell
   Add-WindowsPackage -Path C:\WinPE\mount\ -PackagePath C:\WinPE-Res\Updates\LCU\windows10.0-kb5003173-x64_4e3b4345ad6e3bf44183d6f25879a0c5ca1b7ef9.msu
   ```
1. Aplicamos la última LCU:
   ```powershell
   Add-WindowsPackage -Path C:\WinPE\mount\ -PackagePath C:\WinPE-Res\Updates\LCU\windows10.0-kb5004476-x64_d921e030a0749cb41551bbfa9b53c35edbb1e763.msu
   ```
1. Desmontamos confirmando los cambios.
   ```powershell
   Dismount-WindowsImage -Path "C:\WinPE\mount" -Save
   ```
Ya tenemos actualizada la imagen de inicio de Windows a la última versión.

## Cómo añadir controladores de dispositivo adicionales
1. Montamos la imagen de inicio:
   ```powershell
   Mount-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim" -Path "C:\WinPE\mount" -Index 1
   ```
   
1. Podemos comprobar si ya tiene algún controlador añadido. Es caso de no tenerlos el comando no dará ninguna salida.

   ```powershell
   Get-WindowsDriver -Path "C:\WinPE\mount"
   ```

1. Situamos los controladores en una carpeta (p.e. C:\WinPE\Drivers).

1. Agregamos de una vez todos los controladores de dispositivo que cuelgan de esa carpeta.
   ```powershell
   Add-WindowsDriver -Path "C:\WinPE\mount" -Driver "C:\WinPE\Drivers" -Recurse
   ```
   
1. Comprobamos que los controladores se han agregado a la imagen:
   ```powershell
   Get-WindowsDriver -Path "C:\WinPE\mount"
   ```
   
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   ```powershell
   Dismount-WindowsImage -Path "C:\WinPE\mount" -Save
   ```

## Cómo establecer el idioma a español
1. Montamos la imagen de inicio:
   ```powershell
   Mount-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim" -Path "C:\WinPE\mount" -Index 1
   ```
1. Ejecutamos los siguientes comandos:
   ```Batchfile
   Dism /image:C:\WinPE\mount /Set-SysLocale:es-ES
   Dism /image:C:\WinPE\mount /Set-UserLocale:es-ES
   Dism /image:C:\WinPE\mount /Set-InputLocale:es-ES
   ```
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   ```powershell
   Dismount-WindowsImage -Path "C:\WinPE\mount" -Save
   ```

## Añadir soporte para PowerShell y otros componentes opcionales
* [Referencia de componentes opcionales (OC) de WinPE](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/winpe-add-packages--optional-components-reference)

1. Ejecutamos los siguientes comandos:
   ```powershell
   $WinPEFolder = "C:\WinPE"
   $PackagesDir = "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\WinPE_OCs"

   Mount-WindowsImage -ImagePath "$WinPEFolder\media\sources\boot.wim" -Index 1 -Path "$WinPEFolder\mount"
   
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-WMI.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-WMI_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-SecureStartup.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-SecureStartup_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-NetFX.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-NetFX_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-Scripting.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-Scripting_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-PowerShell.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-PowerShell_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-SecureBootCmdlets.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-StorageWMI.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-StorageWMI_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-DismCmdlets.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-DismCmdlets_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-WDS-Tools.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-WDS-Tools_es-es.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-PlatformId.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\WinPE-EnhancedStorage.cab"
   Add-WindowsPackage -Path "$WinPEFolder\mount" -PackagePath "$PackagesDir\es-es\WinPE-EnhancedStorage_es-es.cab"
   
   Dismount-WindowsImage -Path "$PEDir\mount" -Save
   ```
1. Para iniciar PowerShell desde el entorno de Windows PE lo haremos con el siguiente comando:
   ```Batchfile
   X:\Windows\system32\WindowsPowerShell\v1.0\powershell
   ```

## Añadir Dism e ImageX
1. Montamos la imagen de inicio:
   ```powershell
   Mount-WindowsImage -ImagePath "C:\WinPE\media\sources\boot.wim" -Path "C:\WinPE\mount" -Index 1
   ```
   
1. Añadimos Dism.exe e ImageX.exe.
   ```powershell
   New-Item -Path "C:\WinPE\mount\Windows\DISM" -ItemType Directory -Force
   robocopy "C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\DISM" "C:\WinPE\mount\Windows\DISM"
   ```
     
1. Una vez hayamos terminado, y si no queremos seguir modificando la imagen, la desmontamos confirmando los cambios.
   
   ```powershell
   Dismount-WindowsImage -Path "C:\WinPE\mount" -Save
   ```

## Posibles problemas
Si al desmontar la imagen da error, eliminamos manualmente el contenido del directorio Mount y ejecutamos el siguiente comando:
   ```powershell
   Clear-WindowsCorruptMountPoint
   ```

## Generar el medio de instalación en formato ISO
1. Iniciamos como **Administrador** el programa **Deployment and Imaging Tools** o **Entorno de herramientas de implementación y creación de imágenes**:
   ```Batchfile
   MakeWinPEMedia /ISO C:\WinPE C:\WinPE\MyWinPE.iso
   ```

## Generar el medio de instalación en un pendrive
1. Iniciamos como **Administrador** el programa **Deployment and Imaging Tools** o **Entorno de herramientas de implementación y creación de imágenes**:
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
* [WinPE Optional Components (OC) Reference](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/winpe-add-packages--optional-components-reference)
* [Wpeinit and Startnet.cmd: Using WinPE Startup Scripts](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/wpeinit-and-startnetcmd-using-winpe-startup-scripts)
* [Windows Network Drivers -A WinPE, NDIS and OS Version Graphical Overview](https://www.symantec.com/connect/articles/windows-network-drivers-winpe-ndis-and-os-version-graphical-overview)
* [Install Windows 10 using a previous version of Windows PE](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/copy-dism-to-another-computer)
* [Update Windows installation media with Dynamic Update](https://learn.microsoft.com/en-us/windows/deployment/update/media-dynamic-update)

## SCConfigMgr
* [Build a WinPE with wireless support](https://www.scconfigmgr.com/2018/03/06/build-a-winpe-with-wireless-support/)

## Syst & Deploy
* [Add keyboard shortcuts in Windows PE](http://www.systanddeploy.com/2019/12/add-keyboard-shortcuts-in-windows-pe.html)

## Deployment Research
* [A Good ISO File is a Quiet ISO File](https://deploymentresearch.com/a-good-iso-file-is-a-quiet-iso-file/)

## OSDeploy
* [WinPE PowerShell Gallery](https://www.osdeploy.com/blog/2021/winpe-powershell-gallery)