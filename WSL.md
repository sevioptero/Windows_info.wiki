Contenido: 

***

* [WSL 2](#wsl-2)
   * [Instalación](#instalación).
* [WSL 1](#wsl-1)
   * [Instalación de Windows Subsystem for Linux en Windows](#instalación-de-windows-subsystem-for-linux-en-windows)
   * [Notas](#notas)
   * [Cómo abrir archivos del filesystem Linux desde Windows](#cómo-abrir-archivos-del-filesystem-linux-desde-windows)
   * [How to Reset User Password in Windows Subsystem for Linux (WSL) Distro in Windows 10](#how-to-reset-user-password-in-windows-subsystem-for-linux-wsl-distro-in-windows-10)
   * [Script para instalar las diferentes WSL vía PowerShell](#script-para-instalar-las-diferentes-wsl-vía-powershell)
   * [Actualizar WSL](#actualizar-wsl)
* [Desarrollo](#desarrollo)
* [Referencia](#referencia)

***

# WSL 2
## Instalación
1. Lo primero es instalar WSL 1 (instrucciones de [instalación](https://docs.microsoft.com/es-es/windows/wsl/install-win10)).
1. En **Activar o desactivar las características de Windows** habilitamos el componente opcional **Plataforma de máquina virtual**
```powershell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
1. Reiniciamos el equipo.
1. Establecemos la versión de WSL a 2 en la distribución deseada. Primero averiguamos el nombre de la distribución con `wsl -l`. Si por ejemplo nos da **Ubuntu-18.04** pondríamos:
```powershell
wsl --set-version Ubuntu-18.04 2
```

* También podemos establecer que por defecto todas las distribuciones que instalemos lo hagan como WSL 2 con:
```powershell
wsl --set-default-version 2
```
* O podemos cambiar una distribución de WSL 2 a WSL 1 con:
```powershell
wsl --set-version Ubuntu-18.04 1
```

Para ver qué versión de WSL usa cada distribución instalada usaremos:
```powershell
wsl -l -v
```

# Interfaz gráfica en Ubunto sobre WSL2
* [WSL2 Ubuntu GUI](https://www.youtube.com/watch?v=IL7Jd9rjgrM)

# WSL 1
## Instalación de Windows Subsystem for Linux en Windows
1. En **Programas y características**, **Activar y desactivar características de Windows** activamos el **Subsistema de Windows para Linux**. Reiniciamos.
1. Entramos en la **Microsoft Store**, buscamos **Ubuntu** (u otra distribución de las disponibles), le damos a **Instalar**.
1. Cuando termine le damos a **Iniciar** y finalizará la instalación. La primera vez que abramos Ubuntu nos pedirá un usuario y contraseña.

## Notas
### Ubicación de los perfiles de usuario:
```
/mnt/c/Users/Username/
```
### La configuración del usuario de Ubuntu se almacena en:
79rhkp1fndgsc puede variar de una versión a otra.
```
C:\Users\Username\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_79rhkp1fndgsc\LocalState\rootfs\home\Username
```

## Cómo abrir archivos del filesystem Linux desde Windows
Desde la consola Linux, ejecutamos:
```bash
explorer.exe .
```

## How to Reset User Password in Windows Subsystem for Linux (WSL) Distro in Windows 10
* [How to Reset User Password in Windows Subsystem for Linux (WSL) Distro in Windows 10](https://www.tenforums.com/tutorials/127712-reset-password-windows-subsystem-linux-distro-windows-10-a.html)

## Script para instalar las diferentes WSL vía PowerShell
Visto en [Descargar e instalar todas las distribuciones Linux de WSL en Windows 10](https://www.youtube.com/watch?v=Ym-Y8TcQauw).
```powershell
$URLs = "https://aka.ms/wsl-ubuntu-1804" ,"https://aka.ms/wsl-ubuntu-1604" ,"https://aka.ms/wsl-debian-gnulinux" ,"https://aka.ms/wsl-kali-linux" ,"https://aka.ms/wsl-opensuse-42" ,"https://aka.ms/wsl-sles-12"

$ProgressPreference = 'SilentlyContinue'
$ErrorActionPreference = 'Stop'
Foreach($URL in $URLs){
    $Filename = "$(Split-Path $URL -Leaf).appx"
    Write-Host "Downloading: $Filename" -Foreground Yellow -NoNewline
    try{
        Invoke-WebRequest -Uri $URL -OutFile $Filename -UseBasicParsing
        Add-AppxPackage -Path $Filename
        if($?){
            Write-Host " Done" -Foreground Green
        }
    }
    catch{
        Write-Host " Failed" -Foreground Red
    }
}
```

## Actualizar WSL
* [WSL: cómo actualizar nuestro Ubuntu en Windows a Disco Dingo](https://ubunlog.com/wsl-como-actualizar-nuestro-ubuntu-en-windows-a-disco-dingo/)

# Desarrollo
* [Procedimientos recomendados para configurar un entorno de desarrollo de WSL](https://docs.microsoft.com/es-es/windows/wsl/setup/environment)

# Referencia
## Microsoft Docs
* [Documentación del subsistema de Windows para Linux](https://docs.microsoft.com/es-es/windows/wsl/)
* [Comandos WSL y configuraciones de inicio](https://docs.microsoft.com/es-es/windows/wsl/wsl-config)
* [WSL 2](https://docs.microsoft.com/es-es/windows/wsl/wsl2-index)
* [Release notes](https://docs.microsoft.com/es-es/windows/wsl/release-notes)

## blogs msdn microsoft-com
* [Automatically Configuring WSL](https://blogs.msdn.microsoft.com/commandline/2018/02/07/automatically-configuring-wsl/)
* [What’s new for WSL in Windows 10 version 1903?](https://blogs.msdn.microsoft.com/commandline/2019/02/15/whats-new-for-wsl-in-windows-10-version-1903/)
* [Do not change Linux files using Windows apps and tools](https://devblogs.microsoft.com/commandline/do-not-change-linux-files-using-windows-apps-and-tools/)

## Windows7bugs
* [Windows Subsystem for Linux | Backup & restore](https://windows7bugs.wordpress.com/2019/05/13/windows-subsystem-for-linux-backup-restore/)

## adamtheautomator
* [Windows Subsystem for Linux (WSL): The Ultimate Guide](https://adamtheautomator.com/windows-subsystem-for-linux/)

## smashingmagazine
* [Moving Your JavaScript Development To Bash On Windows](https://www.smashingmagazine.com/2019/09/moving-javascript-development-bash-windows/)
* [Sharing SSH keys between Windows and WSL 2](https://devblogs.microsoft.com/commandline/sharing-ssh-keys-between-windows-and-wsl-2/)

## 4sysops
* [Install Subsystem for Linux 2 (WSL 2) on Windows 10 2004](https://4sysops.com/archives/install-subsystem-for-linux-2-wsl-2-on-windows-10-2004/)

## ubunlog
* [VcXsrv nos permite usar apps de Linux con interfaz de usuario en Windows 10](https://ubunlog.com/vcxsrv-nos-permite-usar-apps-de-linux-con-interfaz-de-usuario-en-windows-10/)
