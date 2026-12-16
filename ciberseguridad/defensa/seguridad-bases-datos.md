# 🗄️ Seguridad en Bases de Datos

Buenas prácticas enfocadas a mantener los datos consistentes, optimizar y asegurar las consultas a la base de datos y proteger la integridad de la información almacenada.

---

## 🧱 Diseño y Consultas Seguras

- **Normalización de la información en las BD:** estructurar correctamente las tablas y relaciones evita duplicidades innecesarias, inconsistencias y anomalías al insertar, modificar o borrar registros.
- ***Stored Procedures* (Procedimientos almacenados):** encapsular consultas frecuentes dentro de la propia base de datos **agiliza las peticiones de red** (en lugar de mandar múltiples consultas sueltas desde la aplicación, se llama a un procedimiento ya almacenado en el servidor BD). Además, cuando utilizan parámetros tipados correctamente, ayudan a reducir la superficie frente a [inyecciones SQL](../amenazas/vulnerabilidades-software.md).
- **Verificación de integridad:** para comprobar que registros críticos o exportaciones de la base de datos no han sido alterados, se aplican controles mediante [hashes, checksums o HMAC](../fundamentos/criptografia.md).
