Contenido:

* [Gestión de la BIOS en HP](#gestión-de-la-bios-en-hp-con-hp-client-management-script-library)
   * [Instalar el módulo HPCMSL](#Instalar-el-módulo-hpcmsl)
   * [Consultar versión de la BIOS del equipo](#consultar-versión-de-la-bios-del-equipo)
   * [Consultar la última versión de la BIOS disponible para el equipo](#consultar-la-última-versión-de-la-bios-disponible-para-el-equipo)
   * [Consultar el modo de inicio del equipo](#consultar-el-modo-de-inicio-del-equipo)
   * [Descargar el último archivo de BIOS disponible](#descargar-el-último-archivo-de-bios-disponible)
   * [Aplicar la actualización de la BIOS](#aplicar-la-actualización-de-la-bios)
   * [Documentación](#documentación)
* [Gestión de la BIOS en Lenovo](#gestión-de-la-bios-en-lenovo)
* [Gestión de la BIOS en Dell](#gestión-de-la-bios-en-dell)
* [Enlaces](#enlaces)

***

# Gestión de la BIOS en HP con HP Client Management Script Library
## Instalar el módulo HPCMSL
```powershell
Install-Module -Name HPCMSL
```

## Consultar versión de la BIOS del equipo
```powershell
Get-HPBIOSVersion
```

## Consultar la última versión de la BIOS disponible para el equipo
```powershell
Get-HPBIOSUpdates -Latest
```

## Consultar el modo de inicio del equipo
Para consultar si el equipo ha iniciado en modo UEFI o en modo Legacy (BIOS):
```powershell
(Get-HPDeviceBootInformation).Mode
```

## Descargar el último archivo de BIOS disponible
```powershell
Get-HPBIOSUpdates -Download
```
El archivo se descargará en `$env:USERPROFILE\Documents`.

También podemos especificar la ruta completa del archivo descargado así:
```powershell
Get-HPBIOSUpdates -Download -SaveAs C:\swsetup\BIOS\Bios.BIN
```

## Aplicar la actualización de la BIOS
Una vez descargado el archivo de actualización, podemos aplicarlo así:
```powershell
Update-HPFirmware -File "C:\swsetup\BIOS\Bios.BIN" -Quiet
```

El proceso de actualización no se inicia hasta que no se reinicia el equipo.

## Documentación
* [PowerShell Gallery - HPCMSL](https://www.powershellgallery.com/packages/HPCMSL)
* [BIOS and Device](https://developers.hp.com/hp-client-management/doc/bios-and-device)
* [HP BIOS Password Management](https://www.configjon.com/hp-bios-password-management/)
* [Configuring HP BIOS Settings During OSD/IPU](https://ryandengstrom.com/2019/04/22/configuring-hp-bios-settings-during-osd-ipu/)
* [HP Client Management Script Library](https://ftp.hp.com/pub/caps-softpaq/cmit/hp-cmsl.html)

# Gestión de la BIOS en Lenovo
* [Lenovo BIOS Password Management](https://www.configjon.com/lenovo-bios-password-management/)
* [Modern BIOS Management – Lenovo Systems](https://www.scconfigmgr.com/2017/07/13/modern-bios-management-lenovo-systems/)
* [Lenovo BIOS Settings Management](https://www.configjon.com/lenovo-bios-settings-management/)
* [Lenovo BIOS/UEFI Deployment Guide](https://download.lenovo.com/cdrt/wp/bios.html)

# Gestión de la BIOS en Dell
* [Dell BIOS Settings Management](https://www.configjon.com/dell-bios-settings-management/)

# Enlaces
* [List and change BIOS settings with PowerShell](http://www.systanddeploy.com/2019/03/list-and-change-bios-settings-with.html)
* [Firmware and BIOS management scripts](https://github.com/ConfigJon/Firmware-Management)
* [GetBIOS module new version - List BIOS Settings from local or remote computer](http://www.systanddeploy.com/2020/07/getbios-module-new-version-list-bios.html)