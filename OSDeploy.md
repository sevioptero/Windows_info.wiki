# Instalación
```powershell
Install-Module -Name OSBuilder -Force
Import-Module -Name OSBuilder -Force
```
Nota: Antes de poder ejecutar el módulo deberemos habilitar la ejecución de scripts.
```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```
**Referencia:**
* [Installation](https://www.osdeploy.com/osbuilder/docs/basics/installation)

# Actualización
Si ya lo tenemos instalado, para actualizar a la última versión del módulo, desinstalamos y volvemos a instalarlo:
```powershell
Uninstall-Module -Name OSBuilder -AllVersions -Force
Install-Module -Name OSBuilder -Force
Import-Module -Name OSBuilder -Force
```
**Referencia:**
* [Installation](https://www.osdeploy.com/osbuilder/docs/basics/installation#update-existing-version)

# Creación de carpetas
Podemos establecer la ubicación en la que se almacenarán todos los direcotiors y archivos generados por OSBuilder.
```powershell
Get-OSBuilder -CreatePaths -SetPath C:\OSBuilder
```
**Referencia:**
* [Get-OSBuilder](https://www.osdeploy.com/osbuilder/docs/basics/get-started#get-osbuilder)

# Comprobación
Una vez instalado, para comprobar el estado (si hay nuevas versiones del módulo o de los catálogos).
```powershell
OSBuilder
```

# Desinstalación
Si hay nueva versión, para actualizar, antes debemos eliminar la actual.
```powershell
Uninstall-Module -Name OSBuilder -AllVersions -Force
```
**Referencia:**
* [Installation](https://www.osdeploy.com/osbuilder/docs/basics/installation#update-existing-version)

# Actualizar catálogo
Una vez instalada la última versión, para actualizar el catálogo:
```powershell
Get-OSBUpdate -UpdateCatalogs
```
**Referencia:**
* [Get-OSBuilderUpdates -UpdateCatalogs](https://www.osdeploy.com/osbuilder/docs/functions/osbupdate/get-osbupdate#get-osbuilderupdates-updatecatalogs)

# Actualizar los OSMedia
Si tenemos varios [OSMedia](https://www.osdeploy.com/osbuilder/docs/functions/osmedia), podemos actualizarlos así:
```powershell
Get-OSMedia | Update-OSMedia -DownloadUpdates
```

# Creación paso a paso
## Importar un sistema operativo
Montamos la ISO de Windows que queremos importar y ejecutamos:
```powershell
Import-OSMedia
```
Evalúa la ISO y nos muestra un Grid-View con las ediciones encontradas. Seleccionamos la(s) deseada(s) y pulsamos **Aceptar**.

Si ya tenemos clara la edición a importar:
```powershell
Import-OSMedia -EditionId Education -SkipGridView
```

## Actualizar un sistema operativo
```powershell
Update-OSMedia -DownloadUpdates -Execute
```

# Creación de una tarea
Le damos el nombre indicado a la tarea, nos aparecera un GridView donde seleccionaremos las Appx que queremos que se eliminen de la imagen de instalación y se habilitará la característica .NET Framework 3.5.
```powershell
New-OSBuildTask -TaskName 'Win10 Edu x64 1809 HP' -RemoveAppxProvisionedPackage -EnableNetFX3 
```
**Referencia:**
* [New-OSBuildTask](https://www.osdeploy.com/osbuilder/docs/functions/osbuild/new-osbuildtask)

# Crear una nuevo "sistema operativo"
Una vez tenemos todo a nuestro gusto creamos el sistema operativo, que incluirá todas nuestras personalizaciones.
```powershell
New-OSBuild -Execute
```

# Creación de la imagen ISO
Una vez creado podemos crear una ISO.
```powershell
New-OSBMediaISO
```
**Referencia:**
* [New-OSBMediaISO](https://www.osdeploy.com/osbuilder/docs/functions/osbmedia/new-osbmediaiso)

# Enlaces
* [Imágenes de Windows 10 siempre actualizadas con OSBuilder](http://www.manelrodero.com/blog/notas/imagenes-de-windows-10-siempre-actualizadas-con-osbuilder.html)
* [Customize Windows 10 Installations: Part 1 – Using OSBuilder](http://supportishere.com/customize-windows-10-installations-part-1-using-osbuilder/)
* [Trabajando con OSBuilder](http://blogs.itpro.es/octaviordz/2018/08/31/trabajando-con-osbuilder/)
* [Update-OneDriveSetup](https://www.osdeploy.com/osbuilder/docs/functions/osbuild/new-osbuildtask-external-content/powershell-scripts/update-onedrivesetup)
* [Offline Servicing vs Reference Image](https://www.osdeploy.com/blog/2019-02/offline-servicing-vs-reference-image)
* [OSBuild Registry](https://www.osdeploy.com/osbuilder/docs/guides/registry)
* [OSBuild Templates](https://www.osdeploy.com/osbuilder/docs/guides/templates)
