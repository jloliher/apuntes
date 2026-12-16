# 💻 Seguridad en Aplicaciones y Desarrollo

Buenas prácticas orientadas a proteger aplicaciones web y software a lo largo de su ciclo de vida frente a accesos indebidos, fallos de entrada y dependencias inseguras.

---

## 🐝 OWASP (*Open Web Application Security Project*)

**OWASP** es una **organización sin ánimo de lucro** de referencia mundial dedicada a mejorar la seguridad del software.

- **OWASP Top 10:** su listado más conocido, que recoge los **10 problemas de seguridad web más críticos y frecuentes** que afectan a las empresas (se actualiza aproximadamente cada 3 años).
- **OWASP Community Pages (y Cheat Sheets):** documentación abierta mantenida por la comunidad con guías prácticas, listas de verificación y recomendaciones para desarrolladores.

---

## 🛡️ Control de Amenazas en Aplicaciones

Para proteger una aplicación en producción conviene vigilar estos cinco puntos básicos:

| Medida | Qué aporta básicamente |
| :--- | :--- |
| **Controlar el acceso no autorizado** | Verificar autenticación y permisos en cada petición desde el servidor (nunca confiar solo en validaciones visuales del cliente). |
| **Tiempo de inactividad** *(Session Timeout)* | Cerrar automáticamente la sesión tras un periodo sin actividad para evitar que terceros usen sesiones abiertas en equipos desatendidos. |
| **Actualizar periódica y manualmente** | Mantener al día frameworks, librerías y servidores. Combinar actualizaciones periódicas con **parches manuales urgentes** ante vulnerabilidades críticas (probando antes en entornos críticos para evitar caídas). |
| **2FA / MFA** | Exigir un segundo factor de autenticación además de la contraseña para frenar accesos con credenciales robadas. |
| **Backups** | Contar con copias de seguridad probadas para recuperar datos y servicio ante borrados, fallos o ransomware. |

---

## 🧪 Validación de Entradas, Dependencias y Ofuscación

- **Validar siempre las entradas del usuario:** nunca confiar en los datos que llegan desde formularios, URLs o APIs (fundamental para evitar ataques como [SQLi o XSS](../amenazas/vulnerabilidades-software.md)).
  - Cuando un dato tiene **reglas matemáticas verificables** —como la **letra de control del DNI** o el **dígito verificador de un ISBN**—, conviene aplicar esa comprobación matemática para filtrar entradas inválidas o manipuladas antes de procesarlas.
- **Cuidado con los SDKs y la reutilización de código:** integrar librerías externas o reutilizar código agiliza el desarrollo, pero también importa sus vulnerabilidades o posibles comportamientos ocultos. Usar solo fuentes oficiales y revisar versiones.
- **Camuflar el software (*Ofuscación*):** dificultar la lectura del código distribuido al cliente (apps móviles, escritorio o frontend) para frenar la **ingeniería inversa**. *(Nota: es una capa extra de dificultad, pero nunca debe usarse para esconder contraseñas o claves privadas en el cliente).*
