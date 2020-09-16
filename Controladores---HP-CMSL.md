Contenido:

* [Instalación](#instalación)
* [Gestión de la BIOS y del dispositivo](#gestión-de-la-bios-y-del-dispositivo)
* [Referencia](#referencia)

***

# Instalación

Se descarga desde la [Download Library](https://www8.hp.com/us/en/ads/clientmanagement/download.html) de HP Client Management Solutions.

También está disponible en la [PowerShell Gallery](https://www.powershellgallery.com/packages/HPCMSL/), aunque puede que esté menos actualizado.

```powershell
Install-Module -Name HPCMSL -Force -AcceptLicense -SkipPublisherCheck -AllowClobber
```

# Gestión de la BIOS y del dispositivo
## Comprobar la versión de la BIOS del sistema
```powershell
Get-HPBIOSVersion
```

## Comprobar si la versión de la BIOS del sistema es la última disponible
Devuelve True si está actualizada y False si no lo está.
```powershell
Get-HPBIOSUpdates -Check
```
## Comprobar la última versión de BIOS disponible para el sistema
```powershell
Get-HPBIOSUpdates -Latest
```

## Actualizar la BIOS a la última versión disponible para ese equipo
```powershell
Get-HPBIOSUpdates -Flash -Force
```


* [BIOS and Device](https://developers.hp.com/hp-client-management/doc/bios-and-device)

# Referencia

* [HP Client Management Script Library](https://developers.hp.com/hp-client-management/doc/client-management-script-library)
* [HP Client Management Script Library - FAQ](https://developers.hp.com/hp-client-management/doc/FAQ)
* [Installing the HP Client Management Script Library](https://www.configjon.com/installing-the-hp-client-management-script-library/)