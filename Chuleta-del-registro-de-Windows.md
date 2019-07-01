Contenido:

* [Sobre el registro de Windows](#sobre-el-registro-de-windows)
* [Ubicación de los hives](#ubicación-de-los-hives)
* [Listar los valores dentro de una clave del registro](#listar-los-valores-dentro-de-una-clave-del-registro)
* [Listar un valor concreto dentro de una clave del registro](#listar-un-valor-concreto-dentro-de-una-clave-del-registro)
* [Buscar el valor de una clave en la raíz HKLM](#buscar-el-valor-de-clave-dontdisplaylastusername-en-la-raíz-hklm)
[Modificación del registro](#consulta-del-registro)
* [Agregar una clave al registro](#agregar-una-clave-al-registro)
* [Agregar un valor a una clave del registro](#agregar-un-valor-a-una-clave-del-registro)
* [Modificar un valor de una clave del registro](#modificar-un-valor-de-una-clave-del-registro)
* [Modificar un valor de una clave del registro sin confirmación](#modificar-un-valor-de-una-clave-del-registro-sin-confirmación)
* [Eliminar una clave del registro y sus subclaves y valores](#eliminar-una-clave-del-registro-y-sus-subclaves-y-valores)
* [Eliminar un valor de una clave del registro](#eliminar-un-valor-de-una-clave-del-registro)
* [Eliminar un valor de una clave del registro sin confirmación](#eliminar-un-valor-de-una-clave-del-registro-sin-confirmación)
* [Recursos](#recursos)

***

# Sobre el registro de Windows
Las posibles claves raíz son:

| Abreviatura | Clave                 |
| ----------- | --------------------- |
| HKLM        | HKEY_LOCAL_MACHINE    |
| HKCU        | HKEY_CURRENT_USER     |
| HKCR        | HKEY_CLASSES_ROOT     |
| HKU         | HKEY_USERS            |
| HKCC        | HKEY_CURRENT_CONFIG   |
|             | HKEY_PERFORMANCE_DATA |
|             | HKEY_DYN_DATA         |

Los tipos de dato más comunes son:

| Tipo          | Descripción                          |
| ------------- | ------------------------------------ |
| REG_SZ        | Valor de cadena                      |
| REG_MULTI_SZ  | Valor de cadena múltiple             |
| REG_EXPAND_SZ | Valor de cadena "expandible"         |
| REG_DWORD     | Número entero no negativo de 32 bits |
| REG_QWORD     | Número entero de 64 bits             |
| REG_BINARY    | Dato binario                         |
| REG_NONE      | Datos sin ningún tipo                |

 Si se omite, se asume que el tipo es REG_SZ.

# Ubicación de los hives

| Registry hive               | Archivo                             |
| --------------------------- | ----------------------------------- |
| HKEY_CURRENT_CONFIG         | C:\Windows\System32\config\SYSTEM   |
| HKEY_CURRENT_USER           | %USERPROFILE%\NTUSER.DAT            |
| HKEY_LOCAL_MACHINE\SAM      | C:\Windows\System32\config\SAM      |
| HKEY_LOCAL_MACHINE\Security | C:\Windows\System32\config\SECURITY |
| HKEY_LOCAL_MACHINE\Software | C:\Windows\System32\config\SOFTWARE |
| HKEY_LOCAL_MACHINE\System   | C:\Windows\System32\config\SYSTEM   |
| HKEY_USERS\.DEFAULT         | C:\Users\Default\NTUSER.DAT         |


# Consulta del registro

## Listar los valores dentro de una clave del registro
```batch
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
```
## Listar un valor concreto dentro de una clave del registro
```batch
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v dontdisplaylastusername
```
## Buscar el valor de clave “dontdisplaylastusername” en la raíz HKLM
```batch
reg query hklm /f dontdisplaylastusername /s
```

# Modificación del registro
## Agregar una clave al registro
```batch
reg ADD HKLM\SOFTWARE\MiClave
```
## Agregar un valor a una clave del registro
```batch
reg ADD HKLM\SOFTWARE\MiClave /v MiValor /t REG_DWORD /d 1
```
```batch
reg ADD HKLM\SOFTWARE\MiClave /v MiValor2 /t REG_SZ /d "MiDato"
```
```batch
reg ADD HKLM\SOFTWARE\MiClave /v MiValor3 /t REG_BINARY /d 1
```
## Modificar un valor de una clave del registro
```batch
reg ADD HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v dontdisplaylastusername /t REG_DWORD /d 1
```
## Modificar un valor de una clave del registro sin confirmación
```batch
reg ADD HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v dontdisplaylastusername /t REG_DWORD /d 1 /f
```
## Eliminar una clave del registro y sus subclaves y valores
```batch
reg DELETE HKLM\SOFTWARE\MiClave
```
## Eliminar un valor de una clave del registro
```batch
reg DELETE HKLM\SOFTWARE\MiClave /v MiValor3
```
## Eliminar un valor de una clave del registro sin confirmación
```batch
reg DELETE HKLM\SOFTWARE\MiClave /v MiValor2 /f
```

# Recursos
## Microsoft Docs
* [Registry Hives](https://docs.microsoft.com/es-es/windows/desktop/sysinfo/registry-hives)
## Wikipedia:
* [Registro de Windows](https://es.wikipedia.org/wiki/Registro_de_Windows)
## www-fwhibbit-es:
* [Registro de Windows. Uso de RegRipper](https://www.fwhibbit.es/registro-de-windows-prepara-la-cafetera)
## www-sysadmit-com
* [Windows: Editar registro offline](http://www.sysadmit.com/2018/03/windows-editar-registro-offline.html)
## Jose Espitia
* [How to automatically configure your default profile in Windows 10](https://www.joseespitia.com/2017/11/22/how-to-automatically-configure-your-default-profile/)

## Microsoft Support
* [El registro del sistema ya no tiene una copia en la carpeta RegBack a partir de 10 Windows versión 1803](https://support.microsoft.com/es-es/help/4509719/the-system-registry-is-no-longer-backed-up-to-the-regback-folder-start)