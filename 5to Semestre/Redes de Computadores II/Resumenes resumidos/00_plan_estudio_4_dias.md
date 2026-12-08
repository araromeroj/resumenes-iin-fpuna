# Plan de estudio intensivo (4 días) — Redes de Computadoras II

**Basado en:**
- `1 Final - Redes de Computadoras II - Maxi_261123_194203.pdf` (diapositivas del profesor; **fuente principal de temas**)
- `1. Redes de computadoras - Tanenbaum 6ta.pdf` (base teórica para desarrollar)

**Examen:** teórico (explicar, describir, funcionamiento, citar detalladamente).  
**Objetivo:** cubrir lo más preguntable en 4 días.

---

## Cómo estudiar (método recomendado)
1. **Primero diapositivas**: te marcan el alcance real del examen.
2. **Luego Tanenbaum**: completa definiciones, pasos, ventajas/desventajas y ejemplos.
3. Para cada tema prepara una respuesta tipo examen con esta estructura:
   - **Definición** (1-2 líneas)
   - **Para qué sirve / problema que resuelve**
   - **Cómo funciona** (pasos/flujo)
   - **Componentes/campos importantes** (si aplica)
   - **Ventajas, limitaciones y comparación** (si aplica)
   - **Ejemplo** (si aplica)
4. **Repaso activo**: explicar en voz alta o escribir de memoria (no solo leer).

---

## Lista priorizada

### A. IMPRESCINDIBLE (alta probabilidad) — ~18–20 h
| # | Tema | Qué debes saber explicar | Dónde repasarlo | Tiempo |
|---|---|---|---|---:|
| A1 | Diseño de la capa de red (5.1) | Store-and-forward; datagramas vs circuitos virtuales; implementación; comparación; servicios a transporte. | Slides 5.1.1–5.1.5; Tanenbaum 5.1 | 1.5 h |
| A2 | Algoritmos de enrutamiento (5.2) | Camino más corto (Dijkstra); inundación; vector de distancia (conteo al infinito, RIP); estado de enlace (OSPF/IS-IS idea); jerárquico; broadcast/multicast/anycast. | Slides 5.2.1–5.2.9; Tanenbaum 5.2 | 3.0 h |
| A3 | Congestión/tráfico en red (5.3) | Qué es congestión; técnicas: enrutamiento consciente, control de admisión, regulación, descarte de carga, notificación. | Slides 5.3.x; Tanenbaum 5.3 | 1.5 h |
| A4 | Internet: IPv4/IPv6 + soporte (5.7) | Cabecera IPv4; direccionamiento/NAT; IPv6 (diferencias); ICMP; ARP; DHCP. | Slides 5.7 + IPv4/IPv6/ICMP/ARP/DHCP; Tanenbaum 5.7 | 3.5 h |
| A5 | Enrutamiento en Internet (OSPF/BGP/MPLS) | OSPF (áreas/estado de enlace); BGP (interdominio, política); MPLS (etiquetas). | Slides OSPF/BGP/MPLS; Tanenbaum 5.6/5.7 | 2.0 h |
| A6 | Transporte: servicio y protocolos (6.1–6.2) | Primitivas; sockets (idea); direccionamiento/puertos; establecimiento (3 vías); liberación (2 ejércitos); control de errores/flujo; multiplexación; recuperación. | Slides 6.1–6.2; Tanenbaum 6.1–6.2 | 2.0 h |
| A7 | UDP y TCP (6.4–6.5) | UDP (cabecera/uso); TCP (servicio, cabecera, handshake, cierre, ventana deslizante, timers, congestión, CUBIC). | Slides 6.4–6.5.11; Tanenbaum 6.4–6.5 | 4.0 h |
| A8 | DNS (7.1) | Jerarquía; resolución recursiva/iterativa; registros (A, AAAA, NS, MX, CNAME, SOA, PTR); caching; DoT/DoH/DNSSEC (idea). | Slides 7.1; Tanenbaum 7.1 | 1.5 h |

### B. MUY IMPORTANTE — ~8–9 h
| # | Tema | Qué cubrir | Dónde repasarlo | Tiempo |
|---|---|---|---|---:|
| B1 | QoS / IntServ / DiffServ (5.4) | Requisitos de apps; tráfico; scheduling; admisión; IntServ vs DiffServ. | Slides 5.4; Tanenbaum 5.4 | 1.5 h |
| B2 | Control de congestión en transporte (6.3) | Asignación de ancho de banda; regulación de tasa; inalámbrico. | Slides 6.3; Tanenbaum 6.3 | 1.0 h |
| B3 | QUIC / BBR / futuro de TCP (6.6) | QUIC sobre UDP, handshake, multiplexación; BBR; evolución. | Slides 6.6; Tanenbaum 6.6 | 0.75 h |
| B4 | Correo electrónico (7.2) | Arquitectura; MIME; SMTP; POP3/IMAP. | Slides 7.2; Tanenbaum 7.2 | 1.25 h |
| B5 | Web / HTTP / HTTPS (7.3) | HTTP mensajes/métodos; cookies; HTTP/1.1 vs HTTP/2 vs HTTP/3; HTTPS/TLS. | Slides 7.3; Tanenbaum 7.3 | 2.0 h |
| B6 | Seguridad: fundamentos y amenazas (8.1–8.2) | CIA+autenticación/no repudio; criptografía básica; spoofing; DoS. | Slides 8.1–8.2; Tanenbaum 8 | 2.0 h |
| B7 | Firewalls / IDS / DMZ (8.3–8.4) | Tipos de firewall; DMZ; IDS/IPS; ubicación. | Slides 8.3/8.4; Tanenbaum 8.6 | 0.75 h |

### C. COMPLEMENTARIO — ~3–4 h
| # | Tema | Tiempo |
|---|---|---:|
| C1 | Internetworking / fragmentación / tunneling (5.5) | 0.75 h |
| C2 | SDN (5.6) | 0.5 h |
| C3 | RTP/RTCP y streaming (6.4.3, 7.4) | 1.0 h |
| C4 | Rendimiento de red (6.7) | 0.5 h |
| C5 | Extras (sockets, anycast, multicast Internet, disputas DNS) | 0.75 h |

**Total estimado:** 29–33 h efectivas.

---

## Plan de 4 días (intensivo)

### Día 1 — Capa de Red: fundamentos + ruteo (8 h)
| Bloque | Tema | Tiempo |
|---|---|---:|
| 1 | A1 Diseño de la capa de red (datagramas vs CV, store-and-forward) | 2.0 h |
| 2 | A2 Algoritmos de ruteo (Dijkstra, flooding, DV/RIP, link-state, jerárquico, broadcast/multicast) | 3.0 h |
| 3 | A3 Congestión/tráfico en capa de red | 1.5 h |
| 4 | Repaso activo: comparaciones escritas de memoria | 1.5 h |

### Día 2 — Capa de Red en Internet (8 h)
| Bloque | Tema | Tiempo |
|---|---|---:|
| 1 | A4 IPv4 (cabecera/campos), direccionamiento, NAT | 2.0 h |
| 2 | A4 IPv6 + ICMP | 1.5 h |
| 3 | A4 ARP + DHCP (secuencia de funcionamiento) | 1.5 h |
| 4 | A5 OSPF, BGP, MPLS | 2.0 h |
| 5 | B1 QoS / IntServ / DiffServ (esencial) | 1.0 h |

### Día 3 — Capa de Transporte (8 h)
| Bloque | Tema | Tiempo |
|---|---|---:|
| 1 | A6 Servicio de transporte + elementos de protocolos | 2.0 h |
| 2 | A7 UDP (cabecera, usos) + comparación UDP/TCP | 1.5 h |
| 3 | A7 TCP a fondo (cabecera, handshake, cierre, ventana, timers) | 2.5 h |
| 4 | A7 Congestión TCP (slow start, AIMD, fast retransmit/recovery, CUBIC) | 1.5 h |
| 5 | B2/B3 Congestión transporte + QUIC/BBR | 0.5 h |

### Día 4 — Aplicación + Seguridad + Repaso (8 h)
| Bloque | Tema | Tiempo |
|---|---|---:|
| 1 | A8 DNS (resolución, registros, recursivo/iterativo) | 1.5 h |
| 2 | B4 Correo (SMTP/POP3/IMAP/MIME) | 1.25 h |
| 3 | B5 Web/HTTP/HTTPS/HTTP2-3/cookies | 2.0 h |
| 4 | B6 Seguridad (CIA, amenazas, cripto, spoofing, DoS) | 2.0 h |
| 5 | B7 Firewall/IDS/DMZ | 0.75 h |
| 6 | Repaso final: preguntas tipo examen + fichas rápidas | 0.5 h |

---

## Checklist de preguntas típicas (practicar en voz alta)
- Diferencia entre datagramas y circuitos virtuales.
- ¿Cómo funciona el enrutamiento por vector de distancia y qué es el conteo al infinito?
- ¿Cómo funciona el enrutamiento por estado de enlace?
- Explique la cabecera IPv4 (campos principales) y para qué sirve NAT.
- ¿Cómo obtiene una IP un host? (DHCP) ¿Cómo resuelve una MAC? (ARP)
- Diferencia entre OSPF y BGP.
- Explique el establecimiento y liberación de conexión TCP (3-way handshake / cierre).
- ¿Cómo controla TCP la congestión?
- Diferencia entre UDP y TCP; ¿cuándo usar cada uno?
- ¿Cómo resuelve DNS un nombre? (recursivo/iterativo, tipos de registros)
- Diferencias entre HTTP/1.1, HTTP/2 y HTTP/3; ¿qué aporta HTTPS?
- SMTP vs POP3 vs IMAP.
- Confidencialidad/integridad/disponibilidad + cifrado simétrico vs asimétrico.
- ¿Qué es un firewall, una DMZ y un IDS?

## Archivos de estudio generados
- `01_cap5_capa_de_red.md` — Capa de red (diseño, ruteo, congestión, QoS, Internet/IP, OSPF/BGP/MPLS)
- `02_cap6_transporte_tcp_udp.md` — Transporte (servicios, UDP/TCP, congestión, QUIC/BBR)
- `03_cap7_aplicacion.md` — Aplicación (DNS, correo, Web/HTTP, streaming)
- `04_cap8_seguridad_y_repaso.md` — Seguridad + repaso final tipo examen
