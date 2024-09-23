Contenido:

* [Windows](#windows)
   * [Windows 10](#windows-10)
   * [Windows 8/8.1](#windows-881)
   * [Windows 7](#windows-7)
* [Microsoft Office](#microsoft-office)
* [OneDrive](#onedrive)
* [Navegadores](#navegadores)
   * [Internet Explorer](#internet-explorer)
   * [Google Chrome](#google-chrome)
   * [Mozilla Firefox](#mozilla-firefox)
   * [Microsoft Edge](#microsoft-edge)
* [Varios](#varios)
   * [Microsoft Desktop Optimization Pack](#microsoft-desktop-optimization-pack)
   * [Citrix Receiver](#citrix-receiver)
   * [Adobe Acrobat](#adobe-acrobat)
* [Notas sobre las políticas](#notas-sobre-las-políticas)
   * [Ubicación](#ubicación)
   * [Restablecer las directivas de grupo](#restablecer-las-directivas-de-grupo)
   * [Habilitar GPEDIT en Windows 10 Home](#habilitar-gpedit-en-windows-10-home)
* [Enlaces](#enlaces)

***

# Windows
## Windows 10
* [Group Policy Settings Reference Spreadsheet for Windows 10 May 2021 Update (21H1)](https://www.microsoft.com/en-us/download/details.aspx?id=103125)
* [Administrative Templates (.admx) for Windows 10 October 2020 Update (20H2) - v2.0](https://www.microsoft.com/en-us/download/details.aspx?id=103060)
* [Administrative Templates (.admx) for Windows 10 October 2020 Update (20H2)](https://www.microsoft.com/en-us/download/details.aspx?id=102157)
* [Administrative Templates (.admx) for Windows 10 May 2020 Update (2004)](https://www.microsoft.com/en-us/download/101445)
* [Administrative Templates (.admx) for Windows 10 November 2019 Update (1909)](https://www.microsoft.com/en-us/download/100591)
* [Administrative Templates (.admx) for Windows 10 May 2019 Update (1903)](https://www.microsoft.com/es-es/download/details.aspx?id=58495).
* [Administrative Templates (.admx) for Windows 10 October 2018 Update (1809)](https://www.microsoft.com/en-us/download/details.aspx?id=57576).
* [Administrative Templates (.admx) for Windows 10 April 2018 Update (1803) - Español](https://www.microsoft.com/es-es/download/details.aspx?id=56880).
* [Administrative Templates (.admx) for Windows 10 (1607) and Windows Server 2016 - Español](https://www.microsoft.com/es-es/download/details.aspx?id=53430).
* [Administrative Templates (.admx) for Windows 10 - Español](https://www.microsoft.com/es-es/download/details.aspx?id=48257).

## Windows 8/8.1
* [Administrative Templates (.admx) for Windows 8.1 Update and Windows Server 2012 R2 Update](https://www.microsoft.com/en-us/download/details.aspx?id=43413).
* [Administrative Templates (.admx) for Windows 8 and Windows Server 2012 - Español](https://www.microsoft.com/es-es/download/details.aspx?id=36991).

## Windows 7
* [Administrative Templates (ADMX) for Windows Server 2008 R2 and Windows 7](https://www.microsoft.com/en-us/download/details.aspx?id=6243).
* [Administrative Templates (.admx) for Windows Vista](https://www.microsoft.com/en-us/download/details.aspx?id=17835)

# Microsoft Office
* [Administrative Template files (ADMX/ADML) and Office Customization Tool for Office 365 ProPlus, Office 2019, and Office 2016](https://www.microsoft.com/en-us/download/details.aspx?id=49030)
* [Office 2013 Administrative Template files (ADMX/ADML) and Office Customization Tool](https://www.microsoft.com/en-us/download/details.aspx?id=35554).
* [Office 2010 Administrative Template files (ADM, ADMX/ADML) and Office Customization Tool download](https://www.microsoft.com/en-us/download/details.aspx?id=18968).
* [Archivos de la plantilla administrativa de 2007 Office system (ADM, ADMX y ADML) y Herramienta de personalización de Office, versión 2.0](https://www.microsoft.com/es-es/download/details.aspx?id=22666).

# OneDrive
Instalamos el cliente y copiamos los archivos a la carpeta C:\Windows\PolicyDefinitions.

* `%Version%` es la versión de OneDrive.

```batch
copy /Y %localappdata%\Microsoft\OneDrive\%Version%\adm\OneDrive.admx %windir%\PolicyDefinitions
copy /Y %localappdata%\Microsoft\OneDrive\%Version%\adm\es\OneDrive.adml %windir%\PolicyDefinitions\es-ES
```

# Navegadores
## Internet Explorer
* [Administrative Templates for Internet Explorer](https://www.microsoft.com/en-us/download/details.aspx?id=40905).

## Google Chrome
* [Definir políticas de Chrome en dispositivos para ordenadores gestionados](https://support.google.com/chrome/a/answer/187202?hl=es).
* [The Chromium Projects - Policy Templates](https://www.chromium.org/administrators/policy-templates).

## Mozilla Firefox
* [Mozilla Firefox - Policy-templates](https://github.com/mozilla/policy-templates).

## Microsoft Edge
* [Microsoft Edge - Policy-templates](https://www.microsoft.com/es-es/edge/business/download)

# Varios
## Microsoft Desktop Optimization Pack
* [Plantillas administrativas de Microsoft Desktop Optimization Pack](https://www.microsoft.com/es-es/download/details.aspx?id=55531).

## Citrix Receiver
* [Configurar la plantilla administrativa de objeto de directiva de grupo](https://docs.citrix.com/es-es/receiver/windows/current-release/configure/config-gpo-template.html).
* [Receiver for Windows](https://www.citrix.com/downloads/citrix-receiver/windows/receiver-for-windows-latest.html).

## Adobe Acrobat
* [Adobe Acrobat Group Policy-Active Directory](https://www.adobe.com/devnet-docs/acrobatetk/tools/DesktopDeployment/gpo.html).
* [Adobe adds Group Policy Administrative Templates to Adobe Acrobat and Reader DC](https://www.404techsupport.com/2015/07/15/adobeacrobat-readerdc-grouppolicy/).
* [Adobe Acrobat ADM Template (ftp)](ftp://ftp.adobe.com/pub/adobe/acrobat/win/AcrobatDC/misc/AcrobatADMTemplate.zip).

# Notas sobre las políticas
## Ubicación
Cuando se configura una política desde GPEDIT.MSC se modifica el registro de Windows. Además se crea dentro de `C:\Windows\System32\GroupPolicy\Machine\` o de `C:\Windows\System32\GroupPolicy\User\` los archivos `comment.cmtx` y `Registry.pol` que contienen información de las políticas aplicadas. 

## Restablecer las directivas de grupo
Si eliminamos esos directorios se eliminan las políticas aplicadas.

## Habilitar GPEDIT en Windows 10 Home
Crear y ejecutar el siguiente archivo BAT.
```dosbatch
@echo off 
pushd "%~dp0" 

dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt 
dir /b %SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt 

for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i" 
pause
```

# Enlaces
* [GetADMX - Group Policy Administrative Templates Catalog](https://getadmx.com/).
* [Group Policy Administrative Templates Catalog](https://admx.help/)
* [Group Policy Search](https://gpsearch.azurewebsites.net/)

Original de:

[https://blog.soporteti.net/plantillas-administrativas-de-gpos-para-office-google-chrome-y-mas/](https://blog.soporteti.net/plantillas-administrativas-de-gpos-para-office-google-chrome-y-mas/).