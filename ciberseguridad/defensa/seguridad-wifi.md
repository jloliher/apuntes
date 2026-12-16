# 📶 Seguridad en Redes Wi-Fi

Medidas prácticas para proteger redes inalámbricas, centradas en qué estándares usar, cuáles desactivar y cómo autenticar usuarios de forma segura en entornos profesionales.

---

## ✅ Qué Usar y Qué Evitar

Para ver el detalle de cada protocolo y su evolución histórica, consulta [ataques-de-red.md](../amenazas/ataques-de-red.md). A nivel de **medida defensiva**:

- **Evitar `WEP`:** está completamente roto y se puede vulnerar en minutos.
- **Desactivar `WPS`** (*Wi-Fi Protected Setup*): el mecanismo de conexión por PIN facilita ataques de fuerza bruta para sacar la clave Wi-Fi.
- **Usar `WPA2` o preferiblemente `WPA3`:** son los estándares actuales que garantizan cifrado robusto.

---

## 🪪 Cómo Funciona Básicamente EAP (*Extensible Authentication Protocol*)

En una red doméstica todo el mundo usa la misma contraseña Wi-Fi compartida, pero en una empresa eso no escala: si un empleado se va o se filtra la clave, habría que cambiarla en todos los equipos.

**EAP** soluciona esto actuando como un **marco de autenticación extensible** (usado habitualmente junto al estándar **802.1X**) que verifica la identidad individual de cada usuario o dispositivo antes de dejarlo acceder a la red:

```mermaid
flowchart LR
    C["💻 Usuario / Dispositivo"] -->|"1. Pide acceso Wi-Fi"| AP["📡 Punto de Acceso"]
    AP -->|"2. Reenvía credenciales / certificado"| R["🏛️ Servidor de Autenticación\n(ej. RADIUS)"]
    R -->|"3. Verifica identidad"| AP
    AP -->|"4. Abre el acceso a la red"| C
```

1. Cuando te conectas a la Wi-Fi, el punto de acceso bloquea tu tráfico excepto el diálogo de autenticación.
2. **EAP** define el "canal" para negociar cómo identificarte (usuario y contraseña personales, token o **certificados digitales**).
3. El punto de acceso reenvía la petición a un servidor central (normalmente **RADIUS**), que comprueba si eres quien dices ser y autoriza o rechaza la conexión.

### Mutual Authentication (Autenticación Mutua)
Con variantes como **EAP-TLS**, la comprobación funciona en **ambos sentidos** (igual que en [mTLS](../../web-y-redes/http/tls-ssl.md)):
- El **servidor** verifica el certificado del dispositivo del usuario.
- El **dispositivo** verifica el certificado del servidor antes de enviar nada, evitando conectarse por error a un punto de acceso falso montado por un atacante.
