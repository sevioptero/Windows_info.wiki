Contenido:
* [Listar impresoras instaladas e indicar la que está por defecto](#)
* [Mostrar el nombre de la impresora por defecto](#)
* [Ver el nombre de una impresora conociendo una parte de éste](#)
* [Eliminar una impresora](#)
* [Referencia](#)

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
