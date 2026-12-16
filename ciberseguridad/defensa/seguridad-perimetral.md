# 🛡️ Seguridad Perimetral y Estrategias de Defensa

Principios arquitectónicos y controles de red pensados para dificultar el avance de un atacante, aislar zonas sensibles y frenar intrusiones antes de que alcancen los activos internos.

---

## 🧠 Estrategias Clave de Defensa

| Estrategia | En qué consiste básicamente |
| :--- | :--- |
| **Protección por capas** *(Defensa en profundidad)* | Poner varias barreras seguidas. Si un atacante logra saltarse una (por ejemplo, el firewall), todavía tendrá que lidiar con otras detrás (segmentación, autenticación, antivirus/EDR...). |
| **Principio de mínimo privilegio** | Dar a cada usuario, proceso o servicio **solo los permisos mínimos imprescindibles** para hacer su trabajo, ni uno más. |
| **Protecciones variadas** *(Diversidad)* | Evitar que todas las barreras sean idénticas o del mismo fabricante/tecnología: si encuentran un fallo en una capa, que no les sirva automáticamente para saltar las demás. |
| **Ocultar información innecesaria** | No ir regalando pistas sobre qué sistema operativo, servidor web o versión exacta de software usas (banners, cabeceras HTTP...). *Nota: ayuda a reducir el ruido de escaneos, pero nunca sustituye a parchear.* |
| **Sencilla por dentro, compleja por fuera** | Mantener la arquitectura interna limpia, ordenada y fácil de administrar (menos errores humanos y menor superficie de ataque), mientras de cara al exterior resulta opaca y difícil de atravesar. |

---

## 🧱 Segmentación de Redes y DMZ

- **Segmentación de redes:** dividir la red interna en zonas aisladas (por ejemplo, separar la red de oficinas, la de servidores críticos y la de invitados/[IoT](iot.md)). Si un equipo cae comprometido en una zona, no tiene acceso libre al resto.
- **DMZ (*Demilitarized Zone*):** subred intermedia entre Internet y la red interna donde se colocan los servicios que deben ser accesibles desde fuera (web pública, correo...). Si alguien compromete un servidor de la DMZ, sigue aislado de la red corporativa interna.

---

## 🚨 Sistemas Activos de Prevención: IPS y AMP

Son los **"amigos gemelos"** que suelen acompañar a firewalls y dispositivos de red para ir más allá de abrir o cerrar puertos:

| Herramienta | Qué hace básicamente |
| :--- | :--- |
| **IPS** (*Intrusion Prevention System*) | Analiza el tráfico de red en tiempo real buscando patrones de ataque y **bloquea activamente** los paquetes maliciosos antes de que lleguen a su destino (ver [arquitectura SOC](../blue-team/soc.md)). |
| **AMP** (*Advanced Malware Protection*) | Protección avanzada frente a malware (en red o endpoints) que analiza archivos sospechosos, comportamientos y reputación para frenar amenazas que los antivirus clásicos no ven. |
