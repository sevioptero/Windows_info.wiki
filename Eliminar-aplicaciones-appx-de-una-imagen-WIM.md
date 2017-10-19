Partimos de una imagen ISO original de Windows 10. 
Montamos la ISO y copiamos el archivo \sources\install.wim al directorio C:\Lab\images.
```cmd
Dism /Mount-Image /ImageFile:C:\Lab\images\install.wim /Index:1 /MountDir:C:\Lab\offline
```
Listamos las aplicaciones Appx que van instaladas en la imagen:
```
Dism /Image:C:\Lab\offline /Get-ProvisionedAppxPackages
```
Desmontamos la imagen (como no hemos modificado no se guardarán los cambios):
```
Dism /Unmount-Image /MountDir:C:\Lab\offline /discard
```
## Recursos:
### Microsoft TechNet
* [Formato de archivo Windows Imaging (WIM)](https://technet.microsoft.com/es-es/library/cc749478(v=ws.10).aspx)
* [ImageX y el formato de imagen WIM](https://technet.microsoft.com/es-es/library/aa905070.aspx)

