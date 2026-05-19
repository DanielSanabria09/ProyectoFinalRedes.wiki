# Esquema de Direccionamiento IP

## 1. Bloque de Direcciones de Partida

El bloque asignado para el proyecto es **10.0.0.0/8**, del cual se derivaron 
las subredes para cada zona aplicando diseño estructurado.

---

## 2. Criterios de Diseño

Para determinar el tamaño de cada subred se consideraron los siguientes factores:

- **Zona LAN:** equipos de empleados. SurConnect tiene aproximadamente 9.000 
empleados con crecimiento proyectado del 30%, lo que da un total de ~11.700 hosts 
requeridos. Se seleccionó una subred /18 que soporta hasta 16.382 hosts.
- **Zona DMZ:** contiene únicamente los servidores expuestos (Nginx, Squid). 
Se requieren pocos hosts, por lo que se usó una subred /29 (6 hosts útiles).
- **Zona Servidores Internos:** contiene FreeIPA y Windows Server. 
Se usó una subred /28 (14 hosts útiles), con margen para crecimiento.

---

## 3. Tabla de Subneteo

| Zona | Subred | Prefijo | Máscara | Hosts útiles | Rango de hosts | Broadcast |
|---|---|---|---|---|---|---|
| LAN | 10.0.0.0 | /18 | 255.255.192.0 | 16.382 | 10.0.0.1 – 10.0.63.254 | 10.0.63.255 |
| DMZ | 10.0.64.16 | /29 | 255.255.255.248 | 6 | 10.0.64.17 – 10.0.64.22 | 10.0.64.23 |
| Servidores Internos | 10.0.64.0 | /28 | 255.255.255.240 | 14 | 10.0.64.1 – 10.0.64.14 | 10.0.64.15 |

---

## 4. Tabla de Direccionamiento por Dispositivo

| VM | Nombre | Zona | IP | Máscara | Gateway | Servicios |
|---|---|---|---|---|---|---|
| VM 1 | pfSense WAN | — | 192.168.5.215 | /24 | DHCP | WAN hacia Internet |
| VM 1 | pfSense LAN | LAN | 10.0.0.1 | /18 | — | Gateway LAN |
| VM 1 | pfSense DMZ | DMZ | 10.0.64.17 | /29 | — | Gateway DMZ |
| VM 1 | pfSense INTERNA | Servidores Internos | 10.0.64.1 | /28 | — | Gateway Interna |
| VM 2 | Nginx-SurConnect | DMZ | 10.0.64.18 | /29 | 10.0.64.17 | Servidor web |
| VM 3 | Squid-SurConnect | DMZ | 10.0.64.19 | /29 | 10.0.64.17 | Proxy |
| VM 4 | PCTrabajador | LAN | 10.0.0.2 | /18 | 10.0.0.1 | Cliente empleado |
| VM 5 | PCAdmin | LAN | 10.0.0.3 | /18 | 10.0.0.1 | Cliente soporte |
| VM 6 | FreeIPA | Servidores Internos | 10.0.64.2 | /28 | 10.0.64.1 | LDAP/DNS/Kerberos |
| VM 7 | WinServer-SurConnect | Servidores Internos | 10.0.64.3 | /28 | 10.0.64.1 | AD/GPOs/SMB |

---

## 5. Resolución DNS

El servidor FreeIPA (10.0.64.2) actúa como DNS para todas las zonas de la red, 
resolviendo el dominio corporativo:

| Nombre | Tipo | Valor |
|---|---|---|
| des.net | A | 10.0.64.18 |
| ipa.surconnect.local | A | 10.0.64.2 |
| WinServer-SC.surconnect.local | A | 10.0.64.3 |

---

## 6. Justificación del Diseño

La selección de subredes responde directamente al principio de **mínimo privilegio 
y eficiencia en el uso del espacio de direcciones**:

- La LAN recibe el bloque más grande (/18) porque debe acomodar el crecimiento 
proyectado de empleados.
- La DMZ y la zona de Servidores Internos usan bloques pequeños (/29 y /28) 
porque contienen un número reducido y conocido de servidores, minimizando 
el espacio de ataque en caso de intrusión.
- Las tres zonas usan rangos dentro de 10.0.0.0/8 (RFC 1918), garantizando 
que ninguna dirección sea enrutable desde Internet.