# Conclusiones y Referencias

## 1. Conclusiones

### Sobre el diseño de la arquitectura
El proyecto demostró que la segmentación de la red en zonas 
diferenciadas (LAN, DMZ, Servidores Internos) es fundamental 
para la seguridad empresarial. pfSense como dispositivo central 
de control de acceso permitió implementar el principio de mínimo 
privilegio de forma granular, garantizando que cada zona tenga 
acceso únicamente a los recursos estrictamente necesarios.

### Sobre la autenticación centralizada
La implementación de una solución híbrida FreeIPA + Windows Server AD 
demostró que en entornos heterogéneos no existe una única solución 
que cubra todos los casos. FreeIPA es potente para entornos Linux 
y gestión centralizada de DNS, mientras que Windows Server AD 
es indispensable para la aplicación de GPOs en clientes Windows. 
La integración de ambas tecnologías es el enfoque más completo 
para organizaciones con infraestructura mixta.

### Sobre los retos técnicos
El mayor aprendizaje del proyecto fue la importancia de definir 
y probar la estrategia de red desde el inicio cuando se trabaja 
con VMs distribuidas en múltiples equipos físicos. Trabajar de 
forma individual y luego intentar integrar generó problemas de 
conectividad que consumieron tiempo valioso. El trabajo conjunto 
y la comunicación constante entre los integrantes del equipo 
son tan importantes como los conocimientos técnicos.

### Sobre la virtualización
VMware Workstation demostró ser una herramienta robusta para 
implementar infraestructuras de red complejas en entornos 
de laboratorio. Sin embargo, la distribución de VMs en múltiples 
equipos anfitriones requiere una planificación cuidadosa de 
la conectividad entre hosts antes de comenzar la configuración 
de servicios.

### Sobre la seguridad perimetral
Las reglas de pfSense implementadas siguen el principio de 
mínimo privilegio correctamente: cada zona tiene acceso únicamente 
a los puertos y destinos necesarios. El bloqueo explícito de 
TeamViewer (5938) y AnyDesk (7070) demuestra que la seguridad 
no depende solo de permitir lo correcto, sino también de bloquear 
explícitamente lo prohibido.

---

## 2. Recomendaciones

1. **Alta disponibilidad:** Implementar una réplica de FreeIPA 
para eliminar el punto único de falla en los servicios de 
autenticación y DNS.

2. **Certificados SSL:** Reemplazar el certificado autofirmado 
de Nginx por un certificado emitido por una CA interna de FreeIPA, 
eliminando las advertencias de seguridad en los navegadores.

3. **Monitoreo:** Implementar una solución de monitoreo 
(Zabbix, Nagios o Prometheus) para supervisar el estado 
de todos los servidores y generar alertas ante fallas.

4. **Política de contraseñas:** Corregir la configuración 
de FreeIPA para cumplir exactamente con R5: longitud mínima 
de 10 caracteres y bloqueo tras 3 intentos fallidos.

5. **Documentación de configuraciones:** Exportar y versionar 
todas las configuraciones (pfSense XML, nginx.conf, squid.conf) 
en el repositorio de GitHub para facilitar la reproducción 
de la implementación.

6. **Segmentación adicional:** Para una implementación de 
producción, se recomienda agregar una VLAN de gestión separada 
para el acceso administrativo a los servidores, aislada de 
la LAN de usuarios.

---

## 3. Referencias en Normas IEEE

[1] Internet Engineering Task Force, "Address Allocation for 
Private Internets," RFC 1918, Feb. 1996. [Online]. Available: 
https://datatracker.ietf.org/doc/html/rfc1918

[2] Internet Engineering Task Force, "The IP Network Address 
Translator (NAT)," RFC 1631, May 1994. [Online]. Available: 
https://datatracker.ietf.org/doc/html/rfc1631

[3] Internet Engineering Task Force, "Security Architecture 
for the Internet Protocol," RFC 4301, Dec. 2005. [Online]. 
Available: https://datatracker.ietf.org/doc/html/rfc4301

[4] Internet Engineering Task Force, "The Secure Shell (SSH) 
Protocol Architecture," RFC 4251, Jan. 2006. [Online]. 
Available: https://datatracker.ietf.org/doc/html/rfc4251

[5] A. Tanenbaum and D. Wetherall, Computer Networks, 5th ed. 
Upper Saddle River, NJ, USA: Prentice Hall, 2011.

[6] W. Stallings, Network Security Essentials: Applications 
and Standards, 6th ed. Upper Saddle River, NJ, USA: Pearson, 2016.

[7] B. Forouzan, Data Communications and Networking, 5th ed. 
New York, NY, USA: McGraw-Hill, 2013.

[8] Netgate, "pfSense Documentation," 2024. [Online]. Available: 
https://docs.netgate.com/pfsense/en/latest/

[9] Red Hat, "FreeIPA Documentation," 2024. [Online]. Available: 
https://www.freeipa.org/page/Documentation

[10] Microsoft, "Active Directory Domain Services Overview," 
2024. [Online]. Available: https://shorturl.at/Ty9T1

[11] Squid Project, "Squid Configuration Reference," 2024. 
[Online]. Available: http://www.squid-cache.org/Doc/

[12] Nginx Inc., "Nginx Documentation," 2024. [Online]. 
Available: https://nginx.org/en/docs/

[13] VMware, "VMware Workstation Pro Documentation," 2024. 
[Online]. Available: 
https://docs.vmware.com/en/VMware-Workstation-Pro/index.html