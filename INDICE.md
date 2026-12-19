# 🗺️ Índice Completo de Apuntes

Catálogo centralizado de todos los apuntes disponibles en el repositorio.

> 🔍 **¿Cómo buscar aquí?** Si deseas buscar un tema en concreto, puedes pulsar **`Ctrl + F`** (o `Cmd + F` en macOS) y buscarlo directamente por su nombre o palabra clave (por ejemplo: `tls`, `sni`, `psexec`, `dicat`, `cgroups`...).
>
> ⬅️ Volver a la [portada del repositorio](README.md).

---

## 🐧 Linux

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Contenedores** | [Linux Namespaces](linux/contenedores/namespaces.md) | Aislamiento de recursos en el kernel, `netns`, mapeo de puertos y base de los contenedores. | `namespace`, `netns`, `pid`, `mnt`, `uts`, `user`, `ipc`, `docker`, `contenedores`, `puertos` |
| **Procesos** | [cgroups — Control Groups](linux/procesos/cgroups.md) | Limitación, priorización y contabilidad de recursos sobre árboles de procesos y contenedores. | `cgroups`, `control groups`, `cpu`, `ram`, `oom`, `pid 1`, `procesos`, `contenedores` |

---

## 🔒 Ciberseguridad

### 🧩 Fundamentos

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Riesgos** | [Gestión de Riesgos](ciberseguridad/fundamentos/riesgos.md) | Activo, vulnerabilidad, amenaza y fórmula básica de riesgo. | `activo`, `vulnerabilidad`, `amenaza`, `riesgo`, `probabilidad`, `impacto` |
| **Dominios** | [Dominios de Seguridad](ciberseguridad/fundamentos/dominios-seguridad.md) | Dominios de amenaza, usuarios, aplicación y nube (pública y privada). | `dominio`, `amenaza`, `usuarios`, `aplicacion`, `sistemas criticos`, `nube privada`, `nube publica` |
| **Criptografía** | [Hash, Checksum y HMAC](ciberseguridad/fundamentos/criptografia.md) | Control de integridad y autenticidad de mensajes mediante hash, checksum y HMAC. | `criptografia`, `hash`, `sha-256`, `checksum`, `hmac`, `integridad`, `autenticidad` |

### 🛡️ Defensa y Buenas Prácticas

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Perímetro y Estrategia** | [Seguridad Perimetral](ciberseguridad/defensa/seguridad-perimetral.md) | Defensa en profundidad, mínimo privilegio, segmentación, DMZ, IPS y AMP. | `seguridad perimetral`, `defensa en profundidad`, `minimo privilegio`, `segmentacion`, `dmz`, `ips`, `amp` |
| **Acceso e Identidad** | [Control de Acceso e Identidad](ciberseguridad/defensa/control-acceso.md) | AAA, políticas Zero Trust, ACLs, modelos DAC/MAC/RBAC/ABAC/RuBAC/TAC/NAC e identidad federada. | `aaa`, `autenticacion`, `autorizacion`, `accounting`, `zero trust`, `acl`, `dac`, `mac`, `rbac`, `abac`, `rubac`, `tac`, `nac`, `identidad federada`, `sso` |
| **Protocolos** | [Protocolos Seguros de Red](ciberseguridad/defensa/protocolos-seguros.md) | Alternativas cifradas (SSH, HTTPS, SFTP, POP3S, S/MIME, SNMPv3) y seguridad VoIP. | `ssh`, `telnet`, `https`, `sftp`, `ftp`, `snmpv3`, `s/mime`, `pop3s`, `voip` |
| **Wi-Fi** | [Seguridad en Redes Wi-Fi](ciberseguridad/defensa/seguridad-wifi.md) | Medidas prácticas (evitar WEP/WPS, usar WPA2/WPA3), EAP, 802.1X, RADIUS y Mutual Authentication. | `wifi`, `wpa2`, `wpa3`, `wps`, `wep`, `eap`, `802.1x`, `radius`, `mutual authentication` |
| **IoT** | [Sistemas IoT y Embebidos](ciberseguridad/defensa/iot.md) | Riesgos de los dispositivos IoT/embebidos y buenas prácticas de protección y segmentación. | `iot`, `embebidos`, `camaras ip`, `firmware`, `botnet`, `vlan` |
| **Movilidad** | [Dispositivos Móviles y BYOD](ciberseguridad/defensa/dispositivos-moviles.md) | Políticas BYOD y riesgos de root (Android) y jailbreak (iOS). | `byod`, `dispositivos moviles`, `jailbreak`, `root`, `sandbox`, `vpn` |
| **Aplicaciones** | [Seguridad en Aplicaciones](ciberseguridad/defensa/seguridad-aplicaciones.md) | OWASP Top 10, control de sesiones, 2FA, validación de entradas (DNI/ISBN), SDKs y ofuscación. | `owasp`, `owasp top 10`, `2fa`, `session timeout`, `validacion`, `dni`, `isbn`, `sdk`, `ofuscacion` |
| **Bases de Datos** | [Seguridad en Bases de Datos](ciberseguridad/defensa/seguridad-bases-datos.md) | Normalización, stored procedures y verificación de integridad en BD. | `bases de datos`, `normalizacion`, `stored procedure`, `integridad`, `sqli` |
| **Disponibilidad** | [Disponibilidad y Alta Disponibilidad](ciberseguridad/defensa/disponibilidad.md) | Regla de los 5 nueves, redundancia N+1, STP en red local, HVAC y backups. | `disponibilidad`, `alta disponibilidad`, `5 nueves`, `99.999`, `redundancia`, `n+1`, `stp`, `spanning tree`, `hvac`, `backups`, `copias de seguridad` |

### ⚔️ Amenazas y Vulnerabilidades

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Malware** | [Tipos de Malware](ciberseguridad/amenazas/malware.md) | Virus, gusanos, troyanos, bomba lógica, keyloggers y grayware. | `malware`, `virus`, `gusano`, `worm`, `troyano`, `trojan`, `bomba logica`, `logic bomb`, `keylogger`, `grayware`, `trackeo`, `pup` |
| **Red y Wi-Fi** | [Ataques de Red, Spoofing y Wi-Fi](ciberseguridad/amenazas/ataques-de-red.md) | DoS/DDoS, ICMP flood, ARP vs MAC spoofing, MitM/MitMo, EMI/RFI y WEP/WPA/WPA2/WPA3. | `dos`, `ddos`, `botnet`, `icmp`, `arp spoofing`, `mac spoofing`, `mitm`, `mitmo`, `emi`, `rfi`, `wep`, `wpa`, `wpa2`, `wpa3` |
| **Software y Web** | [Vulnerabilidades de Software](ciberseguridad/amenazas/vulnerabilidades-software.md) | Inyecciones (SQLi, XSS, XMLi, LDAPi, DLLi) y desbordamiento de búfer. | `sqli`, `xss`, `xmli`, `ldapi`, `dlli`, `inyeccion`, `desbordamiento de bufer`, `buffer overflow`, `memoria` |
| **Factor Humano** | [Ingeniería Social](ciberseguridad/amenazas/ingenieria-social.md) | Vishing, SMiShing, quid pro quo, pretexto, fraude de identidad, shoulder surfing y tailgating. | `ingenieria social`, `vishing`, `smishing`, `phishing`, `quid pro quo`, `pretexto`, `pretexting`, `fraude de identidad`, `impersonation`, `shoulder surfing`, `tailgating` |

### 🛡️ Blue Team

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Análisis de Red** | [Wireshark para Blue Team](ciberseguridad/blue-team/wireshark.md) | Estadísticas, filtros de análisis por protocolo y detección de amenazas en capturas `.pcap`. | `wireshark`, `pcap`, `conversations`, `syn`, `ack`, `rst`, `escaneo`, `c2`, `xxe`, `psexec`, `smb`, `smb2`, `ntlm`, `http.authbasic`, `base64`, `mysql`, `tls` |
| **Detección** | [Detección de Amenazas](ciberseguridad/blue-team/deteccion-amenazas.md) | Registros de actividad (logs), Syslog (`PRI`), sniffers, honeypots y sumideros DNS. | `logs`, `registros`, `syslog`, `pri`, `facility`, `severity`, `sniffers`, `honeypot`, `sumidero dns`, `dns sinkhole`, `deteccion` |
| **Ciberinteligencia** | [Inteligencia de Amenazas](ciberseguridad/blue-team/inteligencia-amenazas.md) | APT, diferencia entre IoC e IoA, AIS (CISA) y comunidades de inteligencia. | `apt`, `amenaza persistente avanzada`, `ioc`, `ioa`, `indicator of compromise`, `indicator of attack`, `ais`, `cisa`, `mitre`, `first`, `sans`, `isc2`, `security news wire` |
| **Vulnerabilidades** | [Gestión de Vulnerabilidades](ciberseguridad/blue-team/gestion-vulnerabilidades.md) | CVE, CVSS, NVD y escáneres de vulnerabilidades (Nessus, Retina, GFI LanGuard, Core Impact). | `cve`, `cvss`, `nvd`, `mitre`, `first`, `nist`, `escaner`, `vulnerabilidades`, `nessus`, `retina`, `core impact`, `gfi languard`, `languard` |
| **Operaciones (SOC)** | [SOC — Elementos y Flujo de Alertas](ciberseguridad/blue-team/soc.md) | SIEM, IDS (Snort), IPS, EDR, SOAR, diagrama de red, fases de detección y comparativa con XDR. | `soc`, `siem`, `ids`, `ips`, `edr`, `soar`, `xdr`, `snort`, `port mirroring`, `alertas`, `falsos positivos` |

### 📜 Normativa y Marcos Regulatorios

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Gobernanza** | [Gobernanza y Políticas](ciberseguridad/normativa/gobernanza.md) | Gobernanza de datos, gobernanza de seguridad y políticas de ciberseguridad. | `gobernanza`, `gobernanza de datos`, `gobernanza de seguridad`, `politica`, `alcance`, `vision` |
| **Resumen** | [Índice de Marcos Regulatorios](ciberseguridad/normativa/marcos-regulatorios.md) | Tabla comparativa de ámbito, obligatoriedad y enfoque de todos los marcos normativos. | `normativa`, `comparativa`, `aapp`, `obligatoriedad`, `cumplimiento` |
| **Estándares** | [Familia ISO/IEC 27000 (27001 / 27002)](ciberseguridad/normativa/marcos/iso-27000.md) | ISO 27001/27002, SGSI, DIC/CIA, SoA, objetivos de control, cláusulas 4–10, PDCA y Anexo A. | `iso 27000`, `iso 27001`, `iso 27002`, `sgsi`, `dic`, `cia`, `soa`, `declaracion de aplicabilidad`, `objetivo de control`, `control`, `pdca`, `dafo`, `swot`, `en transito`, `en reposo`, `en proceso`, `riesgos`, `anexo a`, `soc` |
| **España** | [ENS — Esquema Nacional de Seguridad](ciberseguridad/normativa/marcos/ens.md) | RD 311/2022, ámbito AAPP, dimensiones DICAT, marcos `org`/`op`/`mp`, refuerzos e ITS. | `ens`, `rd 311/2022`, `aapp`, `dicat`, `autenticidad`, `trazabilidad`, `org`, `op`, `mp`, `refuerzos`, `its` |
| **Privacidad** | [RGPD, LOPDGDD y AEPD](ciberseguridad/normativa/marcos/rgpd.md) | Protección de datos personales, adaptación española, organismo regulador y derechos ARCO+. | `rgpd`, `gdpr`, `lopdgdd`, `aepd`, `datos personales`, `derechos digitales`, `arco`, `privacidad` |
| **Unión Europea** | [NIS 2](ciberseguridad/normativa/marcos/nis2.md) | Directiva UE 2022/2555 para infraestructuras críticas, entidades esenciales e importantes. | `nis 2`, `directiva 2022/2555`, `entidades esenciales`, `importantes`, `cadena de suministro`, `incidentes` |
| **Bastionado** | [CIS Controls y Benchmarks](ciberseguridad/normativa/marcos/cis.md) | Buenas prácticas técnicas (IG1/2/3 y clasificación v7) y guías de bastionado (Level 1 y 2). | `cis`, `cis controls`, `cis benchmarks`, `ig1`, `ig2`, `ig3`, `basicos`, `fundamentales`, `organizacionales`, `bastionado`, `hardening` |
| **EE.UU.** | [NIST](ciberseguridad/normativa/marcos/nist.md) | Organismos y marcos estadounidenses: CSF 2.0 (6 funciones), SP 800-53 y SP 800-171. | `nist`, `csf 2.0`, `govern`, `sp 800-53`, `sp 800-171`, `cui`, `riesgos` |
| **EE.UU.** | [FISMA](ciberseguridad/normativa/marcos/fisma.md) | Ley federal estadounidense de seguridad de la información para agencias y contratistas. | `fisma`, `federal`, `eeuu`, `nist`, `auditoria` |
| **Cloud** | [CSA y CCM](ciberseguridad/normativa/marcos/csa-ccm.md) | Alianza de Seguridad en la Nube y Matriz de Controles en la Nube (197 objetivos). | `csa`, `ccm`, `cloud controls matrix`, `nube`, `cloud`, `197 objetivos` |
| **Auditoría** | [SOC II](ciberseguridad/normativa/marcos/soc-ii.md) | Informe de auditoría emitido por un CPA según AICPA y criterios Trust Service Criteria (TSC). | `soc 2`, `soc ii`, `cpa`, `aicpa`, `tsc`, `auditoria`, `saas`, `proveedores` |

---

## 🌐 Web y Redes

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **HTTP & Seguridad** | [TLS / SSL y Seguridad en HTTP](web-y-redes/http/tls-ssl.md) | Cifrado, Handshake TLS/mTLS, certificados `.crt`/`.key`, firmas de CA y TLS Inspection. | `tls`, `ssl`, `https`, `mtls`, `handshake`, `ecdhe`, `pfs`, `.crt`, `.key`, `ca`, `firma digital`, `tls inspection`, `mitm` |
