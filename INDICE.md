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

### 🛡️ Blue Team

| Tema | Apunte | Descripción | Palabras clave |
| :--- | :--- | :--- | :--- |
| **Análisis de Red** | [Wireshark para Blue Team](ciberseguridad/blue-team/wireshark.md) | Estadísticas, filtros de análisis por protocolo y detección de amenazas en capturas `.pcap`. | `wireshark`, `pcap`, `conversations`, `syn`, `ack`, `rst`, `escaneo`, `c2`, `xxe`, `psexec`, `smb`, `smb2`, `ntlm`, `http.authbasic`, `base64`, `mysql`, `tls` |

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
