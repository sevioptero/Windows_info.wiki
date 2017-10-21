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