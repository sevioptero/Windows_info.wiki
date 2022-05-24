
***

## Comprobar si un equipo tiene Secure Boot habilitado
```powershell
Confirm-SecureBootUEFI
```
Otra forma:
`0` = está deshabilitado, `1` = está habilitado.
```powershell
Get-ItemProperty -Path hklm:\System\CurrentControlSet\Control\SecureBoot\State | Select-Object UEFISecureBootEnabled
```

# Enlaces
* [Reparar arranque UEFI en Windows 10](https://es.easeus.com/partition-manager-tips/fix-uefi-boot-in-windows-10.html)
* [Secure Boot](https://docs.microsoft.com/es-es/windows-hardware/design/device-experiences/oem-secure-boot)
* [Solución avanzada de problemas de arranque de Windows](https://docs.microsoft.com/es-es/windows/client-management/advanced-troubleshooting-boot-problems)
* [Plop - Boot manager para equipos antiguos](https://www.plop.at/)

# Pete Batard
* [UEFI:NTFS - Boot NTFS partitions from UEFI](https://github.com/pbatard/uefi-ntfs)
* [Adding a driver to a UEFI firmware](https://github.com/pbatard/efifs/wiki/Adding-a-driver-to-a-UEFI-firmware)
* [Why do I need to disable Secure Boot to use UEFI:NTFS?](https://github.com/pbatard/rufus/wiki/FAQ#why-do-i-need-to-disable-secure-boot-to-use-uefintfs)

# Out of Office Hours (Michael Niehaus)
* [Geeking con UEFI](https://oofhours.com/2019/09/02/geeking-out-with-uefi/)
* [UEFI Secure Boot: Who controls what can run?](https://oofhours.com/2021/01/19/uefi-secure-boot-who-controls-what-can-run/)
* [UEFI Secure Boot: Yes, again](https://oofhours.com/2021/01/27/uefi-secure-boot-yes-again/)
