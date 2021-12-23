Contenidos:
* [Desactivar experiencias del consumidor de Windows](#desactivar-experiencias-del-consumidor-de-windows)
* [Script para optimizar experiencia de uso de Windows 10 en equipos con pocos recursos](#script-para-optimizar-experiencia-de-uso-de-windows-10-en-equipos-con-pocos-recursos)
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

## Script para optimizar experiencia de uso de Windows 10 en equipos con pocos recursos
* [DNXDOScript](https://github.com/Deen0X/DNXDOScript/)


## Recursos
### Microsoft TechNet:
* [Opciones de línea de comandos de administración de imágenes de DISM](https://technet.microsoft.com/es-es/library/hh825258.aspx)
* [Reg.exe](https://technet.microsoft.com/es-es/library/cc732643(v=ws.11).aspx)
### Microsoft Docs:
* [Get-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Get-WindowsImage)
* [Remove-WindowsImage](https://docs.microsoft.com/es-es/powershell/module/dism/Remove-WindowsImage)