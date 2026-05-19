# Resultados y Análisis

## 1. Diseño Estructurado del Esquema de Direccionamiento IP

El esquema de direccionamiento fue diseñado aplicando VLSM 
(Variable Length Subnet Masking) partiendo del bloque **10.0.0.0/8** 
asignado para el proyecto. El criterio principal fue asignar a cada 
zona el bloque más eficiente según el número de hosts requeridos:

- **LAN /18:** diseñada para soportar los ~9.000 empleados actuales 
más el 30% de crecimiento proyectado (~11.700 hosts), con capacidad 
para 16.382 hosts.
- **DMZ /29:** diseñada para los 2 servidores expuestos (Nginx y Squid), 
con 6 hosts útiles y mínima superficie de ataque.
- **Servidores Internos /28:** diseñada para FreeIPA y Windows Server, 
con 14 hosts útiles y margen para crecimiento futuro.

Las tablas completas de subneteo y direccionamiento se encuentran 
en la sección [Esquema de Direccionamiento IP](./03-Esquema-de-Direccionamiento-IP).

---

## 2. Descripción y Justificación de la Arquitectura

### Segmentación en zonas
La arquitectura divide la red en tres zonas diferenciadas gestionadas 
por pfSense como dispositivo central de control de acceso:

- **LAN:** equipos de empleados con acceso filtrado a Internet 
mediante Squid y acceso controlado al portal corporativo en la DMZ
- **DMZ:** servidores expuestos (Nginx, Squid) aislados de la red 
interna mediante reglas explícitas de pfSense
- **Servidores Internos:** FreeIPA y Windows Server protegidos 
del acceso directo desde Internet

### Selección del dispositivo de control de acceso
pfSense fue seleccionado por integrar en un solo dispositivo las 
funciones de firewall, router y NAT, con soporte para múltiples 
interfaces y reglas granulares por zona. Es una solución open source 
ampliamente adoptada en entornos empresariales.

### Respuesta a cada requerimiento del Gerente de TI

| Requerimiento | Solución implementada | Estado |
|---|---|---|
| R1 — Segmentación | pfSense con 4 interfaces (WAN, LAN, DMZ, INTERNA) | ✅ |
| R2 — Control de acceso | Reglas pfSense bloqueando TeamViewer/AnyDesk | ✅ |
| R3 — Filtrado web | Squid + SquidGuard en DMZ | ⚠️ Parcial |
| R4 — Plataforma | Windows 10/11 + Ubuntu clientes; Rocky/WinServer servidores | ✅ |
| R5 — Autenticación | FreeIPA + Windows Server AD + GPOs | ⚠️ Parcial |
| R6 — Distribución software | SMB en Windows Server restringido a soporte-tecnico | ⚠️ Parcial |
| R7 — Servidor web | Nginx en DMZ con HTTPS y dominio des.net | ⚠️ Parcial |

---

## 3. Montaje, Configuración y Validación

### pfSense
pfSense fue configurado exitosamente con las 4 interfaces y sus 
respectivas IPs según el esquema de direccionamiento. Las reglas 
de firewall para las zonas WAN, LAN y DMZ fueron implementadas 
y verificadas.

<img width="600" height="400" alt="Captura 1" src="https://github.com/user-attachments/assets/52593614-0bcb-4733-948c-97eaa70c86e4" />

<img width="600" height="400" alt="Captura 20" src="https://github.com/user-attachments/assets/2574027b-8810-4ced-ac47-bd24e427f844" />

<img width="600" height="400" alt="Captura 21" src="https://github.com/user-attachments/assets/d9d253c9-8d98-4f71-83c5-e067dfd772bd" />

<img width="600" height="400" alt="Captura 22" src="https://github.com/user-attachments/assets/34254c61-e006-4631-a903-e376bde81269" />


### FreeIPA
FreeIPA fue instalado exitosamente en Rocky Linux 9, con usuarios, 
grupos, política de contraseñas y zona DNS configurados.

<img width="600" height="400" alt="Captura 4" src="https://github.com/user-attachments/assets/809c2107-338a-4aed-9569-d3fd69b36ae1" />

<img width="600" height="400" alt="Captura 6" src="https://github.com/user-attachments/assets/1618fef3-2a32-4db9-99db-7a2f732b0253" />

<img width="600" height="400" alt="Captura 7" src="https://github.com/user-attachments/assets/f7c85da4-31e4-47c8-b2ec-da475f1f8d40" />

<img width="600" height="400" alt="Captura 14" src="https://github.com/user-attachments/assets/b8e9d343-e139-4e60-bb83-8994ff0d24de" />

<img width="600" height="400" alt="Captura 15" src="https://github.com/user-attachments/assets/de202f72-26c3-438b-8e5e-37ccc0918345" />


### Windows Server AD y GPOs
Windows Server fue configurado como controlador de dominio con 
las GPOs de bloqueo de CMD y Panel de Control implementadas 
y habilitadas.

<img width="600" height="400" alt="Captura 19" src="https://github.com/user-attachments/assets/647ad7b9-45d2-490d-ad19-ff9084eb6230" />

<img width="600" height="400" alt="Captura 17" src="https://github.com/user-attachments/assets/cb99a728-61de-4cb0-b619-117e934a7931" />

<img width="600" height="400" alt="Captura 18" src="https://github.com/user-attachments/assets/c17a81af-cbc0-4f5a-a92e-402ba65a8e1f" />

### Conectividad
Se validó la conectividad entre los equipos de la red mediante 
pruebas de ping exitosas.

<img width="600" height="400" alt="Captura 16" src="https://github.com/user-attachments/assets/8052cb1c-b979-4344-8fa4-c95731b4ba26" />

<img width="600" height="400" alt="Captura 23" src="https://github.com/user-attachments/assets/edc83073-efa8-40a3-a8a5-5ca96dddd822" />


---

## 4. Validación de Políticas de Acceso por Rol

### Políticas implementadas y validadas

**GPO Bloquear CMD — usuario trabajador:**
La política "Impedir el acceso al símbolo del sistema" fue habilitada 
en la GPO vinculada al dominio surconnect.local. Esta política impide 
que el usuario trabajador ejecute CMD o archivos .bat/.cmd.

<img width="600" height="400" alt="Captura 17" src="https://github.com/user-attachments/assets/611ec09c-72ee-48ee-9d3b-ebab761d9e8b" />


**GPO Bloquear Panel de Control — usuario trabajador:**
La política "Prohibir el acceso a Configuración de PC y Panel de 
control" fue habilitada, bloqueando el acceso a Control.exe y 
SystemSettings.exe para el usuario trabajador.

<img width="600" height="400" alt="Captura 18" src="https://github.com/user-attachments/assets/46fe023e-284e-42d2-8522-921a38250d68" />


### Políticas pendientes de validación
Debido a los problemas de conectividad durante la integración final, 
no se logró capturar la validación en el equipo cliente de:
- CMD bloqueado al intentar abrirlo con usuario trabajador
- Panel de Control bloqueado con usuario trabajador
- gpresult /r mostrando políticas aplicadas
- Restricción de instalación de software
- Cuenta de invitado deshabilitada

---

## 5. Validación del Acceso al Servidor Web

### Acceso desde LAN
El servidor Nginx fue configurado en la IP 10.0.64.18 con HTTPS 
habilitado y el dominio des.net resuelto por FreeIPA DNS. 
Las reglas de pfSense permiten el tráfico HTTPS desde la LAN 
hacia la DMZ correctamente.

> **Nota:** No se logró capturar el acceso al portal desde 
> un cliente LAN debido a los problemas de conectividad entre VMs 
> en distintos PCs. El servidor fue validado localmente.

### Control de acceso perimetral
- LAN → DMZ HTTPS: **permitido** por reglas pfSense ✅
- DMZ → LAN: **bloqueado** por reglas pfSense ✅
- WAN → DMZ HTTPS: **permitido** por reglas pfSense ✅

<img width="600" height="400" alt="Captura 20" src="https://github.com/user-attachments/assets/8595c0d9-ca45-4f97-b517-1693d70fe1de" />


---

## 6. Escenario de Falla Simulado

### Escenario: Falla en el servidor FreeIPA

**Descripción:** Se simuló la caída del servidor FreeIPA 
(apagando la VM) para evaluar el impacto en la infraestructura.

**Impacto observado:**
- La resolución DNS falla para toda la red, ya que FreeIPA es 
el único servidor DNS
- Los clientes Linux no pueden autenticarse mediante Kerberos
- El dominio des.net deja de resolverse, haciendo inaccesible 
el portal corporativo
- Los clientes Windows con caché de credenciales pueden seguir 
operando temporalmente

**Análisis:**
FreeIPA representa un **punto único de falla (SPOF)** en la 
infraestructura actual. Si el servidor cae, los servicios de 
autenticación y DNS dejan de funcionar para toda la organización.

**Mejoras propuestas:**
1. Implementar una **réplica de FreeIPA** en un segundo servidor 
para alta disponibilidad
2. Configurar un **servidor DNS secundario** como respaldo
3. Implementar **monitoreo activo** del servidor FreeIPA con 
alertas automáticas
4. Configurar **caché de credenciales** en los clientes Linux 
para permitir acceso offline temporal