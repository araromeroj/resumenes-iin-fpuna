# Capítulo 8 — Seguridad en Redes + Repaso final (guía de estudio)

> **Fuente principal:** diapositivas del profe (Cap. 8).  
> **Apoyo:** Tanenbaum 6ta ed., Cap. 8.

---

## 8.1 Fundamentos de seguridad (MUY IMPORTANTE)

### 8.1.1 Objetivos clásicos (CIA)
- **Confidencialidad:** que solo accedan los autorizados (evitar espionaje).
- **Integridad:** que los datos no sean alterados sin autorización.
- **Disponibilidad:** que los servicios/datos estén accesibles cuando se necesitan.

Objetivos adicionales frecuentes:
- **Autenticación:** verificar la identidad de una entidad.
- **No repudio:** impedir que alguien niegue haber realizado una acción (firma digital).

### 8.1.2 Amenazas y ataques (conceptual)
Ejemplos típicos:
- **Intercepción / sniffing** (confidencialidad)
- **Modificación** (integridad)
- **Suplantación / spoofing** (autenticación)
- **Interrupción / DoS** (disponibilidad)
- **Repetición (replay)**

### 8.1.3 De amenazas a soluciones
La seguridad se logra con combinación de:
- Criptografía
- Políticas y control de acceso
- Protocolos seguros
- Firewalls / IDS / IPS
- Buenas prácticas operativas

---

## 8.2 Ingredientes básicos de seguridad (MUY IMPORTANTE)

### 8.2.1 Criptografía (lo mínimo para examen)
#### Cifrado simétrico
- Misma clave para cifrar y descifrar.
- Rápido.
- Problema: distribución segura de la clave.
- Ejemplos (a nivel nombre): AES.

#### Cifrado asimétrico (clave pública)
- Par de claves: pública y privada.
- Lo cifrado con una se descifra con la otra (según uso).
- Permite intercambio de claves y firmas.
- Más lento que simétrico.
- Ejemplos (a nivel nombre): RSA.

#### Hash criptográfico
- Función de una vía que produce un resumen (digest).
- Sirve para verificar integridad.
- Propiedades deseadas: resistencia a colisiones, preimagen.
- Ejemplos (nombres): SHA-2/SHA-256.

#### Firma digital (concepto)
- Se firma (normalmente sobre hash) con clave privada.
- Se verifica con clave pública.
- Aporta autenticidad, integridad y no repudio.

#### Certificados y PKI (concepto)
- Un certificado vincula una identidad con una clave pública.
- Una CA (autoridad certificadora) lo emite/valida.
- Base de HTTPS/TLS.

### 8.2.2 Autenticación e intercambio de claves (idea)
- Combinar asimétrico para autenticar/intercambiar clave + simétrico para cifrar datos (rendimiento).
- TLS usa este enfoque.

### 8.2.3 Spoofing (suplantación)
**Spoofing:** hacerse pasar por otra entidad.
Ejemplos:
- **ARP spoofing/poisoning:** enviar respuestas ARP falsas para asociar la IP de la víctima/gateway a la MAC del atacante (MITM).
- **IP spoofing:** falsificar IP origen.
- **DNS spoofing/cache poisoning:** inyectar respuestas DNS falsas.

**Contramedidas (nombrar alguna):**
- Validación/autenticación (DNSSEC, TLS), tablas estáticas/inspección (ARP), filtrado, detección en red.

### 8.2.4 Disrupción (DoS/DDoS)
- **DoS:** ataque para agotar recursos (CPU, ancho de banda, memoria, conexiones).
- **DDoS:** DoS distribuido desde muchas máquinas (botnet).
- Impacta la **disponibilidad**.

Contramedidas generales: filtrado, rate limiting, firewall/IPS, mitigación anti-DDoS, redundancia.

---

## 8.3 Seguridad en protocolos (mencionar según diapositivas)

### 8.3.1 TLS (HTTPS)
- Proporciona confidencialidad, integridad y autenticación del servidor (y opcionalmente cliente).
- Usado en HTTPS.

### 8.3.2 IPsec (concepto)
- Seguridad a nivel de red.
- Puede proveer autenticación, integridad y confidencialidad.
- Usado en VPNs.

### 8.3.3 DNSSEC
- Firma registros DNS para validar autenticidad/integridad.
- No cifra la consulta (eso lo hacen DoT/DoH).

### 8.3.4 VPN
- Crea un túnel seguro sobre una red no confiable (Internet).
- Usa cifrado/autenticación (a menudo IPsec o TLS).

---

## 8.4 Firewalls, DMZ e IDS/IPS (MUY IMPORTANTE)

### 8.4.1 Firewall
**Definición:** dispositivo/software que controla el tráfico de red según reglas de seguridad.

**Funciones:**
- Filtrar tráfico entrante/saliente.
- Separar redes (interna/externa).
- Aplicar políticas.

**Tipos (a nivel examen):**
- **Filtro de paquetes:** revisa IP/puertos/protocolo.
- **Stateful (con estado):** considera estado de la conexión.
- **Firewall de aplicación/proxy:** inspecciona a nivel de aplicación.

### 8.4.2 DMZ (Zona Desmilitarizada)
- Subred intermedia entre Internet y red interna.
- Se colocan servidores públicos (web, correo) para reducir riesgo a la red interna.
- Si se compromete la DMZ, no se expone directamente la LAN interna.

### 8.4.3 IDS / IPS
- **IDS (Intrusion Detection System):** detecta actividad sospechosa y alerta.
- **IPS (Intrusion Prevention System):** detecta y además bloquea.
- Puede ser basado en host (HIDS) o red (NIDS).

**Diferencia firewall vs IDS (simple):**
- Firewall aplica reglas de filtrado predefinidas.
- IDS analiza patrones/comportamientos para detectar intrusiones (y alertar).

---

## Repaso final ultra-rápido (lo que sí o sí debes poder explicar)

### Capa de Red
- Datagramas vs circuitos virtuales.
- Dijkstra / flooding / distance vector / link state.
- Conteo al infinito (DV) y por qué LS converge mejor.
- Congestión vs control de flujo.
- IPv4: campos clave + NAT.
- ARP, DHCP, ICMP.
- OSPF vs BGP.

### Transporte
- TCP handshake (3 vías) y cierre.
- Cabecera TCP (SEQ, ACK, flags, window).
- Control de flujo (rwnd) y congestión (cwnd, slow start, AIMD).
- UDP: simple, rápido, sin garantías.
- QUIC: transporte moderno sobre UDP (HTTP/3), menor latencia.

### Aplicación
- DNS: jerárquico, resolución iterativa/recursiva, registros.
- SMTP vs POP3/IMAP.
- HTTP request/response, métodos y códigos.
- HTTP/1.1 vs HTTP/2 vs HTTP/3, HTTPS/TLS.

### Seguridad
- CIA + autenticación/no repudio.
- Simétrico vs asimétrico, hash, firma, certificado.
- Spoofing y DoS/DDoS.
- Firewall, DMZ, IDS.

---

## Plantilla de respuesta tipo examen (úsala siempre)

**Tema:** ______________________

1. **Definición:**  
2. **Objetivo / problema que resuelve:**  
3. **Cómo funciona (pasos):**  
   - 
   - 
   - 
4. **Elementos/campos/protocolos involucrados:**  
5. **Ventajas / desventajas / comparación:**  
6. **Ejemplo corto:**  

---

## Mini simulacro (para el Día 4, 30–45 min)
1. Explique la diferencia entre servicio sin conexión y orientado a conexión en la capa de red.
2. Describa el algoritmo de estado de enlace y nombre un protocolo que lo use.
3. ¿Qué es NAT y qué problema genera/resuelve?
4. Describa el proceso DHCP (DORA).
5. Explique el establecimiento de conexión TCP.
6. Compare UDP y TCP.
7. Explique cómo TCP controla la congestión.
8. Describa la resolución DNS de un nombre.
9. Diferencie HTTP/2 y HTTP/3.
10. Explique qué son firewall, DMZ e IDS y cómo se relacionan.  
