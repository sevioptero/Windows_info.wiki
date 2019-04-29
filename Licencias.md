Contenido:
* [Obtener el Product Key de Windows](#obtener-el-product-key-de-windows)
* [Obtener el nombre del servidor KMS (descubierto por dns)](#obtener-el-nombre-del-servidor-kms-descubierto-por-dns)
* [Referencia](#referencia)

***

# Obtener el Product Key de Windows
```powershell
(Get-WmiObject -Class SoftwareLicensingService).OA3xOriginalProductKey
```

# Obtener el nombre del servidor KMS (descubierto por dns)
```powershell
(Get-WmiObject -Class SoftwareLicensingService).DiscoveredKeyManagementServiceMachineName
```

# Referencia
## Idera
* [Managing Windows License Key](https://community.idera.com/database-tools/powershell/powertips/b/tips/posts/managing-windows-license-key).
* [Managing Windows License Key (Part 2)](https://community.idera.com/database-tools/powershell/powertips/b/tips/posts/managing-windows-license-key-part-2).
* [Managing Windows License Key (Part 3)](https://community.idera.com/database-tools/powershell/powertips/b/tips/posts/managing-windows-license-key-part-3).

## powertheshell
* [SoftwareLicensingService](http://www.powertheshell.com/reference/wmireference/root/cimv2/softwarelicensingservice/).