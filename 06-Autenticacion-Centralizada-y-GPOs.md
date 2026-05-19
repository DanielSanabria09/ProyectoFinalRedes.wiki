# Autenticación Centralizada y GPOs

## 1. Descripción General

SurConnect IT Solutions requería una solución de autenticación centralizada 
que permitiera gestionar usuarios, grupos y políticas de acceso diferenciadas 
por rol. El equipo implementó una arquitectura híbrida:

- **FreeIPA (Rocky Linux 9)** → autenticación centralizada para la red, 
DNS y gestión de usuarios Linux mediante LDAP y Kerberos
- **Windows Server 2022 con Active Directory** → gestión de políticas de 
grupo (GPOs) para clientes Windows

Esta combinación permite cubrir entornos heterogéneos (Linux y Windows) 
desde un directorio centralizado.

---

## 2. Implementación de FreeIPA

### 2.1 Instalación

FreeIPA fue instalado en Rocky Linux 9 con IP fija 10.0.64.2/28. 
La instalación se completó exitosamente con el siguiente resultado:

<img width="600" height="400" alt="Captura 4" src="https://github.com/user-attachments/assets/27ff0fdd-ed80-43e0-9524-dc10cae40c26" />


La instalación configuró automáticamente los siguientes servicios:
- **LDAP** (puerto 389) — directorio de usuarios y grupos
- **Kerberos** (puerto 88) — autenticación segura
- **DNS** (puerto 53) — resolución de nombres para toda la red
- **HTTPS** (puerto 443) — interfaz web de administración

### 2.2 Usuarios Creados

Se crearon dos usuarios en FreeIPA representando los roles definidos 
por el enunciado:

**Usuario trabajador** (rol empleado normal):


<img width="600" height="400" alt="Captura 6" src="https://github.com/user-attachments/assets/8e7f55e0-941c-4e7a-9ae7-8ce1958517bd" />


**Usuario admin.soporte** (rol soporte técnico):


<img width="600" height="400" alt="Captura 7" src="https://github.com/user-attachments/assets/8f78f6af-4a1e-4fbb-8551-6ba25d16bcf2" />


### 2.3 Grupos Creados

Se crearon dos grupos para aplicar políticas diferenciadas por rol:

<img width="500" height="300" alt="Captura 8" src="https://github.com/user-attachments/assets/c9ed22b6-8da8-4618-8725-23cd3de140de" />

<img width="600" height="200" alt="Captura 9" src="https://github.com/user-attachments/assets/a3496098-d4e5-44c5-bc0b-8f7ee2bc31a0" />


Los usuarios fueron asignados a sus grupos correspondientes:


<img width="600" height="400" alt="Captura 15" src="https://github.com/user-attachments/assets/5c6d045b-2c53-4641-9e24-cd3e7a9077c2" />


### 2.4 Política de Contraseñas

Se configuró la política global de contraseñas en FreeIPA:

<img width="600" height="400" alt="Captura 14" src="https://github.com/user-attachments/assets/444a04e8-1855-4b6b-89cd-1f1b815ad55f" />


| Parámetro | Valor configurado | Valor requerido (R5) |
|---|---|---|
| Longitud mínima | 8 caracteres | 10 caracteres |
| Clases de caracteres | 3 | Mayúsculas, minúsculas, números y especiales |
| Máximo de fallas | 5 | 3 intentos |
| Duración de bloqueo | 600 segundos | — |
| Vida máxima | 90 días | — |

>  **Nota:** Durante la implementación se configuró una longitud mínima 
> de 8 caracteres en lugar de los 10 requeridos por R5, y el máximo de 
> fallas se dejó en 5 en lugar de 3. Esto se debió a un error de 
> configuración identificado durante las pruebas. El comando correcto 
> para cumplir R5 sería:
> ```bash
> ipa pwpolicy-mod global_policy --minlength=10 --minclasses=3 --maxfail=3
> ```

### 2.5 Zona DNS

FreeIPA fue configurado como servidor DNS autoritativo para la red, 
incluyendo la zona del portal corporativo:

- Zona `surconnect.local` → dominio interno
- Zona `iniciales.net` → dominio del portal corporativo 
(des.net en producción)

---

## 3. Implementación de Windows Server AD y GPOs

### 3.1 Dominio Configurado

Windows Server 2022 fue configurado como controlador de dominio 
para **surconnect.local**:


<img width="600" height="400" alt="Captura 19" src="https://github.com/user-attachments/assets/97bf07c3-dfa7-4243-8767-903d51485758" />


Los usuarios del dominio Windows fueron creados con los mismos 
roles definidos en FreeIPA:

<img width="515" height="190" alt="Captura 2" src="https://github.com/user-attachments/assets/328a2d5b-7ec6-45c9-b09f-51525485e03b" />


### 3.2 GPO — Bloquear CMD

Se creó y vinculó al dominio la GPO "Bloquear CMD" mediante PowerShell:


<img width="600" height="400" alt="Captura 10" src="https://github.com/user-attachments/assets/8123e193-f3a8-44b9-99f9-1c334815a86d" />


La regla fue configurada habilitando la política 
"Impedir el acceso al símbolo del sistema":


<img width="600" height="400" alt="Captura 12" src="https://github.com/user-attachments/assets/3d4420ad-d7e5-4d6d-aeec-f86034fede82" />

<img width="600" height="400" alt="Captura 17" src="https://github.com/user-attachments/assets/0aa36532-a1bd-453f-8838-a92f89fbb992" />


### 3.3 GPO — Bloquear Panel de Control

Se creó y vinculó al dominio la GPO "Bloquear Panel Control":


<img width="600" height="400" alt="Captura 11" src="https://github.com/user-attachments/assets/43a314be-a570-4e23-992e-5b6abe8f3468" />


La regla fue configurada habilitando la política 
"Prohibir el acceso a Configuración de PC y Panel de control":


<img width="600" height="400" alt="Captura 13" src="https://github.com/user-attachments/assets/3996e8f1-375a-4c8b-8cdb-966313231d94" />


<img width="600" height="400" alt="Captura 18" src="https://github.com/user-attachments/assets/ed16ca5f-ee56-4a2e-affb-ff1e632cf1fd" />


---

## 4. Políticas Implementadas vs Requeridas (R5)

| Política | Requerimiento | Estado |
|---|---|---|
| Deshabilitar CMD (usuarios normales) | R5 | ✅ Implementada |
| Deshabilitar Panel de Control (usuarios normales) | R5 | ✅ Implementada |
| Longitud mínima de contraseña: 10 caracteres | R5 | ⚠️ Configurada en 8 |
| Complejidad de contraseña | R5 | ✅ 3 clases configuradas |
| Bloqueo tras 3 intentos fallidos | R5 | ⚠️ Configurado en 5 |
| Restricción instalación de software | R5 | ⚠️ Pendiente de validación |
| Deshabilitar cuenta de invitado | R5 | ⚠️ Pendiente de validación |

---

## 5. Preguntas Guía

### R5 — ¿Qué servicio de directorio permite gestionar autenticación 
y políticas en entornos heterogéneos?

Para entornos **exclusivamente Windows**, Active Directory Domain Services 
(AD DS) es el estándar de la industria. Para entornos **heterogéneos 
(Linux + Windows)**, FreeIPA es la alternativa open source más completa, 
ya que integra LDAP, Kerberos y DNS en un solo servicio, compatible con 
clientes Linux y con la posibilidad de sincronización con AD mediante 
trust relationships.

El equipo implementó ambas soluciones en paralelo: FreeIPA para la gestión 
centralizada de usuarios y DNS, y Windows Server AD para la aplicación de 
GPOs en clientes Windows, dado que las GPOs son una tecnología nativa de 
Microsoft sin equivalente directo en FreeIPA para clientes Windows.

### 5.4 — ¿Cómo verificar que una GPO se aplica correctamente en un cliente Windows?

El comando estándar para verificar la aplicación de GPOs en Windows es:

```powershell
gpresult /r
```

Este comando muestra las políticas aplicadas al usuario y al equipo, 
incluyendo el nombre de cada GPO activa. También puede usarse:

```powershell
gpresult /h reporte.html
```

Para generar un reporte HTML detallado con todas las políticas aplicadas.
Adicionalmente, se puede forzar la actualización de políticas con:

```powershell
gpupdate /force
```