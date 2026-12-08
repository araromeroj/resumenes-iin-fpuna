# Capítulo 5 — Capa de Red (guía de estudio para examen teórico)

> **Fuente principal:** diapositivas del profe (Cap. 5).  
> **Apoyo:** Tanenbaum 6ta ed., Cap. 5.

---

## 5.1 Diseño de la capa de red (IMPRESCINDIBLE)

### 5.1.1 ¿Qué hace la capa de red?
- **Función:** transportar paquetes desde un origen hasta un destino a través de **múltiples redes/enlaces** (posiblemente atravesando routers).
- **Dónde actúa:** es común a hosts y routers (a diferencia de enlace/física que es por salto).
- **Problemas clave:** direccionamiento/ruteo, interconexión de redes, congestión, calidad de servicio.

**Idea de examen:** "La capa de red se encarga del encaminamiento y reenvío de paquetes extremo a extremo entre redes."

### 5.1.2 Conmutación de paquetes store-and-forward
- **Store-and-forward (almacenamiento y reenvío):** el router recibe el paquete **completo**, verifica errores (Capa 2) y recién entonces lo reenvía por el siguiente enlace según su tabla.
- Implica **retardo de procesamiento/cola/transmisión** por salto.
- Contrasta con conmutación de circuitos (donde se reserva un camino antes de enviar datos).

**Qué mencionar en examen:** paquete completo antes de reenviar + decisión de salida basada en tabla de enrutamiento.

### 5.1.3 Servicios ofrecidos a la capa de transporte
Dos modelos de servicio:
1. **Sin conexión (datagramas)**
   - Cada paquete se trata de forma independiente.
   - Cada paquete lleva la **dirección destino completa**.
   - La red no garantiza orden ni entrega (depende de protocolos superiores).
   - Ejemplo típico: **IP**.
2. **Orientado a conexión (circuitos virtuales)**
   - Se establece una conexión lógica (circuito virtual, VC) antes de enviar datos.
   - Los paquetes llevan una **etiqueta/identificador de VC** (no necesariamente la dirección completa en cada salto).
   - Los routers mantienen estado por conexión.
   - Ejemplos mencionados en entorno de redes: Frame Relay, ATM, MPLS (y también VLANs como concepto de conmutación/segmentación en otro contexto).

**Objetivos de diseño del servicio (importante):**
- Independiente de la tecnología de routers.
- Aislar a transporte de la cantidad/tipo/topología de routers.
- Esquema de direccionamiento uniforme para transporte.

### 5.1.4 Implementación del servicio sin conexión (datagramas)
**Funcionamiento:**
1. La aplicación genera datos.
2. Transporte agrega su encabezado y pasa a red.
3. Red puede fragmentar si hace falta y envía paquetes como datagramas.
4. Cada router consulta su **tabla de enrutamiento** (destino -> línea/siguiente salto) y reenvía.
5. Paquetes de un mismo flujo pueden seguir **rutas diferentes** (por cambios de tabla o balanceo) y llegar desordenados.

**Características:**
- No requiere establecimiento previo.
- Más robusto ante fallas (se puede rerutar paquete a paquete).
- La red es “simple”, la inteligencia de control va más en los extremos (filosofía Internet).

### 5.1.5 Implementación del servicio orientado a conexión (circuitos virtuales)
**Funcionamiento:**
1. Fase de **establecimiento**: se elige una ruta y se crean entradas de VC en cada router.
2. Cada paquete lleva un identificador de VC (etiqueta).
3. Cada router reenvía según tabla de VC (puerto/etiqueta de entrada -> puerto/etiqueta de salida).
4. Fase de **liberación**: se eliminan entradas.

**Características:**
- Mantiene orden de paquetes dentro del VC.
- Puede facilitar QoS/reserva de recursos.
- Requiere estado en routers y señalización.

### 5.1.6 Comparación datagramas vs circuitos virtuales (muy preguntable)
| Aspecto | Datagramas (sin conexión) | Circuitos virtuales (orientado a conexión) |
|---|---|---|
| Establecimiento | No | Sí |
| Direccionamiento en paquete | Dirección destino completa | Etiqueta/ID de VC |
| Estado en routers | No por conexión (tabla de ruteo) | Sí, por VC |
| Ruta | Puede cambiar por paquete | Fijada al establecer (en general) |
| Orden de llegada | No garantizado | Normalmente garantizado |
| Tolerancia a fallas | Alta (reruteo fácil) | Requiere reestablecer VC |
| QoS/reserva | Más difícil | Más natural |
| Ejemplo | IP | ATM/Frame Relay/MPLS (concepto de etiquetas) |

**Frase útil:** “IP usa datagramas; MPLS introduce conmutación por etiquetas similar a VC dentro de redes IP.”

---

## 5.2 Algoritmos de enrutamiento (IMPRESCINDIBLE)

### 5.2.0 Conceptos base
- **Ruteo (routing):** decide rutas/caminos (construye tablas).
- **Reenvío (forwarding):** mueve un paquete de entrada a salida usando la tabla.
- **Objetivos deseables:** corrección, simplicidad, robustez, estabilidad, equidad y eficiencia.
- Se modela la red como **grafo** (nodos=routers, aristas=enlaces con costo).
- Métricas posibles: número de saltos, retardo, ancho de banda, costo, carga.

### 5.2.1 Principio de optimalidad
- Si el camino óptimo de `I` a `K` pasa por `J`, entonces la porción `J -> K` de ese camino también es óptima.
- Base teórica de algoritmos de camino más corto y de la idea de **árbol sumidero (sink tree)**.

### 5.2.2 Algoritmo del camino más corto (Dijkstra / Shortest Path)
**Qué hace:** calcula el camino de menor costo desde un origen al resto.

**Idea de funcionamiento (Dijkstra):**
1. Inicializar distancias: origen=0, demás=∞.
2. Elegir el nodo no visitado con menor distancia.
3. “Relajar” vecinos: si `dist(u) + costo(u,v) < dist(v)`, actualizar.
4. Repetir hasta visitar todos.

**Uso:** base de enrutamiento por estado de enlace (OSPF usa SPF/Dijkstra).

**Para mencionar:** requiere conocer topología/costos (en LS se difunden estados de enlace).

### 5.2.3 Inundación (Flooding)
**Funcionamiento:** cada router reenvía un paquete entrante por **todas** las líneas excepto por la que llegó.

**Ventajas:**
- Muy robusto.
- Llega por el camino más corto (y por otros también).
- Útil para distribuir información de control (ej. LSPs en link-state).

**Problemas:** genera muchísimos duplicados/carga.

**Mecanismos para limitar:**
- Número de secuencia para no reenviar duplicados.
- TTL/contador de saltos.

### 5.2.4 Enrutamiento por vector de distancia (Distance Vector)
**Idea:** cada router conoce el costo a sus vecinos y mantiene un vector (tabla) con “distancia al destino y próximo salto”. Intercambia su vector con vecinos periódicamente.

**Algoritmo (Bellman-Ford distribuido):**
- Para cada destino X, el costo desde A vía vecino V es: `costo(A,V) + costo(V,X)`.
- Se elige el mínimo.

**Ejemplo clásico:** RIP (Routing Information Protocol).

**Ventajas:** simple, distribuido.
**Desventajas:**
- Convergencia lenta.
- **Conteo al infinito** ante fallas (los routers se pasan información desactualizada y aumentan el costo progresivamente).
- En RIP se usa “infinito” = 16 saltos (límite).

**Cómo explicarlo en examen (resumen):**
“Cada router anuncia su tabla a vecinos; actualiza distancias usando Bellman-Ford. Si cae un enlace, puede producir conteo al infinito por propagación lenta de malas noticias.”

### 5.2.5 Enrutamiento por estado de enlace (Link State)
**Idea:** cada router conoce (o construye) el mapa de la red y calcula rutas con Dijkstra.

**Pasos típicos:**
1. Descubrir vecinos y medir costo del enlace.
2. Construir un paquete de estado de enlace (LSP).
3. **Inundar** LSPs a todos los routers.
4. Cada router arma la base de datos de topología.
5. Ejecutar Dijkstra para obtener rutas/siguiente salto.

**Ejemplos:** OSPF, IS-IS.

**Ventajas:** converge más rápido, evita conteo al infinito típico de DV.
**Costo:** más complejidad y más memoria/CPU.

### 5.2.6 Enrutamiento jerárquico
- Se divide la red en regiones/áreas para reducir tamaño de tablas y tráfico de control.
- Los routers conocen en detalle su área y rutas resumidas hacia otras.
- **Ventaja:** escalabilidad.
- **Desventaja:** rutas pueden no ser óptimas globalmente (pero se gana eficiencia).

### 5.2.7 Enrutamiento de difusión (Broadcast)
Enviar un paquete a todos los nodos. Métodos:
- Envío individual (ineficiente).
- Inundación.
- **Multidestino** (lista de destinos).
- **Árbol de expansión (spanning tree)** / reverse path forwarding (según implementación): eficiente si se conoce topología.

### 5.2.8 Enrutamiento multidifusión (Multicast)
Enviar a un **grupo** de hosts (no a todos).
- Se usan árboles de distribución multicast (compartidos o por fuente).
- Más eficiente que múltiples unicast cuando hay varios receptores.
- Se apoya en protocolos como IGMP (gestión de grupos en LAN) y PIM (enrutamiento multicast en Internet, a nivel conceptual).

### 5.2.9 Anycast
- Un mismo identificador/dirección lógica representa **varios destinos posibles**; se entrega al “más cercano” según métrica de ruteo.
- Útil para servicios replicados (ej. DNS/servidores cercanos).

### Comparación rápida DV vs LS (para examen)
| Aspecto | Vector de distancia | Estado de enlace |
|---|---|---|
| Información | Distancias a destinos vía vecinos | Estado de enlaces/topología |
| Intercambio | Con vecinos | Inundación a toda el área |
| Algoritmo | Bellman-Ford distribuido | Dijkstra |
| Convergencia | Más lenta | Más rápida |
| Problema típico | Conteo al infinito | Mayor complejidad/costo |
| Ejemplo | RIP | OSPF/IS-IS |

---

## 5.3 Control de congestión / manejo de tráfico (IMPRESCINDIBLE)

### 5.3.1 Congestión
- **Congestión:** ocurre cuando la carga ofrecida supera la capacidad de la red/routers (colas se llenan).
- Síntomas: aumento de retardo, pérdida de paquetes, caída del throughput útil.
- **Congestión ≠ control de flujo**:
  - Control de flujo: evita que un emisor rápido desborde a un receptor.
  - Congestión: problema de capacidad de la red (múltiples fuentes/routers).

### 5.3.2 Enfoques de manejo de tráfico
(El nombre exacto puede variar en la slide, pero la idea es esta)
- **Provisionamiento / capacidad:** agregar recursos.
- **Enrutamiento consciente del tráfico:** elegir rutas considerando carga.
- **Control de admisión:** no aceptar nuevo tráfico si empeorará la congestión (común en QoS/VC).
- **Regulación de tráfico (traffic shaping):** limitar tasa/ráfagas en la fuente.
- **Desprendimiento de carga (load shedding):** descartar paquetes cuando no hay más remedio.
- **Políticas de cola / notificación:** RED/ECN, paquetes reguladores (choke packets) (si se menciona).

### 5.3.3 Técnicas que conviene saber explicar
- **Traffic-aware routing:** cambia métricas/rutas según congestión (cuidado con oscilaciones).
- **Admission control:** “¿hay recursos suficientes?” si no, rechazar conexiones/flows.
- **Traffic shaping:** leaky bucket / token bucket (concepto: suavizar ráfagas).
- **Load shedding:** descartar; decidir qué descartar (p. ej. en multimedia, perder frames menos importantes).

---

## 5.4 Calidad de servicio (QoS) (MUY IMPORTANTE)

### 5.4.1 Requisitos de aplicaciones
Parámetros típicos:
- **Ancho de banda**
- **Retardo (latencia)**
- **Jitter (variación del retardo)**
- **Pérdida**
Aplicaciones diferentes toleran diferente cosa (voz en tiempo real tolera poca pérdida pero requiere bajo retardo/jitter; transferencia de archivos requiere cero errores pero tolera retardo).

### 5.4.2 Modelado de tráfico / programación de paquetes
- **Scheduling (programación de colas):** decide qué paquete sale primero.
  - FIFO
  - Prioridades
  - Fair Queueing / WFQ (idea: repartir equitativamente)
- Influye en retardo y equidad.

### 5.4.3 Servicios Integrados (IntServ)
- Modelo orientado a flujos con **reserva de recursos**.
- Usa señalización (RSVP) para reservar.
- Puede dar buenas garantías, pero **no escala bien** en redes grandes (estado por flujo).

### 5.4.4 Servicios Diferenciados (DiffServ)
- Clasifica paquetes en **clases** (marcado en campo DSCP en IP).
- Los routers aplican un comportamiento por salto (PHB) según la clase.
- **Escala mejor** (no estado fino por flujo en el núcleo).
- Ofrece QoS “aproximada” por clases, no garantía estricta por flujo como IntServ.

**Comparación IntServ vs DiffServ (típica):**
| Aspecto | IntServ | DiffServ |
|---|---|---|
| Granularidad | Por flujo | Por clase |
| Reserva | Sí (RSVP) | No necesariamente |
| Estado en routers | Alto | Bajo |
| Escalabilidad | Baja | Alta |
| Garantía | Más fuerte | Más laxa |

---

## 5.5 Internetworking (complementario pero útil)

### 5.5.1 Problema
Interconectar redes heterogéneas (diferentes MTU, direccionamiento, servicios, tiempos, etc.).

### 5.5.2 Diferencias entre redes
Pueden diferir en: servicio ofrecido, direccionamiento, tamaño máximo de paquete, orden, confiabilidad, QoS, etc.

### 5.5.3 Soluciones
- **Routers/gateways** para interconectar.
- **Tunneling:** encapsular un paquete de una red como carga útil en otra red para atravesarla.
- **Fragmentación:** dividir paquetes cuando el MTU del siguiente enlace es menor.
  - IPv4 permite fragmentación (en routers, y también origen); IPv6 evita fragmentación en routers (se espera que el origen ajuste MTU).

---

## 5.6 SDN (Software Defined Networking) (complementario)

- **Idea central:** separar **plano de control** (decide rutas/políticas) del **plano de datos** (reenvía paquetes).
- Controlador SDN centralizado lógicamente programa switches/routers.
- **Ventajas:** gestión centralizada, flexibilidad, automatización, innovación más rápida.
- **Plano de datos programable:** dispositivos que aplican reglas (match-action).

---

## 5.7 Capa de red en Internet (IMPRESCINDIBLE)

### 5.7.1 IPv4 — Cabecera (saber campos clave)
Campos importantes a poder explicar:
- **Version** (4)
- **IHL** (longitud de cabecera)
- **DS/ToS (servicios diferenciados)**: clasificación/QoS
- **Total Length**: tamaño total del datagrama
- **Identification, Flags (DF/MF), Fragment Offset**: fragmentación/reensamblado
- **TTL**: evita bucles; decrementa en cada salto
- **Protocol**: indica protocolo superior (TCP/UDP/ICMP, etc.)
- **Header Checksum**: verificación de cabecera
- **Source/Destination Address**: direcciones IP origen/destino
- **Options** (raras): extensión

**Tip de examen:** si te piden “explicar cabecera IPv4”, nombra 6-10 campos y su función.

### 5.7.2 Direccionamiento IPv4 y NAT
- Dirección IPv4: 32 bits, identifica interfaz en red IP.
- Notación decimal con puntos.
- Subredes/CIDR (idea): prefijo de red + parte de host.
- Direcciones especiales: loopback, broadcast, privadas, etc. (saber que existen y para qué).

**NAT (Network Address Translation):**
- **Problema que resuelve:** escasez de IPv4 / uso de direcciones privadas.
- **Cómo funciona:** el router NAT traduce IP privada:puerto a IP pública:puerto y mantiene una tabla de traducciones.
- **Tipos (si aparecen):** estática, dinámica, PAT/NAT sobrecarga.
- **Limitaciones/objeciones:** rompe modelo extremo-a-extremo, complica servidores entrantes, algunas aplicaciones/protocolos.

### 5.7.3 IPv6 (lo esencial)
**Motivaciones:** espacio de direcciones mucho mayor, simplificación de cabecera, mejor soporte para extensiones.

Diferencias clave frente a IPv4 (nivel examen):
- Direcciones de 128 bits.
- Cabecera base más simple.
- No hay checksum de cabecera.
- Fragmentación no la hacen routers (la hace el origen; se usan extensiones/Path MTU Discovery).
- Soporte nativo para autoconfiguración (concepto).

### 5.7.4 Protocolos de control: ICMP, ARP, DHCP

#### ICMP (Internet Control Message Protocol)
- Mensajes de control y error de IP (ej. destino inalcanzable, time exceeded, echo request/reply).
- Usado por herramientas como `ping` y `traceroute` (conceptual).
- No corrige errores; informa.

#### ARP (Address Resolution Protocol)
- **Problema:** en una LAN se necesita la MAC para enviar la trama.
- **Función:** resolver IP -> MAC dentro de la misma red local.
- **Funcionamiento:**
  1. Host A busca en su tabla ARP.
  2. Si no está, envía ARP Request en broadcast: “¿quién tiene IP X?”
  3. El dueño responde ARP Reply unicast con su MAC.
  4. A guarda en caché (tabla ARP).
- **ARP spoofing/poisoning** (se retoma en seguridad): respuestas falsas para desviar tráfico.

#### DHCP (Dynamic Host Configuration Protocol)
- **Función:** asignar configuración IP automáticamente (IP, máscara, gateway, DNS).
- **Proceso típico (DORA):**
  1. **Discover** (cliente broadcast)
  2. **Offer** (servidor ofrece)
  3. **Request** (cliente solicita una oferta)
  4. **Ack** (servidor confirma)
- Puede haber varios servidores; la concesión tiene tiempo (lease).

### 5.7.5 MPLS (importante en diapositivas)
- **Multiprotocol Label Switching:** reenvío basado en etiquetas, no solo en IP destino.
- Inserta una etiqueta (label) entre L2 y L3 (concepto).
- **Ventajas:** ingeniería de tráfico, encaminamiento rápido, VPNs, QoS.
- Se parece a circuitos virtuales por uso de etiquetas.

### 5.7.6 OSPF (interior / dentro de un AS)
- Protocolo de gateway interior (IGP), **link-state**.
- Usa inundación de LSAs y Dijkstra (SPF).
- Organiza redes grandes en **áreas** (área backbone 0) para escalar.
- Métrica basada en costo (a menudo relacionado a ancho de banda).

### 5.7.7 BGP (exterior / entre AS)
- Protocolo de gateway exterior (EGP), usado entre sistemas autónomos (AS).
- Enrutamiento basado en **políticas** (no solo métrica técnica).
- Intercambia rutas/anuncios de prefijos; selecciona rutas según atributos/políticas.
- Fundamental para el funcionamiento de Internet global.

### 5.7.8 Multidifusión en Internet (complementario)
- Usa grupos multicast y protocolos como IGMP (hosts-router) y PIM (entre routers).
- Objetivo: entregar eficientemente a múltiples receptores.

---

## Respuestas cortas modelo (para practicar)

### “Explique datagrama vs circuito virtual”
Un servicio de datagramas envía paquetes independientes con la dirección destino completa, sin establecimiento previo; pueden seguir rutas distintas y llegar desordenados. Un circuito virtual establece previamente un camino lógico, asigna una etiqueta a los paquetes y mantiene estado en los routers; conserva el orden y facilita QoS, pero requiere señalización y es menos flexible ante fallas.

### “Explique vector de distancia”
Cada router mantiene una tabla con el costo estimado a cada destino y el siguiente salto. Periódicamente intercambia su vector con vecinos y actualiza sus rutas usando Bellman-Ford: elige el vecino que minimiza costo al destino. Es simple, pero puede converger lento y sufrir conteo al infinito; RIP es un ejemplo (infinito=16).

### “Explique link-state”
Cada router descubre vecinos, genera un paquete de estado de enlace y lo inunda por la red. Con esa información construye un mapa de topología y ejecuta Dijkstra para calcular caminos más cortos. Converge rápido y escala mejor con áreas (OSPF), aunque consume más CPU/memoria.

### “¿Para qué sirve DHCP y cómo funciona?”
DHCP asigna automáticamente parámetros de red. Funciona con DORA: el cliente envía Discover (broadcast), el servidor responde Offer, el cliente pide con Request y el servidor confirma con Ack, incluyendo IP, máscara, gateway y DNS por un tiempo de concesión.
