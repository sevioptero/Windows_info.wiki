Contenido:

# Descarga
* [Elija entre la versión de 64 bits, 32 y ARM de OneDrive](https://support.microsoft.com/es-es/office/elija-entre-la-versi%C3%B3n-de-64-bits-32-y-arm-de-onedrive-9d36d262-4fc2-4019-a8f6-314ef41a29d1)

# Configuración
* [Ubicación de las plantillas .adml y .admx](#ubicación-de-las-plantillas-adml-y-admx)
* [Configurar las cuentas de usuario silenciosamente en OneDrive](#configurar-las-cuentas-de-usuario-silenciosamente-en-onedrive)
* [Eliminar la configuración de OneDrive](#eliminar-la-configuración-de-onedrive)
* [Deshabilitar las notificaciones de OneDrive](#deshabilitar-las-notificaciones-de-onedrive)
* [Referencia](#referencia)

***

# Ubicación de las plantillas .adml y .admx
En una instalación por usuario (opción por defecto):
```batch
%localappdata%\Microsoft\OneDrive\VERSION\adm
```
En una instalación por equipo:
```batch
"%ProgramFiles(x86)%\Microsoft OneDrive\VERSION\adm"
```

# Configurar las cuentas de usuario silenciosamente en OneDrive
## Desde PowerShell
El TenantID debe sustituirse por el de la organización
```powershell
#
# AutoConfiguracion de OneDrive para la Empresa
#
# Fecha: 29/05/2019
# Version: 0.2
#


# TenantID 
$TenantID = "1111-2222-3333-4444"

# Habilitar inicio de sesion silencioso en OneDrive para la Empresa
Write-Host "[$env:COMPUTERNAME] Habilitar inicio de sesion silencioso en OneDrive para la Empresa" -ForegroundColor Green
$rutaRegistro = "HKLM:\SOFTWARE\Policies\Microsoft\OneDrive"
$Name = "SilentAccountConfig"
$Value = 1
if (!(Test-Path $rutaRegistro)) {
    New-Item -Path $rutaRegistro -Force | Out-Null
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $Value -PropertyType DWORD -Force | Out-Null
}
else {
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $Value -PropertyType DWORD -Force | Out-Null
}

# Habilitar Mover las carpetas conocidas de Windows a OneDrive
Write-Host "[$env:COMPUTERNAME] Habilitar Mover las carpetas conocidas de Windows a OneDrive" -ForegroundColor Green
$rutaRegistro = "HKLM:\SOFTWARE\Policies\Microsoft\OneDrive"
$Name = "KFMSilentOptIn"
$Name2 = "KFMSilentOptInWithNotification"
$Value2 = 1  # 1 avisa de la redireccion, 0 no avisa

if (!(Test-Path $rutaRegistro)) {
    New-Item -Path $rutaRegistro -Force | Out-Null
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $TenantID -PropertyType STRING -Force | Out-Null
    New-ItemProperty -Path $rutaRegistro -Name $Name2 -Value $Value2 -PropertyType DWORD -Force | Out-Null
}
else {
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $TenantID -PropertyType STRING -Force | Out-Null
    New-ItemProperty -Path $rutaRegistro -Name $Name2 -Value $Value2 -PropertyType DWORD -Force | Out-Null
}

# Habilitar la sincronizacion bajo demanda
Write-Host "[$env:COMPUTERNAME] Habilitar la sincronizacion bajo demanda" -ForegroundColor Green
$rutaRegistro = "HKLM:\SOFTWARE\Policies\Microsoft\OneDrive"
$Name = "FilesOnDemandEnabled"
$Value = 1
if (!(Test-Path $rutaRegistro)) {
    New-Item -Path $rutaRegistro -Force | Out-Null
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $Value -PropertyType DWORD -Force | Out-Null
}
else {
    New-ItemProperty -Path $rutaRegistro -Name $Name -Value $Value -PropertyType DWORD -Force | Out-Null
}
```

## Desde el Símbolo de sistema
El TenantID debe sustituirse por el de la organización
```dosbatch
::
:: AutoConfiguracion de OneDrive para la Empresa
::
:: Fecha: 27/05/2019
:: Version: 0.1
::

@echo off
:: TenantID 
set TenantID=1111-2222-3333-4444

echo Habilitar inicio de sesion silencioso en OneDrive para la Empresa
%systemroot%\system32\reg add "HKLM\SOFTWARE\Policies\Microsoft\OneDrive" /V "SilentAccountConfig" /T REG_DWORD /D 1 /F

echo Habilitar Mover las carpetas conocidas de Windows a OneDrive
%systemroot%\system32\reg add "HKLM\SOFTWARE\Policies\Microsoft\OneDrive" /V "KFMSilentOptIn" /T REG_SZ /D "%TenantID%" /F

echo Habilitar que avise de la redireccion automatica de carpetas
:: 1 avisa de la redireccion, 0 no avisa
%systemroot%\system32\reg add "HKLM\SOFTWARE\Policies\Microsoft\OneDrive" /V "KFMSilentOptInWithNotification" /T REG_DWORD /D 1 /F

echo Habilitar la sincronizacion bajo demanda
%systemroot%\system32\reg add "HKLM\SOFTWARE\Policies\Microsoft\OneDrive" /V "FilesOnDemandEnabled" /T REG_DWORD /D 1 /F
```

# Eliminar la configuración de OneDrive
```powershell
#
# Elimina la autoConfiguracion de OneDrive para la Empresa
#
# Fecha: 29/05/2019
# Version: 0.1
#

$rutaRegistro = "HKLM:\SOFTWARE\Policies\Microsoft\OneDrive"

if (Test-Path ($rutaRegistro)) {
    Write-Host "[$env:COMPUTERNAME] Eliminando configuración silenciosa de OneDrive para la Empresa" -ForegroundColor Green
    $Property = "SilentAccountConfig"
    Remove-ItemProperty -Path "$rutaRegistro" -Name $Property
    $Property = "KFMSilentOptIn"
    Remove-ItemProperty -Path "$rutaRegistro" -Name $Property
    $Property = "KFMSilentOptInWithNotification"
    Remove-ItemProperty -Path "$rutaRegistro" -Name $Property
    $Property = "FilesOnDemandEnabled"
    Remove-ItemProperty -Path "$rutaRegistro" -Name $Property
}
else {
    Write-Host "[$env:COMPUTERNAME] No existe configuración silenciosa de OneDrive para la Empresa" -ForegroundColor Red -BackgroundColor Black
}
```

# Deshabilitar las notificaciones de OneDrive
```
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Notifications\Settings\Microsoft.SkyDrive.Desktop\Enabled = 0 (DWORD)
```

# Referencia
## Microsoft Docs
* [Guía de OneDrive para empresas](https://docs.microsoft.com/es-es/onedrive/plan-onedrive-enterprise)
* [Configurar las cuentas de usuario silenciosamente](https://docs.microsoft.com/es-es/onedrive/use-silent-account-configuration)
* [Iniciar la sesión de los usuarios en modo silencioso en el cliente de sincronización de OneDrive con sus credenciales de Windows](https://docs.microsoft.com/es-es/onedrive/use-group-policy#silently-sign-in-users-to-the-onedrive-sync-client-with-their-windows-credentials)
* [Mover en modo silencioso carpetas conocidas de Windows a OneDrive](https://docs.microsoft.com/es-es/onedrive/use-group-policy#silently-move-windows-known-folders-to-onedrive)
* [Buscar el identificador de inquilino de Office 365](https://docs.microsoft.com/es-es/onedrive/find-your-office-365-tenant-id)
* [Listado de directivas configurables en OneDrive](https://docs.microsoft.com/es-es/onedrive/use-group-policy#list-of-policies)
* [Usar la directiva de grupo para controlar la configuración de sincronización de OneDrive](https://docs.microsoft.com/es-es/onedrive/use-group-policy)
* [Top 5 tips for efficiently deploying and configuring OneDrive](https://techcommunity.microsoft.com/t5/Microsoft-OneDrive-Blog/Top-5-tips-for-efficiently-deploying-and-configuring-OneDrive/ba-p/913188)
* [Notas de la versión de OneDrive](https://support.microsoft.com/es-es/office/notas-de-la-versi%c3%b3n-de-onedrive-845dcf18-f921-435e-bf28-4e24b95e5fc0?ui=es-es&rs=es-es&ad=es)