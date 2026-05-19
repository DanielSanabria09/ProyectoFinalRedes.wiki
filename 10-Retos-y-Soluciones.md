# Retos y Soluciones

## 1. Descripción General

Durante el desarrollo del proyecto el equipo enfrentó varios retos 
técnicos que afectaron el alcance final de la implementación. 
A continuación se documenta cada problema, su causa identificada 
y la solución aplicada o propuesta.

---

## 2. Problemas de Conectividad entre VMs en Distintos PCs

### Descripción
Cada integrante configuró sus VMs de forma individual inicialmente. 
Al momento de integrar todas las máquinas, surgieron problemas de 
conectividad: las VMs en distintos PCs no se encontraban en la misma 
red y no podían comunicarse entre sí.

### Causa identificada
Las redes virtuales (VMnet) configuradas en cada PC son locales 
al equipo anfitrión. Una VMnet configurada en el PC de Santiago 
no es visible automáticamente para las VMs del PC de Daniel o Esteban. 
Sin una red de interconexión física entre los anfitriones, 
las VMs en distintos PCs están completamente aisladas.

### Solución aplicada
Se utilizó la red física **192.168.137.0/24** como red de 
interconexión entre los tres PCs anfitriones. Toda la configuración 
fue rehecha de forma conjunta con los tres integrantes presentes, 
en lugar de hacerlo de forma individual y luego intentar integrar.

### Lección aprendida
En proyectos distribuidos con virtualización, la estrategia de red 
debe definirse y probarse conjuntamente desde el inicio, antes de 
configurar cualquier servicio.

---

## 3. Problemas con la Instalación de Ubuntu

### Descripción
Ubuntu Server no se instaló correctamente en varias ocasiones, 
generando errores durante el proceso de instalación que impedían 
completarlo.

### Causa identificada
Incompatibilidades entre la versión de la ISO descargada y la 
configuración del hardware virtualizado, específicamente con la 
asignación de memoria y el tipo de controlador de disco en VMware.

### Solución aplicada
Se optó por usar versiones alternativas de Ubuntu y se ajustó 
la configuración de la VM (memoria RAM mínima de 2GB, 
controlador de disco SCSI en lugar de SATA). En algunos casos 
se reemplazó Ubuntu por Rocky Linux 9 donde era viable.

---

## 4. Problemas con el Acceso a Internet desde las VMs

### Descripción
Las VMs no tenían acceso a Internet para descargar paquetes 
e instalar servicios, lo que bloqueó la instalación de FreeIPA, 
Nginx y Squid.

### Causa identificada
La configuración de NAT en VMware no estaba correctamente 
habilitada, y los adaptadores de red de las VMs no tenían 
la configuración de gateway y DNS correcta para salir a Internet.

### Solución aplicada
Se configuró un adaptador NAT adicional en cada VM durante 
la fase de instalación de paquetes, y se eliminó una vez 
completada la instalación para dejar solo las interfaces 
de red correspondientes a cada zona.

---

## 5. Problemas con la Descarga de ISOs

### Descripción
La descarga de las ISOs de Rocky Linux 9, Windows Server 2022 
y pfSense tomó más tiempo del esperado debido al tamaño de 
los archivos y la velocidad de la red disponible.

### Causa identificada
Las ISOs de sistemas operativos empresariales tienen tamaños 
considerables (Rocky Linux ~10GB, Windows Server ~5GB), 
lo que con conexiones domésticas generó tiempos de descarga 
de varias horas.

### Solución aplicada
Se distribuyó la descarga entre los tres integrantes, 
cada uno descargando las ISOs correspondientes a sus VMs, 
y se compartieron mediante USB para evitar descargas repetidas.

---

## 6. Problemas con la Configuración del Firewall

### Descripción
Las reglas de pfSense inicialmente bloqueaban tráfico legítimo 
entre zonas, impidiendo la comunicación entre FreeIPA y los 
clientes, y entre el servidor web y la LAN.

### Causa identificada
El orden de las reglas en pfSense es crítico: pfSense evalúa 
las reglas de arriba hacia abajo y aplica la primera que coincide. 
Reglas de bloqueo colocadas antes de las reglas de permiso 
bloqueaban tráfico que debía ser permitido.

### Solución aplicada
Se reorganizó el orden de las reglas colocando las reglas de 
permiso específicas antes de las reglas de bloqueo general, 
y se verificó el tráfico mediante los logs de pfSense 
(Status > System Logs > Firewall).

---

## 7. Problemas con la Unión del Cliente Windows al Dominio

### Descripción
El PC Trabajador no pudo unirse al dominio surconnect.local 
con el error: *"El equipo PCTrabajador no pudo unirse al dominio 
surconnect.local... el dominio especificado no existe o no se 
pudo poner en contacto con él."*

<img width="600" height="400" alt="Captura 5" src="https://github.com/user-attachments/assets/fac8c5e1-8e69-4728-b666-a9a8e4f432cb" />

<img width="600" height="400" alt="Error Wha" src="https://github.com/user-attachments/assets/c2ed2d67-5f3e-40ed-a3c3-17a70e6f4a35" />



### Causa identificada
El PC Trabajador tenía configurado un servidor DNS incorrecto. 
Para unirse a un dominio Active Directory, el cliente debe 
apuntar su DNS al controlador de dominio (Windows Server), 
no a un servidor externo. Sin resolver el nombre del dominio 
internamente, el cliente no puede localizar el controlador.

### Solución propuesta
Configurar el DNS del PC Trabajador apuntando a la IP del 
Windows Server (10.0.64.3) antes de ejecutar el comando 
Add-Computer:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" `
-ServerAddresses "10.0.64.3"

Add-Computer -DomainName "surconnect.local" -Restart
```

---

## 8. Problemas con la Configuración del DNS

### Descripción
La resolución del dominio des.net desde los clientes no 
funcionaba correctamente, impidiendo el acceso al portal 
corporativo por nombre.

### Causa identificada
Los clientes no tenían configurado FreeIPA como servidor DNS, 
o la zona des.net no estaba completamente propagada en FreeIPA 
al momento de las pruebas.

### Solución aplicada
Se verificó la zona DNS en FreeIPA con el comando 
`ipa dnszone-find` y se configuraron los clientes para usar 
10.0.64.2 como servidor DNS primario.