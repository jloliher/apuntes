# ⚖️ Gestión de Riesgos: Activo, Vulnerabilidad y Amenaza

Conceptos fundamentales utilizados para identificar qué protege una organización, qué fallos existen y cómo se calcula el nivel de riesgo.

---

## 🧩 Los Tres Conceptos Base

| Concepto | Qué es básicamente |
| :--- | :--- |
| **Activo** | Cualquier cosa de valor para la organización que deba protegerse (servidores, bases de datos, código, personas, reputación...). |
| **Vulnerabilidad** | Una **debilidad** o fallo en un sistema, configuración o diseño que puede ser explotado por un atacante. |
| **Amenaza** | Cualquier peligro o circunstancia potencial capaz de **aprovechar una vulnerabilidad** y causar daño a un activo (un atacante, un malware, un fallo eléctrico...). |

> 💡 **Relación rápida:** Una **amenaza** explota una **vulnerabilidad** de un **activo**, generando un **riesgo**.

---

## 📐 Fórmula Básica del Riesgo

En ciberseguridad, el nivel de riesgo se expresa de forma conceptual así:

$$\text{Riesgo} = \text{Probabilidad} \times \text{Impacto}$$

- **Probabilidad:** lo fácil o frecuente que es que una amenaza ocurra o explote una vulnerabilidad.
- **Impacto:** el daño económico, operativo, legal o reputacional que sufriría la organización si llegara a ocurrir.

> 💡 **Por qué importa:** Un fallo muy grave pero casi imposible de explotar puede tener menos prioridad que un fallo de impacto medio que ocurre todos los días. Este cálculo es la base de las matrices de riesgos usadas en marcos como [ISO 27001](../normativa/marcos/iso-27001.md) o el [ENS](../normativa/marcos/ens.md).
