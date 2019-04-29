Contenido:
* [Dynamics Update](#dynamics-update)
* [Recursos](#recursos)

***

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


# Recursos
## Microsoft Docs
* [DynamicUpdate](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-setup-dynamicupdate)
* [Dynamic Update and Resulting Internet Communication in Windows 7 and Windows Server 2008 R2](https://docs.microsoft.com/es-es/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/ee126093(v=ws.10))
## Microsoft Techcommunity
* [The benefits of Windows 10 Dynamic Update](https://techcommunity.microsoft.com/t5/Windows-IT-Pro-Blog/The-benefits-of-Windows-10-Dynamic-Update/ba-p/467847)

