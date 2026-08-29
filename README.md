#  Tecnure Serveis 
> Proyecto de consultoría IT para el diseño e implementación de una infraestructura completa de sistemas, redes, ciberseguridad, monitorización y servicios cloud.

> **Calificación final: 10/10** · SMR (Sistemas Microinformáticos y Redes) · IES Thos i Codina · Mataró · 2025–2026

![Raspberry Pi](https://img.shields.io/badge/-Raspberry%20Pi-C51A4A?logo=raspberrypi&logoColor=white)
![Debian](https://img.shields.io/badge/-Debian-A81D33?logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazonaws&logoColor=white)
![WireGuard](https://img.shields.io/badge/-WireGuard-88171A?logo=wireguard&logoColor=white)
![Tailscale](https://img.shields.io/badge/-Tailscale-4A4A4A?logo=tailscale&logoColor=white)
![Apache](https://img.shields.io/badge/-Apache-D22128?logo=apache&logoColor=white)
![BIND9](https://img.shields.io/badge/-BIND9-005571?logo=bind9&logoColor=white)
![WordPress](https://img.shields.io/badge/-WordPress-21759B?logo=wordpress&logoColor=white)
![Nextcloud](https://img.shields.io/badge/-Nextcloud-0082C9?logo=nextcloud&logoColor=white)
![n8n](https://img.shields.io/badge/-n8n-EA4B71?logo=n8n&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/-Let's%20Encrypt-003A70?logo=letsencrypt&logoColor=white)
![Wazuh](https://img.shields.io/badge/-Wazuh-4C4C4C?logo=wazuh&logoColor=white)
![Suricata](https://img.shields.io/badge/-Suricata-F15A24?logo=suricata&logoColor=white)
![Fail2ban](https://img.shields.io/badge/-Fail2ban-000000?logo=fail2ban&logoColor=white)
![Kali Linux](https://img.shields.io/badge/-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Graylog](https://img.shields.io/badge/-Graylog-FF3633?logo=graylog&logoColor=white)
![Wireshark](https://img.shields.io/badge/-Wireshark-1679A7?logo=wireshark&logoColor=white)
![Bacula](https://img.shields.io/badge/-Bacula-005571?logo=bacula&logoColor=white)
![Nota](https://img.shields.io/badge/Nota-10%2F10-brightgreen?style=flat)



---
# Arquitectura de la Infraestructura
![Estructura del proyecto](diagrama-infraestructura-v2.png)
> Diagrama de arquitectura de la infraestructura IT, con la distribución de servidores y servicios, flujos de red, sistemas de seguridad, monitorización, copias de seguridad e integración con servicios cloud.
## Descripción del proyecto

**Tecnure Serveis** es una consultora informática ficticia creada como proyecto final transversal de **2.º curso de SMR**. El proyecto consiste en la **implantación completa de un departamento de informática desde cero** para **Grup Alimentari Guissona**, una cooperativa agroalimentaria catalana con más de **4.300 empleados** y una facturación anual superior a **15 millones de euros**.

Tecnure Serveis actuó como proveedor tecnológico externo, asumiendo todas las funciones de un departamento de TI interno: diseño de redes, administración de servidores, ciberseguridad, automatización, monitorización y copias de seguridad.

![Tarjeta de Identidad](/screenshots/08-empresa/identidad.png)
> Datos fictícios
---

## Equipo

| Miembro | Rol |
|---------|-----|
| **Amadou Traore Keita** | Responsable de Infraestructura, Sistemas, Seguridad y Automatización |
| **Willy Anthony Machuca Sierra** | Responsable de Sistemas Físicos, Redes y Diseño |

---
## Hardware
![Raspberry](screenshots/00-server/raspberry.jpg)

| Componente | Detalle |
|---|---|
| **Modelo** | Raspberry Pi 4 Model B |
| **Fabricante** | Raspberry Pi Foundation |
| **Año de fabricación** | 2018 |
| **Procesador** | ARM Cortex-A72, 4 núcleos a 1,5 GHz |
| **Memoria RAM** | 4 GB LPDDR4-2400 SDRAM |
| **Almacenamiento** | MicroSD de 64 GB |
| **Conectividad** | Ethernet Gigabit + Wi-Fi |
| **Sistema operativo** | Debian 12 (Bookworm) |
| **Arquitectura** | ARM64 (aarch64) |
| **Dirección IP interna** | 10.3.2.200/24 |
| **Ubicación** | Casa |
| **Función principal** | Servidor principal de la infraestructura |
##  Arquitectura

```text
Internet (Fibra DIGI) — IP Pública: 79.xxx.xxx.xxx → guissona.ddns.net
         │
    Router / Firewall (10.3.2.1) — Puertos: 443, 80, 51820
         │
    ┌────┴────────────────────────────────┐
    │                                     │
server-guissona (10.3.2.200)         ad-server (10.3.2.203)
Raspberry Pi 4 · Debian              Windows Server
    │                                Active Directory + DNS
    ├── Apache2 Reverse Proxy
    ├── WordPress + Let's Encrypt → guissona.ddns.net
    ├── Postfix + Rainloop → correu.guissona.test
    ├── WireGuard VPN (puerto 51820)
    ├── Tailscale (VPN de contingencia)
    ├── Agente Wazuh ───────────────→ siem-guissona (10.3.2.201) AWS
    ├── Suricata IDS/IPS               Wazuh Manager + Indexer + Dashboard
    ├── Fail2ban                       n8n SOAR → Alertas a técnicos
    ├── Grafana + Prometheus → monitor.guissona.test
    ├── Cliente Bacula → backup.guissona.test → SSD 500 GB
    │
    └── DOCKER (3 servicios)      syslog-guissona (10.3.2.202)
        ├── Nextcloud → drive.guissona.test      Graylog · 8 GB RAM · 4 CPU
        ├── n8n → auto.guissona.test
        └── ProFTPD → sftp.guissona.test
```
---

##  Tecnologías

### Infraestructura y Red

### Infraestructura y Red

- **Topología:** Estrella de estrellas
- **Servidor principal:** Raspberry Pi 4 (ARM Cortex-A72, 4 GB RAM, MicroSD de 64 GB)
- **Sistema operativo:** Debian 12 Bookworm
- **Red:** 10.3.2.0/24 · Switch TP-Link · Fibra DIGI
- **DDNS:** IP dinámica → `guissona.ddns.net`
- **Virtualización:** VirtualBox
- **Máquina virtual:** Windows Server
- **Servicios virtualizados:** Active Directory + DNS

### Servicios

| Servicio | Tecnología | URL | Entorno |
|----------|------------|-----|----------|
| Página web corporativa | WordPress | `guissona.ddns.net` | Público |
| Certificados SSL | Let's Encrypt | `guissona.ddns.net` | Público |
| Correo corporativo | Postfix + Rainloop | `correu.guissona.test` | Privado |
| Almacenamiento corporativo | Nextcloud | `drive.guissona.test` | Privado |
| Directorio corporativo | Active Directory | `ad-server.guissona.lan` | Interno |
| DNS corporativo | Windows Server DNS | `ad-server.guissona.lan` | Interno |
| FTP Seguro | ProFTPD | `sftp.guissona.test` | Privado |
| Monitorización | Grafana + Prometheus | `monitor.guissona.test` | Privado |
| Copias de seguridad | Bacula + Bacularis | `backup.guissona.test` | Privado |
| Automatización | n8n | `auto.guissona.test` | Privado |
| DNS Interno | BIND9 | Zonas `.test` | Interno |
| Reverse Proxy | Apache2 mod_proxy | Todos los subdominios | Interno |
| VPN Principal | WireGuard | Puerto 51820 | Interno |
| VPN de Respaldo | Tailscale | Contingencia | Interno |

---

##  Ciberseguridad — SOC

| Capa | Herramienta | Función |
|------|-------------|----------|
| **SIEM** | Wazuh (Agente → AWS) | Detección y respuesta ante incidentes en tiempo real |
| **IDS/IPS** | Suricata | Análisis del tráfico de red y detección de intrusiones |
| **IPS** | Fail2ban | Bloqueo automático de ataques por fuerza bruta |
| **SOAR** | n8n | Automatización de alertas y envío de resúmenes a técnicos |
| **Auditoría** | Lynis | Auditoría de hardening del sistema (**80/100**) |
| **Pentesting** | Kali Linux | Pruebas internas de penetración (Nmap, Burp Suite y Nikto) |
| **Cifrado** | SSL/TLS Let's Encrypt | Todas las comunicaciones cifradas |

> 💡 **Arquitectura distribuida de Wazuh:** el agente se ejecuta en la Raspberry Pi y envía todos los eventos al servidor Wazuh alojado en **AWS EC2 (10.3.2.201)**, permitiendo monitorización en tiempo real, alertas y un panel centralizado.

---

## Monitorización y Registros

| Herramienta | Función |
|-------------|----------|
| Grafana | Paneles visuales de métricas del sistema |
| Prometheus | Motor de recopilación de métricas |
| Graylog | Centralización de registros de TODOS los servidores (servidor dedicado 10.3.2.202) |
| Wireshark | Análisis forense del tráfico de red |

---

##  Copias de Seguridad

- **Bacula + Bacularis:** copias de seguridad empresariales (completas e incrementales).
- **Almacenamiento:** SSD externo de 500 GB (NAS).
- **Programación:** copias automáticas diarias y semanales.

---



##  Resultados Obtenidos

- ✅ **Puntuación de hardening con Lynis: 80/100**
- ✅ SOC completo: Suricata + Wazuh + n8n SOAR (alertas automáticas a técnicos)
- ✅ Arquitectura distribuida de Wazuh: agente local + servidor AWS
- ✅ HTTPS en todos los servicios mediante Let's Encrypt y Apache2 Reverse Proxy
- ✅ VPN redundante: WireGuard (principal) + Tailscale (contingencia)
- ✅ Copias de seguridad automáticas diarias y semanales con Bacula sobre SSD NAS
- ✅ Monitorización 24/7 mediante Grafana, Prometheus y Graylog
- ✅ Documentación del proyecto con más de 90 páginas de contenido y explicación

---



## Contexto Académico

- **Ciclo Formativo:** Sistemas Microinformáticos y Redes (SMR) — 2.º curso
- **Centro:** IES Thos i Codina · Mataró
- **Curso académico:** 2025–2026
- **Calificación:** 10/10 
- **Integrantes:** Amadou Traore Keita y Willy Anthony Machuca Sierra
---

<div align="center">

**Última actualización:** 29/08/2026

---

### Author

**Amadou Traore Keita**

SMR Technician · IT Infrastructure · Systems Administration

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amtraorek-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amtraorek/) [![Email](https://img.shields.io/badge/Email-amtraorek-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:amtraorek@gmail.com)

</div>
