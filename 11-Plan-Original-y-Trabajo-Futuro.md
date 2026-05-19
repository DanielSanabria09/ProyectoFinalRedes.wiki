# Plan Original y Trabajo Futuro

## 1. Descripción

Esta sección documenta el plan completo que el equipo tenía para 
la implementación del proyecto, incluyendo los componentes que 
funcionaron exitosamente y los que no pudieron completarse debido 
a los retos técnicos descritos en la sección anterior. 
El objetivo es demostrar que el equipo comprendió a cabalidad 
la arquitectura requerida y tenía claridad sobre cada paso 
del proceso.

---

## 2. Lo que Funcionó

| Componente | Descripción |
|---|---|
| pfSense | 4 interfaces configuradas con IPs correctas |
| Reglas de firewall | WAN, LAN y DMZ implementadas con mínimo privilegio |
| Bloqueo TeamViewer/AnyDesk | Puertos 5938 y 7070 bloqueados en LAN |
| FreeIPA instalación | Completada exitosamente en Rocky Linux 9 |
| FreeIPA usuarios y grupos | trabajador, admin.soporte, empleados, soporte-tecnico |
| FreeIPA DNS | Zona iniciales.net creada y apuntando a Nginx |
| FreeIPA política contraseñas | Configurada (con ajustes menores pendientes) |
| Windows Server AD | Dominio surconnect.local configurado |
| GPO Bloquear CMD | Creada, vinculada y habilitada |
| GPO Bloquear Panel Control | Creada, vinculada y habilitada |
| Conectividad entre equipos | Ping exitoso entre FreeIPA, pfSense y Windows Server |

---

## 3. Lo que Faltó y Cómo se Hubiera Completado

### 3.1 Unión del PC Trabajador al Dominio

**Qué faltó:** El PC Trabajador no logró unirse al dominio 
surconnect.local por problemas de DNS durante la integración final.

**Plan original:** Una vez unido al dominio, el usuario trabajador 
habría iniciado sesión con sus credenciales de AD, y las GPOs 
se habrían aplicado automáticamente. La validación se haría con:

```powershell
gpresult /r
```

Mostrando las GPOs "Bloquear CMD" y "Bloquear Panel Control" 
activas para el usuario trabajador, y verificando que:
- Al intentar abrir CMD aparece el mensaje de bloqueo
- Al intentar abrir Panel de Control el sistema lo deniega

### 3.2 Validación Completa de Políticas R5

**Qué faltó:** Capturar la validación en el cliente de todas 
las políticas R5.

**Plan original:** Con el cliente unido al dominio, se habrían 
implementado y validado las políticas restantes:

```powershell
# Deshabilitar cuenta invitado
Disable-LocalUser -Name "Guest"

# Restricción instalación software
# GPO: Computer Configuration > Windows Settings > 
# Security Settings > Software Restriction Policies

# Bloqueo tras 3 intentos fallidos
Set-ADDefaultDomainPasswordPolicy -Identity surconnect.local `
-LockoutThreshold 3 -LockoutDuration 00:10:00
```

### 3.3 Configuración Completa de Squid

**Qué faltó:** Capturar el bloqueo de sitios web desde un 
cliente LAN a través de Squid.

**Plan original:** Con Squid configurado en la DMZ 
(puerto 3128), los clientes LAN habrían configurado el proxy 
en su navegador apuntando a 10.0.64.19:3128. SquidGuard 
habría bloqueado categorías de contenido adulto y sitios 
no autorizados, mostrando una página de error de Squid 
al intentar acceder a sitios bloqueados.

### 3.4 Acceso al Portal des.net desde Cliente LAN

**Qué faltó:** Capturar el acceso exitoso al portal corporativo 
desde un equipo de la LAN.

**Plan original:** Con el DNS apuntando a FreeIPA y Nginx 
funcionando en 10.0.64.18, el flujo habría sido:

1. Cliente LAN escribe https://des.net en el navegador
2. FreeIPA resuelve des.net → 10.0.64.18
3. pfSense permite el tráfico LAN → DMZ puerto 443
4. Nginx sirve el portal corporativo de SurConnect IT Solutions
5. El navegador muestra el portal con certificado HTTPS

### 3.5 Validación SMB — Acceso Diferenciado

**Qué faltó:** Capturar el acceso al repositorio de software 
con ambos usuarios.

**Plan original:** Desde el PC Trabajador intentar acceder a: \WinServer-SC\SoftwareRepo
Con usuario **trabajador** → acceso denegado (no pertenece 
al grupo soporte-tecnico)

Con usuario **admin.soporte** → acceso exitoso, puede 
descargar instaladores del repositorio

### 3.6 Réplica FreeIPA para Alta Disponibilidad

**Qué faltó:** Implementar VM7 como réplica de FreeIPA 
(mencionado como opcional en la topología).

**Plan original:** Configurar una réplica de FreeIPA en un 
segundo servidor Rocky Linux para eliminar el punto único 
de falla identificado en el análisis de la sección de 
Resultados y Análisis.

---

## 4. Arquitectura Final vs Plan Original

| Componente | Plan Original | Estado Final |
|---|---|---|
| pfSense 4 interfaces | ✅ | ✅ Completado |
| Reglas firewall todas las zonas | ✅ | ⚠️ Falta INTERNA |
| Squid + SquidGuard funcional | ✅ | ⚠️ Sin validación cliente |
| Nginx + des.net accesible | ✅ | ⚠️ Sin validación cliente |
| FreeIPA completo | ✅ | ✅ Completado |
| Windows Server AD + GPOs | ✅ | ✅ Completado |
| Cliente Windows unido al dominio | ✅ | No completado |
| Validación GPOs en cliente | ✅ | No completado |
| SMB diferenciado por rol | ✅ | Sin validación |
| Réplica FreeIPA | Opcional |  No implementado |