# Propuesta de Arquitectura

## 1. Topología de Red

La arquitectura propuesta segmenta la red empresarial de SurConnect IT Solutions 
en tres zonas de seguridad diferenciadas, interconectadas y controladas por pfSense 
como dispositivo central de control de acceso.

<img width="902" height="808" alt="Topologia" src="https://github.com/user-attachments/assets/1e6d08ad-0468-45b5-83ba-9857c4b5f357" />

---

## 2. Zonas de Seguridad

### Zona LAN
Red interna donde operan los equipos de los empleados. Tiene acceso a Internet 
filtrado a través de Squid y acceso al portal corporativo en la DMZ.

### Zona DMZ (Zona Desmilitarizada)
Contiene los servidores accesibles desde la LAN de forma controlada. Aloja el 
servidor web Nginx y el proxy Squid. Está aislada de la red interna para evitar 
que una intrusión en la DMZ comprometa los servidores internos.

### Zona de Servidores Internos
Contiene los servidores críticos no accesibles directamente desde Internet: 
FreeIPA (autenticación centralizada y DNS) y Windows Server 2022 
(GPOs y repositorio de software).

---

## 3. Listado de Equipos y Justificación

| VM | Nombre | Zona | SO | Servicios | Justificación |
|---|---|---|---|---|---|
| VM 1 | pfSense | — | FreeBSD | Firewall, Router, NAT | Solución open source robusta para control de acceso perimetral con soporte multi-interfaz |
| VM 2 | Nginx-SurConnect | DMZ | Ubuntu Server | Servidor web HTTPS | Nginx es liviano, eficiente y ampliamente usado para servir contenido web seguro |
| VM 3 | Squid-SurConnect | DMZ | Ubuntu Server | Proxy + SquidGuard | Permite filtrado de contenido web por categorías, ideal para R3 |
| VM 4 | PCTrabajador | LAN | Windows 10/11 | Cliente empleado | Sistema operativo estándar corporativo compatible con GPOs de Windows Server |
| VM 5 | PCAdmin | LAN | Ubuntu Desktop | Cliente soporte técnico | Alternativa Linux para demostrar autenticación centralizada en entorno heterogéneo |
| VM 6 | FreeIPA | Servidores Internos | Rocky Linux 9 | LDAP, Kerberos, DNS, DHCP | Solución open source de directorio empresarial para entornos Linux |
| VM 7 | WinServer-SurConnect | Servidores Internos | Windows Server 2022 | AD, GPOs, SMB | Necesario para aplicar políticas de grupo en clientes Windows |

---

## 4. Respuesta a Requerimientos del Gerente de TI

### R1 — Segmentación de la red
La arquitectura propone tres zonas diferenciadas (LAN, DMZ, Servidores Internos) 
gestionadas por pfSense. Este dispositivo actúa simultáneamente como firewall, 
router y controlador de acceso entre zonas, respondiendo directamente al problema 
de servidores sin segmentación.

### R2 — Control de acceso
pfSense restringe la administración remota de servidores exclusivamente a SSH (22) 
para Linux y RDP (3389) para Windows, bloqueando explícitamente TeamViewer (5938) 
y AnyDesk (7070).

### R3 — Filtrado de Internet
Squid con SquidGuard en la DMZ filtra el tráfico web de la LAN por categorías de 
contenido, bloqueando sitios no autorizados antes de que lleguen al usuario.

### R4 — Plataforma de clientes y servidores
Los clientes usan Windows 10/11 y Ubuntu Desktop. Los servidores usan Rocky Linux 9 
(FreeIPA) y Windows Server 2022 (AD/GPOs), seleccionados según el servicio que 
prestan y su compatibilidad con los protocolos requeridos.

### R5 — Autenticación centralizada
FreeIPA provee autenticación centralizada para clientes Linux mediante LDAP y 
Kerberos. Windows Server AD gestiona la autenticación y GPOs para clientes Windows, 
permitiendo una solución heterogénea que cubre ambos sistemas operativos.

### R6 — Distribución de software
Windows Server 2022 aloja el repositorio de software mediante SMB, restringido 
al grupo soporte-tecnico del directorio. Se ubica en la zona de Servidores Internos 
por ser un recurso crítico no expuesto a Internet.

### R7 — Portal web corporativo
Nginx en la DMZ sirve el portal corporativo de SurConnect IT Solutions en 
https://des.net, resuelto por FreeIPA DNS para todos los equipos de la red.

---

## 5. Pregunta Guía — R1

**¿Qué tipo de dispositivo puede cumplir simultáneamente las funciones de 
firewall, router y control de acceso entre zonas?**

pfSense es una distribución FreeBSD diseñada específicamente para este propósito. 
Integra en un solo dispositivo las funciones de firewall con inspección de paquetes, 
enrutamiento entre interfaces y NAT, lo que lo hace ideal para gestionar el tráfico 
entre las tres zonas de la red.

**¿Cómo se interconectan las zonas a nivel físico y lógico en un entorno virtualizado?**

En el entorno virtualizado con VMware Workstation, cada zona se implementó como una 
red virtual independiente (VMnet). pfSense tiene una interfaz conectada a cada VMnet, 
actuando como el único punto de comunicación entre zonas. La red física entre los PCs 
del equipo (192.168.137.x) sirvió como red de interconexión entre los tres equipos 
anfitriones.

## 6. Pregunta Guía — R4

**¿Cómo se justifica la selección del sistema operativo para cada servidor?**

- **Rocky Linux 9** para FreeIPA: es la distribución recomendada oficialmente por 
el proyecto FreeIPA, con soporte empresarial de largo plazo y compatibilidad 
nativa con LDAP y Kerberos.
- **Windows Server 2022** para AD y GPOs: es el estándar de la industria para 
gestión de políticas en entornos Windows, con soporte nativo para GPOs y SMB.
- **Ubuntu Server** para Nginx y Squid: distribución Linux ampliamente documentada, 
liviana y con repositorios actualizados para ambos servicios.