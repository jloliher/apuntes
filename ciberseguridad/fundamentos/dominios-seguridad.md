# 🗺️ Dominios de Seguridad e Infraestructura

En la arquitectura y gestión de un sistema de información, el entorno suele dividirse en **dominios** para delimitar responsabilidades, controles y posibles puntos de entrada para un atacante.

---

## 📋 Principales Dominios

| Dominio | Qué engloba básicamente |
| :--- | :--- |
| **Dominio de amenaza** | Área de control, autoridad o protección que los atacantes pueden aprovechar o explotar para ganar acceso al sistema (ej. dispositivos sin parchear, redes mal segmentadas). |
| **Dominio de usuarios** | Todas las **personas** con acceso al Sistema de Información (empleados, administradores, proveedores...), junto con sus cuentas, contraseñas y permisos. Suele ser el eslabón más atacado vía [ingeniería social](../amenazas/ingenieria-social.md). |
| **Dominio de aplicación** *(o Sistemas/Aplicaciones)* | Incluye las **aplicaciones, bases de datos y los sistemas o servidores críticos** que procesan y almacenan la información de la organización. |
| **Dominio de nube** *(Cloud)* | Servidores, recursos o infraestructura alojados externamente y disponibles para los miembros a través de Internet. |

---

## ☁️ Tipos de Nube en el Dominio de Nube

```mermaid
flowchart TD
    N["☁️ Dominio de Nube"] --> PR["🔒 Nube Privada<br/>(Exclusiva para la organización)"]
    N --> PU["🌐 Nube Pública<br/>(Infraestructura compartida / accesible bajo demanda por Internet)"]
```

- **Nube privada:** infraestructura dedicada exclusivamente a una sola organización (ya sea alojada en su propio CPD o gestionada por un tercero en exclusiva). Ofrece mayor control y aislamiento.
- **Nube pública:** servicios e infraestructura ofrecidos por proveedores externos (AWS, Azure, GCP...) a través de Internet y compartidos de forma aislada entre múltiples clientes.
