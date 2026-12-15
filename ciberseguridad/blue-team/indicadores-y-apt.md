# 📡 APT, Indicadores (IoC vs IoA) e Inteligencia de Amenazas

Conceptos clave de **Blue Team** y ciberinteligencia orientados a detectar ataques sofisticados, identificar rastros de intrusión y compartir amenazas de forma temprana.

---

## 🕵️ APT — Amenaza Persistente Avanzada

Una **APT** (*Advanced Persistent Threat*) es un **ataque continuo, sigiloso y muy dirigido** donde un atacante (normalmente grupos con muchos recursos) logra entrar en una red y se queda dentro durante semanas o meses buscando **espiar, analizar la red y robar información sin ser detectado**.

- **Avanzada:** usa técnicas sofisticadas y a medida (a menudo evitando antivirus tradicionales).
- **Persistente:** su objetivo no es entrar y salir rápido, sino mantener el acceso oculto a largo plazo.
- **Amenaza:** suele ir detrás de objetivos concretos de alto valor (empresas, gobiernos, infraestructuras).

---

## 🔍 IoC vs IoA (No confundir)

Ambos sirven para detectar actividad maliciosa, pero miran **momentos distintos** del ataque:

| Concepto | Significado | En qué se fija | Qué te dice básicamente |
| :--- | :--- | :--- | :--- |
| **IoC** | *Indicator of Compromise* (**Indicador de Compromiso**) | **Evidencias o rastros** concretos (hashes de archivos maliciosos, IPs de [C2](wireshark.md), dominios sospechosos, firmas no identificadas) | *"Algo malicioso ya ha pasado o está presente aquí"* (enfoque forense / reactivo) |
| **IoA** | *Indicator of Attack* (**Indicador de Ataque**) | **Comportamientos y secuencias de acciones** en tiempo real (un Word ejecutando PowerShell, movimiento lateral con [PsExec](wireshark.md)) | *"Alguien está intentando atacar ahora mismo"* (enfoque proactivo / conductual) |

> ⚠️ **Aclaración:** Aunque a veces se llame informalmente "indicador de riesgo" al **IoC**, su nombre exacto es **Indicador de Compromiso** (*Indicator of Compromise*): indica que un sistema ya muestra señales de haber sido comprometido, no solo un riesgo potencial.

---

## 🤝 AIS — *Automated Indicator Sharing*

**AIS** (*Automated Indicator Sharing*) es una iniciativa/capacidad gratuita de la **CISA** (*Cybersecurity and Infrastructure Security Agency*, EE.UU.) que permite a organizaciones públicas y privadas **intercambiar IoCs en tiempo real y de forma automatizada** (habitualmente mediante estándares como STIX/TAXII).

La idea es sencilla: si una empresa detecta y bloquea hoy un ataque con ciertos **IoCs**, puede compartirlos automáticamente vía AIS para que el resto de organizaciones conectadas se protejan al instante antes de sufrir el mismo ataque.
