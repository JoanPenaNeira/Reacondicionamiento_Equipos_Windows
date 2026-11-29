# Reacondicionamiento_Equipos_Windows

# Reacondicionar un equipo Windows: sacarlo del dominio y reinstalar Windows 11 Pro
 
Este repo es para documentar una de las tareas que más he repetido en mis prácticas de sysadmin (estoy en 2º de ASIR). Básicamente nos llega un ordenador que estaba unido al dominio y hay que dejarlo como nuevo: sacarlo del dominio, comprobar que está todo actualizado, limpiarlo y meterle una instalación limpia de Windows 11 Pro.
 
Lo escribo sobre todo para mí, para tener los pasos y comandos a mano, pero si a alguien le sirve, genial.
 
## Resumen de los pasos
 
1. Entrar con el administrador local y sacar el equipo del dominio
2. Hacer un diagnóstico y pasarle Windows Update (también las opcionales, por los drivers)
3. Borrar los perfiles que ya no se usan y los temporales
4. Reinstalar Windows 11 Pro desde un USB multiboot
## Qué necesitas
 
- La contraseña del administrador local del equipo
- Un USB con Ventoy (o el multiboot que uséis) con la ISO de Windows 11
- Conexión a internet para las actualizaciones
- Que el equipo cumpla los requisitos de Windows 11 (TPM 2.0 y Secure Boot sobre todo)
---
 
## 1. Entrar como administrador local y sacarlo del dominio
 
En la pantalla de login le doy a "Otro usuario" y pongo el usuario con `.\` delante. Si no lo pones, intenta validar contra el dominio y no entra:
 
```
.\Administrador
```
 
Antes de nada miro si de verdad está en el dominio:
 
```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```
 
Para sacarlo lo más fácil es por la interfaz gráfica:
 
`Win + R` → `sysdm.cpl` → Nombre de equipo → Cambiar → marcar Grupo de trabajo → `WORKGROUP` → Aceptar y reiniciar.
 
También se puede hacer con PowerShell:
 
```powershell
Remove-Computer -UnjoinDomainCredential "DOMINIO\usuario" -WorkgroupName "WORKGROUP" -Restart -Force
```
 
Una cosa que aprendí: después hay que ir a "Usuarios y equipos de Active Directory" y borrar (o mover) el objeto del equipo. Si no, se van acumulando equipos que ya no existen.
 
---
 
## 2. Diagnóstico y Windows Update
 
La idea de este paso es comprobar que el equipo funciona bien y que no le falta ningún driver antes de formatearlo.
 
Para ver la versión de Windows uso `winver`, o esto si quiero más info:
 
```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```
 
También le paso esto para revisar que el sistema no tenga archivos dañados:
 
```powershell
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```
 
Luego voy a **Configuración → Windows Update** y le doy a buscar actualizaciones hasta que no salga nada más. A veces hay que reiniciar 2 o 3 veces.
 
Lo importante es ir también a **Opciones avanzadas → Actualizaciones opcionales**, porque ahí suelen estar los drivers (chipset, red, audio...). Si no las instalas, puede que algún dispositivo se quede sin driver.
 
Para asegurarme de que no falta nada miro el Administrador de dispositivos (`devmgmt.msc`) o lanzo esto, que muestra los dispositivos con algún problema:
 
```powershell
Get-PnpDevice | Where-Object { $_.Status -ne 'OK' }
```
 
Si no devuelve nada, está todo bien.
 
---
 
## 3. Limpieza de perfiles y temporales
 
Cuando sacas el equipo del dominio, los perfiles de los usuarios que lo usaban se quedan ahí ocupando espacio.
 
**Ojo con esto:** no hay que borrar las carpetas de `C:\Users` a mano. Si lo haces, se queda la entrada en el registro y luego da problemas (perfiles temporales y cosas así). Me lo explicó mi tutor y es de las primeras cosas que te dicen.
 
La forma correcta es desde `sysdm.cpl` → Opciones avanzadas → Perfiles de usuario → Configuración, y desde ahí eliminarlos.
 
O con PowerShell, que va más rápido si hay muchos. Primero los listo para ver qué voy a borrar:
 
```powershell
Get-CimInstance Win32_UserProfile | Where-Object { -not $_.Special -and -not $_.Loaded } | Select-Object LocalPath, LastUseTime
```
 
Y después los borro (dejando fuera el administrador):
 
```powershell
Get-CimInstance Win32_UserProfile | Where-Object { -not $_.Special -and -not $_.Loaded -and $_.LocalPath -notlike "*Administrador*" } | Remove-CimInstance
```
 
Para los temporales:
 
```powershell
Remove-Item "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "C:\Windows\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue
```
 
Y también paso el liberador de espacio (`cleanmgr`) o voy a Configuración → Sistema → Almacenamiento → Archivos temporales.
 
---
 
## 4. Reinstalar Windows 11 Pro con el USB multiboot
 
Usamos un USB con **Ventoy**. Lo bueno es que solo tienes que copiar la ISO al pendrive, sin tener que "quemarla" cada vez, y puedes tener varias ISOs en el mismo USB.
 
Antes de formatear miro si el equipo tiene la clave de Windows guardada en la BIOS, para que luego se active solo:
 
```powershell
(Get-CimInstance SoftwareLicensingService).OA3xOriginalProductKey
```
 
Pasos:
 
1. Conecto el USB y entro al menú de arranque. Depende de la marca: F12, F9, Esc...
2. Elijo el USB y en el menú de Ventoy selecciono la ISO de Windows 11.
3. Instalar ahora → elijo **Windows 11 Pro** → Instalación personalizada.
4. Borro todas las particiones del disco y le doy a Siguiente sobre el espacio sin asignar.
5. Espero a que acabe y hago la configuración inicial.
Al terminar compruebo que Windows esté activado (Configuración → Sistema → Activación) y vuelvo a mirar que no falte ningún driver.
 
---
 
## Problemas que me he encontrado
 
- **No me dejaba entrar con el admin local:** me faltaba poner `.\` delante del usuario.
- **Windows Update se quedaba colgado:** paré los servicios `wuauserv` y `bits`, vacié la carpeta `C:\Windows\SoftwareDistribution` y los volví a iniciar.
- **El USB no arrancaba:** era por el Secure Boot. La primera vez con Ventoy hay que hacer el "Enroll Key", o desactivar el Secure Boot temporalmente.
- **El instalador decía que el equipo no cumple los requisitos:** el TPM estaba desactivado en la BIOS (a veces sale como PTT o fTPM).
## Qué he aprendido con esta tarea
 
Sobre todo a entender un poco mejor cómo funciona un equipo dentro de un dominio de Active Directory. También a usar más PowerShell en vez de hacerlo todo con clics, y a ser ordenado con los pasos, porque cuando haces varios equipos seguidos es fácil saltarse alguno.
