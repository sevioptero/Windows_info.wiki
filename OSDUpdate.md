# OSDUpdate
* [OSDUpdate](https://osdupdate.osdeploy.com)

# Instalar el módulo
```powershell
Install-Module OSDUpdate
Import-Module OSDUpdate -Force
```
Después de instalar hay que cerrar todas las sesiones abiertas de PowerShell.

# Actualizar el módulo
```powershell
Update-ModuleOSDUpdate
```
Después de actualizar hay que cerrar todas las sesiones abiertas de PowerShell.

# Descargar actualizaciones de Office 2016
* [Update Office Setup Media](https://osdupdate.osdeploy.com/docs/basics/update-office-setup-media)
D:\Office_2016\Update
Descarga las actualizaciones para Office 2016 64 bits.
* En "D:\OfficePackage" se guardan los paquetes con un script de instalación. 
* En "D:\Office\Update" se guardan en la carpeta Update de la instalación de Office 2016.
```powershell
New-OSDUpdatePackage -PackageName "Office 2016 64-Bit" -PackagePath "D:\OfficePackage" -OfficeSetupUpdatesPath "D:\Office\Update"
```