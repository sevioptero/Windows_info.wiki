Contenido:

* [Varios](#varios)
* [Dynamics Update](#dynamics-update)
* [Enlaces](#enlaces)
* [Alternativas](#alternativas)
* [HP](#hp)
* [Recursos](#recursos)

***

# Varios
## Consultar el punto de distribución de Windows Update
Clave:
```
HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate
```
Nombre:
```
WUServer
```


# Dynamics Update
## Habilitar Dynamic Update en instalación manual
Sustituiremos `enable` por `disable` para deshabilitarla.
```dosbatch
setup /auto upgrade /DynamicUpdate enable
```

## Habilitar Dynamic Update en instalación desatendida
Sustituiremos `True` por `False` para deshabilitarla.
```xml
<DynamicUpdate>
     <Enable>True</Enable>
</DynamicUpdate>
```
# Enlaces
* [Solución de problemas de Windows Update](https://docs.microsoft.com/es-es/windows/deployment/update/windows-update-troubleshooting)
* [Códigos de error de Windows Update por componente](https://docs.microsoft.com/es-es/windows/deployment/update/windows-update-error-reference)
* [Mitigación y errores comunes de Windows Update](https://docs.microsoft.com/es-es/windows/deployment/update/windows-update-errors)
* [Historial de actualizaciones de Windows 10](https://support.microsoft.com/es-es/help/4464619/windows-10-update-history)
* [Update and Configure the Automatic Updates Client Computer](https://docs.microsoft.com/es-es/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd939900(v=ws.10))
* [Ocultar actualizaciones de Windows o de controladores](https://support.microsoft.com/es-es/help/4026726/windows-10-hide-updates-or-driver-updates)
* [The benefits of Windows 10 Dynamic Update](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/the-benefits-of-windows-10-dynamic-update/ba-p/467847)
* [WinRE - Eliminar actualizaciones offline ante fallas de arranque](https://www.youtube.com/watch?v=i6Y3Fpx095U)
* [How many types of Windows updates are there?](https://oofhours.com/2021/10/25/how-many-types-of-windows-updates-are-there/)

# Alternativas
* [Patchfluent](https://github.com/builtbybel/patchfluent)
* [WuMgr](https://github.com/DavidXanatos/wumgr)
* [Windows Update MiniTool](https://www.majorgeeks.com/files/details/windows_update_minitool.html)
* [Módulo PS PSWindowsUpdate](https://www.powershellgallery.com/packages/PSWindowsUpdate/)
* [UUP dump](https://uupdump.ml/)
* [Windows Update Restored](http://windowsupdaterestored.com/)
* [Legacy Update](https://legacyupdate.net/)

# HP
* [HP Commercial Systems Automatic BIOS Update Through Windows Update Whitepaper](https://t.co/hd3eBNFmRG)

# Recursos

## Microsoft Docs
* [DynamicUpdate](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-setup-dynamicupdate)
* [Dynamic Update and Resulting Internet Communication in Windows 7 and Windows Server 2008 R2](https://docs.microsoft.com/es-es/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ee126093(v=ws.10))
* [Windows Update log files](https://docs.microsoft.com/en-us/windows/deployment/update/windows-update-logs)

## Microsoft Techcommunity
* [The benefits of Windows 10 Dynamic Update](https://techcommunity.microsoft.com/t5/Windows-IT-Pro-Blog/The-benefits-of-Windows-10-Dynamic-Update/ba-p/467847)
* [Updating Windows 10 media with Dynamic Update packages](https://techcommunity.microsoft.com/t5/Windows-IT-Pro-Blog/Updating-Windows-10-media-with-Dynamic-Update-packages/ba-p/982477)

## GitHub
* [Registry keys for configuring Automatic Updates & WSUS](https://github.com/vFense/vFenseAgent-win/wiki/Registry-keys-for-configuring-Automatic-Updates-&-WSUS)
