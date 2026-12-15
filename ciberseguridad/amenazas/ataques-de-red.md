# 🌐 Ataques de Red, Spoofing y Seguridad Física/Wi-Fi

Recopilación de ataques centrados en la disponibilidad de la red, suplantación de identidad a nivel de enlace, interceptación de tráfico e interferencias en el medio físico/inalámbrico.

---

## 💥 Disponibilidad y Saturación

### DoS — *Denial of Service* (Denegación de Servicio)
Ataque que busca **tumbar un servicio o dejarlo inaccesible** para los usuarios legítimos, agotando sus recursos (CPU, memoria, ancho de banda o conexiones simultáneas). Normalmente parte de **un único origen**.

### DDoS — *Distributed Denial of Service*
Es la versión distribuida del DoS: en lugar de atacar desde una sola máquina, se lanzan peticiones masivas desde **miles de dispositivos al mismo tiempo** usando una **botnet** (una red de equipos comprometidos y controlados remotamente). Al venir el tráfico de tantísimas IPs distintas, es mucho más difícil de bloquear.

### Saturación de ICMP (*ICMP Flood*)
Consiste en inundar a una víctima con paquetes **ICMP** (el protocolo que usa el comando `ping` con mensajes *Echo Request*). Si el servidor recibe millones de peticiones por segundo, consume todo su ancho de banda o su capacidad de procesamiento respondiendo *Echo Reply* hasta saturarse y dejar de atender tráfico legítimo.

---

## 🎭 Suplantación e Interceptación (Capa 2 y Red)

### ARP Spoofing vs MAC Spoofing (¿Por qué se confunden?)

Estos dos ataques se suelen confundir mucho porque ambos ocurren en la **capa 2 del modelo OSI** (la red local) y ambos giran en torno a **direcciones MAC**. Sin embargo, no hacen lo mismo:

| Concepto | ¿Qué falsifica? | Objetivo habitual |
| :--- | :--- | :--- |
| **MAC Spoofing** | Cambias **tu propia** dirección MAC | Saltarte filtros MAC o suplantar a un dispositivo autorizado en la red |
| **ARP Spoofing** | Mientes a **los demás** sobre qué MAC corresponde a una IP | Colarte en medio de las comunicaciones (MitM) sin cambiar tu propia MAC |

- **MAC Spoofing:** **básicamente** consiste en cambiar la dirección MAC que anuncia tu propia tarjeta de red para que parezca la de otro dispositivo (por ejemplo, clonando la MAC de un equipo permitido para saltarte el control de acceso de un router).
- **ARP Spoofing** *(también llamado ARP Poisoning)*: **básicamente** consiste en enviar respuestas ARP falsas al resto de equipos (y al router) diciéndoles *"la IP del router ahora está en mi MAC"*. Así **envenenas la tabla ARP** de los demás para que te envíen el tráfico a ti en lugar de al destino real.

> 💡 **De dónde viene la confusión:** los dos atacan la confianza en las direcciones MAC en capa 2. La diferencia clave está en dónde ocurre el engaño: en el **MAC Spoofing** te disfrazas tú cambiando tu MAC; en el **ARP Spoofing** engañas a la tabla ARP de los demás asociando una IP ajena a tu MAC.

```mermaid
flowchart LR
    subgraph MAC["MAC Spoofing"]
        direction LR
        A1["Atacante cambia su propia MAC<br/>por la de un equipo autorizado"] --> R1["Router / Switch lo deja pasar"]
    end
    subgraph ARP["ARP Spoofing"]
        direction LR
        A2["Atacante envía ARP falso:<br/>'Soy la IP del Router'"] --> V2["Víctima envía su tráfico<br/>al atacante (MitM)"]
    end
```

---

### MitM — *Man in the Middle* (Hombre en el Medio)
Técnica en la que el atacante **se coloca en medio de la comunicación** entre dos partes (por ejemplo, entre tu ordenador y el router mediante ARP Spoofing) sin que ninguna lo note. De esta forma puede **leer, modificar o interceptar** todo el tráfico que pasa entre ambos (si no va debidamente cifrado con [TLS](../../web-y-redes/http/tls-ssl.md)).

### MitMo — *Man in the Mobile*
Es una variante del MitM enfocada a **teléfonos móviles**. El atacante infecta el smartphone de la víctima (por ejemplo con un troyano) para **interceptar mensajes SMS o códigos de verificación bancaria (2FA/OTP)** que llegan al móvil, logrando completar operaciones fraudulentas aunque el banco pida confirmación por SMS.

---

## 📡 Interferencias Físicas y Seguridad Wi-Fi

### EMI y RFI (Interferencias en el medio físico)
Son fenómenos que degradan o bloquean la señal de red a nivel físico (no siempre son ataques, aunque pueden provocarse intencionadamente para hacer un DoS físico):

| Sigla | Significado | Qué es básicamente |
| :--- | :--- | :--- |
| **EMI** | *Electro Magnetic Interference* | Interferencias causadas por **campos electromagnéticos** (motores, cables eléctricos mal apantallados, transformadores...) que meten ruido en cables de cobre (Ethernet) o equipos. |
| **RFI** | *Radio Frequency Interference* | Interferencias por **ondas de radiofrecuencia** en el mismo rango que usa una red inalámbrica (Wi-Fi, Bluetooth...). Un *jammer* (inhibidor de frecuencia) o incluso un microondas antiguo puede generar RFI y tumbar la conexión Wi-Fi. |

### Evolución de la seguridad Wi-Fi: WEP → WPA → WPA2 (→ WPA3)

> ⚠️ **Ojo con el orden de seguridad:** aunque a veces se anote rápidamente como `WEP > WPA > WPA2` pensando en orden cronológico, en términos de **seguridad** es justo al revés: **`WEP < WPA < WPA2 < WPA3`**.

| Protocolo | Nivel de seguridad | Estado actual |
| :--- | :---: | :--- |
| **WEP** | ❌ Muy bajo | Totalmente roto y obsoleto; se puede descifrar la clave en minutos. |
| **WPA** | ⚠️ Bajo | Mejora temporal sobre WEP (usa TKIP), pero ya es vulnerable e inseguro. |
| **WPA2** | ✅ Bueno (estándar clásico) | Usa cifrado **AES** (CCMP). Sigue siendo muy común, aunque requiere contraseñas robustas. |
| **WPA3** | 🛡️ El más seguro | Estándar moderno; protege mejor frente a ataques de diccionario y refuerza el cifrado en redes abiertas. |
