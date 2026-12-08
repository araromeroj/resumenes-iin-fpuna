# Capítulo 7 — Capa de Aplicación (DNS, Correo, Web, Streaming) (guía de estudio)

> **Fuente principal:** diapositivas del profe (Cap. 7).  
> **Apoyo:** Tanenbaum 6ta ed., Cap. 7.

---

## 7.1 DNS — Sistema de Nombres de Dominio (IMPRESCINDIBLE)

### 7.1.1 ¿Qué es DNS y para qué sirve?
- DNS traduce **nombres de dominio** legibles (ej. `www.ejemplo.com`) a **direcciones IP** (y otros datos).
- Es un sistema **distribuido y jerárquico**.
- También soporta alias, correo (MX), delegación de zonas, etc.

**Por qué no una tabla central única:** no escala, sería un cuello de botella y punto único de falla.

### 7.1.2 Espacio de nombres DNS (jerárquico)
- Estructura en árbol:
  - Raíz `.`
  - TLDs (Top-Level Domains): `.com`, `.org`, `.edu`, `.py`, etc.
  - Dominios de segundo nivel, subdominios, hosts.
- La administración se **delega** por zonas.

### 7.1.3 Componentes/actores
- **Resolver (cliente DNS):** en el SO/aplicación; hace consultas.
- **Servidor recursivo/local:** resuelve en nombre del cliente (suele dar el ISP o red local).
- **Servidores autoritativos:** responden por una zona.
- **Root servers:** apuntan a TLDs.

### 7.1.4 Proceso de resolución (MUY PREGUNTABLE)
#### Resolución iterativa (la más común entre servidores)
1. Cliente pregunta al resolver local por `www.ejemplo.com`.
2. Si no está en caché, el resolver pregunta a un root server.
3. Root responde con referencia al TLD (`.com`).
4. Resolver pregunta al servidor TLD.
5. TLD responde con el autoritativo de `ejemplo.com`.
6. Resolver pregunta al autoritativo.
7. Autoritativo responde con la IP (registro A/AAAA).
8. Resolver devuelve respuesta al cliente y la guarda en caché.

#### Resolución recursiva
- El cliente pide al servidor que “se encargue de todo” y devuelva la respuesta final.
- En la práctica: el cliente hace consulta recursiva al resolver local; el resolver suele hacer consultas iterativas hacia la jerarquía.

### 7.1.5 Registros DNS (RR) importantes
- **A:** nombre -> IPv4
- **AAAA:** nombre -> IPv6
- **CNAME:** alias -> nombre canónico
- **NS:** servidor de nombres autoritativo de la zona
- **MX:** servidor de correo del dominio (con prioridad)
- **SOA:** información administrativa de la zona
- **PTR:** IP -> nombre (resolución inversa)
- **TXT:** texto (verificación/políticas, etc.)

**Saber explicar al menos A, AAAA, NS, MX, CNAME.**

### 7.1.6 Caché y TTL
- Las respuestas se guardan en caché para reducir latencia y carga.
- Cada registro tiene **TTL** (tiempo de vida).

### 7.1.7 Privacidad y seguridad en DNS (nivel conceptual)
- DNS tradicional puede ir en texto claro (consultas visibles).
- **DoT (DNS over TLS)** y **DoH (DNS over HTTPS):** cifran consultas DNS entre cliente y resolver.
- **DNSSEC:** agrega autenticación/integridad de respuestas mediante firmas (no cifra, valida autenticidad).

---

## 7.2 Correo electrónico (MUY IMPORTANTE)

### 7.2.1 Arquitectura y servicios
Componentes:
- **UA (User Agent):** cliente de correo (Outlook, Thunderbird, webmail).
- **MTA (Mail Transfer Agent):** servidor que transfiere correo.
- **Mailbox:** buzón del usuario.

Flujo básico:
1. Emisor redacta mensaje en su UA.
2. UA envía al servidor de correo saliente (SMTP).
3. MTAs transfieren el mensaje hasta el servidor destino (SMTP).
4. Receptor obtiene el mensaje con POP3/IMAP (o webmail por HTTP/HTTPS).

### 7.2.2 Formato de mensajes
- Formato estándar con encabezados y cuerpo.
- Encabezados típicos: `From`, `To`, `Subject`, `Date`, `Message-ID`, `CC/BCC`.
- **MIME (Multipurpose Internet Mail Extensions):** permite adjuntos, multimedia, caracteres no ASCII y múltiples partes.
  - Headers MIME como `Content-Type`, `Content-Transfer-Encoding`.

### 7.2.3 SMTP (transferencia de correo)
- Protocolo para **enviar/transferir** correo entre cliente-servidor y servidor-servidor.
- Orientado a texto, usa TCP (puerto 25; también 587/465 en despliegues modernos según contexto).
- Modelo push.

**Fases/idea de funcionamiento:**
- Establece conexión TCP.
- Saludo/identificación (HELO/EHLO).
- `MAIL FROM`, `RCPT TO`, `DATA`, contenido, fin con punto.
- Cierre (`QUIT`).

**Limitación histórica:** mensaje ASCII; por eso se usa MIME para contenido rico.

### 7.2.4 Entrega final: POP3 vs IMAP
#### POP3
- Descarga mensajes al cliente (modelo simple).
- Bueno para acceso desde un solo dispositivo.
- Operaciones básicas (listar, recuperar, borrar).

#### IMAP
- Mantiene mensajes en el servidor.
- Permite carpetas, sincronización multi-dispositivo, lectura parcial.
- Más flexible para uso actual.

**Comparación rápida (preguntable):**
| Aspecto | POP3 | IMAP |
|---|---|---|
| Dónde quedan los mails | Generalmente en el cliente | En el servidor |
| Multi-dispositivo | Limitado | Muy bueno |
| Gestión de carpetas en servidor | No | Sí |
| Complejidad | Menor | Mayor |

---

## 7.3 La World Wide Web / HTTP (MUY IMPORTANTE)

### 7.3.1 Arquitectura web (visión general)
- Web basada en recursos identificados por **URL**.
- Cliente (navegador) solicita recursos a servidor web.
- Usa HTTP/HTTPS sobre TCP (y HTTP/3 sobre QUIC/UDP).

**Componentes:** navegador, servidor web, URL, HTML/CSS/JS, cookies/cache.

### 7.3.2 Contenido estático vs dinámico
- **Estático:** archivo fijo (HTML, imagen) servido tal cual.
- **Dinámico:** se genera al momento (scripts del lado servidor, bases de datos, APIs).
- También hay páginas dinámicas en cliente (JavaScript).

### 7.3.3 HTTP (funcionamiento)
**HTTP es un protocolo de aplicación de solicitud-respuesta.**

#### Mensaje de petición (request)
- Línea de solicitud: método + URL/ruta + versión (ej. `GET /index.html HTTP/1.1`)
- Cabeceras (Host, User-Agent, Accept, Cookie, etc.)
- Cuerpo (opcional, en POST/PUT)

#### Mensaje de respuesta (response)
- Línea de estado: versión + código + frase (ej. `HTTP/1.1 200 OK`)
- Cabeceras (Content-Type, Content-Length, Set-Cookie, etc.)
- Cuerpo (HTML, JSON, imagen, etc.)

#### Métodos comunes
- `GET` (obtener)
- `POST` (enviar/procesar)
- `PUT` (crear/reemplazar)
- `DELETE` (eliminar)
- `HEAD` (solo cabeceras)

#### Códigos de estado (saber categorías)
- **1xx** informativos
- **2xx** éxito (200 OK)
- **3xx** redirección (301/302/304)
- **4xx** error del cliente (404, 403)
- **5xx** error del servidor (500)

### 7.3.4 HTTP/1.1 vs HTTP/2 vs HTTP/3 (pregunta moderna)
#### HTTP/1.1
- Conexiones persistentes, pero problemas de eficiencia (head-of-line blocking a nivel de aplicación/uso de conexiones, pipelining limitado en práctica).

#### HTTP/2
- Binario (no texto).
- **Multiplexación** de múltiples streams en una misma conexión TCP.
- Compresión de cabeceras (HPACK).
- Server push (menos usado hoy).

#### HTTP/3
- Ejecuta HTTP sobre **QUIC (UDP)**.
- Mantiene multiplexación pero evita HOL blocking de TCP entre streams.
- Mejor desempeño en redes con pérdida/latencia y cambios de red.

### 7.3.5 HTTPS
- HTTPS = HTTP sobre **TLS** (cifrado, integridad, autenticación del servidor mediante certificados).
- Protege contra espionaje y modificación en tránsito.
- Usa normalmente puerto 443.

### 7.3.6 Cookies y privacidad web (conceptual)
- **Cookies:** estado en el navegador para sesiones, preferencias, seguimiento.
- Problemas de privacidad: rastreo de terceros, fingerprinting.
- Contramedidas: políticas de cookies, same-site, bloqueo de terceros, HTTPS.

---

## 7.4 Streaming de audio y video (COMPLEMENTARIO)

### 7.4.1 Audio/video digital (idea)
- Audio y video se digitalizan (muestreo/cuantización/compresión).
- Requieren gran ancho de banda y baja latencia/jitter para tiempo real.

### 7.4.2 Streaming
- **Descarga progresiva / streaming:** reproducir mientras se recibe.
- **Tiempo real** (videollamada) vs **on-demand** (YouTube/Netflix).
- Problemas: jitter, buffering, pérdida.

### 7.4.3 RTP/RTCP (si te lo toman)
- RTP transporta medios en tiempo real (timestamps, secuencia).
- RTCP reporta calidad.

---

## Respuestas modelo cortas

### “Explique cómo resuelve DNS un nombre”
El cliente consulta a su resolver local. Si no hay caché, el resolver consulta iterativamente a root, luego TLD y luego al servidor autoritativo de la zona. El autoritativo responde con el registro solicitado (por ejemplo A/AAAA), el resolver lo cachea según TTL y lo devuelve al cliente.

### “Diferencia entre SMTP, POP3 e IMAP”
SMTP se usa para enviar/transferir correo entre cliente y servidores o entre servidores. POP3 e IMAP se usan para que el usuario acceda a su buzón: POP3 generalmente descarga los mensajes al cliente, mientras IMAP los mantiene en el servidor y permite sincronización y carpetas.

### “Diferencia entre HTTP/2 y HTTP/3”
HTTP/2 multiplexa varios streams sobre una sola conexión TCP y comprime cabeceras, pero sufre HOL blocking si se pierde un segmento TCP. HTTP/3 usa QUIC sobre UDP, mantiene multiplexación y reduce el impacto del HOL blocking de TCP, mejorando latencia y desempeño en redes con pérdidas.
