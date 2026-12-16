# ⏱️ Disponibilidad y Alta Disponibilidad

Medidas enfocadas a garantizar que los servicios y sistemas sigan operativos sin interrupciones (pilar **Disponibilidad** de la tríada DIC / [DICAT](../normativa/marcos/ens.md)) frente a fallos de hardware, red o entorno físico.

---

## 📊 Métricas y Niveles de Redundancia

### La Regla de los "5 Nueves" (`99.999%`)
Es el estándar habitual de **alta disponibilidad**: significa que un servicio permanece operativo el **99,999 % del tiempo** al año, lo que deja un margen máximo de caída de apenas **~5 minutos anuales**. Alcanzarlo exige eliminar puntos únicos de fallo (*Single Points of Failure*).

### Redundancia `N + 1`
Consiste en tener siempre **al menos un componente de respaldo adicional** por encima de los necesarios para operar (`N`).
- Si un sistema necesita 2 servidores o 2 fuentes de alimentación para funcionar (`N = 2`), se instalan **3** (`N + 1`).
- Si uno falla o entra en mantenimiento, el resto mantiene el servicio sin cortes.

---

## 🌐 Alta Disponibilidad en Red: STP (*Spanning Tree Protocol*)

En una red bien diseñada no se depende de un único cable entre switches: si ese cable falla, todo un departamento pierde conexión. Por eso se añaden **enlaces y switches redundantes** con varios caminos posibles.

El problema de tener varios caminos en red local es que los paquetes podrían circular en bucle infinito y tumbar la red. **¿Qué aporta STP?**
- Permite contar con esa **infraestructura redundante sin que se formen bucles**.
- Si el camino principal cae, **STP activa automáticamente un enlace alternativo**, aportando **alta disponibilidad y tolerancia a fallos** a nivel de red.

---

## 🏢 Infraestructura Física y Copias de Seguridad

- **HVAC (*Heating, Ventilation, and Air Conditioning*):** sistemas de **climatización, ventilación y control de humedad** en salas de servidores o CPDs. Un fallo de refrigeración provoca apagados térmicos o averías de hardware que afectan a la disponibilidad tanto como un ciberataque. *(Nota: la sigla correcta es **HVAC**, no "HAVC").*
- **Backups (Copias de seguridad):** respaldo periódico de los datos en una ubicación separada (idealmente aislada u *offline*) para garantizar la recuperación ante fallos graves de almacenamiento, errores humanos o ransomware. Conviene **probar las restauraciones** periódicamente.
