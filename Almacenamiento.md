# TRIM y SSD
* [Windows: TRIM, SSD](https://www.sysadmit.com/2019/03/windows-trim-ssd.html)

# REAgentC
* [REAgentC command-line options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/reagentc-command-line-options)

# Almacenamiento reservado de Windows
* [DISM Reserved Storage Command-line Options](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/dism-storage-reserve)
* [Windows 10 and reserved storage](https://techcommunity.microsoft.com/t5/storage-at-microsoft/windows-10-and-reserved-storage/ba-p/428327)
* [How to Check Reserved Storage Size in Windows 10](https://www.tenforums.com/tutorials/124859-check-reserved-storage-size-windows-10-a.html)

# Tamaño máximo de ruta
* [Maximum Path Length Limitation](https://docs.microsoft.com/es-es/windows/win32/fileio/maximum-file-path-limitation)

# Determinar URL de descarga de un archivo
En las particiones NTFS Windows almacena en los metadatos la URL desde la que se descargó un archivo.

Abrimos un Símbolo del sistema con privilegios de administrador.
```dosbatch
notepad EViews12Installer(64-bit).exe:Zone.Identifier
```
Nos abre el archivo con los metadatos:
```
[ZoneTransfer]
ZoneId=3
ReferrerUrl=https://eviews.com/
HostUrl=https://cdn1.eviews.com/EViews12Installer%2864-bit%29.exe
```
No funciona con archivos que tengan espacios en el nombre.

# Referencia
## Microsoft Docs:
* [Hard drives and partitions](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/hard-drives-and-partitions).
* [BIOS/MBR-based hard drive partitions](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/configure-biosmbr-based-hard-drive-partitions).
* [UEFI/GPT-based hard drive partitions](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions)
* [Windows and GPT FAQ](https://docs.microsoft.com/es-es/previous-versions/windows/hardware/design/dn640535(v=vs.85))
* [Sample: Configure UEFI/GPT-Based Hard Drive Partitions by Using Windows PE and DiskPart](https://docs.microsoft.com/es-es/previous-versions/windows/it-pro/windows-8.1-and-8/hh825686(v=win.10))

## Windows File Recovery
* [Microsoft Store - Windows File Recovery](https://www.microsoft.com/es-es/p/app/9n26s50ln705)
* [Recover lost files on Windows 10](https://support.microsoft.com/es-es/help/4538642/windows-10-restore-lost-files)
* [Exploring File Recovery in Windows 10](https://adamtheautomator.com/exploring-file-recovery-in-windows-10/)

## Mike Terrill
* [USB Flash Drives, UEFI and large WIMs](https://miketerrill.net/2016/10/16/usb-flash-drives-uefi-and-large-wims/)
* [Create multiple partitions on ANY USB Flash Drive](https://miketerrill.net/2016/11/21/create-multiple-partitions-on-any-usb-flash-drive/)

## Operating System Deployment Couture
* [MDT : Solving the 4 GB file limitation of UEFI and USB Flash drives for good](http://www.osd-couture.com/2019/05/mdt-solving-4-gb-file-limitation-on.html)

## Ten Forums
* [Create bootable USB installer if install.wim is greater than 4GB](https://www.tenforums.com/tutorials/118137-create-bootable-usb-installer-if-install-wim-greater-than-4gb.html)

## Pete Batard
* [UEFI:NTFS - Boot NTFS partitions from UEFI](https://github.com/pbatard/uefi-ntfs)
* [Adding a driver to a UEFI firmware](https://github.com/pbatard/efifs/wiki/Adding-a-driver-to-a-UEFI-firmware)

## Ventoy
Permite crear un USB que inicia desde archivos ISO.
* [Ventoy](https://www.ventoy.net/)
* [GitHub - Ventoy](https://github.com/ventoy/Ventoy)
* [GitHub - Ventoy (Releases)](https://github.com/ventoy/Ventoy/releases)