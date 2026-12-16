# 🔌 Seguridad en Sistemas IoT y Embebidos

El **IoT** (*Internet of Things*) engloba dispositivos conectados y sistemas embebidos como cámaras IP, impresoras en red, termostatos, sensores industriales, cerraduras inteligentes o pantallas conectadas.

---

## ⚠️ El Gran Olvidado de la Ciberseguridad

En muchas organizaciones todo el esfuerzo de seguridad se centra en portátiles, servidores y móviles, mientras **el IoT apenas se toma en consideración** porque se percibe como *"solo una cámara"* o *"solo un sensor"*.

Sin embargo, **hay que protegerlos exactamente igual que al resto de activos**:
- Suelen llegar de fábrica con **contraseñas por defecto** fáciles de buscar en Internet (`admin/admin`).
- Muchos fabricantes apenas sacan actualizaciones de seguridad (o nadie se acuerda de aplicarlas).
- Si un atacante toma el control de uno de estos equipos, puede utilizarlo para **pivotar hacia la red interna** o reclutarlo dentro de una **botnet** para lanzar ataques DDoS.

---

## 🛡️ Buenas Prácticas Básicas para IoT

- **Cambiar siempre las credenciales por defecto** antes de conectar el dispositivo a la red.
- **Aislarlos mediante segmentación:** meter los dispositivos IoT en su propia VLAN o red separada, sin acceso directo a servidores ni equipos de trabajo (ver [seguridad perimetral](seguridad-perimetral.md)).
- **Actualizar el firmware** cuando existan parches disponibles y retirar equipos que hayan quedado sin soporte del fabricante.
- **Desactivar servicios y puertos innecesarios** (por ejemplo, interfaces web abiertas, Telnet o UPnP si no hacen falta).
