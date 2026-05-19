# Contribuciones del Equipo

## 1. Integrantes y Roles

| Integrante | Rol en el proyecto |
|---|---|
| Santiago Escobar| Infraestructura de red y servidores Windows |
| Daniel Sanabria| Autenticación centralizada y filtrado web |
| Esteban Sequeda | Servidor web y clientes LAN |

---

## 2. Contribuciones Específicas por Integrante

### Santiago
**Responsabilidad principal:** PC1 — pfSense + Windows Server 2022

**Actividades realizadas:**
- Instalación y configuración de pfSense 2.7.2 con 4 interfaces 
(WAN, LAN, DMZ, INTERNA)
- Configuración del esquema de direccionamiento IP en cada interfaz
- Implementación de reglas de firewall para zonas WAN, LAN y DMZ
- Bloqueo explícito de TeamViewer (5938), AnyDesk (7070) y Telnet (23)
- Instalación y configuración de Windows Server 2022 como 
controlador de dominio (surconnect.local)
- Creación de usuarios trabajador y adminsc en Active Directory
- Creación y vinculación de GPOs al dominio:
  - GPO "Bloquear CMD" con política DisableCMD=2
  - GPO "Bloquear Panel Control" con política NoControlPanel=1
- Configuración del recurso compartido SMB SoftwareRepo
- Restricción de acceso SMB al grupo soporte-tecnico
- Pruebas de conectividad entre Windows Server y pfSense

**Evidencias verificables:**
- Captura — pfSense interfaces
- Capturas — GPOs creadas y configuradas
- Capturas — GPOs habilitadas en editor
- Captura — Dominio surconnect.local configurado
- Capturas — Reglas firewall por zona
- Captura — Conectividad Windows Server

---

### Daniel
**Responsabilidad principal:** PC2 — FreeIPA + Squid

**Actividades realizadas:**
- Instalación y configuración de Rocky Linux 9 con IP fija
- Instalación completa de FreeIPA con realm SURCONNECT.LOCAL
- Configuración de kinit admin y verificación de servicios Kerberos
- Creación de usuarios en FreeIPA: trabajador y admin.soporte
- Creación de grupos: empleados y soporte-tecnico
- Asignación de usuarios a sus grupos correspondientes
- Configuración de política global de contraseñas
- Configuración de zona DNS iniciales.net → 10.0.64.18
- Instalación de Squid en Ubuntu Server para filtrado web
- Configuración de SquidGuard para bloqueo por categorías
- Pruebas de conectividad entre FreeIPA y pfSense

**Evidencias verificables:**
- Captura — FreeIPA IP fija configurada
- Captura — FreeIPA instalación exitosa
- Capturas — Usuarios creados
- Capturas — Grupos creados
- Captura — Política contraseñas + DNS
- Captura — Grupos y miembros
- Captura — Conectividad FreeIPA

---

### Esteban
**Responsabilidad principal:** PC3/PC4 — Nginx + Clientes LAN

**Actividades realizadas:**
- Instalación y configuración de Ubuntu Server en zona DMZ
- Instalación y configuración de Nginx como servidor web
- Generación de certificado SSL autofirmado para HTTPS
- Configuración del virtual host para el dominio des.net
- Personalización del portal corporativo de SurConnect IT Solutions
- Configuración del PC Trabajador (Windows 10/11) como cliente LAN
- Intento de unión del PC Trabajador al dominio surconnect.local
- Configuración de DNS en el cliente apuntando a FreeIPA y Windows Server
- Coordinación de pruebas de integración entre todas las VMs
- Documentación de problemas de conectividad durante la integración

**Evidencias verificables:**
- Captura — Usuarios Windows AD
- Captura — Problema ping pfSense *(documenta reto técnico)*
- Imágenes WhatsApp — Intento unión dominio *(documenta reto técnico)*

---

## 3. Participación en Actividades Conjuntas

Las siguientes actividades fueron realizadas de forma conjunta 
por los tres integrantes:

| Actividad | Participantes |
|---|---|
| Diseño de la topología y esquema de direccionamiento | Santiago, Daniel, Esteban |
| Definición de zonas y selección de tecnologías | Santiago, Daniel, Esteban |
| Integración de VMs en red compartida 192.168.137.0/24 | Santiago, Daniel, Esteban |
| Pruebas de conectividad entre zonas | Santiago, Daniel, Esteban |
| Redacción de la Wiki en GitHub | Santiago, Daniel, Esteban |
| Grabación del video demostrativo | Santiago, Daniel, Esteban |