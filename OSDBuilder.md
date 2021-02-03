Contenido:

* [Actualización de catálogos](#actualización-de-catálogos)
* [Instalación y mantenimiento de OSDBuilder](#instalación-y-mantenimiento-de-osdbuilder)
* [Desinstalación](#desinstalación)
* [Actualización](#actualización)
* [Establecer ubicación de carpetas](#establecer-ubicación-de-carpetas)
* [Comprobación](#comprobación)
* [Importar un OSMedia](#importar-un-osmedia)
* [Descarga de actualizaciones](#descarga-de-actualizaciones)
* [Añadir versión actualizada de OneDrive](#añadir-versión-actualizada-de-onedrive)
* [Actualizar un OSMedia](#actualizar-un-osmedia)
* [Creación de una nueva tarea](#creación-de-una-nueva-tarea)
* [Añadir un diseño de Menú inicio personalizado](#añadir-un-diseño-de-menú-inicio-personalizado)
* [Crear un nuevo sistema operativo](#crear-un-nuevo-sistema-operativo)
* [Creación de medios de instalación](#creación-de-medios-de-instalación)
* [Resolver problemas](#resolver-problemas)
* [Enlaces](#enlaces)

***

# Actualización de catálogos
OSDBuilder utiliza a [OSDSUS](https://osdsus.osdeploy.com/) para gestionar los catálogos, por lo que antes de empezar a trabajar lo actualizaremos con:
```powershell
Update-OSDSUS
```

# Instalación y mantenimiento de OSDBuilder
## Instalación
```powershell
Install-Module -Name OSDBuilder -Force
Import-Module -Name OSDBuilder -Force
```
Nota:   
Antes de poder ejecutar el módulo deberemos habilitar la ejecución de scripts.

```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```
Después de instalarlo debemos cerrar PowerShell e iniciarlo de nuevo para que no dé errores.   
**Referencia:**

* [Installation](https://osdbuilder.osdeploy.com/docs/basics/installation)

## Desinstalación
Para desinstalar el módulo.
```powershell
Uninstall-Module OSDBuilder -AllVersions -Force
```

## Actualización
Si ya lo tenemos instalado, para actualizar a la última versión el módulo y los catálogos:
```powershell
OSDBuilder -Update
```
Después de una actualización debemos cerrar PowerShell e iniciarlo de nuevo para que no dé errores.   
**Referencia:**
* [Update OSDBuilder](https://osdbuilder.osdeploy.com/docs/basics/update-osdbuilder)

## Establecer ubicación de carpetas
Podemos establecer la ubicación en la que se almacenarán todos los directorios y archivos generados por OSBuilder.   
Con el parámetro `-CreatePaths` se crearán tambien los directorios.
```powershell
Get-OSDBuilder -SetPath E:\OSBuilder -CreatePaths
```
**Referencia:**
* [Get-OSDBuilder -SetPath C:\OSD](https://www.osdeploy.com/osdbuilder/docs/basics/get-started#get-osdbuilder-setpath-c-osd)

## Comprobación
Una vez instalado, para comprobar el estado (si hay nuevas versiones del módulo o de los catálogos).   
Si tenemos la última versión esta nos aparecerá en color verde.
```powershell
Get-OSDBuilder
```
**Referencia:**
* [Check OSDBuilder for Updates](https://osdbuilder.osdeploy.com/docs/basics/update-osdbuilder)


# OSMedia
## Importar un OSMedia

Hay que importar un sistema operativo para usarlo con OSDBuilder. Para ello montamos una ISO original de Windows y lanzamos el siguiente comando (en este caso para importar la edición Education). Si no se indica el parámetro se nos pregunta cuál queremos importar.

```powershell
Import-OSMedia -EditionId Education
```

Se escanearán las unidades y nos mostrará una lista con los que haya encontrado. Seleccionamos el que queramos importar. Si una ISO tiene varias ediciones podemos seleccionar varias a la vez. Tras pulsar Ok se inicia el proceso de importación.

Importar una edición concreta sin que pregunte cuál.
```powershell
Import-OSMedia -EditionId Education -SkipGrid
```

## Descarga de actualizaciones
Para ver las actualizaciones disponibles para un OSMedia:
```powershell
Update-OSMedia
```

Si se muestran actualizaciones disponibles pero aparecen como **Missing** es que no están descargadas.

Si añadimos el parámetro `-Download` se descargarán las actualizaciones, pero aun no se instalarán.

```powershell
Update-OSMedia -Download
```

Si además añadimos el parámetro `-Execute` se descargarán las actualizaciones y se instalarán.

```powershell
Update-OSMedia -Download -Execute
```

**Referencia:**

* [Automatic Download](https://www.osdeploy.com/osdbuilder/docs/basics/windows-updates/automatic-download)
* [Update-OSMedia](https://osdbuilder.osdeploy.com/#update-osmedia)

## Añadir versión actualizada de OneDrive
```powershell
OSDBuilder -Download OneDrive
```
**Referencia:**
* [OneDrive](https://www.osdeploy.com/osdbuilder/docs/basics/content/onedrive)
* [Notas de la versión de OneDrive](https://support.office.com/es-es/article/notas-de-la-versión-de-onedrive-845dcf18-f921-435e-bf28-4e24b95e5fc0)

## Actualizar un OSMedia

Cuando tenemos las actualizaciones descargadas podemos aplicarlas al OSMedia.

```powershell
Update-OSMedia -Execute
```
Si no están todas las actualizaciones descargadas se deshabilitará la execución.

Si añadimos el parámetro `-Download` se descargarán todas las actualizaciones que falten antes de iniciar el proceso de actualización del OSMedia.

```powershell
Update-OSMedia -Download -Execute
```

# Tareas
## Creación de una nueva tarea
Las tareas permiten aplicar personalizaciones a un OSMedia existente.   

Ejemplos de tareas:

### Eliminar aplicaciones Appx
Para crear una tarea que elimine todas o varias aplicaciones Appx que vienen aprovisionadas en la imagen de Windows.

1. Ejecutamos el comando
    ```powershell
    New-OSBuildTask -TaskName 'Eliminar Appx' -RemoveAppx
    ```
1. Nos preguntará por el OSMedia al que se debe aplicar. Lo seleccionamos de la lista.
1. Nos mostrará una lista de las aplicaciones aprovisionadas en la que seleccionaremos las que queremos que se eliminen.

### Habilitar .Net Framework 3.5
1. Ejecutamos el comando
    ```powershell
    New-OSBuildTask -TaskName 'Habilitar NetFx3' -EnableNetFX3
    ```
1. Nos preguntará por el OSMedia al que se debe aplicar. Lo seleccionamos de la lista.

### Eliminar aplicaciones Appx y habilitar .Net Framework 3.5
Para crear una tarea que elimine todas o varias aplicaciones Appx que vienen aprovisionadas en la imagen de Windows y habilitar .Net Framework 3.5.

1. Ejecutamos el comando
    ```powershell
    New-OSBuildTask -TaskName 'Eliminar Appx y habilita NetFX' -RemoveAppx -EnableNetFX3
    ```
1. Nos preguntará por el OSMedia al que se debe aplicar. Lo seleccionamos de la lista.
1. Nos mostrará una lista de las aplicaciones aprovisionadas en la que seleccionaremos las que queremos que se eliminen.

### Añadir controladores
1. Ejecutamos el comando
    ```powershell
    New-OSBuildTask -TaskName 'Integrar controladores' -ContentDrivers
    ```
1. Nos preguntará por el OSMedia al que se debe aplicar. Lo seleccionamos de la lista.
1. Luego nos preguntará la carpeta de controladores que deberá estar en `OSBuilder\Content\Drivers`.

Las dos tareas anteriores se pueden hacer en un solo paso.
```powershell
New-OSBuildTask -TaskName 'Sin APPx. Habilitar NetFx3. Drivers' -EnableNetFX3 -RemoveAppx -ContentDrivers
```

## Añadir un diseño de Menú inicio personalizado
Creamos un layout personalizado.
* [Enable or Disable Changing Start Layout in Windows 10](https://www.tenforums.com/tutorials/105056-enable-disable-changing-start-layout-windows-10-a.html)
* [Set Default Start Layout for Users in Windows 10](https://www.tenforums.com/tutorials/105001-set-default-start-layout-users-windows-10-a.html)
* [Personalizar y exportar el diseño de la pantalla Inicio](https://docs.microsoft.com/es-es/windows/configuration/customize-and-export-start-layout)
* [Administrar el diseño del menú Inicio y la barra de tareas de Windows 10](https://docs.microsoft.com/es-es/windows/configuration/windows-10-start-layout-options-and-policies)
```powershell
New-OSBuildTask -TaskName 'Nombre de la tarea' -ContentStartLayout
```
Al crear el SO nos preguntará por el archivo de la tarea.

**Referencia:**
* [New-OSBuildTask](https://osdbuilder.osdeploy.com/#new-osbuildtask)

# Crear un nuevo sistema operativo
Una vez tenemos todo a nuestro gusto creamos el sistema operativo, que incluirá todas nuestras personalizaciones.   
Si queremos que se añadan controladores a la imagen de Windows (por ejemplo de tarjetas de red no soportadas por Windows) debemos copiarlos en la carpeta `OSBuilder\Content\Drivers`.

## Validación
Primero validamos todo mediante el comando:
```powershell
New-OSBuild
```
Si hubiera actualizaciones pendiente de aplicar o descargar nos lo diría en este punto.

Lo solucionamos con el comando:
```powershell
New-OSBuild -Download
```

## Creación
Cuando ya tenemos todo listo iniciamos la creación.
```powershell
New-OSBuild -Execute
```
Una vez creado se copiará en `OSBuilder\OSBuilds`.

Podemos hacer que cree una imagen ISO una vez finalizado el proceso añadiendo el parámetro -OSDISO.
```powershell
New-OSBuild -Execute -Download -OSDISO
```

**Refrencia:**
* [OSBuild Validate](https://www.osdeploy.com/osdbuilder/docs/basics/new-osbuild/osbuild-validate)
* [OSBuild Download](https://www.osdeploy.com/osdbuilder/docs/basics/new-osbuild/osbuild-download)
* [OSBuild Execute](https://www.osdeploy.com/osdbuilder/docs/basics/new-osbuild/osbuild-execute)

# Creación de medios de instalación
## Creación de una imagen ISO
Una vez creado podemos crear una ISO.
```powershell
New-OSBMediaISO
```

**Referencia:**
* [New-OSBMediaISO](https://www.osdeploy.com/osdbuilder/docs/basics/media-functions/create-an-iso)

# Resolver problemas
Si durante el proceso de los archivos se produce un error algún archivo WIM podría quedar montado y luego nos dará error al intentar lanzar otra vez el script. Se debería solucionar así:
```powershell
Get-WindowsImage -Mounted | Dismount-WindowsImage -Discard
```

# Enlaces
* [Imágenes de Windows 10 siempre actualizadas con OSBuilder](http://www.manelrodero.com/blog/notas/imagenes-de-windows-10-siempre-actualizadas-con-osbuilder.html)
* [Customize Windows 10 Installations: Part 1 – Using OSBuilder](http://supportishere.com/customize-windows-10-installations-part-1-using-osbuilder/)
* [Trabajando con OSBuilder](http://blogs.itpro.es/octaviordz/2018/08/31/trabajando-con-osbuilder/)
* [Update-OneDriveSetup](https://www.osdeploy.com/osbuilder/docs/functions/osbuild/new-osbuildtask-external-content/powershell-scripts/update-onedrivesetup)
* [Offline Servicing vs Reference Image](https://www.osdeploy.com/blog/2019-02/offline-servicing-vs-reference-image)
* [OSBuild Registry](https://www.osdeploy.com/osbuilder/docs/guides/registry)
* [OSBuild Templates](https://www.osdeploy.com/osbuilder/docs/guides/templates)
* [Quick Start Guide Windows 10 WaaS Servicing Updates via OSDBuilder](https://www.moderndeployment.com/quick-start-guide-windows-10-waas-servicing-updates-via-osdbuilder/)
* [Using OSD Builder to Create a Multi-Language Windows 10 Image](https://deploymentresearch.com/using-osd-builder-to-create-a-multi-language-windows-10-image/)
* [Usando OSDBuilder para crear imagen personalizada de Windows Server 2019](https://www.youtube.com/watch?v=nFK0KdQydvA)
* [Documentación OSDBuilder de Manel Rodero](https://github.com/manelrodero/OSDBuilder)