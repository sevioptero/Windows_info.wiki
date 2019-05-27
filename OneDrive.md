# Configurar las cuentas de usuario silenciosamente en OneDrive
El TenantID debe sustituirse por el de la organzación
```dosbatch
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

# Referencia
## Microsoft Docs
* [Configurar las cuentas de usuario silenciosamente](https://docs.microsoft.com/es-es/onedrive/use-silent-account-configuration)
* [Iniciar la sesión de los usuarios en modo silencioso en el cliente de sincronización de OneDrive con sus credenciales de Windows](https://docs.microsoft.com/es-es/onedrive/use-group-policy#silently-sign-in-users-to-the-onedrive-sync-client-with-their-windows-credentials)
* [Mover en modo silencioso carpetas conocidas de Windows a OneDrive](https://docs.microsoft.com/es-es/onedrive/use-group-policy#silently-move-windows-known-folders-to-onedrive)
* [Buscar el identificador de inquilino de Office 365](https://docs.microsoft.com/es-es/onedrive/find-your-office-365-tenant-id)
