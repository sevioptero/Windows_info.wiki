Contenido:
* [Descripción](#descripcion)
* [Resolver problemas con dominio Azure AD](resolver-problemas-con-dominio-azure-ad)
* [Referencia](#referencia)

***

# Descripción
dsregcmd permite añadir, sacar equipos y consultar estado en Azure Active Directory.

# Resolver problemas con dominio Azure AD
En entornos mixtos (con dominio Active Directory y Azure AD) puede pasar que el equipo se añada al dominio Azure AD pero no al dominio AD.
En ese caso al ir a meterlo en el dominio AD nos dirá que no podemos porque ya está dentro de un dominio Azure AD. Al ir a sacarlo del dominio Azure AD no nos dejará.
Podemos forzar la salida de la siguiente forma:
```
dsregcmd.exe /debug /leave
```
# Referencia
* [Solución de problemas de dispositivos híbridos de Windows 10 y Windows Server 2016 unidos a Azure Active Directory](https://docs.microsoft.com/es-es/azure/active-directory/devices/troubleshoot-hybrid-join-windows-current)
* [Preguntas más frecuentes sobre la administración de dispositivos de Azure Active Directory](https://docs.microsoft.com/es-es/azure/active-directory/devices/faq)
