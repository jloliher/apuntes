# 📱 Seguridad en Dispositivos Móviles y BYOD

Medidas de control para gestionar smartphones, tablets y portátiles en entornos corporativos, especialmente cuando se utilizan dispositivos personales para trabajar.

---

## 💼 BYOD (*Bring Your Own Device*)

**BYOD** es la política por la que una organización permite a sus empleados utilizar **sus propios dispositivos personales** (móvil, portátil, tablet) para acceder a recursos o datos de trabajo.

- **Ventaja:** reduce costes de hardware y da comodidad al usuario.
- **Riesgo principal:** mezcla datos corporativos sensibles con aplicaciones personales, redes domésticas o públicas sin el mismo control que un equipo gestionado por IT.

### Controles habituales en BYOD
- Separar los datos y apps de empresa en un **perfil o contenedor aislado** del entorno personal.
- Exigir **bloqueo de pantalla** (PIN robusto o biometría) y cifrado del dispositivo.
- Disponer de **borrado remoto** de los datos corporativos en caso de pérdida o robo.
- Obligar al uso de **VPN** y **2FA** para acceder a servicios internos.

---

## 🔓 Riesgo de *Jailbreak* (iOS) y *Root* (Android)

**Jailbreakear** un iPhone o **rootear** un móvil Android consiste en saltarse las restricciones de fábrica del sistema operativo para obtener privilegios totales de administrador.

¿Por qué es un problema serio de seguridad?
- Rompe el **aislamiento (*sandbox*) entre aplicaciones**: una app maliciosa instalada en el teléfono puede acceder a datos privados de otras apps (incluidas las corporativas).
- Desactiva mecanismos de integridad del sistema operativo.

Por eso, en entornos profesionales las políticas de seguridad suelen **detectar y bloquear automáticamente el acceso** desde dispositivos rooteados o con jailbreak.
