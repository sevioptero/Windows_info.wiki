Partimos de una imagen ISO original de Windows 10. 
Montamos la ISO y para el ejemplo suponemos que se monta en la unidad E: 
1. Copiamos el archivo E:\sources\install.wim al directorio C:\Lab\images.
```powershell
New-Item -Path "c:\" -Name "Lab\Images" -ItemType "directory"
Copy-Item "E:\sources\install.wim" -Destination "C:\Lab\images"
```
2. Montamos el archivo de imagen **install.wim**. 
```powershell
New-Item -Path "c:\" -Name "Lab\Offline" -ItemType "directory"
Mount-WindowsImage -ImagePath "C:\Lab\Images\install.wim" -Index 1 -Path "C:\Lab\Offline\" 
```
3. Listamos las aplicaciones Appx que van instaladas en la imagen:
```powershell
Get-AppxProvisionedPackage -Path "C:\Lab\Offline" | Format-Table DisplayName
```
Y nos mostrará algo similar a esto:
```
DisplayName
-----------
Microsoft.3DBuilder
Microsoft.BingWeather
Microsoft.DesktopAppInstaller
Microsoft.Getstarted
Microsoft.Messaging
Microsoft.Microsoft3DViewer
Microsoft.MicrosoftOfficeHub
Microsoft.MicrosoftSolitaireCollection
Microsoft.MicrosoftStickyNotes
Microsoft.MSPaint
Microsoft.Office.OneNote
Microsoft.OneConnect
Microsoft.People
Microsoft.SkypeApp
Microsoft.StorePurchaseApp
Microsoft.Wallet
Microsoft.Windows.Photos
Microsoft.WindowsAlarms
Microsoft.WindowsCalculator
Microsoft.WindowsCamera
microsoft.windowscommunicationsapps
Microsoft.WindowsFeedbackHub
Microsoft.WindowsMaps
Microsoft.WindowsSoundRecorder
Microsoft.WindowsStore
Microsoft.XboxApp
Microsoft.XboxGameOverlay
Microsoft.XboxIdentityProvider
Microsoft.XboxSpeechToTextOverlay
Microsoft.ZuneMusic
Microsoft.ZuneVideo
```
4. Desmontamos la imagen:
```powershell
Dismount-WindowsImage -Path "C:\Lab\Offline" -Save
```
## Recursos:
### Microsoft TechNet
* [Formato de archivo Windows Imaging (WIM)](https://technet.microsoft.com/es-es/library/cc749478(v=ws.10).aspx)
* [ImageX y el formato de imagen WIM](https://technet.microsoft.com/es-es/library/aa905070.aspx)

