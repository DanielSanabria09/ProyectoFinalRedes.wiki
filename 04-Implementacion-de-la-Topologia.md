# Implementación de la Topología

## 1. Hipervisor Seleccionado

El equipo seleccionó **VMware Workstation Pro** como hipervisor para la 
implementación del proyecto.

**Justificación:**
- Soporte robusto para redes virtuales personalizadas (VMnet) que permite 
aislar cada zona de seguridad
- Compatibilidad con todos los sistemas operativos requeridos: FreeBSD 
(pfSense), Rocky Linux 9, Ubuntu Server, Windows Server 2022 y Windows 10/11
- Facilidad para configurar múltiples interfaces de red por VM, necesario 
para pfSense con 4 interfaces
- Posibilidad de compartir redes virtuales entre VMs en distintos equipos 
anfitriones mediante redes host-only

---

## 2. Arquitectura de Red Virtual

El proyecto se implementó distribuido en tres equipos físicos (PCs del equipo), 
interconectados mediante una red física compartida **192.168.137.0/24**:

| PC Anfitrión | Integrante | VMs alojadas |
|---|---|---|
| PC1 | Santiago Escobar| pfSense (VM1) + Windows Server (VM7) |
| PC2 | Daniel Sanabria | FreeIPA (VM6) + Squid (VM3) |
| PC3/PC4 | Esteban Sequeda | Nginx (VM2) + PCTrabajador (VM4) |

### Red de interconexión física
Dado que las VMs estaban distribuidas en tres PCs distintos, se utilizó la 
red **192.168.137.0/24** como red de administración e interconexión entre 
los equipos anfitriones. Las IPs del esquema 10.0.x.x corresponden al 
direccionamiento lógico de cada zona dentro de la topología.

---

## 3. Configuración de Redes Virtuales

Se configuraron las siguientes redes virtuales en VMware:

| Red Virtual | Zona | Rango | Propósito |
|---|---|---|---|
| VMnet LAN | Zona LAN | 10.0.0.0/18 | Equipos de empleados |
| VMnet DMZ | Zona DMZ | 10.0.64.16/29 | Servidores expuestos |
| VMnet INTERNA | Servidores Internos | 10.0.64.0/28 | Servidores críticos |
| VMnet WAN | WAN | DHCP | Salida a Internet (NAT VirtualBox) |

---

## 4. Implementación de pfSense

pfSense fue configurado con 4 interfaces de red, una por cada zona:

- **em0 → WAN:** 192.168.5.215/24 (DHCP)
- **em1 → LAN:** 10.0.0.1/18
- **em2 → DMZ (opt1):** 10.0.64.17/29
- **em3 → INTERNA (opt2):** 10.0.64.1/28

<img width="600" height="400" alt="Captura 1" src="https://github.com/user-attachments/assets/cc876c08-dbe4-4569-9315-ead5486007c6" />


---

## 5. Implementación de FreeIPA

FreeIPA fue instalado en Rocky Linux 9 con IP fija configurada mediante nmcli:

- **IP:** 10.0.64.2/28
- **Gateway:** 10.0.64.1
- **DNS:** 10.0.64.2 (apunta a sí mismo)

<img width="600" height="400" alt="Captura 3" src="https://github.com/user-attachments/assets/f28ab440-b164-4084-b5a5-7ec43f86b237" />


---

## 6. Implementación de Windows Server

Windows Server 2022 fue configurado como controlador de dominio para 
**surconnect.local**, con los siguientes parámetros:

- **IP:** 10.0.64.3/28
- **Gateway:** 10.0.64.1
- **Dominio:** surconnect.local
- **NetBIOS:** SURCONNECT

<img width="600" height="400" alt="Captura 19" src="https://github.com/user-attachments/assets/2806d492-054f-469d-b754-327aa1cafed0" />


---

## 7. Conectividad entre Equipos

Se validó la conectividad entre los equipos de la red mediante pruebas de ping:

**Desde FreeIPA hacia pfSense y Windows Server:**


<img width="600" height="400" alt="Captura 16" src="https://github.com/user-attachments/assets/1d4a6782-f165-4da4-bcf0-f16bee87588b" />


**Desde Windows Server hacia pfSense y otros equipos:**


<img width="600" height="400" alt="Captura 23" src="https://github.com/user-attachments/assets/b7c8fde2-9c4c-44b4-9827-9d9106a9bf20" />


---

## 8. Pregunta Guía — 5.2

**¿Qué hipervisor se adapta mejor a las necesidades del equipo?**

VMware Workstation fue seleccionado sobre VirtualBox por su mayor estabilidad 
en redes multi-interfaz y su soporte para conectar VMs distribuidas en distintos 
equipos físicos mediante redes host-only compartidas.

**¿Cómo conectar VMs distribuidas en distintos PCs a la misma red?**

El mayor reto del proyecto fue precisamente este. Cada integrante configuró sus 
VMs de forma individual inicialmente, pero al momento de integrarlas surgieron 
problemas de conectividad entre máquinas en distintos PCs. La solución fue 
utilizar la red física 192.168.137.0/24 como red de interconexión entre los 
equipos anfitriones, reconfigurando todo de forma conjunta en lugar de individual.