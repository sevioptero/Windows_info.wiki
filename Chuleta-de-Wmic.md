Contenido:
* [Listar impresoras instaladas e indicar la que está por defecto](#listar-impresoras-instaladas-e-indicar-la-que-está-por-defecto)
* [Mostrar el nombre de la impresora por defecto](#mostrar-el-nombre-de-la-impresora-por-defecto)
* [Ver el nombre de una impresora conociendo una parte de éste](#ver-el-nombre-de-una-impresora-conociendo-una-parte-de-éste)
* [Eliminar una impresora](#eliminar-una-impresora)
* [Consultar datos sobre la BIOS del sistema](#consultar-datos-sobre-la-bios-del-sistema)
* [Consultar datos sobre la placa base](#consultar-datos-sobre-la-placa-base)
* [Consultar el SKU de un equipo](#consultar-el-sku-de-un-equipo)
* [Consultar el UUID de un equipo](#consultar-el-uuid-de-un-equipo)
* [Utilidades](#utilidades)
* [Referencia](#referencia)

***

# Impresoras
## Listar impresoras instaladas e indicar la que está por defecto
```
wmic printer get name,default
```
Lo que nos da la salida:
```
Default  Name
FALSE    Send To OneNote 2016
FALSE    Microsoft XPS Document Writer
TRUE     Microsoft Print to PDF
FALSE    Fax
```

## Mostrar el nombre de la impresora por defecto
```
wmic printer where Default='TRUE' get name
```
Lo que nos da la salida:
```
Name
Microsoft Print to PDF
```

## Ver el nombre de una impresora conociendo una parte de éste
```
wmic printer where "Name like '%hp%'" get name
```
Lo que nos da la salida:
```
Name
HP Color LaserJet 1600
```

## Eliminar una impresora
```
wmic printer where "Name like '%LaserJet 1600%'" Delete
```
Lo que nos da la salida:
```
Eliminando la instancia \\PC01\ROOT\CIMV2:Win32_Printer.DeviceID="HP Color LaserJet 1600"
Instancia eliminada correctamente.
```
# Hardware
## Consultar número de serie de la placa base
El número de serie de la placa base puede ser distinto del número de serie del equipo.
```
wmic baseboard get serialnumber
```

## Consultar número de serie del equipo
El número de serie de la placa base puede ser distinto del número de serie del equipo.
```
wmic bios get serialnumber
```


## Consultar datos sobre la BIOS del sistema
```
wmic bios get Manufacturer, SMBIOSBIOSVersion, Version
```
Lo que nos da la salida:
```
Manufacturer              SMBIOSBIOSVersion  Version
American Megatrends Inc.  1.90               ALASKA - 1072009
```

## Consultar datos sobre la placa base
```batch
wmic baseboard get Manufacturer, Product, SerialNumber, Status
```
Lo que nos da la salida:
```
Manufacturer                        Product                           SerialNumber  Status
Micro-Star International Co., Ltd.  X370 GAMING PRO CARBON (MS-7A32)  H211784422    OK
```

# Consultar el SKU de un equipo
Podemos consultar el SKU así:
```batch
wmic /namespace:\\root\CIMV2\ path Win32_ComputerSystemProduct get SKUNumber
```

# Consultar el UUID de un equipo
Podemos consultar el UUID así:
```batch
wmic csproduct get uuid
```

# Utilidades
* [WMI Explorer](https://github.com/vinaypamnani/wmie2/)
* [SimpleWMIView](https://www.nirsoft.net/utils/simple_wmi_view.html)


# Referencia

## ss64-com
* [WMIC.exe](https://ss64.com/nt/wmic.html)

## Microsoft TechNet
* [Wmic](https://technet.microsoft.com/es-es/library/aa394531.aspx)

## Microsoft Docs
* [WMI Classes](https://docs.microsoft.com/es-es/windows/desktop/wmisdk/wmi-classes)
* [Win32 Provider](https://docs.microsoft.com/es-es/windows/desktop/cimwin32prov/win32-provider)

## Annop
* [Windows 10 WMI Explorer Details for Configuration Manager|Intune](https://www.anoopcnair.com/wmi-explorer-sccm-configuration-manager/)

## Powershell One
* [WMI Reference for PowerShell](https://powershell.one/wmi/)

## HideAndSec
* [WMI](https://hideandsec.sh/books/cheatsheets-82c/page/wmi)