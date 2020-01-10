Contenido:
* [Creación de un archivo de respuestas para sysprep básico](#creación-de-un-archivo-de-respuestas-para-sysprep-básico)
* [Uso del archivo de respuestas](#uso-del-archivo-de-respuestas)
* [Referencia](#referencia)

***

# Creación de un archivo de respuestas para sysprep básico
## Descarga e instalación de Windows Assessment and Deployment Kit (Windows ADK)
Descargamos el Windows Assessment and Deployment Kit (Windows ADK) desde [aquí](https://docs.microsoft.com/es-es/windows-hardware/get-started/adk-install).
Lo instalamos con las opciones por defecto.

## Creación de un archivo de respuestas para sysprep
1. Abrimos el programa **Administrador de imágenes de sistema de Windows**.
1. Pulsamos en **Nuevo archivo de respuesta**.
    * La primera vez nos dirá: **Si edita un archivo de respuesta sin abrir una imagen de Windows, se le limitará la funcionalidad. ¿Desea abrir una imagen de Windows ahora?**
    * Pulsamos en **Sí**. Indicamos la ruta a la ubicación donde se encuentre el archivo de imagen de Windows (normalmente install.wim) que queremos abir.
    * Nos indica: **No se puede abrir el archivo de catálogo para la imagen Windows 10 Education por el siguiente motivo: No se encuentra el archivo de catálogo asociado con la imagen de Windows 10 Education**.
    * Nos pregunta **¿Desea crear un archivo de catálogo?** Respondemos **Sí**. Se inicia el proceso de creación del catalogo.

## Añadir configuración del idioma y la configuración regional de entrada para el sistema y el usuario

1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-International-Core_** y lo arrastramos a la sección **Archivo de respuesta**, **Components**, **7 oobeSystem**.

2. Escribimos los siguientes valores:

    | Configuración      | Valor         |
    | ------------------ | ------------- |
    | [InputLocale](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core-inputlocale)        | 0c0a:0000040a |
    | [SystemLocale](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core-systemlocale)       | es-ES         |
    | [UILanguage](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core-uilanguage)         | es-ES         |
    | [UILanguageFallback](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core-uilanguagefallback) | es-ES         |
    | [UserLocale](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core-userlocale)         | es-ES         |

## Añadir configuración para eliminar pantallas de OOBE
1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-Shell-Setup_**. Pulsamos en el signo + para desplegar las opciones, seleccionamos **OOBE**  y lo arrastramos a la sección **Archivo de respuesta**, **Components**, **7 oobeSystem**.

2. Escribimos los siguientes valores:
   
    | Configuración             | Valor |
    | ------------------------- | ----- |
    | [HideEULAPage](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-hideeulapage)              | true  |
    | [HideLocalAccountScreen](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-hidelocalaccountscreen)    | true  |
    | [HideOEMRegistrationScreen](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-hideoemregistrationscreen) | true  |
    | [HideOnlineAccountScreens](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-hideonlineaccountscreens)  | true  |
    | [HideWirelessSetupInOOBE](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-hidewirelesssetupinoobe)   | true  |
    | [ProtectYourPC](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-protectyourpc)             | 1     |
    | [NetworkLocation](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-networklocation)  | Deprecated |
    | [UnattendEnableRetailDemo](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-unattendenableretaildemo)  | false |
    | SkipMachineOOBE  | Deprecated |
    | SkipUserOOBE  | Deprecated |
    
3. Si el archivo de respuestas no es para una máquina virtual podemos eliminar [VMModeOptimizations](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe-vmmodeoptimizations).

## Añadir configuración para establecer contraseña de la cuenta Administrador local
1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-Shell-Setup_**. Pulsamos en el signo **+** para desplegar las opciones, seleccionamos **UserAccounts, [AdministratorPassword](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-useraccounts-administratorpassword)**  y lo arrastramos a la sección **Archivo de respuesta**, **Components**, **7 oobeSystem**.
2. Escribimos los siguientes valores:

   | Configuración | Valor    |
   | ------------- | -------- |
   | Value         | Password |

## Añadir configuración para crear una cuenta de usuario administrador local

1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-Shell-Setup_**. Pulsamos en el signo **+** para desplegar las opciones, seleccionamos **UserAccounts, [LocalAccounts](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-useraccounts-localaccounts)**  y lo arrastramos a la sección **Archivo de respuesta**, **Components**, **7 oobeSystem**.

2. En la sección **Archivo de respuesta** nos situamos sobre **LocalAccounts**, hacemos clic con el botón derecho del ratón y seleccionamos **Insertar nuevo LocalAccount**. Para cada cuenta que creemos debemos rellenar los valores:

   | Configuración | Valor           |
   | ------------- | --------------- |
   | Description   | AdminDER        |
   | DisplayName   | AdminDER        |
   | Group         | Administradores |
   | Name          | AdminDER        |

3. Dentro de **LocalAccount**, en **Password**, escribimos la contraseña de la cuenta.

   | Configuración | Valor    |
   | ------------- | -------- |
   | Value         | Password |

## Añadir un grupo de usuarios del dominio al grupo de administradores local

1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-Shell-Setup_**. Pulsamos en el signo **+** para desplegar las opciones, seleccionamos **UserAccounts, [DomainAccounts](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-useraccounts-domainaccounts)**  y lo arrastramos a la sección **Archivo de respuesta**, **Components**, **7 oobeSystem**.
2. En la sección **Archivo de respuesta** nos situamos sobre **DomainAccounts**, hacemos clic con el botón derecho del ratón y seleccionamos **Insertar nuevo [DomainAccountList](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-useraccounts-domainaccounts-domainaccountlist)**. 
3. Dentro de **DomainAccounts**, en **Domain**, escribimos el nombre del dominio al que pertenece el grupo o cuenta a añadir al grupo local.

   | Configuración | Valor    |
   | ------------- | -------- |
   | Domain        | dominio.es |

4. En la sección **Archivo de respuesta** dentro de **DomainAccounts**, nos situamos sobre  **DomainAccountList[Domain="dominio.es"]**, hacemos clic con el botón derecho del ratón y seleccionamos **Insertar nuevo DomainAccount**. 
5. Para el nuevo **DomainAccount** debemos proporcionar los valores:

   | Configuración | Valor    |
   | ------------- | -------- |
   | Group         | Administradores |
   | Name         | Grupo.De.Admins |

## Añadir la opción CopyProfile

Añadir la opción **CopyProfile** nos permite preconfigurar un perfil de usuario para que sirva de perfil por defecto. En la ejecución de sysprep el perfil que se ha preconfigurado se copiará a la cuenta \Users\Default.Esto hace que todos los perfiles de usuario que se creen tras esto compartan la configuración de esta cuenta. No todas las opciones que se han configurado en el perfil se copian. 

1. En **Imagen de Windows**, **Componentes**, seleccionamos **amd64_Microsoft-Windows-Shell-Setup_**. Lo arrastramos a la sección **Archivo de respuesta**, **Components**, **4 specialize**.

2. Eliminamos todos los contenedores que no vamos a usar que hay dentro de **Microsoft-Windows-Shell-Setup** en la sección **4 specialize**.

3. En la zona de propiedades introducimos los siguientes valores:

   | Configuración | Valor    |
   | ------------- | -------- |
   | [CopyProfile](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-copyprofile)         | true |
   | [OEMName](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oemname)         | Nombre Organización |
   | [ComputerName](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-computername)         | * |
   | [RegisteredOrganization](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-registeredorganization)         | Nombre Organización |
   | [RegisteredOwner](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-registeredowner)         | Nombre Propietario |
   | [TimeZone](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-timezone)         | Romance Standard Time |

* Windows [Default Time Zones](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/default-time-zones)

## Grabación del archivo de respuestas
Una vez finalizado el proceso de añadir y configurar las características que queremos que tenga el archivo de respuestas procedemos a validarlo pulsando en **Validar archivo de respuesta**. Cuando no nos muestre error o advertencias procedemos a guardarlo pulsando en **Guardar archivo de respuesta**.

# Uso del archivo de respuestas
El archivo de respuestas generado anteriormente sirve para la automatización de diversas tareas durante las diferentes fases que se llevan a cabo tras la ejecución del comando sysprep.
Tras instalar Windows, cuando se inicia el OOBE (Hola, soy Cortana...), pulsamos [Ctrl]+[Mayúsculas]+[F3] para que el equipo se reinicie en modo Auditoría. Instalamos y configuramos lo que necesitemos. Cuando tengamos el equipo listo copiamos el archivo Unattend.xml a una carpeta del disco duro, por ejemplo %systemroot%\system32\sysprep, y ejecutamos sysprep.
```dosbatch
%systemroot%\system32\sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:Unattend.xml
```

# Referencia

## Microsoft Docs

* [Sysprep (System Preparation) Overview](https://docs.microsoft.com/es-es/windows-hardware/manufacture/desktop/sysprep--system-preparation--overview)
* [Microsoft-Windows-International-Core](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-international-core)
* [Microsoft-Windows-Shell-Setup](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup)
* [Microsoft-Windows-Shell-Setup \ OOBE](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-oobe)
* [Microsoft-Windows-Shell-Setup \ UserAccounts](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-useraccounts)
* [Microsoft-Windows-Shell-Setup \ CopyProfile](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-copyprofile)
* [Microsoft-Windows-Shell-Setup \ ComputerName](https://docs.microsoft.com/es-es/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-computername)