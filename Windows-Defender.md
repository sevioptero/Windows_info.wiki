Contenido:
* [Eliminar manualmente el Historial de protección de Windows Defender](#eliminar-manualmente-el-historial-de-protección-de-windows-defender)
* [Enlaces](#enlaces)

***

# Eliminar manualmente el Historial de protección de Windows Defender
Si tras eliminar las amenazas detectadas nos siguen apareciendo en el **Historial de protección** podemos eliminarlas manualmente:
1. Vamos a **Inicio**, **Configuración**, **Actualización y seguridad**, **Seguridad de Windows**, **Protección contra virus y amenazas**.
1. En **Configuración de antivirus y protección contra amenazas**, **Administrar la configuración**.
1. Deshabilitamos **Protección en tiempo real** y **Protección basada en la nube**.
1. Ahora eliminamos todo el contenido del siguiente directorio:
   ```
   "%ProgramData%\Microsoft\Windows Defender\Scans\History\Service"
   ```
1. Habilitamos **Protección en tiempo real** y **Protección basada en la nube**.
1. El **Historial de protección** aparecerá vacío. 

# Enlaces
* [Configurar y administrar el Antivirus de Windows Defender con la herramienta de línea de comandos mpcmdrun.exe](https://docs.microsoft.com/es-es/windows/security/threat-protection/windows-defender-antivirus/command-line-arguments-windows-defender-antivirus)
* [Definition updates for Windows Defender Antivirus and other Microsoft antimalware](https://www.microsoft.com/en-us/wdsi/definitions)
* [Set method of the MSFT_MpPreference class](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/defender/set-msft-mppreference)
* [How to manage Microsoft Defender Antivirus with PowerShell on Windows 10](https://www.windowscentral.com/how-manage-microsoft-defender-antivirus-powershell-windows-10)
* [By-passing Anti-Malware](https://medium.com/@vishal_thakur/by-passing-anti-malware-ca2bc5edf41)