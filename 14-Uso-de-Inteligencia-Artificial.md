# Uso de Inteligencia Artificial

## 1. Herramienta Utilizada

El equipo utilizó **Claude** (claude.ai), desarrollado por Anthropic, 
como herramienta de asistencia durante el desarrollo del proyecto.

---

## 2. Enlace de Conversación

La conversación completa con Claude donde se obtuvo asistencia 
técnica y apoyo en la redacción de esta Wiki está disponible en:

https://claude.ai/share/028e727a-beff-4b16-b27d-5c196e67d844
https://claude.ai/share/1e927dda-9158-4481-9cb1-239c7777cd29
https://claude.ai/share/d3e48b88-5d2a-47ba-889a-85c339577b7b

---

## 3. Tipo de Asistencia Recibida

### Asistencia técnica
Se consultó a Claude sobre los siguientes temas técnicos:
- Estructura y organización de la Wiki en GitHub
- Comandos de configuración de FreeIPA (ipa user-add, 
ipa group-add, ipa pwpolicy-mod, ipa dnszone-add)
- Comandos PowerShell para GPOs en Windows Server 
(New-GPO, New-GPLink, Set-GPRegistryValue)
- Configuración de Nginx con HTTPS y certificados autofirmados
- Configuración de reglas de firewall en pfSense
- Diagnóstico de problemas de conectividad entre VMs
- Causas y soluciones para errores de unión al dominio AD

### Asistencia en documentación
- Estructura de la Wiki y organización por páginas
- Redacción de cada sección de la Wiki incluyendo 
respuestas a las preguntas guía del enunciado
- Formato de referencias en normas IEEE
- Redacción de la sección de Retos y Soluciones
- Redacción de la sección de Plan Original y Trabajo Futuro

---

## 4. Validación de las Respuestas

El equipo validó las respuestas de Claude de la siguiente manera:

- **Comandos técnicos:** cada comando sugerido fue ejecutado 
en las VMs y verificado mediante su salida en consola antes 
de ser documentado. Los comandos que generaron errores o 
resultados inesperados fueron reportados a Claude para ajuste.

- **Conceptos teóricos:** las explicaciones de Claude sobre 
protocolos, capas del modelo TCP/IP y diferencias entre 
tecnologías fueron contrastadas con las lecturas recomendadas 
del enunciado (Tanenbaum, Stallings, RFCs) y con la 
documentación oficial de cada tecnología.

- **Estructura de la Wiki:** la organización propuesta por Claude 
fue revisada contra los requerimientos exactos del enunciado 
(sección 7, entregable 4) para garantizar que todos los 
puntos solicitados estuvieran cubiertos.

- **Configuraciones:** las configuraciones sugeridas para Nginx, 
pfSense y FreeIPA fueron verificadas contra la documentación 
oficial de cada herramienta antes de aplicarlas.

---

## 5. Aplicación Específica al Proyecto

Las respuestas de Claude fueron adaptadas al contexto específico 
de SurConnect IT Solutions:

- Los comandos de FreeIPA fueron ajustados con los nombres 
de usuarios (trabajador, admin.soporte), grupos (empleados, 
soporte-tecnico) y dominio (surconnect.local) del proyecto
- Las reglas de pfSense fueron configuradas con las IPs exactas 
del esquema de direccionamiento del equipo (10.0.0.0/18, 
10.0.64.0/28, 10.0.64.16/29)
- La Wiki fue redactada incorporando las capturas reales 
obtenidas durante la implementación, no ejemplos genéricos
- Los problemas documentados en Retos y Soluciones 
corresponden a situaciones reales experimentadas por el 
equipo durante el desarrollo del proyecto