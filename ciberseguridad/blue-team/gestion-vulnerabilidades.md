# 🔎 Gestión de Vulnerabilidades (CVE, CVSS, NVD y Escáneres)

Para detectar, nombrar y priorizar fallos de seguridad sin volverse loco con cada aviso que sale en Internet, el sector se apoya en tres estándares básicos y en herramientas de escaneo automatizado.

---

## 🏷️ CVE, CVSS y NVD (¿En qué se diferencian?)

Aunque siempre van de la mano, cada sigla cumple un papel distinto:

```mermaid
flowchart LR
    M["MITRE<br/>Asigna identificador"] --> CVE["CVE<br/>(Nombre único del fallo)"]
    CVE --> NVD["NVD (NIST)<br/>Base de datos pública"]
    F["FIRST<br/>Define escala de gravedad"] --> CVSS["CVSS<br/>(Puntuación 0 – 10)"]
    CVSS --> NVD
```

| Sigla | Nombre completo | Qué es básicamente | Gestionado por |
| :--- | :--- | :--- | :--- |
| **CVE** | *Common Vulnerabilities and Exposures* | El **"DNI" único** de cada vulnerabilidad conocida (ej. `CVE-2021-44228`), para que todo el mundo hable del mismo fallo sin confusiones. | **MITRE** |
| **CVSS** | *Common Vulnerability Scoring System* | Un sistema de **puntuación de 0 a 10** para medir lo **grave** que es una vulnerabilidad (Baja, Media, Alta, Crítica). | **FIRST** |
| **NVD** | *National Vulnerability Database* | La gran **base de datos pública** del gobierno de EE.UU. que recopila los CVEs y los enriquece con su puntuación CVSS, referencias y detalles técnicos. | **NIST** |

---

## 🛠️ Escáneres de Vulnerabilidades

Son herramientas que analizan equipos, servidores o redes buscando versiones desactualizadas, fallos de configuración y **CVEs conocidos**, generando un informe priorizado para parchear antes de que lo aproveche un atacante.

Ejemplos habituales:
- **Nessus:** uno de los escáneres de vulnerabilidades más conocidos y usados en entornos corporativos y auditorías.
- **Retina:** escáner de vulnerabilidades orientado a la gestión y evaluación de riesgos en red (BeyondTrust).
- **GFI LanGuard:** herramienta centrada en auditoría de red, detección de vulnerabilidades y gestión de parches en Windows, macOS y Linux.
- **Core Impact:** más allá de escanear, es una herramienta de **pentesting / explotación automatizada** que permite comprobar si una vulnerabilidad es realmente explotable en un entorno controlado.
