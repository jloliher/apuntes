# 👁️ Detección de Amenazas, Registros y Trampas

Medidas orientadas a ganar visibilidad sobre lo que ocurre dentro de la red y detectar a tiempo la presencia de atacantes o tráfico malicioso.

---

## 📜 Registros y Análisis de Tráfico

- **Generar archivos de registro (*logs*) de toda actividad:** si no registras lo que pasa (inicios de sesión, accesos a bases de datos, errores, tráfico), cuando ocurra un incidente estarás a ciegas para investigar qué ocurrió ni desde dónde entró el atacante.
- **Usar *sniffers*:** herramientas como [Wireshark](wireshark.md) permiten capturar e inspeccionar los paquetes reales que circulan por la red para detectar anomalías, tráfico en texto plano o comunicaciones sospechosas.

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
