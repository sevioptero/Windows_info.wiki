Partimos de una imagen ISO original de Windows 10. 
Montamos la ISO y para el ejemplo suponemos que se monta en la unidad E: 
1. Copiamos el archivo E:\sources\install.wim al directorio C:\Lab\images.
```powershell
New-Item -Path "c:\" -Name "Lab\Images" -ItemType "directory"
Copy-Item "E:\sources\install.wim" -Destination "C:\Lab\images"
```
2. Montamos el archivo de imagen **install.wim**. Como solo vamos a consultarlo lo montamos en solo lectura.
```powershell
New-Item -Path "c:\" -Name "Lab\Offline" -ItemType "directory"
Mount-WindowsImage -ImagePath "C:\Lab\Images\install.wim" -Index 1 -Path "C:\Lab\Offline\" -ReadOnly
```
3. Listamos las aplicaciones Appx que van instaladas en la imagen:
```powershell
Get-AppxProvisionedPackage -Path "C:\Lab\Offline" | Format-Table DisplayName
```
4. Desmontamos la imagen (como no hemos modificado nada no se guardarán los cambios):
```powershell
Dismount-WindowsImage -Path "C:\Lab\Offline"
```
## Recursos:
### Microsoft TechNet
* [Formato de archivo Windows Imaging (WIM)](https://technet.microsoft.com/es-es/library/cc749478(v=ws.10).aspx)
* [ImageX y el formato de imagen WIM](https://technet.microsoft.com/es-es/library/aa905070.aspx)

