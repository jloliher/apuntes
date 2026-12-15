# 📚 Repositorio de Apuntes de Tecnología

¡Bienvenido/a a mi repositorio personal de apuntes y notas sobre tecnología, sistemas, redes y ciberseguridad!

La idea detrás de este repositorio es ir al grano y explicar cada concepto de la forma más clara, visual y sencilla de entender posible, sin renunciar al rigor técnico. Si sientes curiosidad por alguno de estos temas, siéntete libre de curiosear y consultar lo que necesites a tu ritmo. Además, si echas en falta algún tema o te gustaría ver algún concepto explicado por aquí, **cualquier sugerencia es bienvenida** (puedes proponerla abriendo un *issue*).

> 🔍 **¿Buscas un tema concreto?** Consulta el **[Índice completo de apuntes](INDICE.md)** y usa `Ctrl + F` para localizar cualquier concepto, protocolo o herramienta al instante (ej. `tls`, `wireshark`, `cgroups`, `ens`).

---

## 🎯 Público Objetivo y Nivel

> ⚠️ **Aviso previo:** Estos apuntes están orientados a personas que ya cuentan con una **base mínima en informática, redes y desarrollo/sistemas** (por ejemplo, nociones básicas de HTML, HTTP, redes IP o Linux). Si no se dispone de esa base previa, algunos temas como HTTPS/TLS o el análisis de tráfico pueden resultar difíciles de seguir.

---

## 🗂️ Estructura del Repositorio

El repositorio se organiza por **dominios tecnológicos** y subtemas específicos, con una carpeta `assets/` en espejo para guardar diagramas o imágenes asociadas a cada tema. Ejemplo orientativo de la organización:

```text
apuntes/
├── assets/                     # Imágenes y diagramas (estructura espejo)
│   ├── linux/
│   └── web-y-redes/
│       └── http/
├── linux/                      # Dominio principal
│   └── procesos/               # Subtema
│       └── cgroups.md          # Apunte en kebab-case
├── web-y-redes/
│   └── http/
│       └── tls-ssl.md
├── ...                         # Resto de dominios (ciberseguridad/, etc.)
├── INDICE.md                   # Listado completo y buscable de apuntes
└── README.md
```

---

## 🧭 Dominios Principales

| Dominio | Contenido principal | Acceso rápido |
| :--- | :--- | :--- |
| 🐧 **Linux** | Kernel, namespaces, contenedores y gestión de procesos (`cgroups`). | [Ver en el índice](INDICE.md) |
| 🔒 **Ciberseguridad** | Fundamentos, amenazas (malware, red, inyecciones, ingeniería social), Blue Team y marcos normativos. | [Ver en el índice](INDICE.md) |
| 🌐 **Web y Redes** | Protocolos web, cifrado y seguridad en comunicaciones (TLS / SSL, HTTPS). | [Ver en el índice](INDICE.md) |

---

## 📝 Convenciones de Estilo

- **Formato:** Todo el contenido está escrito en Markdown estándar.
- **Diagramas:** Se utilizan diagramas de [Mermaid.js](https://mermaid.js.org/) para explicaciones visuales interactivas (Handshakes, arquitecturas, flujos).
- **Nomenclatura:** Archivos y carpetas nombrados en `kebab-case` (`tls-ssl.md`, `marcos-regulatorios.md`).
