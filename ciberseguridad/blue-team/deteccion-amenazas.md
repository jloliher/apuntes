# 👁️ Detección de Amenazas, Registros y Trampas

Medidas orientadas a ganar visibilidad sobre lo que ocurre dentro de la red y detectar a tiempo la presencia de atacantes o tráfico malicioso.

---

## 📜 Registros y Análisis de Tráfico

- **Generar archivos de registro (*logs*) de toda actividad:** si no registras lo que pasa (inicios de sesión, accesos a bases de datos, errores, tráfico), cuando ocurra un incidente estarás a ciegas para investigar qué ocurrió ni desde dónde entró el atacante.
- **Usar *sniffers*:** herramientas como [Wireshark](wireshark.md) permiten capturar e inspeccionar los paquetes reales que circulan por la red para detectar anomalías, tráfico en texto plano o comunicaciones sospechosas.

### Syslog y el valor `PRI` (*Priority*)

**Syslog** es el protocolo estándar con el que routers, firewalls y servidores Linux envían sus logs a un servidor central o a un [SIEM](soc.md). Si miras un mensaje Syslog en crudo, verás que casi siempre empieza con un número entre `< >`, por ejemplo `<34>`. Ese número es el **`PRI`**.

Lo curioso del **`PRI`** es que **en un solo número empaqueta dos datos clave**:
1. **Facility (`0–23`):** **quién** genera el log (ej. `0` = kernel, `4` = autenticación/seguridad, `16–23` = aplicaciones personalizadas).
2. **Severity (`0–7`):** **qué tan grave** es el evento (desde `0` *Emergency* —el sistema se ha caído— hasta `7` *Debug*).

Se calcula con una fórmula muy simple:

$$\text{PRI} = (\text{Facility} \times 8) + \text{Severity}$$

*(Se multiplica por `8` porque la gravedad va de `0` a `7`, es decir, 8 posibles niveles).*

> 💡 **Ejemplo práctico:** si llega un log que empieza por **`<34>`**:
> - `34 ÷ 8 = 4` (cociente → **Facility 4**: seguridad / autenticación).
> - Resto = `2` (**Severity 2**: *Critical*).
>
> Con mirar solo `<34>`, un SIEM ya sabe automáticamente que es un **evento crítico de seguridad** y puede disparar una alerta o priorizarlo sin ni siquiera analizar el texto completo.

---

## 🍯 Honeypots (Sistemas Trampa)

Un **honeypot** es un sistema, servicio o cuenta **trampa** colocado a propósito dentro de la red con aspecto apetecible (por ejemplo, un supuesto servidor con un puerto abierto o credenciales falsas).

- Ningún usuario legítimo debería tocarlo nunca, así que **cualquier interacción con el honeypot delata de inmediato** que hay alguien husmeando en la red.
- Permite **detectar intrusiones tempranas** y estudiar las técnicas del atacante sin poner en riesgo sistemas reales.

---

## 🕳️ Sumideros DNS (*DNS Sinkholes*)

Un **sumidero DNS** es una técnica defensiva que intercepta las peticiones DNS hacia dominios maliciosos conocidos (por ejemplo, servidores [C2](wireshark.md) usados por malware) y responde con una dirección IP falsa o controlada por el equipo de seguridad.

¿Qué consigue esto?
1. **Corta la comunicación** del malware con su servidor externo.
2. **Permite identificar rápidamente** qué equipo de la red interna está infectado al ver quién intentó resolver ese dominio malicioso.
