# 🔑 Control de Acceso e Identidad

Medidas y modelos encargados de responder a tres preguntas clave en cualquier sistema: **quién eres**, **a qué tienes permiso para entrar** y **qué has hecho mientras estabas dentro**.

---

## 🪪 Modelo AAA

Es la base sobre la que se construye el control de acceso:

| Sigla | Concepto | Qué hace básicamente |
| :---: | :--- | :--- |
| **A** | **Autenticación** (*Authentication*) | Comprueba que eres quien dices ser (contraseña, certificado, biometría, 2FA). |
| **A** | **Autorización** (*Authorization*) | Una vez autenticado, define qué recursos puedes ver o modificar y cuáles no. |
| **A** | **Accounting** *(Registro / Contabilidad)* | **Lleva un registro de todas las acciones** realizadas durante la sesión (qué abriste, cuándo entraste, qué modificaste) para poder auditarlo después. |

> 💡 **Orden lógico:** aunque a veces se mencionen desordenadas, en la práctica primero ocurre la **Autenticación** (entras), luego la **Autorización** (qué puedes tocar) y por último el **Accounting** (queda registrado).

---

## 🛡️ Políticas Zero Trust (*Confianza Cero*)

La filosofía tradicional asumía que si estabas "dentro" de la red de la oficina ya eras de fiar. **Zero Trust** rompe con eso: **"nunca confíes, verifica siempre"**.

- Da igual si te conectas desde casa o desde dentro de la oficina: **cada petición se autentica y autoriza siempre**.
- Se apoya en el principio de mínimo privilegio, comprobación del estado del dispositivo y validación continua.

---

## 📜 ACLs (*Access Control Lists*)

Las **ACLs** son listas de reglas que permiten **controlar de forma minuciosa quién entra, quién sale y qué puede hacer**, tanto en red (firewalls o routers filtrando por IP/puerto) como en sistemas de archivos (qué usuario puede leer o escribir un archivo concreto).

---

## 🧩 Modelos y Tipos de Control de Acceso (`AC`)

| Tipo | Nombre completo | Cómo decide básicamente quién accede |
| :---: | :--- | :--- |
| **DAC** | *Discretionary Access Control* | El **propietario del archivo o recurso** decide libremente a quién le da permisos (ej. compartir una carpeta con un compañero). |
| **MAC** | *Mandatory Access Control* | Un sistema central o administrador fija **niveles y etiquetas estrictas** (ej. "Confidencial", "Secreto"). Ni siquiera el dueño del archivo puede saltárselas ni cambiar los permisos. |
| **RBAC** *(roles)* | *Role-Based Access Control* | Los permisos se asignan al **rol o puesto de trabajo** (ej. "Contabilidad", "Soporte IT"), no a personas sueltas. Si cambias de puesto, cambian tus permisos. |
| **ABAC** | *Attribute-Based Access Control* | Evalúa **atributos dinámicos** combinados en tiempo real: quién eres, desde qué dispositivo entras, en qué departamento estás o desde qué país te conectas. |
| **RuBAC / RBAC** *(rules)* | *Rule-Based Access Control* | Aplica **reglas fijas predefinidas** por el administrador para todo el mundo (por ejemplo, las reglas de un firewall o ACL sobre puertos e IPs). *Se suele abreviar como `RuBAC` para no confundirlo con Roles.* |
| **TAC** | *Time-based Access Control* | Restringe el acceso según **franjas horarias o días concretos** (por ejemplo, bloquear accesos corporativos fuera del horario laboral). |
| **NAC** | *Network Access Control* | Controla qué dispositivos pueden conectarse a la **red física o Wi-Fi**, comprobando antes su identidad (como [802.1X / EAP](seguridad-wifi.md)) o que cumplan requisitos mínimos (antivirus activo, sistema actualizado). |

---

## 🤝 Identidad Federada

La **identidad federada** permite que **varias empresas o servicios distintos confíen entre sí** para que sus usuarios puedan utilizar **las mismas credenciales** y acceder a las redes o aplicaciones de todas las organizaciones del grupo sin tener que crear una cuenta nueva en cada una.

> 💡 Es lo que hace posible que, tras un acuerdo de confianza entre empresas colaboradoras o filiales (mediante estándares como SAML u OpenID Connect), entres con tu usuario corporativo de la Empresa A en plataformas de la Empresa B.
