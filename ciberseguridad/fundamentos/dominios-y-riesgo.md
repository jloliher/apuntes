# 📐 Fundamentos: Cálculo de Riesgo y Dominios de Seguridad

Conceptos base utilizados en gestión de riesgos y arquitectura de seguridad para clasificar qué hay que proteger y dónde pueden surgir problemas.

---

## ⚖️ Fórmula Básica del Riesgo

En ciberseguridad (y gestión de riesgos en general), el nivel de riesgo se calcula de forma conceptual así:

$$\text{Riesgo} = \text{Probabilidad} \times \text{Impacto}$$

- **Probabilidad:** lo fácil o frecuente que es que una amenaza ocurra o explote una vulnerabilidad.
- **Impacto:** el daño económico, operativo, legal o reputacional que sufriría la organización si eso llegara a ocurrir.

> 💡 **Por qué importa:** Un fallo muy grave pero casi imposible de explotar puede tener menos prioridad que un fallo de impacto medio que ocurre todos los días. Este cálculo es la base de las matrices de riesgos usadas en marcos como [ISO 27001](../normativa/marcos/iso-27001.md) o el [ENS](../normativa/marcos/ens.md).

---

## 🗺️ Dominios de Seguridad e Infraestructura

En la gestión de una red o sistema de información, los entornos suelen dividirse en **dominios** para delimitar responsabilidades, controles y posibles puntos de entrada:

| Dominio | Qué engloba básicamente |
| :--- | :--- |
| **Dominio de amenaza** | Área de control, autoridad o protección que los atacantes pueden aprovechar o explotar para ganar acceso al sistema (ej. dispositivos sin parchear, redes mal segmentadas). |
| **Dominio de usuarios** | Todas las **personas** con acceso al Sistema de Información (empleados, administradores, proveedores...), junto con sus cuentas, contraseñas y permisos. Suele ser el eslabón más atacado vía [ingeniería social](../amenazas/ingenieria-social.md). |
| **Dominio de aplicación** *(o Sistemas/Aplicaciones)* | Incluye las **aplicaciones, bases de datos y los sistemas o servidores críticos** que procesan y almacenan la información de la organización. |
| **Dominio de nube** *(Cloud)* | Servidores, recursos o infraestructura alojados externamente y disponibles para los miembros a través de Internet. |

### Tipos de Nube en el Dominio de Nube

```mermaid
flowchart TD
    N["☁️ Dominio de Nube"] --> PR["🔒 Nube Privada<br/>(Exclusiva para la organización)"]
    N --> PU["🌐 Nube Pública<br/>(Infraestructura compartida / accesible bajo demanda por Internet)"]
```

- **Nube privada:** infraestructura dedicada exclusivamente a una sola organización (ya sea alojada en su propio CPD o gestionada por un tercero en exclusiva). Ofrece mayor control y aislamiento.
- **Nube pública:** servicios e infraestructura ofrecidos por proveedores externos (AWS, Azure, GCP...) a través de Internet y compartidos de forma aislada entre múltiples clientes.
