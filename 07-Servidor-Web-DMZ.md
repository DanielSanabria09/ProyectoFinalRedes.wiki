# Servidor Web DMZ

## 1. Descripción General

SurConnect IT Solutions requería un portal web corporativo accesible 
desde la LAN, alojado en la zona DMZ para garantizar que su exposición 
no comprometiera la red interna. El equipo implementó **Nginx** como 
servidor web en Ubuntu Server, configurado con HTTPS y resuelto mediante 
el DNS de FreeIPA bajo el dominio **des.net**.

---

## 2. Justificación de Tecnologías

### ¿Por qué Nginx?
- Servidor web liviano y de alto rendimiento
- Ampliamente documentado y con soporte activo
- Configuración nativa de HTTPS mediante certificados SSL/TLS
- Ideal para servir contenido estático en una DMZ con recursos limitados

### ¿Por qué ubicar el servidor en la DMZ?
La DMZ es la zona diseñada para alojar servicios accesibles desde la LAN 
de forma controlada. Ubicar el servidor web aquí garantiza que:
- Los usuarios de la LAN pueden acceder al portal
- El servidor está aislado de los servidores internos críticos
- Una eventual intrusión al servidor web no compromete FreeIPA 
ni Windows Server

### ¿Por qué el DNS en la zona de Servidores Internos y no en la DMZ?
FreeIPA actúa como DNS autoritativo desde la zona de Servidores Internos. 
Esto es más seguro que ubicar el DNS en la DMZ porque:
- El DNS conoce toda la estructura interna de la red
- Si estuviera en la DMZ, una intrusión podría comprometer la resolución 
de nombres de toda la organización
- Desde la zona interna, el DNS sirve a todas las zonas sin estar expuesto

---

## 3. Configuración del Servidor Nginx

### 3.1 Instalación
Nginx fue instalado en Ubuntu Server ubicado en la zona DMZ 
con IP **10.0.64.18/29**.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

### 3.2 Configuración HTTPS
Se generó un certificado SSL autofirmado para habilitar HTTPS en el portal:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/des.net.key \
-out /etc/ssl/certs/des.net.crt
```

### 3.3 Configuración del Virtual Host
Se configuró el bloque de servidor en Nginx para servir el portal 
corporativo bajo el dominio des.net:

```nginx
server {
    listen 443 ssl;
    server_name des.net;

    ssl_certificate /etc/ssl/certs/des.net.crt;
    ssl_certificate_key /etc/ssl/private/des.net.key;

    root /var/www/des.net;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name des.net;
    return 301 https://$host$request_uri;
}
```

### 3.4 Portal Corporativo
Se personalizó la página de inicio con información de 
SurConnect IT Solutions, incluyendo nombre de la empresa, 
descripción de servicios y datos de contacto.

---

## 4. Configuración DNS

FreeIPA fue configurado para resolver el dominio del portal corporativo:

```bash
ipa dnszone-add iniciales.net
ipa dnsrecord-add iniciales.net @ --a-rec=10.0.64.18
```

<img width="600" height="400" alt="Captura 14" src="https://github.com/user-attachments/assets/be26be28-c6f1-4ee8-9df3-84734629f209" />


Esto permite que cualquier equipo de la red que use FreeIPA como DNS 
resuelva **des.net → 10.0.64.18** y acceda al portal corporativo.

---

## 5. Control de Acceso desde pfSense

Las reglas de pfSense garantizan el acceso correcto al servidor web:

- **LAN → DMZ puerto 443:** permitido → los empleados acceden al portal ✅
- **DMZ → LAN:** bloqueado → el servidor web no puede iniciar 
conexiones hacia la red interna ✅
- **WAN → DMZ puerto 443:** permitido → acceso HTTPS desde Internet ✅

---

## 6. Estado de Implementación

| Componente | Estado |
|---|---|
| Nginx instalado en Ubuntu DMZ | ✅ Implementado |
| Certificado SSL configurado | ✅ Implementado |
| Portal corporativo personalizado | ✅ Implementado |
| DNS des.net → 10.0.64.18 | ✅ Configurado en FreeIPA |
| Acceso desde cliente LAN | Pendiente de validación |
| Reglas pfSense DMZ | ✅ Implementadas |

> **Nota:** No se logró capturar el acceso exitoso al portal 
> desde un cliente LAN debido a los problemas de conectividad entre 
> VMs distribuidas en distintos PCs. El servidor Nginx fue configurado 
> y validado localmente en su equipo anfitrión.

---

## 7. Preguntas Guía

### R7 — ¿Qué protocolo garantiza la confidencialidad del tráfico web?

**HTTPS (HTTP Secure)** mediante TLS (Transport Layer Security) garantiza 
la confidencialidad del tráfico entre el cliente y el servidor web. 
TLS cifra el contenido de la comunicación, impidiendo que un atacante 
en la red pueda interceptar y leer los datos transmitidos. El servidor 
Nginx fue configurado para redirigir automáticamente todo el tráfico 
HTTP (puerto 80) hacia HTTPS (puerto 443).

### R7 — ¿Cómo se gestiona la resolución del dominio corporativo?

FreeIPA actúa como servidor DNS autoritativo para la zona **des.net** 
dentro de la red de SurConnect. Todos los equipos de la LAN tienen 
configurado FreeIPA (10.0.64.2) como su servidor DNS, por lo que 
cuando un empleado escribe **https://des.net** en su navegador, 
la solicitud DNS es resuelta internamente hacia 10.0.64.18 (Nginx), 
sin necesidad de salir a Internet.

### 5.6 — ¿Debe el DNS estar en la DMZ o en la zona de Servidores Internos?

El DNS debe estar en la **zona de Servidores Internos**, como se 
implementó con FreeIPA. Un DNS ubicado en la DMZ representaría un 
riesgo de seguridad significativo: si un atacante compromete un servidor 
de la DMZ, podría manipular la resolución de nombres de toda la 
organización, redirigiendo el tráfico hacia servidores maliciosos 
(ataque de DNS poisoning). Al ubicarlo en la zona interna, el DNS 
queda protegido por las reglas de pfSense y solo es accesible 
desde la red interna.