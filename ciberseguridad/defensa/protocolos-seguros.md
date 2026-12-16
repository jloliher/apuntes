# 🔐 Protocolos Seguros de Red

Una regla básica en seguridad de redes es **desterrar cualquier protocolo que envíe contraseñas o datos en texto plano** por la red y sustituirlo siempre por su versión cifrada.

---

## 🔄 Tabla de Sustitución Recomendada

| Protocolo inseguro (evitar) | Alternativa segura (usar) | Uso principal |
| :--- | :--- | :--- |
| **Telnet** | **SSH** | Administración remota por consola de servidores y equipos de red |
| **HTTP** | **HTTPS** | Navegación web y APIs mediante [TLS / SSL](../../web-y-redes/http/tls-ssl.md) |
| **FTP** | **SFTP** *(o FTPS)* | Transferencia segura de archivos |
| **POP3** *(sin cifrar)* | **POP3 + SSL/TLS (POP3S)** / IMAPS | Descarga cifrada de correo electrónico |
| **Correo sin cifrar/firmar** | **S/MIME** | Cifrado y firma digital de correos extremo a extremo |
| **SNMP v1 / v2c** | **SNMPv3** | Monitorización y gestión de dispositivos de red |

> 💡 **¿Por qué `SNMPv3`?** Las versiones anteriores (`v1` y `v2c`) envían las credenciales (*community strings*) y los datos de monitorización sin cifrar. **`SNMPv3`** añade autenticación real y cifrado del tráfico de gestión.

---

## 📞 VoIP (*Voice over IP*)

La telefonía IP actual viaja por la misma infraestructura de red que el resto de datos de la empresa. Para evitar escuchas de llamadas, suplantación de extensiones o fraudes:
- **Segmentar el tráfico VoIP** en su propia VLAN de voz, separada de los equipos de oficina.
- **Cifrar tanto la señalización** (quién llama a quién) **como el audio** de las conversaciones (por ejemplo, mediante TLS + SRTP).
