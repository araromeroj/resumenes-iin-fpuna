# Capítulo 6 — Capa de Transporte (TCP/UDP) (guía de estudio para examen teórico)

> **Fuente principal:** diapositivas del profe (Cap. 6).  
> **Apoyo:** Tanenbaum 6ta ed., Cap. 6.

---

## 6.1 El servicio de transporte (IMPRESCINDIBLE)

### 6.1.1 Por qué existe la capa de transporte
- La capa de red entrega paquetes entre hosts, pero el servicio puede ser **no confiable** (pérdidas, desorden, duplicados, retrasos).
- La **capa de transporte** proporciona comunicación **extremo a extremo** entre procesos/aplicaciones.
- Aísla a las aplicaciones de los detalles de la red.

**Funciones típicas:**
- Direccionamiento por **puertos** (multiplexación/demultiplexación).
- Segmentación/reensamblado.
- Control de conexión (establecimiento/liberación).
- Control de errores.
- Control de flujo.
- Control de congestión (en TCP).

### 6.1.2 Servicios ofrecidos a las capas superiores
- **Orientado a conexión y confiable** (ej. TCP): entrega ordenada, sin pérdidas/duplicados (a nivel servicio).
- **Sin conexión y no confiable** (ej. UDP): entrega rápida, sin garantías.
- El transporte puede ofrecer confiabilidad incluso sobre una red no confiable.

### 6.1.3 Primitivas del servicio de transporte
Ejemplos conceptuales (pueden variar en nomenclatura):
- LISTEN / CONNECT / SEND / RECEIVE / DISCONNECT
Sirven para describir la interacción entre aplicación y servicio de transporte.

### 6.1.4 Sockets (idea práctica que puede aparecer)
- API estándar (Berkeley sockets) para usar TCP/UDP.
- Conceptos clave: socket, bind, listen, accept, connect, send/recv, close.
- Identificación de una conexión TCP: **(IP origen, puerto origen, IP destino, puerto destino)**.

---

## 6.2 Elementos de los protocolos de transporte (IMPRESCINDIBLE)

### 6.2.1 Direccionamiento
- Transporte usa **puertos** (TSAP) para identificar procesos.
- IP identifica el host; el puerto identifica la aplicación/servicio en el host.
- Puertos bien conocidos (ejemplos): 80 HTTP, 443 HTTPS, 53 DNS, 25 SMTP.

### 6.2.2 Establecimiento de conexión
**Problema:** en una red no confiable pueden existir segmentos duplicados viejos (paquetes retrasados) que confundan la conexión.

**Objetivo:** asegurar que ambos extremos acuerdan iniciar una conexión nueva y sincronizan números de secuencia.

#### Handshake de tres vías (TCP) — explicar en examen
1. Cliente -> Servidor: **SYN** (propone número de secuencia inicial, ISN).
2. Servidor -> Cliente: **SYN-ACK** (reconoce SYN del cliente y propone su ISN).
3. Cliente -> Servidor: **ACK** (confirma SYN del servidor).

**Resultado:** ambos lados sincronizan secuencias y confirman que el otro está vivo.

**Por qué no 2 vías?** porque ACKs/segmentos viejos duplicados pueden generar conexiones falsas o desincronización.

### 6.2.3 Liberación de conexión
Más difícil de lo que parece (problema de los dos ejércitos).

- **Liberación asimétrica:** uno corta y listo (puede perder datos).
- **Liberación simétrica/ordenada:** cada lado cierra su dirección de envío cuando termina (half-close). TCP usa FIN/ACK.

**Problema de los dos ejércitos:** con canal no confiable no hay certeza absoluta de que ambos acordaron terminar; por eso se usan temporizadores/reintentos y estados de cierre.

### 6.2.4 Control de errores y control de flujo
**Control de errores:**
- Detección de corrupción (checksum).
- Pérdidas/duplicados/desorden: números de secuencia + ACKs + retransmisiones.
- Temporizadores (timeout) para detectar pérdida.

**Control de flujo:**
- Evitar que un emisor rápido sature a un receptor lento.
- TCP usa **ventana deslizante** anunciada por el receptor (`rwnd`).

### 6.2.5 Multiplexación
- **Multiplexación ascendente (upward):** varias aplicaciones usan el mismo transporte/red.
- **Multiplexación descendente (downward):** una conexión usa varios caminos/recursos (menos común).
En práctica, lo importante: múltiples conexiones TCP/UDP conviven usando puertos.

### 6.2.6 Recuperación de caídas
- Fallos de host/router o reinicios pueden dejar conexiones en estado inconsistente.
- Se usan temporizadores, números de secuencia y mecanismos de reinicio para detectar peers muertos.

---

## 6.3 Control de congestión en transporte (MUY IMPORTANTE)

### 6.3.1 ¿Por qué controlar congestión?
Si todos envían demasiado rápido, la red se congestiona: colas llenas, pérdidas, más retraso y retransmisiones (empeora aún más).

### 6.3.2 Asignación de ancho de banda / regulación de tasa
- El transporte debe ajustar su tasa para compartir la red de forma eficiente y justa.
- En TCP se hace con una **ventana de congestión (`cwnd`)** además de la ventana del receptor.

### 6.3.3 Redes inalámbricas
- En redes cableadas, la pérdida suele interpretarse como congestión.
- En inalámbricas, puede haber pérdidas por errores del medio (interferencia, desvanecimiento), no por congestión.
- Esto complica el control de congestión (TCP clásico puede reducir tasa innecesariamente).

---

## 6.4 Protocolos de transporte en Internet: UDP (IMPRESCINDIBLE)

### 6.4.1 UDP (User Datagram Protocol)
**Características:**
- Sin conexión.
- No confiable (no garantiza entrega, orden ni no-duplicación).
- Sin control de congestión ni control de flujo.
- Bajo overhead, rápido, simple.
- Mensajes orientados a datagramas.

**¿Cuándo conviene?**
- Consultas/respuestas cortas (DNS).
- Tiempo real/multimedia (cuando importa la latencia más que la confiabilidad total).
- Aplicaciones que implementan su propio control (ej. QUIC sobre UDP).

### 6.4.2 Cabecera UDP (campos)
- Puerto origen (16 bits)
- Puerto destino (16 bits)
- Longitud (16 bits)
- Checksum (16 bits)

**Qué decir en examen:** “UDP agrega direccionamiento por puertos y verificación opcional/simple mediante checksum, con mínimo overhead.”

### 6.4.3 RTP/RTCP (transporte en tiempo real) — complementario
- **RTP:** transporta datos multimedia en tiempo real (marca de tiempo, numeración, tipo de payload).
- **RTCP:** control/estadísticas de calidad (pérdidas, jitter, etc.).
- Frecuentemente usan UDP.

---

## 6.5 TCP (IMPRESCINDIBLE, núcleo del capítulo)

### 6.5.1 Introducción
- TCP (Transmission Control Protocol) es el protocolo de transporte confiable de Internet.
- Provee un **flujo de bytes** confiable, orientado a conexión, extremo a extremo.

### 6.5.2 Modelo de servicio TCP
- Conexión entre dos endpoints (sockets).
- **Flujo de bytes** (no preserva límites de mensajes).
- Entrega confiable, ordenada y sin duplicados.
- Full-duplex (datos en ambos sentidos).
- Usa buffers y control de flujo/congestión.

### 6.5.3 El protocolo TCP (idea operativa)
- Divide el flujo en **segmentos**.
- Numera bytes con **números de secuencia**.
- Confirma recepción con **ACKs** (acumulativos en TCP clásico).
- Retransmite cuando detecta pérdida (timeout o ACKs duplicados).

### 6.5.4 Cabecera TCP (MUY PREGUNTABLE)
Campos importantes:
- **Puerto origen / Puerto destino**
- **Número de secuencia (SEQ):** número del primer byte del segmento
- **Número de acuse/confirmación (ACK):** siguiente byte esperado
- **Data offset / longitud de cabecera**
- **Flags:** 
  - `SYN` (iniciar conexión)
  - `ACK` (confirmación válida)
  - `FIN` (terminar envío)
  - `RST` (reset)
  - `PSH` (entregar pronto a la app)
  - `URG` (urgente)
- **Window:** ventana de recepción (control de flujo)
- **Checksum:** verificación
- **Urgent pointer**
- **Options:** MSS, Window Scale, SACK, Timestamps, etc.

**Respuesta de examen (corta):** “La cabecera TCP incluye puertos, secuencia, ACK, flags de control, ventana para control de flujo, checksum y opciones; permite multiplexación, confiabilidad y control de flujo.”

### 6.5.5 Establecimiento de conexión TCP (3-way handshake)
1. Cliente: `SYN, SEQ=x`
2. Servidor: `SYN+ACK, SEQ=y, ACK=x+1`
3. Cliente: `ACK, SEQ=x+1, ACK=y+1`

**Qué se logra:**
- Sincronizar ISN (números de secuencia iniciales).
- Confirmar disponibilidad de ambos lados.
- Negociar opciones (ej. MSS).

### 6.5.6 Liberación de conexión TCP
Cierre ordenado (4 segmentos típicos, half-close):
1. Lado A: `FIN`
2. Lado B: `ACK` (puede seguir enviando datos)
3. Lado B: `FIN`
4. Lado A: `ACK`

También puede haber cierre con `RST` en situaciones anómalas.

### 6.5.7 Ventana deslizante TCP (control de flujo)
- El receptor anuncia `rwnd` (ventana de recepción) para indicar cuánto puede aceptar.
- El emisor no debe exceder lo permitido por `rwnd`.
- Permite transmisión eficiente en “pipeline” (varios segmentos en vuelo).

**Conceptos:** ventana, ACK acumulativo, retransmisión, segmentos fuera de orden.

### 6.5.8 Temporizadores TCP (gestión de retransmisión)
- TCP mide el **RTT** y estima un **RTO** (timeout de retransmisión).
- Si no llega ACK a tiempo, retransmite.
- También usa temporizadores para situaciones como delayed ACK, persist timer, TIME-WAIT (según nivel de detalle).

**Idea clave:** timeout muy corto => retransmisiones innecesarias; muy largo => respuesta lenta ante pérdidas.

### 6.5.9 Control de congestión TCP (MUY PREGUNTABLE)
TCP ajusta `cwnd` (ventana de congestión). La tasa efectiva está limitada por `min(cwnd, rwnd)`.

#### Fases/mecanismos clásicos (TCP Reno/AIMD)
1. **Slow Start (arranque lento):**
   - Empieza pequeño (ej. 1 MSS) y crece exponencialmente (aprox. +1 MSS por ACK).
   - Hasta alcanzar umbral `ssthresh` o detectar pérdida.
2. **Congestion Avoidance (evitación de congestión):**
   - Crecimiento lineal (aprox. +1 MSS por RTT).
3. **Detección de pérdida por timeout:**
   - Se asume congestión fuerte.
   - `ssthresh` baja (p. ej. a la mitad), `cwnd` vuelve a 1 MSS y se reinicia slow start.
4. **Fast Retransmit / Fast Recovery (pérdida por 3 ACK duplicados):**
   - 3 ACKs duplicados sugieren pérdida pero la red aún entrega paquetes.
   - Retransmite rápido el segmento perdido.
   - Reduce ventana (AIMD) sin volver tan agresivamente al inicio (según versión).

**AIMD:** incremento aditivo, decremento multiplicativo (equilibrio entre eficiencia y estabilidad).

### 6.5.10 TCP CUBIC (lo que debes poder decir)
- Variante moderna de control de congestión (muy usada en Linux).
- Ajusta `cwnd` con una función cúbica del tiempo desde la última pérdida.
- Mejora desempeño en redes de alto ancho de banda y alta latencia (BDP grande) frente a Reno.

### 6.5.11 Recuperación / estados (si se pregunta a nivel conceptual)
- TCP maneja estados de conexión (establecimiento, transmisión, cierre).
- TIME-WAIT ayuda a evitar que segmentos viejos confundan nuevas conexiones.

---

## 6.6 QUIC y BBR (MUY IMPORTANTE en diapositivas modernas)

### 6.6.1 QUIC (Quick UDP Internet Connections)
**Qué es:** protocolo de transporte moderno sobre **UDP** (usado por HTTP/3).

**Motivaciones/problemas que resuelve:**
- Reduce latencia de establecimiento (menos round trips; integra transporte + seguridad).
- Evita **head-of-line blocking** entre streams a nivel transporte (múltiples streams independientes).
- Mejor soporte para movilidad/cambios de IP (identificación de conexión).

**Características clave:**
- Cifrado integrado (basado en TLS 1.3).
- Control de congestión y confiabilidad propios (como TCP), pero en espacio de usuario.

### 6.6.2 BBR (Bottleneck Bandwidth and RTT)
- Algoritmo de control de congestión que estima **ancho de banda del cuello de botella** y RTT.
- No depende solo de la pérdida como señal de congestión.
- Busca operar cerca del punto óptimo (alto throughput, baja cola).

### 6.6.3 Futuro de TCP
- TCP sigue existiendo, pero aparecen mejoras y alternativas (QUIC/BBR) para web moderna, latencia y redes rápidas.

---

## 6.7 Rendimiento (complementario)

### Conceptos a mencionar
- **Throughput** (rendimiento útil), **latencia**, **BDP (bandwidth-delay product)**.
- Cuellos de botella: aplicación, SO, CPU, red.
- Medición de desempeño y QoE (calidad de experiencia).

**Idea de examen:** el rendimiento extremo a extremo depende de toda la cadena, no solo del enlace.

---

## Comparaciones rápidas (para memorizar)

### UDP vs TCP
| Aspecto | UDP | TCP |
|---|---|---|
| Conexión | No | Sí |
| Confiabilidad | No | Sí |
| Orden | No garantizado | Garantizado |
| Control de flujo | No | Sí (ventana) |
| Control de congestión | No | Sí |
| Overhead | Bajo | Mayor |
| Tipo de servicio | Datagrama | Flujo de bytes |
| Uso típico | DNS, voz/video, QUIC | Web, correo, archivos |

### Control de flujo vs control de congestión
- **Flujo:** protege al receptor.
- **Congestión:** protege a la red.

---

## Respuestas modelo cortas

### “Explique el three-way handshake de TCP”
El cliente envía SYN con su ISN. El servidor responde SYN-ACK confirmando el ISN del cliente y enviando el suyo. El cliente responde ACK confirmando el ISN del servidor. Con esto se sincronizan números de secuencia y se establece una conexión confiable.

### “¿Cómo maneja TCP la confiabilidad?”
TCP numera bytes, usa ACKs acumulativos, ventana deslizante y retransmisiones por timeout o por ACKs duplicados. Además verifica errores con checksum y reordena datos en el receptor.

### “¿Cómo controla TCP la congestión?”
Usa una ventana de congestión (cwnd). Inicia en slow start (crecimiento exponencial) y luego pasa a avoidance (crecimiento lineal). Ante pérdidas reduce la tasa: por timeout baja drásticamente; por 3 ACK duplicados aplica fast retransmit/recovery. Versiones modernas como CUBIC optimizan este ajuste.
