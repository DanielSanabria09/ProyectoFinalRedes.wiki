# Control de Acceso y Firewall

## 1. Descripción General

pfSense fue configurado como el dispositivo central de control de acceso 
perimetral de SurConnect IT Solutions. Gestiona el tráfico entre las cuatro 
zonas de la red aplicando el principio de mínimo privilegio: cada zona tiene 
acceso únicamente a los recursos y puertos estrictamente necesarios.

---

## 2. Reglas por Zona

### Zona WAN
La zona WAN aplica las restricciones más estrictas, bloqueando por defecto 
todo tráfico no autorizado desde Internet:

| Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|
| Bloquear | * | RFC 1918 networks | * | * | Block private networks |
| Bloquear | * | Reserved/IANA | * | * | Block bogon networks |
| Permitir | IPv4 TCP | * | WAN address | 443 | Allow HTTPS entrante |

<img width="600" height="400" alt="Captura 22" src="https://github.com/user-attachments/assets/e135bff0-b10b-4918-86ea-4c8cf0d8db36" />


### Zona LAN
La zona LAN controla el tráfico originado desde los equipos de los empleados, 
bloqueando herramientas de acceso remoto no autorizadas y permitiendo 
únicamente navegación web y acceso a la zona interna:

| Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|
| Permitir | * | * | LAN Address | 443/80 | Anti-Lockout Rule |
| Permitir | IPv4 TCP | LAN subnets | 10.0.64.0 | * | LAN a Interna |
| Bloquear | IPv4 TCP | * | * | 23 | Block Telnet |
| Bloquear | IPv4 TCP | * | * | 7070 | Block AnyDesk |
| Bloquear | IPv4 TCP | * | * | 5938 | Block TeamViewer |
| Permitir | IPv4 TCP | * | * | 80-443 | Allow HTTP HTTPS |
| Permitir | IPv4 * | LAN subnets | * | * | Default allow LAN |

<img width="600" height="400" alt="Captura 21" src="https://github.com/user-attachments/assets/a70608b0-6ac6-4fcf-8cab-4afb2defbdc2" />


### Zona DMZ
La zona DMZ permite únicamente tráfico web hacia afuera y bloquea 
explícitamente cualquier intento de acceso desde la DMZ hacia la LAN, 
evitando que una intrusión en la DMZ comprometa la red interna:

| Acción | Protocolo | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|
| Bloquear | IPv4 TCP | DMZ subnets | LAN subnets | * | Block DMZ to LAN |
| Permitir | IPv4 TCP | DMZ subnets | * | 80 | Allow DMZ HTTP |
| Permitir | IPv4 TCP | DMZ subnets | * | 443 | Allow DMZ HTTPS |


<img width="600" height="400" alt="Captura 20" src="https://github.com/user-attachments/assets/bb6422f6-d339-4497-8aa2-b839ff3a4449" />


### Zona INTERNA
El tráfico hacia la zona de Servidores Internos se controla desde las 
reglas de la zona LAN mediante la regla "LAN a Interna" 
(LAN subnets → 10.0.64.0), que permite el acceso de los empleados 
a los servicios de autenticación y directorio sin exponer esta zona 
directamente a Internet.

---

## 3. Bloqueo de Herramientas de Acceso Remoto No Autorizadas

El enunciado prohíbe explícitamente el uso de TeamViewer y AnyDesk 
en la red corporativa. pfSense implementa este bloqueo mediante reglas 
en la zona LAN:

- **TeamViewer** → puerto TCP 5938 bloqueado 
- **AnyDesk** → puerto TCP 7070 bloqueado 
- **Telnet** → puerto TCP 23 bloqueado (protocolo inseguro)

La administración remota de servidores queda restringida exclusivamente a:
- **SSH puerto 22** → servidores Linux (FreeIPA, Nginx, Squid)
- **RDP puerto 3389** → servidores Windows (Windows Server)

---

## 4. Filtrado de Contenido Web — Squid

Para cumplir con R3, se implementó Squid como proxy de filtrado de 
contenido web en la zona DMZ. El tráfico de la LAN hacia Internet 
pasa obligatoriamente por Squid en el puerto 3128, donde SquidGuard 
aplica las listas de bloqueo por categorías.

El proxy intercepta el tráfico HTTP/HTTPS de los clientes LAN y 
deniega el acceso a categorías de contenido no autorizado antes de 
que llegue al destino final.

---

## 5. Preguntas Guía

### R2 — ¿En qué capa del modelo TCP/IP opera la restricción por protocolo/puerto?

La restricción opera en la **capa de transporte (capa 4)** del modelo TCP/IP. 
pfSense inspecciona los encabezados de los paquetes TCP/UDP e identifica 
el puerto de destino para aplicar las reglas de permitir o bloquear. 
Esto permite restringir servicios específicos (SSH:22, RDP:3389, 
TeamViewer:5938) sin afectar otros tipos de tráfico.

### R2 — ¿Qué reglas permiten solo SSH y RDP hacia los servidores?

Se configuraron reglas en las zonas LAN e INTERNA que permiten 
exclusivamente los puertos 22 (SSH) y 3389 (RDP) hacia las IPs 
de los servidores, bloqueando cualquier otro protocolo de acceso remoto 
mediante reglas explícitas de denegación para TeamViewer (5938) y 
AnyDesk (7070).

### R3 — ¿Qué diferencia existe entre un firewall y un proxy con filtrado?

Un **firewall de paquetes** opera en capa 3/4 y toma decisiones basadas 
en IPs y puertos, sin analizar el contenido del tráfico. Un **proxy con 
filtrado de contenido** como Squid opera en capa 7 (aplicación) y puede 
inspeccionar el contenido de las solicitudes HTTP/HTTPS, permitiendo 
el bloqueo por categorías, palabras clave o listas negras de dominios. 
Para el requerimiento R3 de SurConnect, el proxy es la solución adecuada 
porque el bloqueo por categorías de contenido requiere inspección a nivel 
de aplicación.

### 5.3 — ¿En qué interfaz aplicar las reglas para tráfico de LAN vs WAN?

Las reglas para tráfico **originado en la LAN** se aplican en la 
**interfaz LAN** de pfSense, ya que pfSense evalúa las reglas en la 
interfaz de entrada del tráfico. Las reglas para tráfico **entrante 
desde Internet hacia la DMZ** se aplican en la **interfaz WAN**, 
controlando qué conexiones externas pueden llegar a los servidores 
expuestos.