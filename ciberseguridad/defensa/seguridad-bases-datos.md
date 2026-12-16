# 🗄️ Seguridad en Bases de Datos e Integridad

Buenas prácticas enfocadas a mantener los datos consistentes, optimizar y asegurar las consultas a la base de datos y detectar cualquier manipulación no autorizada.

---

## 🧱 Diseño y Consultas Seguras

- **Normalización de la información en las BD:** estructurar correctamente las tablas y relaciones evita duplicidades innecesarias, inconsistencias y anomalías al insertar, modificar o borrar registros.
- ***Stored Procedures* (Procedimientos almacenados):** encapsular consultas frecuentes dentro de la propia base de datos **agiliza las peticiones de red** (en lugar de mandar múltiples consultas sueltas desde la aplicación, se llama a un procedimiento ya almacenado en el servidor BD). Además, cuando utilizan parámetros tipados correctamente, ayudan a reducir la superficie frente a [inyecciones SQL](../amenazas/vulnerabilidades-software.md).

---

## 🔍 Control de Integridad (*Hashes* y *Checksums*)

El **control de integridad** permite verificar que un archivo, descarga o conjunto de datos **no ha sido alterado ni corrompido**, ya sea por un fallo técnico o por la mano de un atacante.

- Se calcula una huella matemática (**hash**, como SHA-256, o un **checksum**) del contenido original.
- Si alguien modifica aunque sea un solo carácter del archivo o registro, el hash resultante cambia por completo y la comprobación detecta la alteración al instante.
