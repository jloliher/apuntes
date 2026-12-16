# 🔏 Criptografía Básica: Hash, Checksum y HMAC

Conceptos criptográficos esenciales para garantizar que los datos **no han sido alterados** (integridad) y comprobar **quién los ha generado** (autenticidad).

---

## 🔍 Hash y Checksum (Control de Integridad)

El **control de integridad** sirve para comprobar que un archivo, descarga o mensaje **no ha sido modificado ni corrompido** por el camino, ya sea por un error de red o por un atacante.

- **Checksum:** comprobación ligera (como CRC32) pensada sobre todo para detectar **errores accidentales** de transmisión o almacenamiento.
- **Hash criptográfico** *(ej. SHA-256)*: genera una huella matemática única de tamaño fijo a partir de los datos. Si alguien cambia aunque sea una coma del archivo original, el hash resultante cambia por completo y se detecta la alteración al instante.

> ⚠️ **Limitación del hash simple:** cualquiera puede modificar un mensaje y volver a calcular su SHA-256. Por sí solo garantiza que *nada se ha corrompido*, pero **no prueba quién envió el mensaje**.

---

## 🔐 HMAC (*Hash-Based Message Authentication Code*)

El **HMAC** soluciona esa limitación combinando dos ingredientes:

$$\text{HMAC} = \text{Hash}(\text{Mensaje} + \text{Clave Secreta Compartida})$$

- Funciona igual que un hash, pero **utiliza una clave secreta que solo conocen el emisor y el receptor**.
- Si un atacante intercepta y modifica el mensaje, **no podrá generar un HMAC válido** porque no tiene la clave secreta.
- De esta forma, **HMAC garantiza dos cosas a la vez**:
  1. **Integridad:** el mensaje no ha sido alterado.
  2. **Autenticidad:** lo ha generado alguien que posee la clave secreta compartida.
