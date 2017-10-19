Partimos de una imagen ISO original de Windows 10. 
Montamos la ISO y para el ejemplo suponemos que se monta en la unidad E: 
1. Copiamos el archivo E:\sources\install.wim al directorio C:\Lab\images.
```
mkdir C:\Lab\images
copy E:\sources\install.wim C:\Lab\images
```
2. Montamos el archivo de imagen **install.wim**.
```
mkdir C:\Lab\offline
Dism /Mount-Image /ImageFile:C:\Lab\images\install.wim /Index:1 /MountDir:C:\Lab\offline
```
3. Listamos las aplicaciones Appx que van instaladas en la imagen:
```
Dism /Image:C:\Lab\offline /Get-ProvisionedAppxPackages
```
4. Desmontamos la imagen (como no hemos modificado nada no se guardarán los cambios):
```
Dism /Unmount-Image /MountDir:C:\Lab\offline /discard
```
## Recursos:
### Microsoft TechNet
* [Formato de archivo Windows Imaging (WIM)](https://technet.microsoft.com/es-es/library/cc749478(v=ws.10).aspx)
* [ImageX y el formato de imagen WIM](https://technet.microsoft.com/es-es/library/aa905070.aspx)

