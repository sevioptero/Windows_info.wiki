Contenido:

* [Descarga](#descarga)
* [Consulta de directivas aplicadas](#consulta-de-directivas-aplicadas)
* [Documentación](#documentación)

***

# Descarga
* [Download New Microsoft Edge](https://www.microsoft.com/en-us/edge)
* [Download and deploy the new Microsoft Edge for business](https://www.microsoft.com/en-us/edge/business/download)

## Descargador de la última versión estable
```powershell
Invoke-WebRequest -Uri "https://edgeupdates.microsoft.com/api/products?view=enterprise" -OutFile "EdgeReleases.json"

$Channel = ((Get-Content -Path .\EdgeReleases.json | ConvertFrom-Json)).Product[2]
$Platform = ((Get-Content -Path .\EdgeReleases.json | ConvertFrom-Json)[2]).Releases[1].Platform
$Architecture = ((Get-Content -Path .\EdgeReleases.json | ConvertFrom-Json)[2]).Releases[1].Architecture
$ProductVersion = ((Get-Content -Path .\EdgeReleases.json | ConvertFrom-Json)[2]).Releases[1].ProductVersion
$URL = ((Get-Content -Path .\EdgeReleases.json | ConvertFrom-Json)[2]).Releases[1].Artifacts[0].Location

Write-Host "Descargando Microsoft Edge del canal $Channel para $Platform $Architecture version $ProductVersion"
Invoke-WebRequest -Uri $URL -OutFile "MicrosoftEdgeEnterpriseX64.msi"
```
Fuente:
* [Using PowerShell to download Edge Chromium for Business](https://deploymentresearch.com/using-powershell-to-download-edge-chromium-for-business/)

# Consulta de directivas aplicadas
```
edge://policy/
```


# Documentación
## Microsoft Docs
* [Microsoft Edge documentation](https://docs.microsoft.com/es-es/deployedge/)
* [Microsoft Edge: directivas](https://docs.microsoft.com/es-es/deployedge/microsoft-edge-policies)
* [List of All Internal Microsoft Edge URLs](https://www.tenforums.com/tutorials/151941-list-all-internal-microsoft-edge-urls.html)
* [Notas de la versión para el canal estable de Microsoft Edge](https://docs.microsoft.com/es-es/deployedge/microsoft-edge-relnote-stable-channel)
* [Instalar Microsoft Edge (Educación](https://docs.microsoft.com/es-es/microsoft-365/education/deploy/install-microsoft-edge)
* [Customer adoption materials for Microsoft Edge](https://docs.microsoft.com/es-es/deployedge/microsoft-edge-customer-adoption-kit)

## osddeployment.dk
* [Deploy Edge without Desktop Icon](https://osddeployment.dk/2020/04/15/deploy-edge-without-desktop-icon/)