# Distribución de Software

## 1. Descripción General

SurConnect IT Solutions requería un repositorio de software autorizado 
accesible únicamente por los analistas de soporte técnico. El equipo 
implementó un servidor de distribución mediante **SMB (Server Message Block)** 
en Windows Server 2022, integrado con Active Directory para restringir 
el acceso exclusivamente al grupo soporte-tecnico.

---

## 2. Justificación de Tecnologías

### ¿Por qué SMB?
- Protocolo nativo de Windows, sin necesidad de software adicional
- Integración directa con Active Directory para control de acceso por grupo
- Ampliamente usado en entornos corporativos Windows para compartir recursos
- Puerto 445 ya habilitado en Windows Server por defecto

### ¿Por qué ubicar el servidor en la zona de Servidores Internos?
El repositorio de software es un recurso crítico que no debe ser 
accesible desde Internet. Ubicarlo en la zona de Servidores Internos 
garantiza que:
- Solo los equipos de la LAN autenticados pueden acceder
- Internet no tiene visibilidad directa del repositorio
- El acceso queda controlado por pfSense y por las credenciales 
del directorio AD

---

## 3. Configuración del Servidor SMB

### 3.1 Creación del Repositorio

Se creó la carpeta SoftwareRepo en Windows Server y se configuró 
como recurso compartido SMB:

```powershell
New-Item -Path "C:\SoftwareRepo" -ItemType Directory
New-SmbShare -Name "SoftwareRepo" -Path "C:\SoftwareRepo" `
-Description "Repositorio de Software Autorizado SurConnect"
```

### 3.2 Restricción de Acceso por Grupo

El acceso al recurso compartido fue restringido exclusivamente 
al grupo soporte-tecnico del dominio surconnect.local:

```powershell
# Remover acceso a Everyone
Revoke-SmbShareAccess -Name "SoftwareRepo" -AccountName "Everyone" -Force

# Otorgar acceso solo a soporte-tecnico
Grant-SmbShareAccess -Name "SoftwareRepo" `
-AccountName "SURCONNECT\soporte-tecnico" `
-AccessRight Full -Force
```

### 3.3 Software de Prueba

Se incluyó al menos un instalador de software en el repositorio 
para demostrar el funcionamiento durante la sustentación, 
verificando que el usuario admin.soporte puede acceder y descargar 
el instalador, mientras que el usuario trabajador recibe 
un error de acceso denegado.

---

## 4. Estado de Implementación

| Componente | Estado |
|---|---|
| Carpeta SoftwareRepo creada | ✅ Implementado |
| Recurso compartido SMB configurado | ✅ Implementado |
| Acceso restringido a soporte-tecnico | ✅ Implementado |
| Validación acceso admin.soporte | ⚠️ Pendiente de captura |
| Validación acceso denegado trabajador | ⚠️ Pendiente de captura |

> ⚠️ **Nota:** La validación del acceso diferenciado al repositorio 
> no pudo ser capturada debido a los problemas de conectividad entre 
> el PC cliente y el Windows Server durante la integración final 
> del proyecto. La configuración fue realizada y verificada localmente 
> en el equipo de Santiago.

---

## 5. Preguntas Guía

### R6 — ¿Cómo restringir SMB a un grupo específico del directorio?

SMB permite asignar permisos de acceso a recursos compartidos 
directamente a grupos de Active Directory. Al vincular el permiso 
del recurso SoftwareRepo al grupo **soporte-tecnico** del dominio 
surconnect.local, cualquier usuario que intente acceder debe 
autenticarse con credenciales del dominio y pertenecer a ese grupo. 
Los usuarios del grupo empleados reciben un error de acceso denegado 
al intentar conectarse al recurso \\WinServer-SC\SoftwareRepo.

### R6 — ¿Dónde debe ubicarse el servidor de distribución de software?

El servidor debe ubicarse en la **zona de Servidores Internos**, 
no en la DMZ. La DMZ está diseñada para servicios accesibles desde 
Internet, lo cual representaría un riesgo de seguridad para un 
repositorio de software corporativo. En la zona interna, el acceso 
queda restringido a los equipos de la LAN autenticados, y pfSense 
garantiza que ningún tráfico externo pueda alcanzar este recurso.