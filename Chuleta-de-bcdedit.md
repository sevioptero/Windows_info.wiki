Contenido:
* [Mostrar las entradas que contiene un almacén](#mostrar-las-entradas-que-contiene-un-almacén)
* [Modificar la descripción de un entrada del menú](#modificar-la-descripción-de-un-entrada-del-menú)
* [Modificar el orden en el que se muestran las entradas](#modificar-el-orden-en-el-que-se-muestran-las-entradas)
* [Modificar el tiempo de muestra del menú](#modificar-el-tiempo-de-muestra-del-menú)
* [Modificar la entrada que se inicia por defecto](#modificar-la-entrada-que-se-inicia-por-defecto)
* [Añadir una entrada al inicio del menú](#añadir-una-entrada-al-inicio-del-menú)
* [Añadir una entrada al final del menú](#añadir-una-entrada-al-final-del-menú)
* [Eliminar una entrada del menú](#eliminar-una-entrada-del-menú)
* [Habilitar PAE para una entrada del menú](#habilitar-pae-para-una-entrada-del-menú)
* [Crear una nueva entrada de inicio en el menú con opciones de inicio diferentes](#crear-una-nueva-entrada-de-inicio-en-el-menú-con-opciones-de-inicio-diferentes)
* [Crear una entrada para iniciar un WIM desde un disco duro](#crear-una-entrada-para-iniciar-un-wim-desde-un-disco-duro)
* [Referencia](#referencia)

***

# Ejemplos de uso de Bcdedit.exe
Es conveniente usar Símbolo del sistema. Desde PowerShell pueden dar error algunos comandos por confusión con los caracteres {}.

## Mostrar las entradas que contiene un almacén
```
bcdedit /enum
```
## Modificar la descripción de un entrada del menú
```
Bcdedit /set ID description "The new description"
```
## Modificar el orden en el que se muestran las entradas
```
bcdedit /displayorder {802d5e32-0784-11da-bd33-000476eba25f} {cbd971bf-b7b8-4885-951a-fa03044f5d71} {ntldr}
```
Se especifican 3 entradas, dos identificadas por su GUId y una por su nombre
## Modificar el tiempo de muestra del menú
```
bcdedit /timeout 5
```
## Modificar la entrada que se inicia por defecto
```
bcdedit /default {current}   <- Si hemos iniciado en la que queremos poner por defecto
bcdedit /default {id}
```
## Añadir una entrada al inicio del menú
```
bcdedit /displayorder {802d5e32-0784-11da-bd33-000476eba25f} /addfirst
```
## Añadir una entrada al final del menú
```
bcdedit /displayorder {802d5e32-0784-11da-bd33-000476eba25f} /addlast
```
## Eliminar una entrada del menú
```
bcdedit /displayorder {802d5e32-0784-11da-bd33-000476eba25f} /remove
```
## Habilitar PAE para una entrada del menú
```
bcdedit /set {802d5e32-0784-11da-bd33-000476eba25f} PAE ForceEnable
```
## Crear una nueva entrada de inicio en el menú con opciones de inicio diferentes
1. Hacemos una copia de la entrada y nos devuelve el ID de la nueva entrada (NewID).
```
bcdedit /copy ID /d "New entry description"
```
2. Modificamos la información de la partición
```
bcdedit /set NewID device partition=d:
bcdedit /set NewID osdevice partition=d:
```
3. Añadimos la nueva entrada al menu
```
Bcdedit /displayorder NewID –addlast
```
## Crear una entrada para iniciar un WIM desde un disco duro
1. Creamos un objeto "Ramdiskoptions" en el almacén BCD.
```
bcdedit /create {ramdiskoptions} /d "Ramdisk options"
bcdedit /set {ramdiskoptions} ramdisksdidevice partition=c:
bcdedit /set {ramdiskoptions} ramdisksdipath \boot\boot.sdi
```
2. Creamos una nueva entrada de inicio
```
bcdedit -create /d "Display Text" /application OSLOADER
```
3. Con el nuevo identificador (NewGUID) configuramos la nueva entrada
```
bcdedit /set {NewGUID} device ramdisk=[c:]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {NewGUID} path \windows\system32\winload.exe
bcdedit /set {NewGUID} osdevice ramdisk=[c:]\sources\boot.wim,{ramdiskoptions}
bcdedit /set {NewGUID} systemroot \windows
```
# Referencia
## Microsoft Docs:
* [Tools for Changing Boot Options for Driver Testing and Debugging](https://docs.microsoft.com/es-es/windows-hardware/drivers/devtest/boot-options-for-driver-testing-and-debugging)
* [Editing Boot Options](https://docs.microsoft.com/es-es/windows-hardware/drivers/devtest/editing-boot-options)

## Microsoft MSDN:
* [BCDEdit Options Reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcd-boot-options-reference)

## Win10-guru
* [Make Windows Boot menu work for you](https://win10.guru/make-windows-boot-menu-work-for-you/)
* [Native Boot VHD – One-Click Deployment](https://win10.guru/native-boot-vhd-one-click-deployment/)