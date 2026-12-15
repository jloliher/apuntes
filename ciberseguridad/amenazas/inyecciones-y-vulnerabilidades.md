# 💉 Inyecciones y Vulnerabilidades de Software

Fallos habituales en aplicaciones web y software que permiten a un atacante alterar el flujo normal de ejecución, leer datos no autorizados o ejecutar código malicioso.

---

## 🧪 Ataques de Inyección

La idea detrás de cualquier **inyección** es siempre la misma: la aplicación confía en una entrada controlada por el usuario (un formulario, una URL, una cabecera...) y la mezcla directamente con código o consultas internas sin limpiarla ni validarla.

| Ataque | Nombre completo | Qué ocurre básicamente |
| :--- | :--- | :--- |
| **SQLi** | *SQL Injection* | El atacante introduce fragmentos de código **SQL** en un campo de entrada para manipular la consulta a la base de datos (saltarse un login, extraer tablas enteras o borrar datos). |
| **XSS** | *Cross-Site Scripting* | El atacante logra inyectar **JavaScript** (u otro código ejecutable en navegador) en una web para que se ejecute en el navegador de otros usuarios (robar cookies de sesión, redirigir o suplantar acciones). |
| **XMLi** | *XML Injection* | Se manipula la estructura de un documento **XML** enviando etiquetas maliciosas para alterar la lógica de la aplicación (muy relacionado con ataques como **XXE**). |
| **LDAPi** | *LDAP Injection* | Igual que el SQLi, pero dirigido a directorios **LDAP** (como Active Directory) para saltarse autenticaciones o enumerar usuarios y permisos. |
| **DLLi** | *DLL Injection* | Técnica en Windows donde un atacante fuerza a un proceso legítimo en ejecución a cargar una **librería `.dll` maliciosa**, ejecutando su código bajo el contexto y permisos de ese proceso fiable. |

> 💡 **Resumen rápido:** `SQLi` ataca a la **base de datos**, `XSS` al **navegador de la víctima**, `LDAPi` al **directorio de usuarios**, `XMLi` a **parsers XML**, y `DLLi` a **procesos de Windows**.

---

## 🧠 Desbordamiento de Búfer (*Buffer Overflow*)

Un **búfer** es un espacio fijo de memoria RAM reservado para guardar datos temporalmente (por ejemplo, una variable de 64 bytes para guardar un nombre).

El **desbordamiento de búfer** ocurre cuando un programa intenta meter **más datos de los que caben** en ese espacio sin comprobar el tamaño. Como resultado, los datos sobrantes "desbordan" y **sobrescriben zonas adyacentes de la memoria**.

Esto permite al atacante:
- **Acceder a la memoria de otras partes del programa o aplicaciones** y provocar fallos críticos (cuelgues / DoS).
- En casos graves, **sobrescribir direcciones de retorno** en la memoria para desviar la ejecución del programa hacia código malicioso propio.
