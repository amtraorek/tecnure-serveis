# Tecnure Serveis

> Proyecto intermodular de 2.º de Sistemas Microinformáticos y Redes (SMR). Diseño e implementación de una infraestructura de sistemas, redes, servicios y seguridad en un entorno de laboratorio.

> **Calificación final: 10/10** · Institut Thos i Codina · Mataró · Curso 2025-2026

El proyecto se desarrolló y defendió en **catalán**, por lo que algunas capturas, diagramas y materiales originales están en ese idioma. Esta documentación del repositorio está en castellano.

![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-C51A4A?logo=raspberrypi&logoColor=white)
![Debian](https://img.shields.io/badge/-Debian-A81D33?logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/-Windows%20Server-0078D4)
![Active Directory](https://img.shields.io/badge/-Active%20Directory-0078D4)
![VirtualBox](https://img.shields.io/badge/-VirtualBox-183A61?logo=virtualbox&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazonaws&logoColor=white)

![WireGuard](https://img.shields.io/badge/-WireGuard-88171A?logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/-Tailscale-4A4A4A?logo=tailscale&logoColor=white)
![No-IP](https://img.shields.io/badge/-No--IP-3E8DCC)
![Apache](https://img.shields.io/badge/-Apache-D22128?logo=apache&logoColor=white)
![BIND9](https://img.shields.io/badge/-BIND9-005571?logo=bind9&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/-Let's%20Encrypt-003A70?logo=letsencrypt&logoColor=white)

![WordPress](https://img.shields.io/badge/-WordPress-21759B?logo=wordpress&logoColor=white)
![Nextcloud](https://img.shields.io/badge/-Nextcloud-0082C9?logo=nextcloud&logoColor=white)
![ProFTPD](https://img.shields.io/badge/-ProFTPD-555555)
![Postfix](https://img.shields.io/badge/-Postfix-4A4A4A)
![RainLoop](https://img.shields.io/badge/-RainLoop-3498DB)
![n8n](https://img.shields.io/badge/-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini API](https://img.shields.io/badge/-Gemini%20API-4285F4?logo=googlegemini&logoColor=white)

![Wazuh](https://img.shields.io/badge/-Wazuh-4C4C4C?logo=wazuh&logoColor=white)
![Suricata](https://img.shields.io/badge/-Suricata-F15A24?logo=suricata&logoColor=white)
![Fail2ban](https://img.shields.io/badge/-Fail2ban-000000?logo=fail2ban&logoColor=white)
![Lynis](https://img.shields.io/badge/-Lynis-636363)
![Kali Linux](https://img.shields.io/badge/-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/-Nmap-004B87)
![Burp Suite](https://img.shields.io/badge/-Burp%20Suite-FF6633?logo=burpsuite&logoColor=white)
![Nikto](https://img.shields.io/badge/-Nikto-555555)
![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?logo=wireshark&logoColor=white)

![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Graylog](https://img.shields.io/badge/-Graylog-FF3633?logo=graylog&logoColor=white)
![Bacula](https://img.shields.io/badge/-Bacula-005571?logo=bacula&logoColor=white)
![Bacularis](https://img.shields.io/badge/-Bacularis-005571)
![Nota](https://img.shields.io/badge/Nota-10%2F10-brightgreen?style=flat)

---

## Arquitectura de la infraestructura

![Estructura del proyecto](diagrama-infraestructura-v2.png)

> Diagrama de la infraestructura del laboratorio: servidores, redes, servicios, seguridad, monitorización y copias de seguridad. Las referencias a IPS en materiales originales deben interpretarse según la configuración real descrita más abajo.

## Descripción del proyecto

**Tecnure Serveis** es una consultora informática ficticia que creamos como trabajo final de grado medio. Tomamos como caso de estudio a **Grup Alimentari Guissona (bonÀrea)** y simulamos el despliegue de un departamento informático para sus distintos departamentos.

No fue un encargo real ni una intervención en la infraestructura de la empresa. Diseñamos la propuesta y montamos un entorno funcional de pruebas sobre una Raspberry Pi, máquinas virtuales y una instancia de AWS Academy.

![Tarjeta de Identidad](screenshots/08-empresa/identidad.png)

> Identidad corporativa utilizada en el proyecto académico; datos ficticios.

## Equipo

El proyecto lo desarrollamos entre Willy y yo. Nos repartimos las tareas de la siguiente manera:

- **Amadou Traore Keita:** me encargué de la Raspberry Pi, el diseño lógico de red y los diagramas, DNS, firewall, WireGuard y Tailscale, No-IP, Apache como proxy inverso y HTTPS. También desplegué Docker, Nextcloud, ProFTPD (SFTP), n8n, Wazuh en AWS, Suricata, Fail2ban y Lynis, y realicé las pruebas de seguridad.
- **Willy Anthony Machuca Sierra:** se encargó de Windows Server y Active Directory, WordPress, el servidor de correo (Postfix y Rainloop), las copias de seguridad con Bacula/Bacularis, incluidas las pruebas de funcionamiento y recuperación, y la monitorización con Grafana/Prometheus y Graylog.

La documentación técnica y la presentación las elaboramos entre los dos.

## Hardware

![Raspberry](screenshots/00-server/raspberry.jpg)

| Componente | Detalle |
|---|---|
| Modelo | Raspberry Pi 4 Model B |
| Procesador | ARM Cortex-A72, 4 núcleos a 1,5 GHz |
| Memoria RAM | 4 GB LPDDR4 |
| Almacenamiento | MicroSD de 64 GB |
| Conectividad | Ethernet Gigabit y Wi-Fi |
| Sistema operativo | Debian 12 (Bookworm), ARM64 |
| Función | Servidor principal del laboratorio |

## Arquitectura

```text
Internet (DIGI) — No-IP / guissona.ddns.net
       |
Router / firewall — WireGuard
       |
Red del laboratorio (10.3.2.0/24)
       |
       +-- Raspberry Pi 4 (Debian)
       |   Apache2, BIND9, WordPress, Postfix + Rainloop
       |   WireGuard + Tailscale
       |   Docker: Nextcloud, n8n y ProFTPD
       |   Wazuh Agent, Suricata IDS, Fail2ban y Lynis
       |   Grafana, Prometheus y Bacula
       |
       +-- Windows Server (VirtualBox)
       |   Active Directory, DNS y GPO
       |
       +-- AWS Academy EC2 (conectada por VPN)
       |   Wazuh Manager, Indexer y Dashboard
       |
       +-- VM Graylog (VirtualBox, conectada por VPN)
```

## Tecnologías

### Infraestructura y red

- Raspberry Pi 4 con Debian 12 como servidor principal.
- Diseño lógico de una red en estrella de estrellas y simulación en laboratorio.
- Windows Server virtualizado con Active Directory, DNS y políticas de grupo (GPO).
- WireGuard como VPN principal y Tailscale como alternativa de acceso para los técnicos.
- No-IP para DNS dinámico y Apache2 como proxy inverso.

### Servicios

| Servicio | Tecnología | Nombre utilizado en el laboratorio | Entorno |
|---|---|---|---|
| Web corporativa | WordPress | `guissona.ddns.net` | Público durante el proyecto |
| Correo y webmail | Postfix + Rainloop | `correu.guissona.test` | Privado |
| Almacenamiento | Nextcloud | `drive.guissona.test` | Privado |
| Directorio corporativo | Active Directory | `ad-server.guissona.lan` | Interno |
| DNS de Windows | Windows Server DNS | `ad-server.guissona.lan` | Interno |
| DNS de servicios | BIND9 | `guissona.test` | Interno |
| Transferencia de archivos | ProFTPD (SFTP) | `sftp.guissona.test` | Privado |
| Monitorización | Grafana + Prometheus | `monitor.guissona.test` | Privado |
| Copias de seguridad | Bacula + Bacularis | `backup.guissona.test` | Privado |
| Automatización | n8n | `auto.guissona.test` | Privado |
| SIEM | Wazuh en AWS | `siem.guissona.test` | Privado |

Los nombres anteriores corresponden al entorno del proyecto, no a servicios actualmente disponibles.

### Seguridad

| Herramienta | Uso en el proyecto |
|---|---|
| Wazuh | Centralización y análisis de registros y alertas de seguridad; agente en la Raspberry Pi y servidor en AWS |
| Suricata | IDS: detección de actividad de red y envío de registros a Wazuh |
| Fail2ban | Bloqueo automático de IPs según intentos de autenticación registrados |
| n8n | Automatización de notificaciones y resúmenes de alertas de Wazuh |
| Lynis | Auditoría de configuración y hardening del servidor |
| Kali Linux | Pruebas controladas de seguridad en nuestro laboratorio |
| Apache y TLS | HTTPS público con Let's Encrypt; HTTPS interno con certificados autofirmados |

### Monitorización y registros

- **Grafana y Prometheus:** métricas del servidor y visualización mediante dashboards.
- **Graylog:** centralización de registros en una máquina virtual desplegada por Willy y conectada al laboratorio mediante la VPN.
- **Wireshark:** análisis del tráfico de red.

### Copias de seguridad

- Bacula y Bacularis para gestionar las copias, utilizando un SSD externo de 500 GB.
- Copias programadas diarias y semanales.
- Prueba de recuperación realizada por Willy: eliminó la configuración del servicio DNS y comprobó que podía restaurarse desde una copia.

## Problemas encontrados durante el despliegue

### Acceso remoto y CGNAT

En un primer momento no podía establecer conexiones entrantes desde Internet porque mi conexión de DIGI estaba detrás de CGNAT. Contraté el servicio de IP única, configuré el reenvío de los puertos necesarios y utilicé No-IP para asociar la IP pública dinámica al nombre del laboratorio.

### Cambios de IP en AWS Academy

La instancia de AWS Academy tenía sesiones limitadas a cuatro horas. Su dirección pública podía cambiar al reiniciarla. Conecté la instancia al laboratorio mediante WireGuard para mantener la comunicación con Wazuh usando direcciones privadas de la VPN, en lugar de depender de la IP pública.

### DNS interno y HTTPS

El único servicio web público era WordPress mediante `guissona.ddns.net`, con un certificado de Let's Encrypt. El resto de los servicios web se resolvían bajo `*.guissona.test` mediante el DNS de la Raspberry Pi y el proxy inverso de Apache, utilizando certificados autofirmados. Los clientes remotos utilizaban ese DNS al conectarse a WireGuard.

Durante las pruebas iniciales, también comprobamos la [resolución del dominio interno a través de Tailscale](screenshots/03-directorios-activo-dns/dns-resolucion-tailscale.png) y la [redirección de HTTP a HTTPS en Apache](screenshots/02-servicios-web/redireccion-http-https.png).

### Automatización de alertas

Además de las notificaciones de Wazuh, desarrollé un flujo de n8n que consultaba su API cada hora y utilizaba la API de Gemini para resumir los registros. Era una automatización de consulta y resumen, no de respuesta automática a incidentes.

## Resultados

- Auditoría con Lynis: índice de hardening de **80/100**.
- 7.708 alertas registradas en Wazuh en una ventana de siete días, procedentes de actividad del sistema y pruebas de laboratorio. No equivalen a 7.708 ataques.
- Integración de los eventos de Suricata IDS con Wazuh.
- Acceso a los servicios internos mediante VPN, DNS y proxy inverso.
- Validación de recuperación desde la copia de seguridad.
- Memoria técnica y defensa del proyecto en catalán.

La monitorización y las pruebas se realizaron durante el proyecto, no como un servicio SOC de producción ni con disponibilidad 24/7 garantizada.

## Contexto académico

- **Ciclo:** Sistemas Microinformáticos y Redes (SMR), 2.º curso.
- **Centro:** Institut Thos i Codina (Mataró).
- **Curso académico:** 2025-2026.
- **Finalización:** mayo de 2026.
- **Idioma original del proyecto y la defensa:** catalán.
- **Calificación:** 10/10.
- **Integrantes:** Amadou Traore Keita y Willy Anthony Machuca Sierra.

Más información: [Tecnure Serveis](docs/tecnure-serveis.md) · [Caso de estudio: Grup Alimentari Guissona](docs/ga-guissona.md).

---

<div align="center">

**Amadou Traore Keita**

SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)

</div>
