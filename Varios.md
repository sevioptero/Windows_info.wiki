Contenidos:

* [Sobre SysWoW64 y la carpeta sysnative](#sobre-syswow64-y-la-carpeta-sysnative)
* [Desactivar experiencias del consumidor de Windows](#desactivar-experiencias-del-consumidor-de-windows)
* [Script para optimizar experiencia de uso de Windows 10 en equipos con pocos recursos](#script-para-optimizar-experiencia-de-uso-de-windows-10-en-equipos-con-pocos-recursos)
* [Recursos](#recursos)

***

## Sobre SysWoW64 y la carpeta sysnative
En un Windows de 64 bits la carpeta `C:\Windows\SysWOW64` contiene el contenido de la carpeta `C:\Windows\system32` pero en sus versiones de 32 bits. Así, cuando una aplicación de 32 bits se ejecuta en un Windows de 64 bits e intenta acceder a `C:\Windows\system32` el sistema la redirige a `C:\Windows\SysWOW64` donde están los comandos de Windows pero en 32 bits.

Lo mismo sucede con la carpeta `C:\Archivos de programa` y `C:\Archivos de programa (x86)`.

En el caso del registro de Windows, cuando una aplicación de 32 bits accede al registro es redirigida a `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node`.

Cuando ejecutamos una aplicación de 32 bits y tenemos que acceder a `C:\Windows\system32` de 64 bits podemos hacerlo mediante la carpeta `C:\Windows\sysnative`.

Si por ejemplo queremos iniciar PowerShell desde una aplicación de 32 bits, haríamos esto:
```dosbatch
c:\Windows\sysnative\WindowsPowerShell\v1.0\powershell.exe
```
Fuente: 
* [The Sysnative Witch Project](https://call4cloud.nl/2021/05/the-sysnative-witch-project/)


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

## Script para optimizar experiencia de uso de Windows 10 en equipos con pocos recursos
* [DNXDOScript](https://github.com/Deen0X/DNXDOScript/)


## Recursos
### Microsoft TechNet:
* [Opciones de línea de comandos de administración de imágenes de DISM](https://technet.microsoft.com/es-es/library/hh825258.aspx)
* [Reg.exe](https://technet.microsoft.com/es-es/library/cc732643(v=ws.11).aspx)
### Microsoft Docs:
* [Get-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Get-WindowsImage)
* [Remove-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Remove-WindowsImage)