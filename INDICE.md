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
| **Riesgos y Dominios** | [Cálculo de Riesgo y Dominios](ciberseguridad/fundamentos/dominios-y-riesgo.md) | Fórmula básica de riesgo y dominios de amenaza, usuarios, aplicación y nube. | `riesgo`, `probabilidad`, `impacto`, `dominio`, `amenaza`, `usuarios`, `aplicacion`, `sistemas criticos`, `nube privada`, `nube publica` |

### ⚔️ Amenazas y Vulnerabilidades

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Malware** | [Tipos de Malware](ciberseguridad/amenazas/malware.md) | Virus, gusanos, troyanos, bomba lógica, keyloggers y grayware. | `malware`, `virus`, `gusano`, `worm`, `troyano`, `trojan`, `bomba logica`, `logic bomb`, `keylogger`, `grayware`, `trackeo`, `pup` |
| **Red y Wi-Fi** | [Ataques de Red, Spoofing y Wi-Fi](ciberseguridad/amenazas/ataques-de-red.md) | DoS/DDoS, ICMP flood, ARP vs MAC spoofing, MitM/MitMo, EMI/RFI y WEP/WPA/WPA2/WPA3. | `dos`, `ddos`, `botnet`, `icmp`, `arp spoofing`, `mac spoofing`, `mitm`, `mitmo`, `emi`, `rfi`, `wep`, `wpa`, `wpa2`, `wpa3` |
| **Software y Web** | [Inyecciones y Buffer Overflow](ciberseguridad/amenazas/inyecciones-y-vulnerabilidades.md) | Ataques SQLi, XSS, XMLi, LDAPi, DLLi y desbordamiento de búfer. | `sqli`, `xss`, `xmli`, `ldapi`, `dlli`, `inyeccion`, `desbordamiento de bufer`, `buffer overflow`, `memoria` |
| **Factor Humano** | [Ingeniería Social](ciberseguridad/amenazas/ingenieria-social.md) | Vishing, SMiShing, quid pro quo, pretexto, fraude de identidad, shoulder surfing y tailgating. | `ingenieria social`, `vishing`, `smishing`, `phishing`, `quid pro quo`, `pretexto`, `pretexting`, `fraude de identidad`, `impersonation`, `shoulder surfing`, `tailgating` |

### 🛡️ Blue Team

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Análisis de Red** | [Wireshark para Blue Team](ciberseguridad/blue-team/wireshark.md) | Estadísticas, filtros de análisis por protocolo y detección de amenazas en capturas `.pcap`. | `wireshark`, `pcap`, `conversations`, `syn`, `ack`, `rst`, `escaneo`, `c2`, `xxe`, `psexec`, `smb`, `smb2`, `ntlm`, `http.authbasic`, `base64`, `mysql`, `tls` |
| **Inteligencia y Detección** | [APT, IoC vs IoA y AIS](ciberseguridad/blue-team/indicadores-y-apt.md) | Amenazas persistentes avanzadas, diferencia entre IoC e IoA e intercambio automatizado AIS. | `apt`, `amenaza persistente avanzada`, `ioc`, `ioa`, `indicator of compromise`, `indicator of attack`, `ais`, `cisa` |

### 📜 Normativa y Marcos Regulatorios

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Resumen** | [Índice de Marcos Regulatorios](ciberseguridad/normativa/marcos-regulatorios.md) | Tabla comparativa de ámbito, obligatoriedad y enfoque de todos los marcos normativos. | `normativa`, `comparativa`, `aapp`, `obligatoriedad`, `cumplimiento` |
| **Estándares** | [ISO/IEC 27001 y SGSI](ciberseguridad/normativa/marcos/iso-27001.md) | Norma internacional, SGSI, tríada DIC, cláusulas 4–10, ciclo PDCA y Anexo A. | `iso 27001`, `sgsi`, `dic`, `pdca`, `dafo`, `swot`, `riesgos`, `anexo a`, `soc` |
| **España** | [ENS — Esquema Nacional de Seguridad](ciberseguridad/normativa/marcos/ens.md) | RD 311/2022, ámbito AAPP, dimensiones DICAT, marcos `org`/`op`/`mp`, refuerzos e ITS. | `ens`, `rd 311/2022`, `aapp`, `dicat`, `autenticidad`, `trazabilidad`, `org`, `op`, `mp`, `refuerzos`, `its` |
| **Privacidad** | [RGPD, LOPDGDD y AEPD](ciberseguridad/normativa/marcos/rgpd.md) | Protección de datos personales, adaptación española, organismo regulador y derechos ARCO+. | `rgpd`, `gdpr`, `lopdgdd`, `aepd`, `datos personales`, `derechos digitales`, `arco`, `privacidad` |
| **Unión Europea** | [NIS 2](ciberseguridad/normativa/marcos/nis2.md) | Directiva UE 2022/2555 para infraestructuras críticas, entidades esenciales e importantes. | `nis 2`, `directiva 2022/2555`, `entidades esenciales`, `importantes`, `cadena de suministro`, `incidentes` |
| **Bastionado** | [CIS Controls y Benchmarks](ciberseguridad/normativa/marcos/cis.md) | Buenas prácticas técnicas (IG1, IG2, IG3) y guías de bastionado por tecnología (Level 1 y 2). | `cis`, `cis controls`, `cis benchmarks`, `ig1`, `ig2`, `ig3`, `bastionado`, `hardening` |
| **EE.UU.** | [NIST](ciberseguridad/normativa/marcos/nist.md) | Organismos y marcos estadounidenses: CSF 2.0 (6 funciones), SP 800-53 y SP 800-171. | `nist`, `csf 2.0`, `govern`, `sp 800-53`, `sp 800-171`, `cui`, `riesgos` |
| **Auditoría** | [SOC II](ciberseguridad/normativa/marcos/soc-ii.md) | Informe de auditoría emitido por un CPA según AICPA y criterios Trust Service Criteria (TSC). | `soc 2`, `soc ii`, `cpa`, `aicpa`, `tsc`, `auditoria`, `saas`, `proveedores` |

---

## 🌐 Web y Redes

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **HTTP & Seguridad** | [TLS / SSL y Seguridad en HTTP](web-y-redes/http/tls-ssl.md) | Cifrado, Handshake TLS/mTLS, certificados `.crt`/`.key`, firmas de CA y TLS Inspection. | `tls`, `ssl`, `https`, `mtls`, `handshake`, `ecdhe`, `pfs`, `.crt`, `.key`, `ca`, `firma digital`, `tls inspection`, `mitm` |
