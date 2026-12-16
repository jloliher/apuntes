# 🛰️ SOC — Elementos y Flujo de Alertas

Un **SOC** (*Security Operations Center*) es el centro neurálgico encargado de **monitorizar, detectar, analizar y responder** a los incidentes de seguridad de una organización de forma continua.

---

## 🧩 Elementos Principales de un SOC

| Elemento | Qué hace básicamente |
| :--- | :--- |
| **SIEM** | El "cerebro" centralizador: **recoge y centraliza alertas y logs** de toda la red (firewalls, servidores, IDS, EDR...) y correlaciona eventos para generar sus propias alertas. |
| **IDS** | Escucha una copia del tráfico de red (usando *port mirroring*). Si detecta patrones maliciosos **genera una alerta para el SIEM, pero NUNCA actúa** (solo notifica). Ejemplo clásico: **Snort**. |
| **IPS** | Hace el mismo análisis que un IDS, pero colocado **en medio de la comunicación** (sin depender de *port mirroring*). Gracias a eso, **tiene potestad para bloquear el tráfico** malicioso al instante. |
| **EDR** | Es el equivalente a un IPS, pero instalado dentro de cada **endpoint** (ordenadores finales, portátiles, servidores). Vigila procesos, archivos y memoria en el propio equipo y puede aislarlo si detecta un ataque. |
| **SOAR** | Por sí solo **no analiza tráfico ni bloquea nada**. Recibe información del resto (normalmente alertas del **SIEM**) y ejecuta **pasos automatizados** (playbooks): consultar una IP en bases de datos de reputación, avisar al equipo por mensajería (ej. Slack/WhatsApp) o, en casos evidentes, ordenar al **IPS** o al **EDR** que bloqueen ese tráfico al momento. |

> 💡 **Matiz sobre el SOAR:** automatiza tareas de respuesta, pero **no actúa de forma proactiva, sino reactiva** (reacciona cuando ya ha saltado una alerta previa).

---

## 🗺️ Esquema de Red en un SOC

Así se conectan habitualmente estos componentes dentro de la red:

```mermaid
flowchart TD
    NET(["🌐 Internet"]) --> FW["🧱 Router / Firewall"]
    FW --> IPS["🛡️ IPS (en línea / en medio)"]
    IPS --> SW["🔀 Switch Central"]

    SW -->|"Tráfico normal"| PC["💻 PC / Servidor + EDR"]
    SW -.->|"Copia de tráfico<br/>(Port Mirroring)"| IDS["👁️ IDS (opcional, ej. Snort)"]
    SW -->|"Logs y eventos"| SIEM["🧠 SIEM"]
    IDS -->|"Alertas"| SIEM
    PC -->|"Alertas endpoint"| SIEM
    SIEM -->|"Alertas para automatizar"| SOAR["⚙️ SOAR"]
    SOAR -.->|"Ordena bloquear<br/>si procede"| SW
```

---

## 🔄 Fases para Generar y Tratar Alertas

Cuando ocurre un posible ataque, el flujo sigue normalmente **tres fases**:

1. **Recopilación de información:** las herramientas recogen datos en crudo desde dos frentes:
   - **En red:** *sniffers* (como [Wireshark](wireshark.md)), logs de red e **IDS** (ver [detección de amenazas](deteccion-amenazas.md)).
   - **En dispositivos (endpoints):** agentes **EDR**, logs del sistema operativo, etc.
2. **Detección:** **IDS**, **EDR** o el propio **SIEM** buscan patrones maliciosos o sospechosos apoyándose en [IoCs e IoAs](inteligencia-amenazas.md). Según la gravedad, se genera una alerta (centralizada en el **SIEM**) o se bloquea directamente si actúa un IPS/EDR.
3. **Análisis y respuesta:** los **analistas del SOC** revisan las alertas en el SIEM para comprobar si son **falsos positivos** o amenazas reales, y deciden la respuesta adecuada (apoyándose en automatizaciones del **SOAR** cuando corresponde).

> 📝 **Por qué nacieron IPS y SOAR:** los **IDS** solo miraban y avisaban; no podían frenar nada por sí solos. Para poder actuar al instante ante una amenaza en red surgieron los **IPS** (bloqueo directo en línea) y el **SOAR** (orquestación automática de respuesta conectando SIEM, EDR e IPS).
