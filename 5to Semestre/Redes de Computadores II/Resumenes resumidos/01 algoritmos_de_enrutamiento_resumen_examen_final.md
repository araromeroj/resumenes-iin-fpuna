# Algoritmos de Enrutamiento (Capa de Red - Tanenbaum)

## 1. Clasificacion y Listado General

Los algoritmos de enrutamiento son los encargados de decidir por cual linea de salida se debe transmitir un paquete entrante. Segun el enfoque de Andrew S. Tanenbaum, se dividen principalmente en dos grandes categorias (No Adaptativos y Adaptativos) y abarcan diversas tecnicas fundamentales para una red unica y modelos de entrega especiales:

1. **Enrutamiento del Camino Mas Corto (Shortest Path Routing - Algoritmo de Dijkstra)**
2. **Inundacion (Flooding)**
3. **Enrutamiento por Vector de Distancia (Distance Vector Routing / Bellman-Ford distribuido)**
4. **Enrutamiento por Estado de Enlace (Link State Routing)**
5. **Enrutamiento Jerarquico (Hierarchical Routing)**
6. **Enrutamiento por Difusion (Broadcast Routing)**
7. **Enrutamiento Multidifusion (Multicast Routing)**
8. **Enrutamiento Anycast (Anycast Routing)**
9. **Enrutamiento por Vector de Ruta (Path Vector Routing - BGP)** *(Enrutamiento entre dominios)*

*Nota fundamental: Todos los algoritmos optimos se basan en el **Principio de Optimalidad** (Bellman, 1957), el cual establece que si el enrutador $J$ esta en la ruta optima del enrutador $I$ al enrutador $K$, entonces la ruta optima de $J$ a $K$ tambien sigue exactamente la misma trayectoria.*

---

## 2. Desglose de Cada Algoritmo

### 2.1. Algoritmo del Camino Mas Corto (Dijkstra)
* **Naturaleza:** Estatico / No adaptativo (base matematica para otros algoritmos).
* **Funcionamiento:** Construye un grafo de la red donde los nodos son enrutadores y las aristas son enlaces con un peso o costo asignado (distancia geografica, numero de saltos, retardo medio, ancho de banda inverso). Calcula la ruta de menor costo desde un nodo origen hacia todos los demas destinos.
* **Mecanismo:** Utiliza etiquetas en cada nodo con el formato `(distancia, nodo_predecesor)`. Inicialmente todas las distancias son $\infty$ (provisionales) excepto el origen ($0$). En cada paso, selecciona el nodo provisional con menor distancia, lo marca como **permanente** y actualiza las distancias de sus vecinos.
* **Limitacion:** Requiere conocer la topologia completa de la red de antemano.

### 2.2. Inundacion (Flooding)
* **Naturaleza:** Estatico / Local.
* **Funcionamiento:** Cada paquete entrante se reenvia por **todas** las lineas de salida, excepto por la linea por la cual llego.
* **Control de duplicados:** Genera una cantidad infinita de paquetes si no se controla. Se mitiga incluyendo un **contador de saltos (hop counter)** en la cabecera que disminuye en cada salto (descartandose al llegar a $0$) o manteniendo un registro de numeros de secuencia por origen para ignorar paquetes ya vistos (inundacion selectiva).
* **Ventajas y Usos:** Es extremadamente robusto (ideal para redes militares donde se destruyen nodos), no requiere configuracion ni tablas, y siempre encuentra el camino mas corto porque prueba todas las rutas en paralelo. Se usa como base para distribuir paquetes de estado de enlace y en redes inalambricas.

### 2.3. Enrutamiento por Vector de Distancia (Distance Vector)
* **Naturaleza:** Dinamico / Adaptativo (tambien llamado algoritmo distribuido de Bellman-Ford).
* **Funcionamiento:** Cada enrutador mantiene una tabla (un vector) con dos datos por cada destino de la red: la **linea de salida preferida** y la **distancia estimada** (saltos, retardo, etc.).
* **Mecanismo:** Periodicamente, cada enrutador envia su vector completo exclusivamente a sus **vecinos directos**. Al recibir el vector de un vecino $X$, el enrutador suma el costo de llegar a $X$ mas la distancia reportada por $X$ hacia cada destino $i$, quedandose con el valor minimo.
* **Problema critico (Cuenta hasta el infinito):** Converge rapidamente ante buenas noticias (un enlace nuevo o mas rapido), pero converge muy lento ante malas noticias (caida de un enlace o nodo), creando bucles de enrutamiento temporales donde los costos suben incrementalmente.
* **Protocolos reales:** RIP (Routing Information Protocol), ARPANET original.

### 2.4. Enrutamiento por Estado de Enlace (Link State)
* **Naturaleza:** Dinamico / Adaptativo. Creado para reemplazar al vector de distancia y solucionar la lenta convergencia.
* **Funcionamiento:** Cada enrutador construye un mapa completo de toda la red y calcula las rutas de forma independiente. Se divide en cinco pasos obligatorios:
  1. Descubrir a sus vecinos mediante paquetes `HELLO`.
  2. Medir el costo o retardo hacia cada vecino (por ejemplo, enviando paquetes `ECHO` y midiendo el tiempo de ida y vuelta dividido por dos).
  3. Construir un **Paquete de Estado de Enlace (LSP)** con su identidad, numero de secuencia, edad y la lista de vecinos con sus costos.
  4. Distribuir el LSP a **todos** los enrutadores de la red utilizando inundacion controlada (con numeros de secuencia y edad para evitar bucles y datos obsoletos).
  5. Ejecutar localmente el **algoritmo de Dijkstra** para calcular las tablas de enrutamiento.
* **Protocolos reales:** OSPF (Open Shortest Path First), IS-IS.

### 2.5. Enrutamiento Jerarquico
* **Naturaleza:** Estructural / Escalabilidad.
* **Funcionamiento:** A medida que las redes crecen, las tablas de enrutamiento consumen demasiada memoria, CPU y ancho de banda. La red se divide en **regiones** (y estas en grupos, zonas, etc.).
* **Mecanismo:** Los enrutadores conocen todos los detalles de como enrutar paquetes dentro de su propia region, pero desconocen la estructura interna de otras regiones; para ellas, solo mantienen una entrada hacia el enrutador frontera correspondiente.
* **Compromiso (Trade-off):** Reduce drasticamente el tamano de las tablas de enrutamiento, pero aumenta la longitud promedio de las rutas (las rutas dejan de ser estrictamente optimas). Kamoun y Kleinrock demostraron que el numero optimo de niveles para una red de $N$ enrutadores es $\ln(N)$.

### 2.6. Enrutamiento por Difusion (Broadcast)
* **Naturaleza:** Entrega uno-a-todos.
* **Funcionamiento:** Envia un paquete desde un origen hacia todos los destinos de la red simultaneamente.
* **Metodos principales:**
  * *Envio de paquetes distintos a cada destino:* Desperdicia ancho de banda y requiere que el origen conozca todas las direcciones.
  * *Enrutamiento multidestino:* El paquete lleva una lista de destinos; los enrutadores bifurcan el paquete segun las lineas de salida necesarias.
  * *Inundacion:* Simple pero genera demasiados duplicados.
  * *Reenvio por camino inverso (Reverse Path Forwarding):* Un enrutador reenvia un paquete de difusion solo si llego por la linea que el mismo utilizaria para enviar paquetes hacia el origen.
  * *Arbol de expansion (Spanning Tree):* Utiliza un subgrafo sin bucles que conecta todos los nodos. Es el metodo mas eficiente en ancho de banda (cero paquetes duplicados), pero requiere que los enrutadores conozcan el arbol.

### 2.7. Enrutamiento Multidifusion (Multicast)
* **Naturaleza:** Entrega uno-a-muchos (a un grupo especifico).
* **Funcionamiento:** Envia mensajes a grupos bien definidos que son grandes pero menores que la red completa. Requiere gestion de membresia de grupos.
* **Mecanismo:** Se construyen arboles de expansion por grupo (arboles basados en el origen o arboles compartidos/nucleo) y se realiza una **poda (pruning)** de las ramas que no contienen miembros del grupo interesado para evitar trafico innecesario.

### 2.8. Enrutamiento Anycast
* **Naturaleza:** Entrega uno-al-mas-cercano de un grupo.
* **Funcionamiento:** Varios nodos (por ejemplo, servidores DNS replicados) comparten exactamente la **misma direccion de red**.
* **Mecanismo:** No requiere un algoritmo nuevo. Tanto Vector de Distancia como Estado de Enlace funcionan de forma nativa: al ver la misma direccion en multiples ubicaciones, los enrutadores simplemente calculan la ruta mas corta hacia la instancia que este topologicamente mas cerca.

### 2.9. Enrutamiento por Vector de Ruta (Path Vector)
* **Naturaleza:** Interdominio (entre Sistemas Autonomos - AS).
* **Funcionamiento:** Similar al vector de distancia, pero en lugar de anunciar solo el costo numerico hacia un destino, cada enrutador anuncia la **ruta completa** (la secuencia exacta de Sistemas Autonomos por los que pasa el trafico).
* **Ventajas:** Permite aplicar politicas de enrutamiento (ej. evitar pasar por un pais o competidor) y elimina por completo el problema de cuenta hasta el infinito, ya que un enrutador descarta inmediatamente cualquier ruta que ya contenga su propio numero de AS (prevencion total de bucles).
* **Protocolo real:** BGP (Border Gateway Protocol).

---

## 3. Cuadro Comparativo para Examen Final

| Algoritmo | Tipo / Alcance | Conocimiento de Topologia | Informacion Intercambiada | Velocidad de Convergencia | Uso de Recursos (CPU / Memoria / Red) | Problema Principal | Protocolo / Ejemplo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Camino Mas Corto (Dijkstra)** | Estatico / Base matematica | Global (completa) | Ninguna (calculo centralizado/local) | No aplica (estatico) | Bajo en red, medio en CPU | No se adapta a fallos ni congestion | Base de OSPF |
| **Inundacion (Flooding)** | Estatico / Local | Ninguno (ni siquiera vecinos) | El paquete de datos completo por todas las lineas | Inmediata (prueba todo en paralelo) | Muy alto en ancho de banda (duplicados) | Tormentas de paquetes duplicados | Redes militares, difusion de LSP |
| **Vector de Distancia** | Dinamico / Intradominio | Local (solo vecinos directos) | Vector completo de distancias estimadas a todos los destinos | Lenta ante malas noticias | Bajo en CPU y memoria; medio en red | Cuenta hasta el infinito (bucles lentos) | RIP, ARPANET antigua |
| **Estado de Enlace** | Dinamico / Intradominio | Global (reconstruida por cada nodo) | Paquetes LSP (solo estado y costo de enlaces vecinos) a toda la red | Rapida | Alto en CPU y memoria; bajo en red estable | Complejidad de implementacion y sincronizacion de LSP | OSPF, IS-IS |
| **Jerarquico** | Estructural / Grandes redes | Parcial (detalle local, resumen externo) | Depende del protocolo subyacente | Rapida (aisla fallos por region) | Muy bajo en memoria y CPU | Rutas suboptimas (mas largas) | Areas en OSPF, Internet |
| **Vector de Ruta** | Dinamico / Interdominio | Secuencia de Sistemas Autonomos (AS) | Ruta completa de AS hacia cada prefijo de red | Rapida | Medio en memoria (tablas globales grandes) | Complejidad en configuracion de politicas | BGP |
| **Difusion (Arbol de Expansion)** | Entrega 1-a-todos | Estructura del arbol sin bucles | Paquetes solo por las ramas del arbol | No aplica | Minimo (cero paquetes duplicados) | Requiere mantener el arbol actualizado | STP (nivel 2), Multicast |
| **Anycast** | Entrega 1-al-mas-cercano | Depende del protocolo base (DV o LS) | Direcciones identicas anunciadas desde distintos puntos | Igual al protocolo subyacente | Igual al protocolo subyacente | No garantiza que paquetes sucesivos vayan al mismo servidor | Servidores DNS raiz, CDN |

---

## 4. Puntos Clave de Examen (Preguntas Frecuentes)

* **Diferencia entre Enrutamiento y Reenvio (Forwarding):** El **enrutamiento** es el proceso global de llenar y actualizar las tablas de rutas ejecutando los algoritmos (plano de control). El **reenvio** es la accion local de tomar un paquete que llega a un enrutador, mirar su direccion en la tabla y sacarlo por el puerto correspondiente (plano de datos).
* **Por que se reemplazo Vector de Distancia por Estado de Enlace en ARPANET (1979):** Debido al problema de la **cuenta hasta el infinito**, que provocaba tiempos de convergencia inaceptables cuando caia un enlace troncal.
* **Como evita bucles el Estado de Enlace:** Mediante el uso de **numeros de secuencia** (para descartar paquetes duplicados o viejos) y un campo de **edad (Age)** que decrementa cada segundo para purgar informacion caducada.
* **Como evita bucles el Vector de Ruta (BGP):** Inspeccionando el atributo `AS-PATH`; si el enrutador ve su propio numero de Sistema Autonomo en la ruta anunciada, la descarta de inmediato.