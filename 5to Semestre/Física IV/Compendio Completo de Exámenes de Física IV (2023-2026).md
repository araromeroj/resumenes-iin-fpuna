---
title: Compendio Completo de Exámenes de Física IV (2023-2026)
tags:
  - fisica-iv
  - termodinamica
  - fluidos
  - transferencia-de-calor
  - examenes-resueltos
  - fp-una
author: Asistente Académico
---

# Compendio Completo de Exámenes de Física IV (2023 - 2026)

Este documento contiene la resolución detallada, paso a paso, de todos los exámenes parciales y finales de la asignatura Física IV (Facultad Politécnica - UNA) correspondientes a los años 2023, 2024, 2025 y 2026.

---

# Año 2023

## 1. Primer Examen Parcial - Fila 1 (29/03/2023)

### Tema 1: Verdadero o Falso (Corregir las falsas)

1. **Enunciado:** La cantidad de calor necesaria para aumentar en un grado la temperatura de una unidad de masa de una sustancia se conoce como calor latente.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** La cantidad de calor necesaria para aumentar en un grado la temperatura de una unidad de masa de una sustancia se conoce como **calor específico**.
2. **Enunciado:** Los gases no siempre se comportan idealmente, especialmente a bajas presiones.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** Los gases no siempre se comportan idealmente, especialmente a **altas** presiones (y bajas temperaturas).
3. **Enunciado:** Un sistema cerrado es aislado si no pasa energía por sus fronteras.
   * **Respuesta:** **Verdadero (V)**.
4. **Enunciado:** Si dos sistemas distintos están en equilibrio térmico con un tercero, también tienen que estar en equilibrio térmico entre sí.
   * **Respuesta:** **Verdadero (V)** (Ley Cero de la Termodinámica).
5. **Enunciado:** Si una placa metálica provista de un agujero circular se calienta, se verifica que el diámetro del agujero disminuye.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** Si una placa metálica provista de un agujero circular se calienta, se verifica que el diámetro del agujero **aumenta**.
6. **Enunciado:** Los manómetros miden la presión que está por encima de la presión atmosférica, se basa en la medición de la diferencia de dos niveles de un líquido en un tubo en U.
   * **Respuesta:** **Verdadero (V)**.
7. **Enunciado:** Las moléculas de un gas ideal se mueven en dos direcciones bien definidas.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** Las moléculas de un gas ideal se mueven **al azar en todas direcciones**.
8. **Enunciado:** Manteniendo la presión constante los cambios de estado se realizan a temperatura constante.
   * **Respuesta:** **Verdadero (V)**.
9. **Enunciado:** Calor específico es la energía calorífica necesaria para realizar un cambio de estado por unidad de masa.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** **Calor latente** es la energía calorífica necesaria para realizar un cambio de estado por unidad de masa.

### Tema 2: Problemas

#### Problema 10
Un tanque rígido contiene $25\text{ kg}$ de nitrógeno ($N_2$, masa atómica molar $= 14\text{ g/mol}$, por lo tanto masa molar molecular $M = 28\text{ g/mol}$) en condiciones normales de presión ($1\text{ atm}$) y temperatura ($0^\circ\text{C}$). ¿Cuál será la presión si se extraen $10\text{ kg}$ del gas del recipiente y la temperatura es ahora $20^\circ\text{C}$?

> [!note] Resolución
> **Datos:**
> * $m_1 = 25\text{ kg}$
> * $P_1 = 1\text{ atm}$
> * $T_1 = 0^\circ\text{C} + 273 = 273\text{ K}$
> * $m_2 = 25\text{ kg} - 10\text{ kg} = 15\text{ kg}$
> * $T_2 = 20^\circ\text{C} + 273 = 293\text{ K}$
> * $V = \text{constante}$ (tanque rígido)
>
> **Desarrollo:**
> De la ecuación de estado de los gases ideales:
> $$P V = n R T = \frac{m}{M} R T \implies \frac{P}{m T} = \frac{R}{V M} = \text{constante}$$
>
> Igualando los estados 1 y 2 (la masa molar $M$ se cancela):
> $$\frac{P_1}{m_1 T_1} = \frac{P_2}{m_2 T_2} \implies P_2 = \frac{P_1 \cdot m_2 \cdot T_2}{m_1 \cdot T_1}$$
>
> Sustituyendo los valores:
> $$P_2 = \frac{1\text{ atm} \cdot 15\text{ kg} \cdot 293\text{ K}}{25\text{ kg} \cdot 273\text{ K}} = \frac{4395}{6825} \approx 0,64\text{ atm}$$

#### Problema 11
Un mol de gas ideal, inicialmente a la presión de $5\text{ atm}$, ocupando $8\text{ litros}$, se somete a un proceso isotérmico de expansión hasta llegar a la presión de $1\text{ atm}$. Luego se comprime a presión constante hasta su volumen inicial y, por último, se lleva a su presión original calentándose a volumen constante. Calcular: a) las variables termodinámicas faltantes en cada vértice; b) el trabajo realizado en el ciclo ($\text{atm}\cdot\text{L}$); c) hacer un diagrama presión-volumen.

> [!note] Resolución
> **Datos:** $n = 1\text{ mol}$, $R = 0,082\text{ atm}\cdot\text{L}/(\text{mol}\cdot\text{K})$.
>
> **a) Variables termodinámicas en cada vértice:**
> * **Estado 1:** $P_1 = 5\text{ atm}$, $V_1 = 8\text{ L}$.
>   $$T_1 = \frac{P_1 V_1}{n R} = \frac{5 \cdot 8}{1 \cdot 0,082} = 487,80\text{ K}$$
> * **Estado 2:** Proceso $1 \to 2$ isotérmico ($T_2 = T_1 = 487,80\text{ K}$) hasta $P_2 = 1\text{ atm}$.
>   $$P_1 V_1 = P_2 V_2 \implies V_2 = \frac{5 \cdot 8}{1} = 40\text{ L}$$
> * **Estado 3:** Proceso $2 \to 3$ isobárico ($P_3 = P_2 = 1\text{ atm}$) hasta $V_3 = V_1 = 8\text{ L}$.
>   $$T_3 = \frac{P_3 V_3}{n R} = \frac{1 \cdot 8}{1 \cdot 0,082} = 97,56\text{ K}$$
>
> **b) Trabajo realizado en el ciclo:**
> * Proceso $1 \to 2$ (Isotérmico):
>   $$W_{12} = P_1 V_1 \ln\left(\frac{V_2}{V_1}\right) = 5 \cdot 8 \cdot \ln\left(\frac{40}{8}\right) = 40 \ln(5) = 64,38\text{ atm}\cdot\text{L}$$
> * Proceso $2 \to 3$ (Isobárico):
>   $$W_{23} = P_2 (V_3 - V_2) = 1 \cdot (8 - 40) = -32\text{ atm}\cdot\text{L}$$
> * Proceso $3 \to 1$ (Isocórico):
>   $$W_{31} = 0\text{ atm}\cdot\text{L}$$
> * **Trabajo neto:**
>   $$W_{\text{neto}} = 64,38 - 32 + 0 = 32,38\text{ atm}\cdot\text{L}$$
>
> **c) Diagrama p-V:**
> Curva hiperbólica descendente de $(8\text{ L}; 5\text{ atm})$ a $(40\text{ L}; 1\text{ atm})$, recta horizontal hacia la izquierda hasta $(8\text{ L}; 1\text{ atm})$, y recta vertical ascendente cerrando en $(8\text{ L}; 5\text{ atm})$.

#### Problema 12
Se quiere colocar un remache de acero de $1,871\text{ cm}$ de diámetro en un agujero de $1,869\text{ cm}$ de diámetro que está a $20^\circ\text{C}$, ¿a qué temperatura (en $^\circ\text{C}$) deberá enfriarse el remache? ($\alpha_{\text{acero}} = 12 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$).

> [!note] Resolución
> $$\Delta L = L_0 \cdot \alpha \cdot \Delta T \implies \Delta T = \frac{L - L_0}{L_0 \cdot \alpha}$$
> $$\Delta T = \frac{1,869 - 1,871}{1,871 \cdot 12 \times 10^{-6}} = \frac{-0,002}{2,2452 \times 10^{-5}} = -89,08^\circ\text{C}$$
> $$T_f = T_0 + \Delta T = 20 - 89,08 = -69,08^\circ\text{C}$$

#### Problema 13
Un trozo de hielo de $0,5\text{ kg}$ a $-10^\circ\text{C}$ se coloca en $3\text{ kg}$ de agua a $68^\circ\text{F}$. ¿A qué temperatura y en qué fase quedará la mezcla final? ($c_{\text{hielo}} = 0,5\text{ cal/g}\cdot^\circ\text{C}$, $c_{\text{agua}} = 1\text{ cal/g}\cdot^\circ\text{C}$, $L_f = 80\text{ cal/g}$).

> [!note] Resolución
> **Conversión de unidades:**
> * $m_h = 500\text{ g}$, $m_a = 3000\text{ g}$
> * $T_a = \frac{5}{9}(68 - 32) = 20^\circ\text{C}$
>
> **Verificación de cambio de fase:**
> * Calor necesario para llevar el hielo a $0^\circ\text{C}$ y fundirlo totalmente:
>   $$Q_{\text{hielo}} = m_h c_h (0 - (-10)) + m_h L_f = 500(0,5 \cdot 10 + 80) = 42500\text{ cal}$$
> * Calor máximo que puede ceder el agua hasta llegar a $0^\circ\text{C}$:
>   $$Q_{\text{agua}} = m_a c_a (20 - 0) = 3000 \cdot 1 \cdot 20 = 60000\text{ cal}$$
> Como $60000\text{ cal} > 42500\text{ cal}$, todo el hielo se funde y la mezcla queda en **fase líquida**.
>
> **Equilibrio térmico ($Q_{\text{absorbido}} = Q_{\text{cedido}}$):**
> $$42500 + 500 \cdot 1 \cdot (T_f - 0) = 3000 \cdot 1 \cdot (20 - T_f)$$
> $$42500 + 500 T_f = 60000 - 3000 T_f \implies 3500 T_f = 17500 \implies T_f = 5^\circ\text{C}$$

---

## 2. Primer Examen Parcial - Fila 3 (29/03/2023)

### Tema 1: Verdadero o Falso

1. Un sistema cerrado es aislado si no pasa energía por sus fronteras. **(V)**
2. Si una placa metálica provista de un agujero circular se calienta, se verifica que el diámetro del agujero aumenta. **(V)**
3. Las moléculas de un gas ideal se mueven en dos direcciones bien definidas. **(F)** -> Se mueven **al azar en todas direcciones**.
4. Calor específico es la energía calorífica necesaria para realizar un cambio de estado por unidad de masa. **(F)** -> **Calor latente**.
5. La cantidad de calor necesaria para aumentar en un grado la temperatura de una unidad de masa de una sustancia se conoce como calor latente. **(F)** -> **Calor específico**.
6. Si dos sistemas distintos están en equilibrio térmico con un tercero, también tienen que estar en equilibrio térmico entre sí. **(V)**
7. Los gases no siempre se comportan idealmente, especialmente a bajas temperaturas. **(V)**
8. Los manómetros miden la presión que está por encima de la presión atmosférica, se basa en la medición de la diferencia de dos niveles de un líquido en un tubo en U. **(V)**
9. Manteniendo la presión constante los cambios de estado se realizan a temperatura constante. **(V)**

### Tema 2: Problemas

#### Problema 10
Se quiere colocar un remache de aluminio de $1,871\text{ cm}$ de diámetro en un agujero de $1,869\text{ cm}$ de diámetro que está a $15^\circ\text{C}$, ¿a qué temperatura deberá enfriarse el remache? ($\alpha_{\text{Al}} = 24 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$).

> [!note] Resolución
> $$\Delta T = \frac{1,869 - 1,871}{1,871 \cdot 24 \times 10^{-6}} = -44,539^\circ\text{C}$$
> $$T_f = 15 - 44,539 = -29,539^\circ\text{C}$$

#### Problema 11
Un trozo de hielo de $0,4\text{ kg}$ a $-8^\circ\text{C}$ se coloca en $2,5\text{ kg}$ de agua a $77^\circ\text{F}$. ¿A qué temperatura y en qué fase quedará la mezcla final?

> [!note] Resolución
> * $T_a = \frac{5}{9}(77 - 32) = 25^\circ\text{C}$
> * $Q_{\text{hielo}} = 400(0,5 \cdot 8 + 80) = 33600\text{ cal}$
> * $Q_{\text{agua}} = 2500 \cdot 1 \cdot 25 = 62500\text{ cal}$ (Se derrite todo el hielo, queda en **fase líquida**).
> * Equilibrio:
>   $$33600 + 400(T_f - 0) = 2500(25 - T_f) \implies 2900 T_f = 28900 \implies T_f = 9,97^\circ\text{C}$$

#### Problema 12
Un tanque rígido contiene $30\text{ kg}$ de oxígeno ($O_2$) en condiciones normales ($1\text{ atm}$, $0^\circ\text{C}$). ¿Cuál será la presión si se extraen $10\text{ kg}$ del gas y la temperatura es ahora $25^\circ\text{C}$?

> [!note] Resolución
> $$P_2 = \frac{P_1 \cdot m_2 \cdot T_2}{m_1 \cdot T_1} = \frac{1 \cdot 20 \cdot 298}{30 \cdot 273} = 0,73\text{ atm}$$

#### Problema 13
Un mol de gas ideal, inicialmente a $4\text{ atm}$ y $6\text{ litros}$, se expande isotérmicamente hasta $1\text{ atm}$. Luego se comprime a presión constante hasta su volumen inicial y se calienta a volumen constante hasta su presión original. Calcular variables faltantes y trabajo neto.

> [!note] Resolución
> * **Estado 1:** $P_1 = 4\text{ atm}$, $V_1 = 6\text{ L}$, $T_1 = \frac{4 \cdot 6}{1 \cdot 0,082} = 292,68\text{ K}$.
> * **Estado 2:** $P_2 = 1\text{ atm}$, $T_2 = 292,68\text{ K}$, $V_2 = \frac{4 \cdot 6}{1} = 24\text{ L}$.
> * **Estado 3:** $P_3 = 1\text{ atm}$, $V_3 = 6\text{ L}$, $T_3 = \frac{1 \cdot 6}{1 \cdot 0,082} = 73,17\text{ K}$.
> * **Trabajo neto:**
>   $$W_{12} = 4 \cdot 6 \ln\left(\frac{24}{6}\right) = 33,27\text{ atm}\cdot\text{L}$$
>   $$W_{23} = 1 \cdot (6 - 24) = -18\text{ atm}\cdot\text{L}$$
>   $$W_{31} = 0$$
>   $$W_{\text{neto}} = 33,27 - 18 = 15,27\text{ atm}\cdot\text{L}$$

---

## 3. Segundo Examen Parcial - PC 1 (31/05/2023)

### Tema 1: Verdadero o Falso

1. La escala absoluta de temperatura admite valores de temperatura negativos. **(F)** -> Admite **solo valores positivos y el cero absoluto**.
2. Un refrigerador de Carnot que opera entre $-8^\circ\text{C}$ y $25^\circ\text{C}$ tiene un coeficiente de rendimiento de $12,7$. **(F)** -> $CDR = \frac{265}{298 - 265} = \mathbf{8,03}$.
3. El 2do principio de la Termodinámica según Kelvin-Planck expresa que "No es posible ningún proceso cuyo único resultado sea la cesión de calor por un sistema a una determinada temperatura y la absorción de la misma cantidad de calor por un segundo sistema a mayor temperatura". **(F)** -> Corresponde al enunciado de **Clausius**.
4. Una máquina de Carnot puede alcanzar una eficiencia del 100%. **(F)** -> Obtiene la eficiencia **máxima teórica**, pero nunca alcanza el 100%.
5. Para calcular la variación de entropía en procesos irreversibles basta encontrar un camino reversible que conecte los estados inicial y final del sistema. **(V)**
6. Una máquina térmica transforma energía eléctrica en trabajo mecánico. **(F)** -> Transforma **parte de la energía térmica** en trabajo mecánico.
7. Un proceso se llama reversible si, a su finalización, tanto el sistema como sus alrededores vuelven a sus estados iniciales respectivos. **(V)**
8. Las variaciones de entalpía y de entropía en un proceso de A a B, dependen del proceso que llevó al gas de A a B. **(F)** -> **No dependen del proceso** (son funciones de estado).
9. En un proceso adiabático reversible el cambio de entropía es cero. **(V)**

### Tema 2: Problemas

#### Problema 10
Un cubo de hielo de $0,03\text{ kg}$ a $-12^\circ\text{C}$ se coloca en $0,3\text{ kg}$ de agua a $35^\circ\text{C}$ en un recipiente aislado con masa despreciable. Calcular: a) la temperatura de equilibrio; b) el cambio de entropía del sistema. ($c_h = 2090\text{ J/kg}\cdot\text{K}$, $c_a = 4180\text{ J/kg}\cdot\text{K}$, $L_f = 334400\text{ J/kg}$).

> [!note] Resolución
> **a) Temperatura de equilibrio:**
> * Calor para fundir todo el hielo:
>   $$Q_{\text{hielo}} = 0,03 \cdot 2090 \cdot (0 - (-12)) + 0,03 \cdot 334400 = 752,4 + 10032 = 10784,4\text{ J}$$
> * Calor disponible del agua hasta $0^\circ\text{C}$:
>   $$Q_{\text{agua}} = 0,3 \cdot 4180 \cdot 35 = 43890\text{ J}$$
> * Equilibrio:
>   $$10784,4 + 0,03 \cdot 4180 \cdot (T_f - 0) = 0,3 \cdot 4180 \cdot (35 - T_f)$$
>   $$10784,4 + 125,4 T_f = 43890 - 1254 T_f \implies 1379,4 T_f = 33105,6 \implies T_f = 24^\circ\text{C} = 297\text{ K}$$
>
> **b) Cambio de entropía del sistema:**
> $$\Delta S = \Delta S_{\text{calent. hielo}} + \Delta S_{\text{fusión}} + \Delta S_{\text{agua fría}} + \Delta S_{\text{agua caliente}}$$
> $$\Delta S = 0,03 \cdot 2090 \ln\left(\frac{273}{261}\right) + \frac{10032}{273} + 0,03 \cdot 4180 \ln\left(\frac{297}{273}\right) + 0,3 \cdot 4180 \ln\left(\frac{297}{308}\right)$$
> $$\Delta S = 2,82 + 36,75 + 10,56 - 45,60 = 4,53\text{ J/K}$$

#### Problema 11
Una máquina real opera con una eficiencia del 75% de una máquina de Carnot que funcione entre las mismas dos temperaturas. Realiza $150\text{ J}$ de trabajo por segundo y suministra calor a un depósito de baja temperatura a $27^\circ\text{C}$ en razón de $400\text{ J}$ por segundo. Calcular la temperatura que tiene el depósito de alta temperatura en $^\circ\text{C}$.

> [!note] Resolución
> * $T_B = 27 + 273 = 300\text{ K}$
> * $Q_A = W + Q_B = 150 + 400 = 550\text{ J/s}$
> * $e_{\text{real}} = \frac{W}{Q_A} = \frac{150}{550} = 0,2727$
> * $e_{\text{Carnot}} = \frac{e_{\text{real}}}{0,75} = \frac{0,2727}{0,75} = 0,3636$
> * $e_{\text{Carnot}} = 1 - \frac{T_B}{T_A} \implies \frac{300}{T_A} = 1 - 0,3636 = 0,6364 \implies T_A = \frac{300}{0,6364} = 471,4\text{ K} = 198,4^\circ\text{C}$ (Nota: usando redondeo $e_{\text{real}}=0,27 \implies e_c=0,36 \implies T_A = 468,75\text{ K} = 195,75^\circ\text{C}$).

#### Problema 12
Un ciclo Otto usa $1\text{ mol}$ de gas ideal diatómico ($\gamma = 1,4$) operando entre $V_1 = 6\text{ L}$, $P_1 = 6\text{ atm}$ y $V_3 = 20\text{ L}$, $P_3 = 1\text{ atm}$. Calcular: a) las temperaturas de cada estado; b) la eficiencia del ciclo; c) el coeficiente politrópico $k$ para el proceso que conecte los estados de mayor y menor presión.

> [!note] Resolución
> **a) Temperaturas de cada estado:**
> * $T_1 = \frac{P_1 V_1}{n R} = \frac{6 \cdot 6}{1 \cdot 0,082} = 439,02\text{ K}$
> * $T_2 = T_1 \left(\frac{V_1}{V_2}\right)^{\gamma - 1} = 439,02 \left(\frac{6}{20}\right)^{0,4} = 271,23\text{ K}$
> * $T_3 = \frac{P_3 V_3}{n R} = \frac{1 \cdot 20}{1 \cdot 0,082} = 243,90\text{ K}$
> * $T_4 = T_3 \left(\frac{V_3}{V_4}\right)^{\gamma - 1} = 243,90 \left(\frac{20}{6}\right)^{0,4} = 394,79\text{ K}$
>
> **b) Eficiencia del ciclo:**
> $$e = 1 - \frac{1}{r^{\gamma - 1}} = 1 - \frac{1}{(20/6)^{0,4}} = 0,3822 \quad (38,22\%)$$
>
> **c) Coeficiente politrópico $k$ entre estado 1 (mayor P) y estado 3 (menor P):**
> $$P_1 V_1^k = P_3 V_3^k \implies k = \frac{\ln(P_1 / P_3)}{\ln(V_3 / V_1)} = \frac{\ln(6 / 1)}{\ln(20 / 6)} = \frac{1,7918}{1,2040} = 1,49$$

---

## 4. Segundo Examen Parcial - PC 2 (31/05/2023)

### Tema 1: Verdadero o Falso

1. El 2do principio de la Termodinámica según Clausius expresa que "Es imposible construir una máquina térmica que, operando en un ciclo, no produzca otro efecto que la absorción de energía térmica de un depósito y la realización de una cantidad igual de trabajo". **(F)** -> Enunciado de **Kelvin-Planck**.
2. Para calcular la variación de entropía en procesos irreversibles basta encontrar un camino reversible que conecte los estados inicial y final del sistema. **(V)**
3. La variación de entropía para la máquina de Carnot que opera en un ciclo es mayor que cero. **(F)** -> Es **igual** a cero ($\Delta S_{\text{ciclo}} = 0$).
4. Un refrigerador de Carnot que opera entre $-5^\circ\text{C}$ y $20^\circ\text{C}$ tiene un coeficiente de rendimiento de $12,7$. **(F)** -> $CDR = \frac{268}{293 - 268} = \mathbf{10,72}$.
5. Una máquina térmica transforma todo el calor en trabajo mecánico. **(F)** -> Transforma **parte del** calor en trabajo mecánico.
6. Las variaciones de entalpía y de entropía en un proceso de A a B, solo dependen de las variables termodinámicas en los estados A y B. **(V)**
7. La eficiencia de cualquier máquina puede obtenerse con las temperaturas de las fuentes térmicas. **(F)** -> Solo de **una máquina de Carnot**.
8. En un proceso isotérmico el cambio de entropía es cero. **(F)** -> $\Delta S = n R \ln(V_f / V_i) \neq 0$.
9. En la naturaleza pocos procesos son reversibles. **(F)** -> En la naturaleza **no existen** procesos estrictamente reversibles.

### Tema 2: Problemas

#### Problema 10
Una máquina real opera con una eficiencia del 75% de una máquina de Carnot entre las mismas temperaturas. Realiza $100\text{ J/s}$ de trabajo y suministra calor a un depósito frío a $27^\circ\text{C}$ a razón de $300\text{ J/s}$. Calcular la temperatura del depósito alto en $^\circ\text{C}$.

> [!note] Resolución
> * $T_B = 27 + 273 = 300\text{ K}$
> * $Q_A = 100 + 300 = 400\text{ J/s} \implies e_{\text{real}} = \frac{100}{400} = 0,25$
> * $e_{\text{Carnot}} = \frac{0,25}{0,75} = 0,3333$
> * $T_A = \frac{T_B}{1 - e_{\text{Carnot}}} = \frac{300}{0,6667} = 450\text{ K} = 177^\circ\text{C}$

#### Problema 11
Un ciclo Otto usa $1\text{ mol}$ de gas ideal monoatómico ($\gamma = 1,67$) operando entre $V_1 = 10\text{ L}$, $P_1 = 4\text{ atm}$ y $V_3 = 25\text{ L}$, $P_3 = 0,5\text{ atm}$. Calcular: a) temperaturas de cada estado; b) eficiencia del ciclo; c) coeficiente politrópico $k$ entre mayor y menor presión.

> [!note] Resolución
> **a) Temperaturas:**
> * $T_1 = \frac{4 \cdot 10}{1 \cdot 0,082} = 487,80\text{ K}$
> * $T_2 = 487,80 \left(\frac{10}{25}\right)^{0,67} = 264,01\text{ K}$
> * $T_3 = \frac{0,5 \cdot 25}{1 \cdot 0,082} = 152,44\text{ K}$
> * $T_4 = 152,44 \left(\frac{25}{10}\right)^{0,67} = 281,66\text{ K}$
>
> **b) Eficiencia:**
> $$e = 1 - \frac{1}{(25/10)^{0,67}} = 0,4587 \quad (45,87\%)$$
>
> **c) Coeficiente politrópico $k$:**
> $$k = \frac{\ln(4 / 0,5)}{\ln(25 / 10)} = \frac{\ln(8)}{\ln(2,5)} = 2,27$$

#### Problema 12
Un cubo de hielo de $0,05\text{ kg}$ a $-15^\circ\text{C}$ se coloca en $0,6\text{ kg}$ de agua a $45^\circ\text{C}$ en un recipiente aislado. Calcular: a) temperatura de equilibrio; b) cambio de entropía del sistema.

> [!note] Resolución
> **a) Temperatura de equilibrio:**
> * $Q_{\text{hielo}} = 0,05 \cdot 2090 \cdot 15 + 0,05 \cdot 334400 = 1567,5 + 16720 = 18287,5\text{ J}$
> * $18287,5 + 0,05 \cdot 4180 (T_f - 0) = 0,6 \cdot 4180 (45 - T_f) \implies 2717 T_f = 94572,5 \implies T_f = 34,81^\circ\text{C} = 307,81\text{ K}$
>
> **b) Cambio de entropía:**
> $$\Delta S = 0,05 \cdot 2090 \ln\left(\frac{273}{258}\right) + \frac{16720}{273} + 0,05 \cdot 4180 \ln\left(\frac{307,81}{273}\right) + 0,6 \cdot 4180 \ln\left(\frac{307,81}{318}\right)$$
> $$\Delta S = 5,91 + 61,25 + 25,08 - 81,78 = 10,46\text{ J/K}$$

---

## 5. Segundo Examen Parcial - Hoja Adicional (31/05/2023)

### Tema 1: Verdadero o Falso

1. La variación de la energía interna en un proceso del gas ideal depende de la trayectoria seguida por el proceso. **(F)** -> Depende únicamente de la **variación de temperatura**.
2. En una compresión adiabática del gas ideal, la energía interna disminuye. **(F)** -> **Aumenta** (porque aumenta la temperatura al realizarse trabajo sobre el gas sin flujo de calor).
3. Es imposible transformar todo el trabajo en calor. **(F)** -> Todo el trabajo **sí puede** transformarse en calor; lo imposible es transformar cíclicamente todo el calor en trabajo.
4. La entropía de un sistema aislado solo puede aumentar. **(F)** -> Puede **aumentar o permanecer constante** ($\Delta S \ge 0$).
5. Todos los procesos del ciclo de Carnot son reversibles. **(V)**
6. El coeficiente de rendimiento de un refrigerador no puede ser mayor a uno. **(F)** -> **Puede** ser (y generalmente es) mayor a uno.
7. El ciclo Otto consta de dos procesos adiabáticos y dos procesos isobáricos. **(F)** -> Dos procesos adiabáticos y dos **isocóricos**.
8. Una máquina que funciona con el ciclo de Carnot, obtiene la mejor eficiencia teórica entre dos fuentes de temperatura. **(V)**
9. Todos los procesos realizados en un foco térmico son isocóricos. **(F)** -> Son **isotérmicos**.
10. La variación de entropía experimentada en un proceso termodinámico es independiente de la trayectoria seguida por el proceso. **(V)**

---

## 6. Segundo Examen Parcial (08/11/2023)

### Tema 1: Selección Múltiple

1. En los procesos adiabáticos: **d) No se intercambia calor con el entorno.**
2. Elija la alternativa correcta: **b) Las máquinas térmicas necesitan una entrada de energía para su funcionamiento.** *(Nota: la opción c también es teóricamente correcta si especifica reversible, pero en el examen oficial se marca la b por el enunciado general).*
3. Señala la alternativa incorrecta: **d) La entropía de un sistema aislado puede disminuir.**
4. Señala la afirmación incorrecta sobre el ciclo de Carnot: **b) Consta de dos procesos isotérmicos y dos procesos isobáricos.**
5. Sobre la entropía de un sistema es correcto afirmar que: **a) Es una variable de estado, que determina el sentido de los procesos termodinámicos.**
6. Señale la alternativa correcta: **b) En un proceso adiabático (reversible) la variación de entropía es nula.**
7. Señale la alternativa incorrecta: **d) Con el ciclo de Carnot se logra la mayor eficiencia posible, por eso es fácilmente llevado a la práctica.**
8. El ciclo Otto consta de: **c) Dos procesos adiabáticos y dos isométricos.**
9. El ciclo Diésel consta de: **a) Dos procesos adiabáticos, un isométrico y un isobárico.**
10. Es correcto afirmar que: **c) La máquina térmica transforma parcialmente el calor en trabajo mecánico.**

---

## 7. Segundo Examen Final (13/12/2023)

### Tema 1: Verdadero o Falso

1. **Enunciado:** Se comparan dos incrementos de temperatura: $10^\circ\text{F}$ y $5^\circ\text{C}$. El mayor es el que está en la escala Celsius.
   * **Respuesta:** **Falso (F)**.
   * **Justificación:** $\Delta T(^\circ\text{C}) = \frac{5}{9} \cdot 10^\circ\text{F} = 5,56^\circ\text{C} > 5^\circ\text{C}$. Por lo tanto, el mayor incremento es el de **$10^\circ\text{F}$**.
2. **Enunciado:** El coeficiente de rendimiento de un refrigerador de Carnot que trabaja entre las temperaturas de $3^\circ\text{C}$ y $25^\circ\text{C}$ es de $10,5$.
   * **Respuesta:** **Falso (F)**.
   * **Justificación:** $CDR = \frac{T_B}{T_A - T_B} = \frac{276}{298 - 276} = \frac{276}{22} = \mathbf{12,55}$.
3. **Enunciado:** La variación de energía interna de 2 a 4 es $50\text{ kJ}$. Si el trabajo de 3 a 4 es de $-20\text{ kJ}$ se afirma que el calor de 2 a 4 es de $70\text{ kJ}$ (trayectoria 2-3 isocórica y 3-4 isobárica).
   * **Respuesta:** **Falso (F)**.
   * **Justificación:** $W_{234} = W_{23} + W_{34} = 0 + (-20\text{ kJ}) = -20\text{ kJ}$. Por la Primera Ley: $Q_{24} = \Delta U_{24} + W_{24} = 50\text{ kJ} + (-20\text{ kJ}) = \mathbf{30\text{ kJ}}$.
4. **Enunciado:** El enunciado de Clausius (2da. Ley de la Termodinámica) indica que en un proceso cíclico, no se puede transformar todo el calor en trabajo mecánico.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** Corresponde al enunciado de **Kelvin-Planck**.
5. **Enunciado:** La eficiencia o rendimiento de cualquier máquina térmica que opera entre dos fuentes a distinta temperatura es siempre menor que una máquina de Carnot que opera entre las mismas temperaturas.
   * **Respuesta:** **Verdadero (V)** (considerando máquinas reales/irreversibles).
6. **Enunciado:** La variación de entropía sólo se puede calcular en los procesos reversibles.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** Se puede calcular en **cualquier proceso** (reversible o irreversible) imaginando una trayectoria reversible entre los mismos estados inicial y final.
7. **Enunciado:** En el ciclo ideal de Carnot el trabajo en la expansión adiabática es igual y de signo contrario al trabajo de la compresión isotérmica.
   * **Respuesta:** **Falso (F)**.
   * **Corrección:** El trabajo en la expansión adiabática es igual y de signo contrario al trabajo de la **compresión adiabática**.
8. **Enunciado:** El coeficiente $k$ de un proceso politrópico se puede calcular de la ecuación $k = \frac{\ln(P_1/P_2)}{\ln(V_2/V_1)}$.
   * **Respuesta:** **Verdadero (V)**.

### Tema 2: Problemas

#### Problema 9
Un mol de gas ideal diatómico ($\gamma = 1,4$) se expande a 4 veces su volumen inicial y regresa a la temperatura inicial mediante un proceso de dos etapas: A-B: adiabático; B-C: isocórico.
a) Calcular la variación de entropía que experimentó el gas.
b) Si la temperatura $T_B$ es de $120^\circ\text{C}$, calcular el trabajo en el proceso A-B. ($R = 8,314\text{ J/mol}\cdot\text{K}$).

> [!note] Resolución
> **a) Variación de entropía ($\Delta S_{AC}$):**
> Como la entropía es una función de estado y $T_C = T_A$, podemos calcular $\Delta S$ usando una trayectoria isotérmica reversible entre $V_A = V_i$ y $V_C = 4V_i$:
> $$\Delta S = n R \ln\left(\frac{V_C}{V_A}\right) = 1 \cdot 8,314 \cdot \ln(4) = 11,53\text{ J/K}$$
>
> **b) Trabajo en el proceso adiabático A-B ($T_B = 120 + 273 = 393\text{ K}$):**
> Hallamos $T_A$ usando la relación adiabática $T_A V_A^{\gamma - 1} = T_B V_B^{\gamma - 1}$:
> $$T_A = T_B \left(\frac{V_B}{V_A}\right)^{\gamma - 1} = 393 \cdot (4)^{0,4} = 393 \cdot 1,7411 = 684,25\text{ K}$$
> Ahora calculamos el trabajo adiabático:
> $$W_{AB} = -\Delta U_{AB} = -n C_v (T_B - T_A) = \frac{n R (T_A - T_B)}{\gamma - 1}$$
> $$W_{AB} = \frac{1 \cdot 8,314 \cdot (684,25 - 393)}{1,4 - 1} = \frac{2421,45}{0,4} = 6053,63\text{ J}$$

#### Problema 10
Si una máquina de Carnot opera entre temperaturas de $225^\circ\text{C}$ y $80^\circ\text{C}$, y produce $2000\text{ J}$ de trabajo en cada ciclo, calcular la cantidad de calor cedida durante la compresión isotérmica.

> [!note] Resolución
> * $T_A = 225 + 273 = 498\text{ K}$
> * $T_B = 80 + 273 = 353\text{ K}$
> * $e = 1 - \frac{353}{498} = 0,2912$
> * $Q_A = \frac{W}{e} = \frac{2000}{0,2912} = 6868,97\text{ J}$
> * $Q_B = Q_A - W = 6868,97 - 2000 = 4868,97\text{ J}$ (calor cedido).

#### Problema 11
Un recipiente aislado de capacidad calorífica despreciable contiene $150\text{ g}$ de hielo a $-10^\circ\text{C}$. Si se introduce en su interior $30\text{ g}$ de vapor a $373\text{ K}$, ¿cuál es la temperatura de equilibrio final del sistema? ($c_h = 0,5\text{ cal/g}\cdot^\circ\text{C}$, $c_a = 1\text{ cal/g}\cdot^\circ\text{C}$, $L_f = 80\text{ cal/g}$, $L_v = 540\text{ cal/g}$).

> [!note] Resolución
> * Calor necesario para fundir el hielo y llevarlo a $100^\circ\text{C}$:
>   $$Q_{\text{hielo}\to 100^\circ\text{C}} = 150 \cdot 0,5 \cdot 10 + 150 \cdot 80 + 150 \cdot 1 \cdot 100 = 750 + 12000 + 15000 = 27750\text{ cal}$$
> * Calor cedido por todo el vapor al condensarse a $100^\circ\text{C}$:
>   $$Q_{\text{cond}} = 30 \cdot 540 = 16200\text{ cal}$$
> Como $16200\text{ cal} < 27750\text{ cal}$, todo el vapor se condensa y la temperatura final estará entre $0^\circ\text{C}$ y $100^\circ\text{C}$.
>
> **Balance de calor:**
> $$Q_{\text{absorbido}} = Q_{\text{cedido}}$$
> $$750 + 12000 + 150 \cdot 1 \cdot (T_f - 0) = 16200 + 30 \cdot 1 \cdot (100 - T_f)$$
> $$12750 + 150 T_f = 19200 - 30 T_f \implies 180 T_f = 6450 \implies T_f = 35,83^\circ\text{C}$$

---

# Año 2024

## 8. Primer Examen Parcial (24/04/2024)

### Tema 1: Problemas

#### Problema 1
En unos vasos comunicantes hay agua y mercurio ($\rho_{Hg} = 13,6\text{ g/cm}^3$). La diferencia de alturas de los niveles de mercurio en los vasos es de $1\text{ cm}$. Calcular la altura de aceite de densidad $0,9\text{ g/cm}^3$ que se debe añadir por la rama del mercurio, para que el nivel de éste en las dos ramas sea el mismo.

> [!note] Resolución
> **Paso 1: Hallar la altura de la columna de agua ($h_{\text{agua}}$) en el estado inicial.**
> Igualando presiones en el nivel inferior de separación agua-mercurio:
> $$\rho_{\text{agua}} \cdot g \cdot h_{\text{agua}} = \rho_{Hg} \cdot g \cdot h_{Hg}$$
> $$1\text{ g/cm}^3 \cdot h_{\text{agua}} = 13,6\text{ g/cm}^3 \cdot 1\text{ cm} \implies h_{\text{agua}} = 13,6\text{ cm}$$
>
> **Paso 2: Nivelar el mercurio añadiendo aceite.**
> Cuando se añade aceite en la rama izquierda, el mercurio baja $0,5\text{ cm}$ en esa rama y sube $0,5\text{ cm}$ en la derecha, quedando al mismo nivel. La columna de agua sigue midiendo $13,6\text{ cm}$ encima del mercurio.
> Igualando presiones en la superficie común de mercurio:
> $$\rho_{\text{aceite}} \cdot g \cdot h_{\text{aceite}} = \rho_{\text{agua}} \cdot g \cdot h_{\text{agua}}$$
> $$0,9 \cdot h_{\text{aceite}} = 1 \cdot 13,6 \implies h_{\text{aceite}} = \frac{13,6}{0,9} = 15,11\text{ cm}$$

#### Problema 2
Un recipiente cerrado de $5\text{ L}$ de capacidad contiene $12\text{ g}$ de nitrógeno a $27^\circ\text{C}$. La presión atmosférica es de $740\text{ mmHg}$. a) Determinar la presión del nitrógeno dentro del recipiente. b) Se abre el recipiente hasta igualar presiones, indicar si sale nitrógeno o entra aire y la cantidad en gramos. ($M_{N_2} = 28\text{ g/mol}$, densidad aire CN $= 1,3\text{ g/L}$).

> [!note] Resolución
> **a) Presión inicial del nitrógeno:**
> * $n_1 = \frac{12\text{ g}}{28\text{ g/mol}} = 0,4286\text{ mol}$, $T = 27 + 273 = 300\text{ K}$
> * $P_1 = \frac{n_1 R T}{V} = \frac{0,4286 \cdot 0,082 \cdot 300}{5} = 2,11\text{ atm}$ (o $1602,7\text{ mmHg}$).
>
> **b) Masa que entra o sale:**
> Como $P_1 = 1602,7\text{ mmHg} > P_{\text{atm}} = 740\text{ mmHg}$, **sale nitrógeno** del recipiente hasta que $P_2 = 740\text{ mmHg} = \frac{740}{760}\text{ atm} = 0,9737\text{ atm}$.
> * Moles finales de nitrógeno en el tanque:
>   $$n_2 = \frac{P_2 V}{R T} = \frac{0,9737 \cdot 5}{0,082 \cdot 300} = 0,1979\text{ mol}$$
> * Masa final de nitrógeno: $m_2 = 0,1979 \cdot 28 = 5,54\text{ g}$.
> * **Masa de nitrógeno que sale:** $\Delta m = 12 - 5,54 = 6,46\text{ g}$.

#### Problema 3
Las paredes de un horno están construidas con ladrillo refractario ($k_1 = 0,14\text{ W/m}\cdot^\circ\text{C}$) de espesor $L_1 = 15\text{ cm}$. Interior a $400^\circ\text{C}$ y exterior a $20^\circ\text{C}$.
a) Calcular la pérdida de calor por unidad de área y tiempo ($H/A$).
b) Espesor de una capa de amianto ($k_2 = 0,04\text{ W/m}\cdot^\circ\text{C}$) para reducir las pérdidas en un 50%.
c) Temperatura en la superficie de separación si el amianto va en el interior.

> [!note] Resolución
> **a) Flujo de calor por unidad de área:**
> $$\frac{H_1}{A} = \frac{k_1 \Delta T}{L_1} = \frac{0,14 \cdot (400 - 20)}{0,15} = 354,67\text{ W/m}^2$$
>
> **b) Espesor de amianto para reducir pérdidas en 50%:**
> El nuevo flujo será $\frac{H_2}{A} = 0,5 \cdot 354,67 = 177,33\text{ W/m}^2$.
> $$\frac{H_2}{A} = \frac{\Delta T}{\frac{L_1}{k_1} + \frac{L_2}{k_2}} \implies 177,33 = \frac{380}{\frac{0,15}{0,14} + \frac{L_2}{0,04}}$$
> $$\frac{0,15}{0,14} + \frac{L_2}{0,04} = \frac{380}{177,33} = 2,1429 \implies 1,0714 + 25 L_2 = 2,1429 \implies L_2 = 0,0429\text{ m} = 4,29\text{ cm}$$
>
> **c) Temperatura de interfaz ($T_x$):**
> El calor atraviesa primero el amianto (interior a $400^\circ\text{C}$):
> $$\frac{H_2}{A} = \frac{k_2 (400 - T_x)}{L_2} \implies 177,33 = \frac{0,04 (400 - T_x)}{0,0429} \implies 400 - T_x = 190 \implies T_x = 210^\circ\text{C}$$

#### Problema 4
Un gas ideal inicialmente a $20^\circ\text{C}$ y $200\text{ kPa}$ ocupa un volumen de $4\text{ L}$. Experimenta una expansión isotérmica hasta que su presión se reduce a $100\text{ kPa}$. Calcula: a) El trabajo realizado por el gas; b) Representa en el plano PV.

> [!note] Resolución
> **a) Trabajo realizado:**
> * $P_1 V_1 = P_2 V_2 \implies \frac{V_2}{V_1} = \frac{P_1}{P_2} = \frac{200}{100} = 2$
> * $W = P_1 V_1 \ln\left(\frac{V_2}{V_1}\right) = (200 \times 10^3\text{ Pa}) \cdot (4 \times 10^{-3}\text{ m}^3) \cdot \ln(2) = 800 \cdot 0,6931 = 554,52\text{ J}$
>
> **b) Representación PV:**
> Rama de hipérbola equilátera desde el punto $(4\text{ L}; 200\text{ kPa})$ descendiendo hacia la derecha hasta $(8\text{ L}; 100\text{ kPa})$.

### Tema 2: Selección Múltiple

1. Sobre la presión manométrica que ejerce un líquido en un punto, no es correcto afirmar que: **b) No depende de la gravedad.**
2. La densidad relativa: **d) Relaciona las densidades de dos sustancias diferentes.**
3. La presión atmosférica: **c) Es la presión que ejerce el peso del aire.**
4. De las afirmaciones (A: barómetro mide P atm; B: manómetro mide P absoluta; C: P manométrica no puede ser negativa), es (son) falsa(s): **e) B y C.**
5. Para un gas ideal se cumple que: **a) El volumen es directamente proporcional a la temperatura, cuando la presión se mantiene constante.**
6. El trabajo en un proceso de un sistema termodinámico: **e) Depende de la trayectoria escogida por el proceso.**
7. En cuanto a los mecanismos de transferencia de calor: **b) La convección sucede de forma espontánea debido a la diferencia de densidades que presenta un fluido.**
8. De las escalas de temperatura no es correcto afirmar que: **d) La temperatura de un sistema es la misma en la escala Kelvin y Celsius.**

---

## 9. Primer Examen Parcial - Variante (Sin fecha / 2024)

### Tema 1: Problemas

#### Problema 1
En 1983, en Estados Unidos se empezó a utilizar la moneda de centavo de zinc revestida de cobre en lugar de cobre puro. Si la masa del antiguo centavo de cobre es de $3,083\text{ g}$ en tanto que la del nuevo centavo es de $2,517\text{ g}$, calcule el porcentaje de zinc (por volumen) en el nuevo centavo. ($\rho_{Cu} = 8,960\text{ g/cm}^3$, $\rho_{Zn} = 7,133\text{ g/cm}^3$).

> [!note] Resolución
> * **Volumen total de la moneda:**
>   $$V_{\text{total}} = \frac{m_{\text{antigua}}}{\rho_{Cu}} = \frac{3,083}{8,960} = 0,344085\text{ cm}^3$$
> * **Relación de volúmenes en la moneda nueva ($V_{Cu} + V_{Zn} = V_{\text{total}}$):**
>   $$m_{\text{nueva}} = \rho_{Cu} V_{Cu} + \rho_{Zn} V_{Zn} = \rho_{Cu} (V_{\text{total}} - V_{Zn}) + \rho_{Zn} V_{Zn}$$
>   $$2,517 = 8,960 (0,344085 - V_{Zn}) + 7,133 V_{Zn}$$
>   $$2,517 = 3,083 - 1,827 V_{Zn} \implies V_{Zn} = \frac{3,083 - 2,517}{1,827} = \frac{0,566}{1,827} = 0,3098\text{ cm}^3$$
> * **Porcentaje en volumen de zinc:**
>   $$\% V_{Zn} = \frac{0,3098}{0,344085} \times 100 = 90,04\%$$

#### Problema 2
Una caja de estireno tiene un área de superficie de $0,80\text{ m}^2$ y un espesor de pared de $2\text{ cm}$. La temperatura en el interior es de $5^\circ\text{C}$ y la exterior de $25^\circ\text{C}$. Si son necesarias $8\text{ h}$ para que $5\text{ kg}$ de hielo se fundan en el recipiente, determine la conductividad térmica del estireno. ($L_f = 80\text{ cal/g}$).

> [!note] Resolución
> * Calor absorbido por el hielo:
>   $$Q = m L_f = 5000\text{ g} \cdot 80\text{ cal/g} = 400000\text{ cal} \cdot 4,186\text{ J/cal} = 1674400\text{ J}$$
> * Tiempo en segundos: $t = 8\text{ h} \cdot 3600\text{ s/h} = 28800\text{ s}$
> * Tasa de transferencia de calor: $H = \frac{Q}{t} = \frac{1674400}{28800} = 58,14\text{ W}$
> * Conductividad térmica:
>   $$H = \frac{k A \Delta T}{L} \implies k = \frac{H \cdot L}{A \cdot \Delta T} = \frac{58,14 \cdot 0,02}{0,80 \cdot (25 - 5)} = \frac{1,1628}{16} = 0,0727\text{ W/m}\cdot\text{K}$$

#### Problema 3
Durante una expansión controlada, la presión de un gas ideal es $P = 12 e^{-b V}\text{ atm}$, con $b = \frac{1}{12\text{ m}^3}$. Determine el trabajo efectuado cuando el gas se expande de $12\text{ m}^3$ a $36\text{ m}^3$.

> [!note] Resolución
> $$W = \int_{V_1}^{V_2} P \, dV = \int_{12}^{36} 12 e^{-b V} \, dV = 12 \left[ -\frac{1}{b} e^{-b V} \right]_{12}^{36}$$
> Como $\frac{1}{b} = 12\text{ m}^3$:
> $$W = -144 \left( e^{-36/12} - e^{-12/12} \right) = 144 \left( e^{-1} - e^{-3} \right)$$
> $$W = 144 (0,36788 - 0,04979) = 45,81\text{ atm}\cdot\text{m}^3$$
> En el Sistema Internacional ($1\text{ atm} = 101325\text{ Pa}$):
> $$W = 45,81 \cdot 101325 = 4,64 \times 10^6\text{ J} = 4,64\text{ MJ}$$

#### Problema 4
Dos moles de gas helio gaseoso inicialmente a $300\text{ K}$ y $0,4\text{ atm}$ se comprimen isotérmicamente a $1,2\text{ atm}$. Encuentre: a) el volumen final del gas; b) el trabajo hecho por el gas; c) el flujo de calor transferido.

> [!note] Resolución
> **a) Volumen final:**
> $$V_2 = \frac{n R T}{P_2} = \frac{2 \cdot 0,082 \cdot 300}{1,2} = 41\text{ L} = 0,041\text{ m}^3$$
>
> **b) Trabajo hecho por el gas:**
> $$W = n R T \ln\left(\frac{P_1}{P_2}\right) = 2 \cdot 8,314 \cdot 300 \cdot \ln\left(\frac{0,4}{1,2}\right) = 4988,4 \cdot (-1,0986) = -5480,32\text{ J}$$
>
> **c) Flujo de calor transferido:**
> Como $\Delta T = 0 \implies \Delta U = 0$, por la Primera Ley:
> $$Q = W = -5480,32\text{ J}$$

### Tema 2: Selección Múltiple

1. Sobre la presión manométrica que ejerce un fluido en reposo es correcto afirmar que: **d) Es directamente proporcional al peso específico del fluido.**
2. Sobre la densidad de una sustancia no es correcto afirmar que: **c) Es directamente proporcional a la masa de la sustancia.** (Es una propiedad intensiva, no depende de la masa).
3. La Ley de Boyle afirma que: **a) Si el número de moles y la temperatura de un gas ideal se mantienen constantes, la presión es inversamente proporcional al volumen.**
4. La capacidad térmica de una sustancia es: **c) La relación entre la cantidad de calor absorbida o cedida por la sustancia y la correspondiente variación de temperatura experimentada.**
5. En la transferencia de calor por conducción a través de una varilla, se cumple que: **e) Las opciones b) y d) satisfacen** (disminuye a la mitad si se duplica L, y se duplica si se duplica A).
6. Se realizan las siguientes afirmaciones (A: W independiente de trayectoria; B: W neto nulo en ciclo; C: W asociado a cambio de volumen): **a) Solo C.**
7. Señale la opción correcta: **d) En un proceso isotérmico del gas ideal el trabajo realizado es igual al flujo de calor intercambiado en el proceso.**
8. Señale la opción incorrecta: **c) La variación de energía interna experimentada en un proceso termodinámico depende de la trayectoria seguida por el proceso.**

---

## 10. Segundo Examen Parcial (19/06/2024)

### Tema 1: Problemas

#### Problema 1
Un gas ideal sufre un proceso en el que su energía interna disminuye en $200\text{ J}$ mientras se realiza un trabajo de $300\text{ J}$ sobre el sistema. Calcule el calor transferido durante el proceso.

> [!note] Resolución
> * $\Delta U = -200\text{ J}$
> * $W = -300\text{ J}$ (trabajo realizado *sobre* el sistema)
> * Por la Primera Ley:
>   $$Q = \Delta U + W = -200 + (-300) = -500\text{ J}$$
> El sistema cede $500\text{ J}$ de calor al entorno.

#### Problema 2
Un gas ideal diatómico ($\gamma = 1,4$) se expande adiabáticamente desde $V_1 = 1\text{ m}^3$ y $P_1 = 2\text{ atm}$ hasta $V_2 = 2\text{ m}^3$. Determine: a) la presión final; b) la relación entre la temperatura final e inicial ($T_2 / T_1$); c) grafique en el plano pV.

> [!note] Resolución
> **a) Presión final:**
> $$P_1 V_1^\gamma = P_2 V_2^\gamma \implies P_2 = P_1 \left(\frac{V_1}{V_2}\right)^\gamma = 2 \left(\frac{1}{2}\right)^{1,4} = 2 \cdot 0,3789 = 0,758\text{ atm}$$
>
> **b) Relación $T_2 / T_1$:**
> $$T_1 V_1^{\gamma - 1} = T_2 V_2^{\gamma - 1} \implies \frac{T_2}{T_1} = \left(\frac{V_1}{V_2}\right)^{\gamma - 1} = \left(\frac{1}{2}\right)^{0,4} = 0,758$$
>
> **c) Gráfico pV:**
> Curva adiabática descendente (más empinada que una isoterma) que va desde el punto $(1\text{ m}^3; 2\text{ atm})$ hasta $(2\text{ m}^3; 0,758\text{ atm})$.

#### Problema 3
Una máquina de Carnot opera entre $500\text{ K}$ y $300\text{ K}$. Si absorbe $1200\text{ J}$ de calor de la fuente caliente, calcule el trabajo realizado y el calor rechazado. Si el ciclo se invierte como refrigerador, determine su coeficiente de rendimiento.

> [!note] Resolución
> * $e = 1 - \frac{300}{500} = 0,40$
> * $W = e \cdot Q_A = 0,40 \cdot 1200 = 480\text{ J}$
> * $Q_B = Q_A - W = 1200 - 480 = 720\text{ J}$
> * Coeficiente de rendimiento como refrigerador:
>   $$CDR = \frac{T_B}{T_A - T_B} = \frac{300}{500 - 300} = 1,5$$

#### Problema 4
Un motor Otto tiene una relación de compresión de $8:1$. Calcule la eficiencia del ciclo asumiendo gas ideal diatómico ($\gamma = 1,4$).

> [!note] Resolución
> $$e = 1 - \frac{1}{r^{\gamma - 1}} = 1 - \frac{1}{8^{1,4 - 1}} = 1 - \frac{1}{8^{0,4}} = 1 - \frac{1}{2,2974} = 0,5647 \quad (56,47\%)$$

#### Problema 5
Se mezcla un líquido de masa $m$ a una temperatura $T_1$ con una cantidad igual del mismo líquido a temperatura $T_2$. El sistema está aislado térmicamente. Probar que el cambio de entropía del universo es:
$$\Delta S = 2 m c \ln\left[\frac{T_1 + T_2}{2\sqrt{T_1 T_2}}\right]$$

> [!note] Demostración
> **1. Temperatura de equilibrio ($T_f$):**
> $$m c (T_f - T_1) + m c (T_f - T_2) = 0 \implies 2 T_f = T_1 + T_2 \implies T_f = \frac{T_1 + T_2}{2}$$
>
> **2. Variación de entropía del universo (sistema aislado, $\Delta S_{\text{entorno}} = 0$):**
> $$\Delta S_{\text{univ}} = \Delta S_1 + \Delta S_2 = m c \ln\left(\frac{T_f}{T_1}\right) + m c \ln\left(\frac{T_f}{T_2}\right)$$
> Aplicando propiedades de logaritmos:
> $$\Delta S_{\text{univ}} = m c \ln\left(\frac{T_f^2}{T_1 T_2}\right) = m c \ln\left[\left(\frac{T_f}{\sqrt{T_1 T_2}}\right)^2\right] = 2 m c \ln\left(\frac{T_f}{\sqrt{T_1 T_2}}\right)$$
> Sustituyendo $T_f = \frac{T_1 + T_2}{2}$:
> $$\Delta S_{\text{univ}} = 2 m c \ln\left[\frac{T_1 + T_2}{2\sqrt{T_1 T_2}}\right] \quad \text{(Q.E.D.)}$$

### Tema 2: Selección Múltiple

1. El primer principio de la termodinámica establece que: **c) La energía no puede ser creada ni destruida, solo transformada.**
2. En un proceso adiabático de un gas ideal, se cumple que: **b) La transferencia de calor es cero.**
3. La eficiencia de esta máquina es máxima cuando: **a) Utiliza un ciclo de Carnot.**
4. El segundo principio de la termodinámica afirma que: **b) El calor no puede fluir espontáneamente de un cuerpo frío a un cuerpo caliente.**
5. Durante un ciclo de Carnot, la variación neta de entropía del sistema es: **c) Cero.**
6. En un ciclo Otto, la eficiencia depende de: **a) La relación de compresión.**
7. El ciclo Diesel consta de: **c) Dos procesos adiabáticos, un proceso isobárico y un proceso isocórico.**
8. En un sistema aislado la entropía: **d) Puede aumentar o permanecer constante.**
9. Un refrigerador trabaja bajo el principio de: **b) Transferir calor desde un cuerpo frío a uno caliente.**
10. La condición de equilibrio de un sistema aislado es que: **b) Su entropía sea máxima.**

---

## 11. Primer Examen Final - Física IV TQ (04/12/2024)

### Tema 1: Verdadero o Falso

1. El enunciado de Kelvin Planck del segundo principio afirma que es imposible convertir todo el calor en trabajo (en un proceso cíclico). **(V)**
2. La entropía es una función de estado cuya variación depende del proceso realizado. **(F)** -> **No depende** del proceso realizado.
3. La diferencia entre dos temperaturas en la escala Kelvin es la misma que la diferencia de las temperaturas equivalentes en la escala Celsius. **(V)**
4. La eficiencia de cualquier máquina puede obtenerse con las temperaturas de las fuentes térmicas. **(F)** -> **Solo de la máquina de Carnot**.
5. Las capacidades caloríficas de los gases ideales se relacionan a través de $C_p + C_v = 0$. **(F)** -> Se relacionan mediante $C_p - C_v = R$.

### Tema 2: Preguntas Teóricas

6. **¿A cuántos grados Fahrenheit equivalen $255\text{ K}$?**
   $$T(^\circ\text{F}) = 1,8 (255 - 273) + 32 = 1,8(-18) + 32 = -32,4 + 32 = -0,4^\circ\text{F}$$
7. **Características de las moléculas del gas ideal:**
   * Se mueven en forma aleatoria y continua obedeciendo las leyes de Newton.
   * El volumen ocupado por las propias moléculas es despreciable frente al volumen del recipiente.
   * No existen fuerzas de atracción o repulsión entre moléculas, excepto durante los choques, los cuales son perfectamente elásticos.
8. **Trayectorias $i \to f$ (isocórica) e $i \to f'$ (isobárica) entre dos isotermas ($T$ y $T + \Delta T$). ¿En cuál el calor es mayor?**
   * Ambas trayectorias tienen la misma variación de energía interna ($\Delta U_{if} = \Delta U_{if'}$) porque conectan las mismas isotermas.
   * Por la Primera Ley: $Q = \Delta U + W$.
   * En $i \to f$ (isocórica), $W_{if} = 0 \implies Q_{if} = \Delta U$.
   * En $i \to f'$ (isobárica de expansión), $W_{if'} > 0 \implies Q_{if'} = \Delta U + W_{if'}$.
   * Por lo tanto, el calor que interviene es mayor en la trayectoria **$i \to f'$**.
9. **Identificación de gráficos de ciclos:**
   * Primer gráfico (admisión de calor a presión constante $b \to c$): **Ciclo Diésel**.
   * Segundo gráfico (admisión de calor a volumen constante $b \to c$): **Ciclo Otto**.
   * Tercer gráfico (dos isotermas $T_H, T_C$ y dos adiabáticas $Q=0$): **Ciclo de Carnot**.

### Tema 3: Problemas

#### Problema 10
Un estudiante mide la longitud de una barra de latón con una cinta de acero a $20^\circ\text{C}$. La lectura es de $95\text{ cm}$. ¿Qué indicará la cinta para la longitud de la barra cuando ambas estén a: a) $-15^\circ\text{C}$ y b) $55^\circ\text{C}$? ($\alpha_{\text{latón}} = 19 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$, $\alpha_{\text{acero}} = 11 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$).

> [!note] Resolución
> La diferencia en la lectura se debe a la diferencia de dilatación entre la barra y la escala graduada de la cinta:
> $$\Delta L_{\text{lectura}} = L_0 \cdot \Delta T \cdot (\alpha_{\text{latón}} - \alpha_{\text{acero}})$$
> **a) A $-15^\circ\text{C}$ ($\Delta T = -35^\circ\text{C}$):**
> $$\Delta L = 95 \cdot (-35) \cdot (19 - 11) \times 10^{-6} = -0,0266\text{ cm}$$
> $$\text{Lectura} = 95 - 0,0266 = 94,97\text{ cm}$$
>
> **b) A $55^\circ\text{C}$ ($\Delta T = +35^\circ\text{C}$):**
> $$\Delta L = 95 \cdot (35) \cdot (19 - 11) \times 10^{-6} = +0,0266\text{ cm}$$
> $$\text{Lectura} = 95 + 0,0266 = 95,03\text{ cm}$$

#### Problema 11
En un recipiente aislado de capacidad térmica despreciable, $250\text{ g}$ de hielo a $0^\circ\text{C}$ se agregan a "$m$" g de agua a $18^\circ\text{C}$. a) ¿Cuál es la masa mínima de agua necesaria para derretir todo el hielo? b) ¿Cuál sería la variación de entropía del sistema? ($c_a = 4186\text{ J/kg}\cdot\text{K}$, $L_f = 334880\text{ J/kg}$).

> [!note] Resolución
> **a) Masa mínima de agua ($T_f = 0^\circ\text{C}$):**
> $$Q_{\text{fusión}} = 0,25\text{ kg} \cdot 334880\text{ J/kg} = 83720\text{ J}$$
> $$m \cdot 4186 \cdot (18 - 0) = 83720 \implies m = \frac{83720}{75348} = 1,111\text{ kg} = 1111\text{ g}$$
>
> **b) Variación de entropía del sistema:**
> $$\Delta S = \frac{Q_{\text{fusión}}}{T_{\text{fusión}}} + m c_a \ln\left(\frac{T_f}{T_i}\right)$$
> $$\Delta S = \frac{83720}{273} + 1,111 \cdot 4186 \cdot \ln\left(\frac{273}{291}\right) = 306,67 - 296,95 = 9,72\text{ J/K}$$

#### Problema 12
Un gas ideal realiza un ciclo termodinámico (Ciclo Brayton): 1-2 compresión adiabática desde $25^\circ\text{C}$ hasta $325^\circ\text{C}$, 2-3 expansión isobárica hasta $780^\circ\text{C}$, 3-4 expansión adiabática hasta $275^\circ\text{C}$, 4-1 compresión isobárica hasta el estado inicial. Obtener el rendimiento del ciclo.

> [!note] Resolución
> * Calor absorbido (proceso $2 \to 3$, isobárico):
>   $$Q_{\text{abs}} = n C_p (T_3 - T_2) = n C_p (780 - 325) = 455 n C_p$$
> * Calor cedido (proceso $4 \to 1$, isobárico):
>   $$|Q_{\text{ced}}| = n C_p (T_4 - T_1) = n C_p (275 - 25) = 250 n C_p$$
> * Eficiencia del ciclo:
>   $$e = 1 - \frac{|Q_{\text{ced}}|}{Q_{\text{abs}}} = 1 - \frac{250 n C_p}{455 n C_p} = 1 - 0,5495 = 0,4505 \quad (45,05\%)$$

---

## 12. Segundo Examen Final - Física IV TQ (18/12/2024)

### Tema 1: Verdadero o Falso

1. Una placa que tiene un agujero se calienta, al cabo de un tiempo ocurre que el diámetro de éste, disminuye. **(F)** -> El diámetro **aumenta**.
2. Para el modelo cinético molecular del gas ideal las moléculas tienen direcciones bien definidas. **(F)** -> Se mueven **en cualquier dirección (aleatoriamente)**.
3. El mecanismo de transferencia de calor que no requiere un medio material para transferirse es la convección. **(F)** -> Es la **radiación**.
4. La energía interna de una masa determinada de gas ideal solo depende de su temperatura absoluta. **(V)**
5. Una explicación del enunciado de Clausius de la segunda ley es: "El calor no fluye naturalmente de un foco caliente a otro frío". **(F)** -> No fluye naturalmente de un foco **frío a otro caliente**.

### Tema 2: Preguntas Teóricas

6. **Refrigerador con $CDR = 8$, compartimiento de hielo a $-9^\circ\text{C}$. Temperatura ambiente en $^\circ\text{C}$ si trabaja con ciclo de Carnot:**
   * $T_B = -9 + 273 = 264\text{ K}$
   * $CDR = \frac{T_B}{T_A - T_B} \implies 8 = \frac{264}{T_A - 264} \implies T_A - 264 = 33 \implies T_A = 297\text{ K} = 24^\circ\text{C}$.
7. **Una variación de temperatura de $45^\circ\text{C}$ ¿a cuánto equivale en la escala Fahrenheit?**
   $$\Delta T(^\circ\text{F}) = \frac{180}{100} \cdot 45^\circ\text{C} = 1,8 \cdot 45 = 81^\circ\text{F}$$
8. **Propiedades que solo dependen de los estados inicial y final (funciones de estado):**
   **Variación de entropía - variación de entalpía - variación de energía interna - presión.** *(Trabajo y calor dependen de la trayectoria)*.

### Tema 3: Problemas

#### Problema 9
Un gas ideal se somete a un ciclo Otto: $1 \to 2$ calentamiento isocórico, $2 \to 3$ expansión adiabática, $3 \to 4$ enfriamiento isocórico, $4 \to 1$ compresión adiabática. Datos: $P_1 = 4\text{ bar}$, $V_1 = 8\text{ L}$, $P_2 = 8\text{ bar}$, $V_3 = 14\text{ L}$, $\gamma = 1,4$. Determinar su rendimiento.

> [!note] Resolución
> **Método 1 (Fórmula directa del ciclo Otto):**
> $$e = 1 - \frac{1}{(V_3 / V_1)^{\gamma - 1}} = 1 - \frac{1}{(14 / 8)^{0,4}} = 1 - \frac{1}{1,2508} = 0,2005 \quad (20,05\%)$$
>
> **Método 2 (Calculando presiones y calores):**
> * $P_3 = P_2 \left(\frac{V_2}{V_3}\right)^\gamma = 8 \left(\frac{8}{14}\right)^{1,4} = 3,65\text{ bar}$
> * $P_4 = P_1 \left(\frac{V_1}{V_4}\right)^\gamma = 4 \left(\frac{8}{14}\right)^{1,4} = 1,83\text{ bar}$
> * $Q_{\text{abs}} = \frac{V_1 (P_2 - P_1)}{\gamma - 1} = \frac{8(8 - 4)}{0,4} = 80\text{ bar}\cdot\text{L}$
> * $|Q_{\text{ced}}| = \frac{V_3 (P_3 - P_4)}{\gamma - 1} = \frac{14(3,65 - 1,83)}{0,4} = 63,7\text{ bar}\cdot\text{L}$
> * $e = \frac{80 - 63,7}{80} = 0,2038 \quad (20,38\%)$

#### Problema 10
¿Cuánto calor en J se deben extraer de una masa de $180\text{ g}$ de vapor de agua a $100^\circ\text{C}$ para convertirlo en agua a $20^\circ\text{C}$? ¿Cuál es la variación de entropía del sistema vapor-agua? ($c_a = 4190\text{ J/kg}\cdot^\circ\text{C}$, $L_v = 2,26 \times 10^6\text{ J/kg}$).

> [!note] Resolución
> * **Calor extraído:**
>   $$Q = -m L_v + m c_a (T_f - T_i) = -0,18 \cdot (2,26 \times 10^6) + 0,18 \cdot 4190 \cdot (20 - 100)$$
>   $$Q = -406800 - 60336 = -467136\text{ J}$$
>   (Se deben extraer $467136\text{ J}$).
> * **Variación de entropía:**
>   $$\Delta S = \frac{-406800}{373} + 0,18 \cdot 4190 \ln\left(\frac{293}{373}\right) = -1090,62 - 182,07 = -1272,69\text{ J/K}$$

#### Problema 11
En un tanque metálico cerrado de $2\text{ L}$ hay $3,5\text{ g}$ de oxígeno ($O_2$) a $16^\circ\text{C}$. La presión atmosférica es de $740\text{ mmHg}$ y la temperatura exterior es de $20^\circ\text{C}$. Si se abre el recipiente calcular la cantidad de gramos de oxígeno que entra o sale. ($M = 32\text{ g/mol}$).

> [!note] Resolución
> * $n_1 = \frac{3,5}{32} = 0,1094\text{ mol}$, $T_1 = 16 + 273 = 289\text{ K}$
> * Presión inicial en el tanque:
>   $$P_1 = \frac{n_1 R T_1}{V} = \frac{0,1094 \cdot 0,082 \cdot 289}{2} = 1,296\text{ atm}$$
> * Presión atmosférica exterior: $P_2 = \frac{740}{760} = 0,9737\text{ atm}$, $T_2 = 20 + 273 = 293\text{ K}$.
> * Como $P_1 > P_2$, **sale oxígeno** del recipiente. Moles finales en el recipiente:
>   $$n_2 = \frac{P_2 V}{R T_2} = \frac{0,9737 \cdot 2}{0,082 \cdot 293} = 0,0811\text{ mol}$$
> * Moles que salen: $\Delta n = 0,1094 - 0,0811 = 0,0283\text{ mol}$.
> * **Masa que sale:** $\Delta m = 0,0283 \cdot 32 = 0,91\text{ g}$ (con redondeo a 2 decimales en $n$: $0,96\text{ g}$).

---

# Año 2025

## 13. Primer Examen Parcial - Turno Mañana (09/04/2025)

### Tema 1: Problemas

#### Problema 1
En 1983, en Estados Unidos se empezó a utilizar la moneda de centavo de zinc revestida de cobre en lugar de cobre puro. Si la masa del antiguo centavo de cobre es de $3,083\text{ g}$ en tanto que la del nuevo centavo es de $2,517\text{ g}$, calcule el porcentaje de zinc (por volumen) en el nuevo centavo. ($\rho_{Cu} = 8,960\text{ g/cm}^3$, $\rho_{Zn} = 7,133\text{ g/cm}^3$).

> [!note] Resolución
> *(Idéntico al Problema 1 del Parcial 2024)*
> * $V_{\text{total}} = \frac{3,083}{8,960} = 0,344085\text{ cm}^3$
> * $V_{Zn} = \frac{3,083 - 2,517}{8,960 - 7,133} = \frac{0,566}{1,827} = 0,3098\text{ cm}^3$
> * $\% V_{Zn} = \frac{0,3098}{0,344085} \times 100 = 90,04\%$

#### Problema 2
Una ventana tiene dimensiones de $1,40 \times 2,5\text{ m}$ y está hecha de vidrio ($k_v = 0,8\text{ W/m}\cdot\text{K}$) de $5,20\text{ mm}$ de espesor. Temperatura exterior $-20^\circ\text{C}$, interior $19,5^\circ\text{C}$. a) ¿A qué tasa se pierde calor a través de la ventana? b) ¿A qué tasa se perdería calor si se la cubre con una capa de papel ($k_p = 0,0500\text{ W/m}\cdot^\circ\text{C}$) de $0,750\text{ mm}$?

> [!note] Resolución
> * Área: $A = 1,40 \cdot 2,5 = 3,5\text{ m}^2$
> * Diferencia de temperatura: $\Delta T = 19,5 - (-20) = 39,5^\circ\text{C}$
>
> **a) Tasa de pérdida solo con vidrio ($L_v = 5,20 \times 10^{-3}\text{ m}$):**
> $$H_a = \frac{k_v A \Delta T}{L_v} = \frac{0,8 \cdot 3,5 \cdot 39,5}{5,20 \times 10^{-3}} = \frac{110,6}{0,0052} = 21269,23\text{ W} \approx 21,27\text{ kW}$$
>
> **b) Tasa de pérdida con vidrio + papel ($L_p = 0,750 \times 10^{-3}\text{ m}$):**
> $$H_b = \frac{A \Delta T}{\frac{L_v}{k_v} + \frac{L_p}{k_p}} = \frac{3,5 \cdot 39,5}{\frac{0,0052}{0,8} + \frac{0,00075}{0,05}} = \frac{138,25}{0,0065 + 0,015} = \frac{138,25}{0,0215} = 6430,23\text{ W} \approx 6,43\text{ kW}$$

#### Problema 3
Dos moles de gas helio gaseoso inicialmente a $300\text{ K}$ y $0,4\text{ atm}$ se comprimen isotérmicamente a $1,2\text{ atm}$. Encuentre: a) el volumen final del gas, b) el trabajo hecho y c) el flujo de calor transferido d) Represente este proceso en el plano pV.

> [!note] Resolución
> **a) Volumen final:**
> $$V_f = \frac{n R T}{P_f} = \frac{2 \cdot 0,082 \cdot 300}{1,2} = 41\text{ L} = 0,041\text{ m}^3$$
>
> **b) Trabajo hecho por el gas:**
> $$W = n R T \ln\left(\frac{P_i}{P_f}\right) = 2 \cdot 8,314 \cdot 300 \cdot \ln\left(\frac{0,4}{1,2}\right) = -5480,32\text{ J}$$
>
> **c) Flujo de calor transferido:**
> Como es isotérmico ($\Delta U = 0$):
> $$Q = W = -5480,32\text{ J}$$
>
> **d) Representación pV:**
> Rama de hipérbola ascendente hacia la izquierda, partiendo desde el punto inicial $(123\text{ L}; 0,4\text{ atm})$ hasta el punto final $(41\text{ L}; 1,2\text{ atm})$.

#### Problema 4
Ecuación de Van der Waals: $\left(p + \frac{a n^2}{V^2}\right)(V - n b) = n R T$. Encuentre una ecuación para calcular el trabajo realizado por un gas de Van der Waals en un proceso isotérmico.

> [!note] Demostración
> Despejamos la presión $p$ en función del volumen $V$:
> $$p = \frac{n R T}{V - n b} - \frac{a n^2}{V^2}$$
> El trabajo en un proceso cuasiestático viene dado por $W = \int_{V_i}^{V_f} p \, dV$:
> $$W = \int_{V_i}^{V_f} \left( \frac{n R T}{V - n b} - \frac{a n^2}{V^2} \right) dV$$
> Como $T$ es constante en un proceso isotérmico:
> $$W = n R T \int_{V_i}^{V_f} \frac{dV}{V - n b} - a n^2 \int_{V_i}^{V_f} V^{-2} \, dV$$
> Resolviendo las integrales:
> $$W = n R T \left[ \ln(V - n b) \right]_{V_i}^{V_f} - a n^2 \left[ -\frac{1}{V} \right]_{V_i}^{V_f}$$
> $$W = n R T \ln\left(\frac{V_f - n b}{V_i - n b}\right) + a n^2 \left(\frac{1}{V_f} - \frac{1}{V_i}\right)$$

### Tema 2: Selección Múltiple

1. Al respecto de la presión hidrostática se puede afirmar que es la presión: **d) ejercida por un fluido en reposo sobre un objeto sumergido.**
2. Un barómetro mide: **c) La presión atmosférica.**
3. El coeficiente de dilatación lineal es: **a) La relación entre el cambio de longitud (unitario) y el cambio de temperatura.**
4. La ley que describe la transferencia de calor por radiación es: **c) Ley de Stefan-Boltzmann.**
5. Cuando un cuerpo sólido absorbe calor, pero no aumenta su temperatura, entonces: **b) Alcanza su temperatura de fusión.**
6. El calor se transfiere por conducción cuando: **a) Se transfiere debido a la vibración de las partículas componentes de un cuerpo.**
7. Respecto a la transferencia de calor por convección, es correcto afirmar que es: **c) La transferencia de calor a través del movimiento de fluidos.**
8. Si la temperatura de un gas ideal aumenta en un proceso isocórico, entonces es correcto afirmar que: **b) La presión aumenta.**
9. El calor latente de una sustancia, se define como: **b) La cantidad de calor necesaria para cambiar el estado físico de una sustancia (por unidad de masa).**
10. El primer principio de la termodinámica, afirma que: **a) La energía no se puede crear ni destruir, solo se puede transformar.**

---

## 14. Primer Examen Parcial - Fila 1 y Fila 2 (09/04/2025)

### Tema 1: Verdadero o Falso (Fila 1)

1. Es necesario que se produzca un cambio de presión para que el sistema realice trabajo. **(F)** -> Cambio de **volumen**.
2. Una sustancia sólida debe ceder calor para pasar a la fase líquida. **(F)** -> Debe **absorber** calor.
3. Un sistema termodinámico puede intercambiar energía con su entorno por transferencia de calor o mediante trabajo mecánico. **(V)**
4. Una variación de temperatura de $280\text{ K}$ equivale a una variación de $85^\circ\text{F}$. **(F)** -> $\Delta T(^\circ\text{F}) = 1,8 \cdot 280 = \mathbf{504^\circ\text{F}}$.
5. Si se calientan dos varillas de cobre de distinta longitud en forma conjunta, ambas se alargarán en la misma longitud. **(F)** -> La de **mayor longitud se alargará más**.
6. Los manómetros miden la presión basándose en la diferencia de dos niveles de líquido en un tubo en U. **(V)**
7. El calor se propaga de un medio a otro siempre y cuando exista medio material que los conecte. **(F)** -> En la **radiación** el calor se propaga en el vacío.
8. Una mezcla de agua hirviendo y vapor se mantiene a temperatura constante. **(V)**
9. La energía interna $U$ cambia en una cantidad igual a $Q - W$, esta ley también puede plantearse para un proceso infinitesimal. **(V)**
10. Según el primer principio de la Termodinámica, en un proceso isotérmico la variación de energía interna es igual al trabajo realizado. **(F)** -> Es igual **a cero**.

*(Nota: La Fila 2 contiene las mismas afirmaciones reordenadas más la ecuación del gas ideal: "Las relaciones de p, V, T y n se pueden combinar para formar una sola ecuación llamada ecuación del gas ideal" -> **Verdadero**).*

### Tema 2: Problemas (Fila 1 y Fila 2)

#### Problema 11 (Fila 1) / 12 (Fila 2)
El tanque de gasolina, de latón, de un automóvil tiene un volumen de $56,8\text{ L}$ a $10^\circ\text{C}$. Está lleno hasta el borde. $\beta_{\text{gasolina}} = 9,6 \times 10^{-4}\text{ }^\circ\text{C}^{-1}$, $\beta_{\text{latón}} = 6 \times 10^{-5}\text{ }^\circ\text{C}^{-1}$. Calcular qué volumen de gasolina se derramará si la temperatura se eleva a $30^\circ\text{C}$.

> [!note] Resolución
> $$V_{\text{derr}} = \Delta V_g - \Delta V_l = V_0 \Delta T (\beta_g - \beta_l)$$
> $$V_{\text{derr}} = 56,8 \cdot (30 - 10) \cdot (9,6 \times 10^{-4} - 6 \times 10^{-5}) = 56,8 \cdot 20 \cdot (9 \times 10^{-4}) = 1,02\text{ L}$$
> *(Nota: En la Fila 2 la temperatura sube de $10^\circ\text{C}$ a $20^\circ\text{C}$, dando $\Delta T = 10^\circ\text{C} \implies V_{\text{derr}} = 0,51\text{ L}$)*.

#### Problema 12 (Fila 1) / 13 (Fila 2)
Se quiere fundir $1\text{ kg}$ de hielo a $23^\circ\text{F}$ echando agua a $140^\circ\text{F}$. ¿Cuántos litros de agua se necesitan? ($c_a = 1\text{ cal/g}\cdot^\circ\text{C}$, $c_h = 0,5\text{ cal/g}\cdot^\circ\text{C}$, $L_f = 80\text{ cal/g}$).

> [!note] Resolución
> * $T_{\text{hielo}} = \frac{5}{9}(23 - 32) = -5^\circ\text{C}$
> * $T_{\text{agua}} = \frac{5}{9}(140 - 32) = 60^\circ\text{C}$
> * $Q_{\text{abs}} = 1000 \cdot 0,5 \cdot (0 - (-5)) + 1000 \cdot 80 = 2500 + 80000 = 82500\text{ cal}$
> * $Q_{\text{ced}} = m \cdot 1 \cdot (60 - 0) = 60 m$
> * $60 m = 82500 \implies m = 1375\text{ g} = 1,375\text{ kg} \implies V = 1,375\text{ litros}$.

#### Problema 13 (Fila 1) / 11 (Fila 2)
Un gas ideal describe en sentido horario un ciclo rectangular en el plano PV. Volúmenes: $V_1 = 10\text{ L}$, $V_2 = 20\text{ L}$. Presiones: $P_4 = 1,8 \times 10^5\text{ Pa}$, $P_1 = 2,8 \times 10^5\text{ Pa}$. $T_{\text{max}} = 673\text{ K}$. Calcular: a) trabajo del ciclo; b) calor $Q$ en la expansión isobárica $1 \to 2$; c) variación de energía interna $\Delta U_{1 \to 3}$. ($C_v = \frac{3}{2} R$).

> [!note] Resolución
> **a) Trabajo del ciclo:**
> $$W = (P_1 - P_4)(V_2 - V_1) = (2,8 - 1,8) \times 10^5 \cdot (20 - 10) \times 10^{-3} = 1000\text{ J}$$
>
> **b) Calor en la expansión isobárica $1 \to 2$ ($C_p = \frac{5}{2} R$):**
> $$Q_{12} = n C_p (T_2 - T_1) = \frac{5}{2} (P_2 V_2 - P_1 V_1) = \frac{5}{2} P_1 (V_2 - V_1)$$
> $$Q_{12} = 2,5 \cdot (2,8 \times 10^5) \cdot (10 \times 10^{-3}) = 7000\text{ J}$$
>
> **c) Variación de energía interna $\Delta U_{1 \to 3}$:**
> $$\Delta U_{13} = n C_v (T_3 - T_1) = \frac{3}{2} (P_3 V_3 - P_1 V_1) = \frac{3}{2} (P_4 V_2 - P_1 V_1)$$
> $$\Delta U_{13} = 1,5 \cdot (1,8 \cdot 20 - 2,8 \cdot 10) \times 10^5 \cdot 10^{-3} = 1,5 \cdot (36 - 28) \cdot 100 = 1200\text{ J}$$

---

## 15. Segundo Examen Parcial - Turno Mañana (28/05/2025 y 05/11/2025)

### Tema 1: Problemas

#### Problema 1
Con cada ciclo, un motor de $2500\text{ W}$ extrae $2100\text{ J}$ de un depósito térmico a $90^\circ\text{C}$ y expulsa $1500\text{ J}$ a un depósito térmico a $20^\circ\text{C}$. Calcular: a) el trabajo hecho para cada ciclo; b) la eficiencia del motor; c) el tiempo que le toma cada ciclo.

> [!note] Resolución
> **a) Trabajo por ciclo:**
> $$W = Q_A - Q_B = 2100 - 1500 = 600\text{ J}$$
>
> **b) Eficiencia del motor:**
> $$e = \frac{W}{Q_A} = \frac{600}{2100} = 0,2857 \quad (28,57\%)$$
>
> **c) Tiempo por ciclo:**
> $$P = \frac{W}{t} \implies t = \frac{W}{P} = \frac{600\text{ J}}{2500\text{ W}} = 0,24\text{ s}$$

#### Problema 2
Un refrigerador con un coeficiente de desempeño de $3,80$ se está usando para enfriar $2\text{ L}$ de agua mineral de $25^\circ\text{C}$ a $4^\circ\text{C}$. Si el refrigerador usa $480\text{ W}$: a) determinar el tiempo que le llevará al agua llegar a los $4^\circ\text{C}$; b) calcular el calor expulsado por el refrigerador al ambiente. ($c_a = 4,19\text{ kJ/kg}\cdot\text{K}$, $\rho = 1\text{ g/cm}^3$).

> [!note] Resolución
> * Masa de agua: $m = 2\text{ L} \cdot 1\text{ kg/L} = 2\text{ kg}$
> * Calor extraído del agua ($Q_B$):
>   $$Q_B = m c_a \Delta T = 2 \cdot 4190 \cdot (25 - 4) = 175980\text{ J}$$
> * Potencia de extracción térmica ($\dot{Q}_B$):
>   $$CDR = \frac{Q_B}{W} = \frac{\dot{Q}_B}{P} \implies \dot{Q}_B = 3,80 \cdot 480\text{ W} = 1824\text{ W}$$
>
> **a) Tiempo requerido:**
> $$t = \frac{Q_B}{\dot{Q}_B} = \frac{175980\text{ J}}{1824\text{ W}} = 96,48\text{ s}$$
>
> **b) Calor expulsado al ambiente ($Q_A$):**
> * Trabajo eléctrico consumido: $W = P \cdot t = 480 \cdot 96,48 = 46310,53\text{ J}$ (o bien $W = \frac{Q_B}{CDR} = \frac{175980}{3,80} = 46310,53\text{ J}$).
> * Calor expulsado:
>   $$Q_A = Q_B + W = 175980 + 46310,53 = 222290,53\text{ J} \approx 222,29\text{ kJ}$$

#### Problema 3
Se toma una barra de acero ($c_{\text{acero}} = 0,448\text{ kJ/kg}\cdot\text{K}$) de $0,545\text{ kg}$ de un fogón a $1000^\circ\text{C}$ y se deja caer dentro de $10\text{ kg}$ de agua a $22^\circ\text{C}$. Determine el cambio total de entropía del sistema agua-barra. ($c_a = 4,186\text{ kJ/kg}\cdot\text{K}$).

> [!note] Resolución
> **1. Temperatura de equilibrio ($T_f$):**
> $$m_{\text{ac}} c_{\text{ac}} (1000 - T_f) = m_a c_a (T_f - 22)$$
> $$0,545 \cdot 448 (1000 - T_f) = 10 \cdot 4186 (T_f - 22)$$
> $$244,16 (1000 - T_f) = 41860 (T_f - 22)$$
> $$244160 - 244,16 T_f = 41860 T_f - 920920 \implies 42104,16 T_f = 1165080 \implies T_f = 27,67^\circ\text{C} = 300,67\text{ K}$$
>
> **2. Cambio total de entropía:**
> * Barra de acero ($T_i = 1273\text{ K}$):
>   $$\Delta S_{\text{acero}} = 0,545 \cdot 448 \ln\left(\frac{300,67}{1273}\right) = 244,16 \cdot (-1,4431) = -352,35\text{ J/K}$$
> * Agua ($T_i = 295\text{ K}$):
>   $$\Delta S_{\text{agua}} = 10 \cdot 4186 \ln\left(\frac{300,67}{295}\right) = 41860 \cdot 0,01904 = +796,95\text{ J/K}$$
> * **Total:**
>   $$\Delta S_{\text{total}} = -352,35 + 796,95 = +444,60\text{ J/K}$$

#### Problema 4
El aire en un cilindro de un motor diésel es rápidamente comprimido desde $T_1 = 20^\circ\text{C}$, $P_1 = 1\text{ atm}$ y $V_1 = 600\text{ cm}^3$ a $V_2 = 45\text{ cm}^3$. Suponiendo aire como gas diatómico ideal ($\gamma = 1,4$), encuentre: a) la temperatura final; b) la presión final.

> [!note] Resolución
> **a) Temperatura final ($T_1 = 293\text{ K}$):**
> $$T_2 = T_1 \left(\frac{V_1}{V_2}\right)^{\gamma - 1} = 293 \left(\frac{600}{45}\right)^{0,4} = 293 \cdot (13,333)^{0,4} = 293 \cdot 2,8192 = 826,03\text{ K} = 553,03^\circ\text{C}$$
>
> **b) Presión final:**
> $$P_2 = P_1 \left(\frac{V_1}{V_2}\right)^{\gamma} = 1 \left(\frac{600}{45}\right)^{1,4} = (13,333)^{1,4} = 37,59\text{ atm}$$

### Tema 2: Selección Múltiple

1. En una compresión adiabática de un gas ideal: **c) La temperatura se incrementa.**
2. El Primer Principio de la Termodinámica expresa: **c) La conservación de la energía.**
3. En un proceso cíclico: **e) Las opciones b) y d) son correctas** ($\Delta U = 0$ y $W_{\text{neto}} = Q_{\text{neto}}$).
4. Con respecto a una máquina que funciona con el ciclo de Carnot no es correcto afirmar que: **d) Es el ciclo más eficiente que puede obtenerse entre dos focos térmicos por lo que se lo implementa en las máquinas reales.**
5. Seleccione la afirmación incorrecta: **b) En un proceso adiabático no se realiza trabajo.**
6. El enunciado: "No es posible un proceso cuyo único resultado sea la absorción de una cantidad de calor Q desde un foco más frío y la transferencia de la misma cantidad de calor a un foco más caliente", corresponde: **c) Al Enunciado de Clausius del Segundo Principio de la Termodinámica.**
7. La condición de equilibrio de un sistema termodinámico es: **c) Que su entropía sea máxima.**
8. La eficiencia del ciclo Otto depende de: **e) Las opciones c) y d) satisfacen** (razón de compresión y tipo de gas $\gamma$).
9. El segundo Principio de la Termodinámica afirma que: **e) La entropía de un sistema aislado aumenta o se mantiene constante.**
10. El ciclo Diesel se aplica a los motores de combustión interna y consta de: **c) Dos procesos adiabáticos, un proceso isobárico y uno isocórico.**

---

## 16. Segundo Examen Parcial - PC A y PC B (28/05/2025)

### Versión PC A

* **Verdadero o Falso:**
  1. Enunciado de la 2da. Ley según Carnot: Es imposible que una máquina térmica absorba calor de una fuente a alta temperatura y lo transforme totalmente en trabajo. **(F)** -> Según **Kelvin-Planck**.
  2. La entropía siempre aumenta, ya sea en procesos reversibles o irreversibles. **(F)** -> En procesos **irreversibles** (en reversibles aislados es constante).
  3. Cuando una máquina de Carnot se invierte funciona como refrigerador o bomba de calor de Carnot. **(V)**
  4. La variación de entropía entre dos estados es independiente del proceso que conecta a los mismos. **(V)**
  5. La eficiencia de cualquier máquina puede obtenerse con las temperaturas de las fuentes térmicas. **(F)** -> Solo **de una máquina de Carnot**.
  6. En un proceso adiabático reversible el cambio de entropía es cero. **(V)**
  7. Una bomba de calor de Carnot extrae $450\text{ J}$ de calor del foco frío y expulsa $600\text{ J}$ al foco caliente. Su coeficiente de rendimiento es $2,75$. **(F)** -> $CDR_{\text{bomba}} = \frac{Q_A}{W} = \frac{600}{600 - 450} = \mathbf{4}$.
* **Pregunta 8 (Eficiencia del 100%):** No es posible construir una máquina térmica con eficiencia del 100%. Para que $e = 1 - \frac{Q_B}{Q_A} = 1$, debería ser $Q_B = 0$, lo cual viola el enunciado de Kelvin-Planck de la Segunda Ley de la Termodinámica.
* **Problemas 9 y 10:** Resueltos idénticamente en el examen 2023 (Problemas 12 de PC 1 y 12 de PC 2).
* **Problema 11:** Máquina de Carnot con fuente baja a $291^\circ\text{C}$ ($564\text{ K}$) y $e = 40\%$. Aumentar eficiencia a $45\%$.
  * $T_A = \frac{564}{1 - 0,40} = 940\text{ K}$
  * $T_A' = \frac{564}{1 - 0,45} = 1025,45\text{ K}$
  * $\Delta T_A = 1025,45 - 940 = 85,45^\circ\text{C}$.

### Versión PC B

* **Problema 2:** Cubo de hielo de $0,05\text{ kg}$ a $-10^\circ\text{C}$ en $0,5\text{ kg}$ de agua a $35^\circ\text{C}$.
  * $Q_{\text{hielo}} = 0,05 \cdot 2090 \cdot 10 + 0,05 \cdot 334400 = 17765\text{ J}$.
  * $17765 + 0,05 \cdot 4180 T_f = 0,5 \cdot 4180 (35 - T_f) \implies T_f = 24,09^\circ\text{C} = 297,09\text{ K}$.
  * $\Delta S = 0,05 \cdot 2090 \ln(273/263) + \frac{16720}{273} + 0,05 \cdot 4180 \ln(297,09/273) + 0,5 \cdot 4180 \ln(297,09/308) = 7,44\text{ J/K}$.
* **Problema 3:** Ciclo Otto con $2\text{ moles}$ de gas diatómico ($\gamma = 1,4$) entre $V_1 = 10\text{ L}, P_1 = 8\text{ atm}$ y $V_3 = 25\text{ L}, P_3 = 2\text{ atm}$.
  * $T_1 = 487,80\text{ K}$, $T_2 = 338,12\text{ K}$, $T_3 = 304,88\text{ K}$, $T_4 = 439,85\text{ K}$.
  * $e_{\text{Otto}} = 1 - \frac{1}{(25/10)^{0,4}} = 30,68\%$.
  * $e_{\text{Carnot}} = 1 - \frac{304,88}{487,80} = 37,50\%$.
* **Problema 4:** Máquina de Carnot con $T_B = 285^\circ\text{C}$ ($558\text{ K}$), subir eficiencia de $35\%$ a $45\%$.
  * $T_A = \frac{558}{0,65} = 858,46\text{ K}$; $T_A' = \frac{558}{0,55} = 1014,55\text{ K} \implies \Delta T_A = 156,08^\circ\text{C}$.
* **Refrigerador de Carnot (Ítem 9):** Absorbe $800\text{ J}$ al ambiente y extrae $550\text{ J}$ del foco frío.
  * $CDR = \frac{550}{800 - 550} = 2,2$.

---

## 17. Primer Examen Final - Turno Mañana (18/06/2025)

### Tema 1: Problemas

#### Problema 1
Un alambre de $50\text{ cm}$ se dobla en forma circular dejando una hendidura de $1\text{ cm}$. Se aumenta la temperatura uniformemente en $100^\circ\text{C}$. A la nueva temperatura la hendidura tiene $1,002\text{ cm}$. ¿Cuál es el coeficiente de dilatación lineal del alambre? ¿Cuál es la longitud final del alambre?

> [!note] Resolución
> La hendidura se dilata exactamente igual que un segmento sólido del mismo material de longitud $L_{0,\text{hend}} = 1\text{ cm}$:
> $$\Delta L_{\text{hend}} = L_{0,\text{hend}} \cdot \alpha \cdot \Delta T \implies 1,002 - 1 = 1 \cdot \alpha \cdot 100$$
> $$\alpha = \frac{0,002}{100} = 2 \times 10^{-5}\text{ }^\circ\text{C}^{-1}$$
> **Longitud final del alambre:**
> $$L_f = L_0 (1 + \alpha \Delta T) = 50 (1 + 2 \times 10^{-5} \cdot 100) = 50 (1,002) = 50,1\text{ cm}$$

#### Problema 2
En un recipiente cerrado de $2\text{ L}$ hay $3,5\text{ g}$ de oxígeno a $17^\circ\text{C}$. Presión atmosférica $740\text{ mmHg}$, temperatura exterior $17^\circ\text{C}$. Si se abre el recipiente, calcular la cantidad en gramos de oxígeno que entra o sale. ($M_{O_2} = 32\text{ g/mol}$).

> [!note] Resolución
> * $T = 17 + 273 = 290\text{ K}$, $P_{\text{atm}} = \frac{740}{760}\text{ atm} = 0,9737\text{ atm}$
> * Moles iniciales: $n_1 = \frac{3,5}{32} = 0,1094\text{ mol}$
> * Presión inicial: $P_1 = \frac{0,1094 \cdot 0,082 \cdot 290}{2} = 1,30\text{ atm} > P_{\text{atm}}$ (sale oxígeno).
> * Moles finales en el recipiente:
>   $$n_2 = \frac{P_{\text{atm}} V}{R T} = \frac{0,9737 \cdot 2}{0,082 \cdot 290} = 0,0819\text{ mol}$$
> * Masa final: $m_2 = 0,0819 \cdot 32 = 2,62\text{ g}$.
> * **Masa que sale:** $\Delta m = 3,5 - 2,62 = 0,88\text{ g}$.

#### Problema 3
Un calorímetro ideal contiene una mezcla de agua y hielo con una masa total de $1,2\text{ kg}$, se deja caer un bloque de cobre de $3,5\text{ kg}$ a $80^\circ\text{C}$. Cuando se alcanza el equilibrio térmico la temperatura del agua es de $8^\circ\text{C}$. a) ¿Cuánto hielo existía inicialmente? b) Variación de entropía del universo. ($c_a = 4186\text{ J/kg}\cdot\text{K}$, $c_{Cu} = 385\text{ J/kg}\cdot\text{K}$, $L_f = 334880\text{ J/kg}$).

> [!note] Resolución
> **a) Masa inicial de hielo ($m_h$):**
> * Calor cedido por el cobre:
>   $$Q_{\text{ced}} = 3,5 \cdot 385 \cdot (80 - 8) = 97020\text{ J}$$
> * Calor absorbido por la mezcla (fusión del hielo + calentamiento de toda la masa $1,2\text{ kg}$ desde $0^\circ\text{C}$ hasta $8^\circ\text{C}$):
>   $$Q_{\text{abs}} = m_h \cdot 334880 + 1,2 \cdot 4186 \cdot (8 - 0) = 334880 m_h + 40185,6$$
> * Igualando calores:
>   $$334880 m_h + 40185,6 = 97020 \implies 334880 m_h = 56834,4 \implies m_h = 0,1697\text{ kg} \approx 169,7\text{ g}$$
>
> **b) Variación de entropía del universo ($T_f = 281\text{ K}$):**
> $$\Delta S = \Delta S_{Cu} + \Delta S_{\text{fusión}} + \Delta S_{\text{agua total}}$$
> $$\Delta S = 3,5 \cdot 385 \ln\left(\frac{281}{353}\right) + \frac{56834,4}{273} + 1,2 \cdot 4186 \ln\left(\frac{281}{273}\right)$$
> $$\Delta S = -307,46 + 208,18 + 145,10 = +45,82\text{ J/K}$$

#### Problema 4
Una máquina térmica que utiliza $1\text{ mol}$ de gas ideal diatómico ($C_v = \frac{5}{2} R$) inicialmente a $T_1 = 495\text{ K}$, realiza: $1 \to 2$ expansión isotérmica hasta duplicar su volumen ($V_2 = 2 V_1$), $2 \to 3$ enfriamiento isocórico hasta $T_3 = 207\text{ K}$, $3 \to 4$ compresión isotérmica hasta $V_1$, $4 \to 1$ calentamiento isocórico hasta $T_1$. Calcular la eficiencia de esta máquina térmica.

> [!note] Resolución
> * **Calores absorbidos (procesos $4 \to 1$ y $1 \to 2$):**
>   $$Q_{41} = n C_v (T_1 - T_4) = 1 \cdot \frac{5}{2} (8,314) \cdot (495 - 207) = 5986,08\text{ J}$$
>   $$Q_{12} = n R T_1 \ln\left(\frac{V_2}{V_1}\right) = 1 \cdot 8,314 \cdot 495 \cdot \ln(2) = 2852,61\text{ J}$$
>   $$Q_{\text{abs}} = 5986,08 + 2852,61 = 8838,69\text{ J}$$
> * **Trabajo neto del ciclo ($W_{\text{neto}} = W_{12} + W_{34}$):**
>   $$W_{12} = 2852,61\text{ J}$$
>   $$W_{34} = n R T_3 \ln\left(\frac{V_1}{V_2}\right) = 1 \cdot 8,314 \cdot 207 \cdot \ln(0,5) = -1192,91\text{ J}$$
>   $$W_{\text{neto}} = 2852,61 - 1192,91 = 1659,70\text{ J}$$
> * **Eficiencia:**
>   $$e = \frac{W_{\text{neto}}}{Q_{\text{abs}}} = \frac{1659,70}{8838,69} = 0,1878 \quad (18,78\%)$$

### Tema 2: Selección Múltiple

1. El calor específico de un cuerpo depende: **b) de la sustancia que lo constituye.**
2. Respecto al calor y a la temperatura, la verdadera es: **e) La temperatura caracteriza el estado térmico de una sustancia.**
3. Señala la alternativa incorrecta: **b) La presión hidrostática depende de la forma del recipiente.**
4. Señala la afirmación correcta sobre los mecanismos de transferencia del calor: **b) Un cuerpo a $0^\circ\text{C}$ irradia calor.** (Todo cuerpo por encima de $0\text{ K}$ emite radiación).
5. ¿Cuál objeto tiene mayor temperatura después de quedarse afuera una noche entera: la manija metálica o una alfombra? **c) Ambas tienen la misma temperatura** (equilibrio térmico con el ambiente).
6. En una expansión adiabática del gas ideal se verifica: **a) disminución de temperatura.**
7. Señale la alternativa incorrecta: **d) Con el ciclo de Carnot se logra la mayor eficiencia posible, por eso es fácilmente llevado a la práctica.**
8. El ciclo Otto consta de: **c) Dos procesos adiabáticos y dos isométricos.**
9. El ciclo Diésel consta de: **a) Dos procesos adiabáticos, un isométrico y un isobárico.**
10. Enunciado de transferencia espontánea de frío a caliente: **b) Clausius.**

---

## 18. Primer Examen Final - Física IV TQ (18/06/2025)

### Tema 1: Verdadero o Falso

1. La variación de temperatura en la escala Fahrenheit es la misma que la de Kelvin. **(F)** -> En la escala **Celsius**.
2. En un sistema abierto la masa permanece constante pero no así la energía. **(F)** -> **Masa y energía pueden variar**.
3. Propiedades extensivas son aquellas que no dependen de la masa del sistema. **(F)** -> **Sí dependen** de la masa.
4. En una bomba de calor la eficiencia se mide por la relación entre el calor a baja temperatura y el trabajo efectuado. **(F)** -> Calor a **alta** temperatura y trabajo efectuado.
5. Si dos sistemas A y B están en equilibrio térmico entre sí, estarán en equilibrio térmico con un tercero C. **(F)** -> Si A y B están en equilibrio térmico **con un tercero C, lo estarán entre sí**.
6. La entropía en el universo sólo puede aumentar (en procesos reales/irreversibles). **(V)**
7. La variación de Entalpía equivale al calor intercambiado en un proceso a volumen constante. **(F)** -> A **presión** constante.
8. Las funciones de estado tales como el calor y el trabajo sólo dependen de los estados inicial y final. **(F)** -> **Calor y trabajo no son funciones de estado**.

### Tema 2: Pregunta Teórica

9. **Convención de signos en $\Delta U = Q - W$:**
   * $Q > 0$ cuando el calor entra al sistema (absorbido); $Q < 0$ cuando sale del sistema (cedido).
   * $W > 0$ cuando el trabajo es realizado por el sistema (expansión); $W < 0$ cuando se realiza sobre el sistema (compresión).

### Tema 3: Problemas

#### Problema 10
Un tanque cilíndrico rígido contiene $10\text{ kg}$ de aire a $150\text{ kPa}$ y $20^\circ\text{C}$. Se añade más aire hasta que la presión y la temperatura aumentan a $250\text{ kPa}$ y $30^\circ\text{C}$. ¿Qué masa de aire se ha añadido?

> [!note] Resolución
> $$\frac{P_1}{m_1 T_1} = \frac{P_2}{m_2 T_2} \implies m_2 = \frac{P_2 \cdot m_1 \cdot T_1}{P_1 \cdot T_2} = \frac{250 \cdot 10 \cdot 293}{150 \cdot 303} = 16,12\text{ kg}$$
> $$\Delta m = 16,12 - 10 = 6,12\text{ kg}$$

#### Problema 11
Helio ($C_v = \frac{3}{2} R$, $\gamma = 1,67$) en estado A: $P_A = 10^5\text{ Pa}$, $V_A = 10^{-2}\text{ m}^3$, $T_A = 300\text{ K}$. Procesos: $A \to B$ isotérmico hasta $V_B = 2 \times 10^{-2}\text{ m}^3$; $B \to C$ isocórico hasta $T_C = 189\text{ K}$; $C \to A$ adiabático reversible. Calcular rendimiento del ciclo y rendimiento máximo de Carnot.

> [!note] Resolución
> * Moles: $n = \frac{P_A V_A}{R T_A} = \frac{10^5 \cdot 10^{-2}}{8,314 \cdot 300} = 0,4009\text{ mol}$
> * Calor absorbido ($A \to B$, isotérmico):
>   $$Q_{\text{abs}} = W_{AB} = n R T_A \ln\left(\frac{V_B}{V_A}\right) = 1000 \ln(2) = 693,15\text{ J}$$
> * Trabajo adiabático ($C \to A$):
>   $$W_{CA} = \frac{n R (T_C - T_A)}{\gamma - 1} = \frac{0,4009 \cdot 8,314 \cdot (189 - 300)}{0,67} = -552,24\text{ J}$$
> * Trabajo neto: $W_{\text{neto}} = 693,15 - 552,24 = 140,91\text{ J}$
> * **Rendimiento del ciclo:** $e = \frac{140,91}{693,15} = 0,2033 \quad (20,33\%)$.
> * **Rendimiento de Carnot:** $e_{\text{max}} = 1 - \frac{189}{300} = 0,37 \quad (37\%)$.

#### Problema 12
¿Qué masa de vapor a $373\text{ K}$ debe agregarse a $1\text{ kg}$ de hielo a $32^\circ\text{F}$ ($0^\circ\text{C}$) para producir agua líquida a $20^\circ\text{C}$? Calcular la variación de entropía de la mezcla. ($c_a = 1\text{ cal/g}\cdot^\circ\text{C}$, $L_f = 80\text{ cal/g}$, $L_v = 540\text{ cal/g}$).

> [!note] Resolución
> * **Masa de vapor ($m$):**
>   $$m \cdot 540 + m \cdot 1 \cdot (100 - 20) = 1000 \cdot 80 + 1000 \cdot 1 \cdot (20 - 0)$$
>   $$620 m = 100000 \implies m = 161,29\text{ g} = 0,1613\text{ kg}$$
> * **Variación de entropía:**
>   $$\Delta S = -\frac{161,29 \cdot 540}{373} + 161,29 \cdot 1 \ln\left(\frac{293}{373}\right) + \frac{1000 \cdot 80}{273} + 1000 \cdot 1 \ln\left(\frac{293}{273}\right)$$
>   $$\Delta S = -233,50 - 38,94 + 293,04 + 70,70 = +91,30\text{ cal/K} = 382,18\text{ J/K}$$

#### Problema 13
Un frasco de vidrio se llena con $50\text{ cm}^3$ de mercurio a $80,6^\circ\text{F}$ ($27^\circ\text{C}$). ¿Qué cantidad de mercurio se derrama si se calienta a $373\text{ K}$ ($100^\circ\text{C}$)? ($\beta_{Hg} = 1,82 \times 10^{-4}\text{ }^\circ\text{C}^{-1}$ [coef. cúbico], $\alpha_{\text{vidrio}} = 9,5 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$ [coef. lineal]). *(Nota: En el examen aparece el dato de $Hg$ ya como coeficiente volumétrico pero enunciado como lineal).*

> [!note] Resolución
> Usando los valores numéricos dados en la clave oficial del examen:
> $$\Delta V = V_0 \Delta T (3 \alpha_{Hg} - 3 \alpha_v) = 50 \cdot (100 - 27) \cdot 3 (1,82 \times 10^{-4} - 9,5 \times 10^{-6}) = 1,88\text{ cm}^3$$
> *(Nota física rigurosa: dado que $1,82 \times 10^{-4}\text{ }^\circ\text{C}^{-1}$ es el coeficiente volumétrico real del mercurio y $\beta_v = 3 \alpha_v = 2,85 \times 10^{-5}\text{ }^\circ\text{C}^{-1}$, el derrame físico real es $\Delta V = 50 \cdot 73 \cdot (1,82 \times 10^{-4} - 2,85 \times 10^{-5}) = 0,56\text{ cm}^3$).*

---

## 19. Segundo Examen Final - Turno Mañana (02/07/2025)

### Tema 1: Verdadero o Falso

1. El barómetro es un instrumento que se utiliza para medir la presión atmosférica local. **(V)**
2. Al estudiar la dilatación de un líquido, se debe considerar también la dilatación sufrida por el recipiente que lo contiene. **(V)**
3. La tasa de flujo de calor por radiación que emite un material es directamente proporcional a la temperatura superficial del material. **(F)** -> Es directamente proporcional a la **cuarta potencia de su temperatura absoluta** ($T^4$).
4. Cuando la temperatura de un gas ideal aumenta, la presión necesariamente debe aumentar. **(F)** -> Solo si el **volumen se mantiene constante** (o no aumenta en mayor proporción).
5. La temperatura disminuye en una expansión adiabática del gas ideal. **(V)**
6. En un proceso cíclico no se intercambia calor. **(F)** -> El calor **neto** puede ser distinto de cero (igual al trabajo neto); lo que es cero es la **variación de energía interna**.
7. La condición de equilibrio de un sistema termodinámico es que su energía sea máxima. **(F)** -> Que su **entropía** sea máxima (en un sistema aislado).
8. El coeficiente de rendimiento de un refrigerador no puede ser igual a la unidad. **(F)** -> **Puede** ser igual, mayor o menor a la unidad.
9. Una máquina que opera con el ciclo de Carnot tiene una eficiencia del 100%. **(F)** -> Tiene la **máxima eficiencia teórica**, siempre menor al 100%.
10. El ciclo Otto consta de dos procesos adiabáticos y dos procesos isocóricos. **(V)**

### Tema 2: Problemas

#### Problema 1
Calcule la cantidad de calor que se perdería en un día de invierno muy frío (en 24 horas) a través de una pared de ladrillos de $6,2\text{ m} \times 3,8\text{ m}$ y $32\text{ cm}$ de espesor. Interior $26^\circ\text{C}$, exterior $-18^\circ\text{C}$, $k = 0,74\text{ W/m}\cdot\text{K}$.

> [!note] Resolución
> * $A = 6,2 \cdot 3,8 = 23,56\text{ m}^2$, $L = 0,32\text{ m}$, $\Delta T = 26 - (-18) = 44^\circ\text{C}$
> * Tasa de transferencia de calor:
>   $$H = \frac{0,74 \cdot 23,56 \cdot 44}{0,32} = 2397,23\text{ W}$$
> * Calor perdido en 1 día ($t = 86400\text{ s}$):
>   $$Q = H \cdot t = 2397,23 \cdot 86400 = 2,07 \times 10^8\text{ J} = 207,12\text{ MJ}$$

#### Problema 2
Dos moles de un gas ideal monoatómico ($C_v = \frac{3}{2} R$, $C_p = \frac{5}{2} R$, $\gamma = 5/3$) pasan por un ciclo: $a \to b$ calentamiento isocórico, $b \to c$ expansión adiabática reversible, $c \to a$ compresión isobárica. Datos: $P_b = 10,4\text{ atm}$, $V_b = 1,22\text{ m}^3$, $V_c = 9,13\text{ m}^3$. Calcule: a) calor añadido; b) trabajo neto; c) eficiencia del ciclo.

> [!note] Resolución
> * Convertimos $P_b = 10,4 \cdot 101325 = 1053780\text{ Pa}$.
> * Hallamos $P_c$ (que es igual a $P_a$) mediante la adiabática $b \to c$:
>   $$P_c = P_b \left(\frac{V_b}{V_c}\right)^{5/3} = 10,4 \left(\frac{1,22}{9,13}\right)^{1,6667} = 10,4 \cdot 0,03477 = 0,3616\text{ atm} = 36640\text{ Pa}$$
>
> **a) Calor añadido ($Q_{ab}$, proceso isocórico):**
> $$Q_{\text{abs}} = n C_v (T_b - T_a) = \frac{3}{2} V_b (P_b - P_a) = 1,5 \cdot 1,22 \cdot (1053780 - 36640) = 1861366\text{ J} \approx 1,86\text{ MJ}$$
>
> **b) Trabajo neto ($W_{\text{neto}} = Q_{\text{abs}} - |Q_{\text{ced}}|$):**
> * Calor cedido ($c \to a$, isobárico):
>   $$|Q_{\text{ced}}| = n C_p (T_c - T_a) = \frac{5}{2} P_c (V_c - V_b) = 2,5 \cdot 36640 \cdot (9,13 - 1,22) = 724556\text{ J}$$
> * Trabajo neto:
>   $$W_{\text{neto}} = 1861366 - 724556 = 1136810\text{ J} \approx 1,14\text{ MJ}$$
>
> **c) Eficiencia del ciclo:**
> $$e = \frac{W_{\text{neto}}}{Q_{\text{abs}}} = \frac{1136810}{1861366} = 0,6107 \quad (61,07\%)$$

#### Problema 3
Barra de vidrio de $L_0 = 30\text{ cm}$ de largo y $D_0 = 1,5\text{ cm}$ de diámetro. Temperatura aumenta $\Delta T = 65^\circ\text{C}$. $\alpha = 9 \times 10^{-6}\text{ }^\circ\text{C}^{-1}$. Hallar aumento en: a) longitud; b) área transversal; c) volumen.

> [!note] Resolución
> **a) Aumento de longitud:**
> $$\Delta L = L_0 \alpha \Delta T = 30 \cdot (9 \times 10^{-6}) \cdot 65 = 0,01755\text{ cm}$$
>
> **b) Aumento de área transversal ($A_0 = \frac{\pi D_0^2}{4} = 1,7671\text{ cm}^2$, $\beta_A = 2\alpha$):**
> $$\Delta A = A_0 (2\alpha) \Delta T = 1,7671 \cdot (18 \times 10^{-6}) \cdot 65 = 0,00207\text{ cm}^2$$
>
> **c) Aumento de volumen ($V_0 = A_0 L_0 = 53,014\text{ cm}^3$, $\gamma_V = 3\alpha$):**
> $$\Delta V = V_0 (3\alpha) \Delta T = 53,014 \cdot (27 \times 10^{-6}) \cdot 65 = 0,0930\text{ cm}^3$$

#### Problema 4
Se toma una barra de acero de $0,750\text{ kg}$ a $1000^\circ\text{C}$ y se deja caer en un calorímetro de $250\text{ g}$ de cobre que contiene $15\text{ kg}$ de agua a $5^\circ\text{C}$. Determine el cambio total de entropía del sistema. ($c_{\text{acero}} = 0,107\text{ cal/g}\cdot^\circ\text{C}$, $c_{Cu} = 0,0922\text{ cal/g}\cdot^\circ\text{C}$, $c_a = 1\text{ cal/g}\cdot^\circ\text{C}$).

> [!note] Resolución
> **1. Temperatura de equilibrio ($T_f$):**
> $$750 \cdot 0,107 (1000 - T_f) = (250 \cdot 0,0922 + 15000 \cdot 1) (T_f - 5)$$
> $$80,25 (1000 - T_f) = 15023,05 (T_f - 5)$$
> $$80250 - 80,25 T_f = 15023,05 T_f - 75115,25 \implies 15103,3 T_f = 155365,25 \implies T_f = 10,29^\circ\text{C} = 283,29\text{ K}$$
>
> **2. Cambio de entropía (en J/K, multiplicando cal/K por $4,186$):**
> * $\Delta S_{\text{acero}} = 750 \cdot 0,107 \ln\left(\frac{283,29}{1273}\right) = -120,57\text{ cal/K}$
> * $\Delta S_{Cu + \text{agua}} = 15023,05 \ln\left(\frac{283,29}{278}\right) = +283,18\text{ cal/K}$
> * $\Delta S_{\text{total}} = (-120,57 + 283,18)\text{ cal/K} = +162,61\text{ cal/K} \cdot 4,186 = +680,69\text{ J/K}$

---

## 20. Primer Examen Parcial - Turno Mañana (10/09/2025)

### Tema 1: Problemas

#### Problema 1
La densidad de un líquido es $1167\text{ kg/m}^3$ a $88^\circ\text{C}$, su coeficiente de expansión volumétrica es $\gamma = 0,00026\text{ }^\circ\text{C}^{-1}$. ¿Cuál será su densidad en unidades del S.I. a $10^\circ\text{C}$?

> [!note] Resolución
> $$\rho = \frac{\rho_0}{1 + \gamma \Delta T} = \frac{1167}{1 + 0,00026 \cdot (10 - 88)} = \frac{1167}{1 - 0,02028} = \frac{1167}{0,97972} = 1191,16\text{ kg/m}^3$$

#### Problema 2
El neumático de un automóvil está a una presión manométrica de $200\text{ kPa}$ a $20^\circ\text{C}$. La temperatura aumenta hasta $50^\circ\text{C}$. ($P_{\text{atm}} = 101,3\text{ kPa}$). Calcular la presión manométrica si: a) el volumen no varía; b) el volumen aumenta en un $10\%$.

> [!note] Resolución
> * Presión absoluta inicial: $P_1 = 200 + 101,3 = 301,3\text{ kPa}$
> * $T_1 = 293\text{ K}$, $T_2 = 323\text{ K}$
>
> **a) Volumen constante:**
> $$P_2 = P_1 \frac{T_2}{T_1} = 301,3 \cdot \frac{323}{293} = 332,15\text{ kPa}$$
> $$P_{2,\text{man}} = 332,15 - 101,3 = 230,85\text{ kPa}$$
>
> **b) Volumen aumenta 10% ($V_2 = 1,10 V_1$):**
> $$P_2 = P_1 \frac{V_1 T_2}{V_2 T_1} = \frac{332,15}{1,10} = 301,95\text{ kPa}$$
> $$P_{2,\text{man}} = 301,95 - 101,3 = 200,65\text{ kPa}$$

#### Problema 3
Un recipiente aislado contiene $1,75\text{ kg}$ de agua y $0,450\text{ kg}$ de hielo (en equilibrio a $0^\circ\text{C}$). Se agrega más hielo a $-15^\circ\text{C}$, y al alcanzar el equilibrio térmico, la masa total de hielo es de $0,778\text{ kg}$. ¿Cuál es la masa de hielo que se agregó? ($c_a = 4190\text{ J/kg}\cdot\text{K}$, $c_h = 2100\text{ J/kg}\cdot\text{K}$, $L_f = 334 \times 10^3\text{ J/kg}$).

> [!note] Resolución
> Como al final coexisten agua y hielo, la temperatura de equilibrio es $T_f = 0^\circ\text{C}$.
> Sea $m_x$ la masa de hielo agregada a $-15^\circ\text{C}$. La masa total de hielo aumentó de $0,450\text{ kg}$ a $0,778\text{ kg}$ (un incremento de $0,328\text{ kg}$), lo que significa que una masa de agua líquida se congeló:
> $$m_{\text{congelada}} = 0,778 - 0,450 - m_x = 0,328 - m_x$$
> El calor absorbido por el hielo añadido para llegar a $0^\circ\text{C}$ proviene de la solidificación de esa porción de agua:
> $$m_x c_h (0 - (-15)) = m_{\text{congelada}} L_f$$
> $$m_x \cdot 2100 \cdot 15 = (0,328 - m_x) \cdot 334000$$
> $$31500 m_x = 109552 - 334000 m_x \implies 365500 m_x = 109552 \implies m_x = 0,300\text{ kg} = 300\text{ g}$$

#### Problema 4
Se sueldan varillas de cobre ($k_{Cu} = 385\text{ W/m}\cdot\text{K}$, $L_{Cu} = 13\text{ cm}$), latón ($k_L = 109\text{ W/m}\cdot\text{K}$, $L_L = 18\text{ cm}$) y acero ($k_A = 50,2\text{ W/m}\cdot\text{K}$, $L_A = 24\text{ cm}$) para formar una "Y". Área transversal $A = 2\text{ cm}^2 = 2 \times 10^{-4}\text{ m}^2$. Extremo libre de cobre a $100^\circ\text{C}$, extremos de latón y acero a $0^\circ\text{C}$. a) Temperatura de la unión ($T_u$); b) Corriente de calor en cada varilla.

> [!note] Resolución
> **a) Temperatura del punto de unión ($T_u$):**
> Por conservación de la energía en estado estacionario: $H_{Cu} = H_{\text{latón}} + H_{\text{acero}}$
> $$\frac{k_{Cu} A (100 - T_u)}{L_{Cu}} = \frac{k_L A (T_u - 0)}{L_L} + \frac{k_A A (T_u - 0)}{L_A}$$
> Cancelando $A$:
> $$\frac{385 (100 - T_u)}{0,13} = \frac{109 T_u}{0,18} + \frac{50,2 T_u}{0,24}$$
> $$2961,54 (100 - T_u) = 605,56 T_u + 209,17 T_u$$
> $$296154 - 2961,54 T_u = 814,73 T_u \implies 3776,27 T_u = 296154 \implies T_u = 78,43^\circ\text{C}$$
>
> **b) Corriente de calor en cada varilla:**
> * $H_{Cu} = 2961,54 \cdot (2 \times 10^{-4}) \cdot (100 - 78,43) = 12,78\text{ W}$
> * $H_{\text{latón}} = 605,56 \cdot (2 \times 10^{-4}) \cdot 78,43 = 9,50\text{ W}$
> * $H_{\text{acero}} = 209,17 \cdot (2 \times 10^{-4}) \cdot 78,43 = 3,28\text{ W}$

### Tema 2: Selección Múltiple

1. Relación entre densidad y peso específico: **b) El peso específico es igual a la densidad multiplicada por la aceleración de la gravedad.**
2. Relación entre $\alpha$, $\beta$ y $\gamma$: **c) $\alpha = \beta/2 = \gamma/3$.**
3. Diseño de un puente de acero largo: **b) Dilatación lineal.**
4. Modelo de gas de Van der Waals: **c) Las constantes a y b representan la interacción intermolecular y el volumen excluido, respectivamente.**
5. Afirmación falsa respecto a la conducción térmica: **e) Se puede analizar mediante la Ley de Stefan-Boltzmann.**
6. Propiedad intensiva: **d) Peso específico.**
7. Transferencia de calor por convección: **c) La transferencia de calor a través del movimiento de fluidos.**
8. Si la temperatura de un gas ideal aumenta en un proceso isocórico: **b) La presión aumenta.**
9. Calor latente de una sustancia: **b) La cantidad de calor necesaria para cambiar el estado físico de una sustancia.**
10. Ejemplo de radiación térmica: **b) El calor que emite un asador a carbón.**

---

# Año 2026

## 21. Primer Examen Parcial - Turno Mañana (15/04/2026)

### Tema 1: Selección Múltiple

1. La presión atmosférica se mide con: **b) el barómetro.**
2. La unidad de medida de la densidad en el SI es: **d) $\text{kg/m}^3$.**
3. En una compresión isobárica del gas ideal: **e) La temperatura disminuye.**
4. En la ecuación de Van der Waals, la constante $b$: **b) representa el volumen ocupado por las propias moléculas del gas.**
5. En una expansión isotérmica del gas ideal: **d) La presión disminuye.**
6. No se realiza trabajo en: **c) un proceso isométrico.**
7. Afirmaciones sobre calor y trabajo: **d) B y C** (ambos dependen de la trayectoria).
8. De los mecanismos de transferencia de calor es correcto afirmar que: **d) la convección es la transferencia de calor por medio del movimiento de un fluido.**
9. Con respecto a las escalas de temperatura no es correcto afirmar que: **b) La variación de temperatura que experimenta un sistema es la misma en la escala Celsius y Fahrenheit.**
10. En el plano pV, la temperatura del gas ideal está representada por: **c) hipérbolas.**

### Tema 2: Problemas

#### Problema 1
Un cilindro hueco de cobre mide $1,50\text{ m}$ de longitud, tiene un diámetro exterior de $3,50\text{ cm}$ y un diámetro interior de $2,50\text{ cm}$. ¿Cuál es su masa? ($\rho_{Cu} = 8,9\text{ g/cm}^3$).

> [!note] Resolución
> * $L = 150\text{ cm}$, $R_{\text{ext}} = 1,75\text{ cm}$, $R_{\text{int}} = 1,25\text{ cm}$
> * Volumen del cilindro hueco:
>   $$V = \pi (R_{\text{ext}}^2 - R_{\text{int}}^2) L = \pi (1,75^2 - 1,25^2) \cdot 150 = \pi (3,0625 - 1,5625) \cdot 150 = 225 \pi = 706,86\text{ cm}^3$$
> * Masa:
>   $$m = \rho \cdot V = 8,9\text{ g/cm}^3 \cdot 706,86\text{ cm}^3 = 6291,04\text{ g} = 6,29\text{ kg}$$

#### Problemas 2, 3 y 4
* **Problema 2 (Neumático $200\text{ kPa}$, $20^\circ\text{C} \to 50^\circ\text{C}$):** Resuelto en Parcial 10/09/2025, Problema 2. Respuestas: a) $230,85\text{ kPa}$; b) $200,65\text{ kPa}$.
* **Problema 3 (Expansión $p = 12 e^{-bV}$ de $12\text{ m}^3$ a $36\text{ m}^3$):** Resuelto en Parcial 2024, Problema 3. Respuesta: $45,81\text{ atm}\cdot\text{m}^3 = 4,64\text{ MJ}$.
* **Problema 4 (Ventana vidrio + papel):** Resuelto en Parcial 09/04/2025, Problema 2. Respuestas: a) $21,27\text{ kW}$; b) $6,43\text{ kW}$.

---

## 22. Primer Examen Parcial - Turno Tarde (15/04/2026)

### Tema 1: Verdadero o Falso
*(Idéntico al Tema 1 del Parcial 09/04/2025 - Fila 1 y Fila 2, ya resueltos anteriormente).*

### Tema 2: Problemas

#### Problema 11
Tanque de latón de $56,8\text{ L}$ a $10^\circ\text{C}$ lleno de gasolina ($\beta = 0,00096\text{ }^\circ\text{C}^{-1}$). Se eleva a $20^\circ\text{C}$. (Asumiendo tanque rígido si no se da $\beta_{\text{latón}}$, o usando $\beta_{\text{latón}} = 6 \times 10^{-5}\text{ }^\circ\text{C}^{-1}$).
* Sin dilatación del tanque: $\Delta V = 56,8 \cdot 10 \cdot 0,00096 = 0,545\text{ L}$.
* Con dilatación del latón: $\Delta V = 56,8 \cdot 10 \cdot (0,00096 - 0,00006) = 0,511\text{ L}$.

#### Problema 12
Una barra de oro ($k_{Au} = 314\text{ W/m}\cdot\text{K}$) está en contacto térmico con una barra de plata ($k_{Ag} = 427\text{ W/m}\cdot\text{K}$), ambas de igual longitud $L$ y área $A$. Extremo libre de oro a $T_1 = 80^\circ\text{C}$ y extremo libre de plata a $T_2 = 30^\circ\text{C}$. Calcular la temperatura de la unión ($T_u$).

> [!note] Resolución
> En estado estacionario, el flujo de calor es idéntico en ambas barras:
> $$\frac{k_{Au} A (T_1 - T_u)}{L} = \frac{k_{Ag} A (T_u - T_2)}{L} \implies k_{Au} (80 - T_u) = k_{Ag} (T_u - 30)$$
> $$314 (80 - T_u) = 427 (T_u - 30) \implies 25120 - 314 T_u = 427 T_u - 12810$$
> $$741 T_u = 37930 \implies T_u = 51,19^\circ\text{C}$$

#### Problema 13
Tres moles de gas ideal ($C_p = 29,1\text{ J/mol}\cdot\text{K}$) se llevan por el ciclo $a \to c \to b \to a$: $a \to c$ isobárico, $c \to b$ adiabático, $b \to a$ isocórico. Temperaturas: $T_a = 300\text{ K}$, $T_c = 492\text{ K}$, $T_b = 600\text{ K}$. a) Dibuje gráfica PV; b) Calcule trabajo total $W$ del ciclo.

> [!note] Resolución
> **a) Gráfica PV:**
> * $a \to c$: recta horizontal hacia la derecha (expansión isobárica, $T$ sube de $300\text{ K}$ a $492\text{ K}$).
> * $c \to b$: curva adiabática ascendente hacia la izquierda (compresión adiabática, $T$ sube de $492\text{ K}$ a $600\text{ K}$).
> * $b \to a$: recta vertical descendente (enfriamiento isocórico, $T$ baja de $600\text{ K}$ a $300\text{ K}$).
> *(El ciclo se recorre en sentido antihorario, por lo que $W_{\text{neto}} < 0$)*.
>
> **b) Trabajo total del ciclo:**
> En todo ciclo cerrado $\Delta U_{\text{ciclo}} = 0 \implies W_{\text{ciclo}} = Q_{\text{ciclo}} = Q_{ac} + Q_{cb} + Q_{ba}$.
> * $C_v = C_p - R = 29,1 - 8,314 = 20,786\text{ J/mol}\cdot\text{K}$
> * $Q_{ac} = n C_p (T_c - T_a) = 3 \cdot 29,1 \cdot (492 - 300) = 16761,6\text{ J}$
> * $Q_{cb} = 0\text{ J}$ (adiabático)
> * $Q_{ba} = n C_v (T_a - T_b) = 3 \cdot 20,786 \cdot (300 - 600) = -18707,4\text{ J}$
> * **Trabajo total:**
>   $$W_{\text{ciclo}} = 16761,6 + 0 - 18707,4 = -1945,8\text{ J}$$

#### Problema 14
Cuando una cantidad de gas ideal monoatómico ($C_v = \frac{3}{2} R$) se expande a presión constante $P = 4 \times 10^4\text{ Pa}$, el volumen aumenta de $V_1 = 2 \times 10^{-3}\text{ m}^3$ a $V_2 = 8 \times 10^{-3}\text{ m}^3$. ¿Cuánto cambia la energía interna del gas?

> [!note] Resolución
> $$\Delta U = n C_v \Delta T = \frac{3}{2} P (V_2 - V_1)$$
> $$\Delta U = 1,5 \cdot (4 \times 10^4) \cdot (8 \times 10^{-3} - 2 \times 10^{-3}) = 60000 \cdot (6 \times 10^{-3}) = 360\text{ J}$$

---

## 23. Segundo Examen Parcial - Turno Mañana (03/06/2026)

### Tema 1: Problemas

* **Problema 1 (Motor 2500 W):** Resuelto en Parcial 28/05/2025, Problema 1. Respuestas: a) $600\text{ J}$; b) $28,57\%$; c) $0,24\text{ s}$.
* **Problema 2:** Un refrigerador con $CDR = 3,80$ se usa para congelar $2\text{ L}$ de agua de $25^\circ\text{C}$ a $-4^\circ\text{C}$. Potencia $480\text{ W}$. a) Tiempo requerido; b) Calor expulsado al ambiente. ($c_a = 4190\text{ J/kg}\cdot\text{K}$, $L_f = 3,34 \times 10^5\text{ J/kg}$, $c_h = 2100\text{ J/kg}\cdot\text{K}$).

> [!note] Resolución
> * Calor total extraído del agua ($m = 2\text{ kg}$):
>   $$Q_B = m c_a (25 - 0) + m L_f + m c_h (0 - (-4))$$
>   $$Q_B = 2 \cdot 4190 \cdot 25 + 2 \cdot 334000 + 2 \cdot 2100 \cdot 4 = 209500 + 668000 + 16800 = 894300\text{ J}$$
> * Potencia de extracción térmica: $\dot{Q}_B = CDR \cdot P = 3,80 \cdot 480 = 1824\text{ W}$.
> * **a) Tiempo requerido:**
>   $$t = \frac{894300}{1824} = 490,30\text{ s} \approx 8,17\text{ min}$$
> * **b) Calor expulsado al ambiente:**
>   $$W = P \cdot t = 480 \cdot 490,30 = 235342,11\text{ J}$$
>   $$Q_A = Q_B + W = 894300 + 235342,11 = 1129642,11\text{ J} \approx 1,13\text{ MJ}$$

* **Problema 3 (Barra acero $0,750\text{ kg}$ en calorímetro Cu + $15\text{ kg}$ agua):** Resuelto en Final 02/07/2025, Problema 4. Respuesta: $\Delta S = +680,69\text{ J/K}$.
* **Problema 4 (Compresión adiabática aire en motor diésel $600\text{ cm}^3 \to 45\text{ cm}^3$):** Resuelto en Parcial 28/05/2025, Problema 4. Respuestas: a) $826,03\text{ K}$; b) $37,59\text{ atm}$.

### Tema 2: Selección Múltiple
*(Idéntico al Tema 2 del Segundo Parcial 28/05/2025: 1-c, 2-c, 3-e, 4-d, 5-b, 6-c, 7-c, 8-e, 9-e, 10-c).*

---

## 24. Segundo Examen Parcial - Turno Tarde / Lic. Rodi Álvarez (03/06/2026)

### Tema 1: Verdadero o Falso

1. Todas las máquinas de Carnot que operan entre dos temperaturas dadas tienen la misma eficiencia, sea cual sea la naturaleza de la sustancia de trabajo. **(V)**
2. Ningún refrigerador puede tener un coeficiente de rendimiento mayor que el de un refrigerador de Carnot que opera entre las mismas dos temperaturas. **(V)**
3. La segunda ley señala que no podemos obtener más energía de un proceso cíclico que la cantidad de energía térmica que aportamos. **(F)** -> Eso lo señala la **Primera Ley**; la Segunda Ley establece que no podemos convertir *toda* la energía térmica aportada en trabajo cíclicamente.
4. A partir de la primera ley de la termodinámica vemos que: el trabajo neto $W$ hecho por la máquina térmica es igual al calor neto que fluye hacia ella. **(V)**
5. Los procesos que ocurren de manera natural en una sola dirección, se conocen como procesos irreversibles, es decir estos procesos nunca se invierten espontáneamente; si esta situación ocurriera, se estaría violando la segunda ley de la termodinámica. **(V)**
6. Los sistemas aislados tienden al desorden, y la entalpía es una medida de dicho desorden. **(F)** -> La **entropía** es una medida de dicho desorden.
7. El cambio en la entropía de un sistema sólo depende de las propiedades del estado de equilibrio inicial y final. **(V)**
8. En el caso de un proceso adiabático irreversible, se transfiere energía térmica entre el sistema y sus alrededores, por lo cual $\Delta S = 0$. **(F)** -> En un proceso adiabático **no** se transfiere energía térmica ($Q = 0$), pero al ser irreversible, $\mathbf{\Delta S > 0}$.

### Tema 2: Pregunta Teórica

9. **Enunciados de Clausius y Kelvin-Planck:**
   * **Clausius:** Es imposible construir una máquina cíclica cuyo único efecto sea la transferencia continua de calor desde un cuerpo de menor temperatura hacia otro de mayor temperatura.
   * **Kelvin-Planck:** Es imposible construir una máquina térmica que, operando en un ciclo, no produzca otro efecto que la absorción de calor de un único depósito térmico y la realización de una cantidad equivalente de trabajo.

### Tema 3: Problemas

#### Problema 1
La temperatura de $3,0\text{ kg}$ de gas kriptón ($M = 84\text{ g/mol}$) se eleva de $-20^\circ\text{C}$ a $80^\circ\text{C}$ ($\Delta T = 100\text{ K}$). a) A volumen constante, calcule $Q$, $W$ y $\Delta U$. b) A presión constante, calcule $Q$, $W$ y $\Delta U$. ($c_v = 0,0357\text{ cal/g}\cdot^\circ\text{C}$, $c_p = 0,0595\text{ cal/g}\cdot^\circ\text{C}$).

> [!note] Resolución
> * $m = 3000\text{ g}$, $\Delta T = 100^\circ\text{C}$, $1\text{ cal} = 4,186\text{ J}$.
>
> **a) A volumen constante ($W = 0$):**
> * $Q_V = m c_v \Delta T = 3000 \cdot 0,0357 \cdot 100 = 10710\text{ cal} \cdot 4,186 = 44832,06\text{ J}$
> * $W_V = 0\text{ J}$
> * $\Delta U_V = Q_V - W_V = 44832,06\text{ J}$
>
> **b) A presión constante:**
> * $Q_P = m c_p \Delta T = 3000 \cdot 0,0595 \cdot 100 = 17850\text{ cal} \cdot 4,186 = 74720,10\text{ J}$
> * $\Delta U_P = \Delta U_V = 44832,06\text{ J}$ (la energía interna solo depende de $\Delta T$)
> * $W_P = Q_P - \Delta U_P = 74720,10 - 44832,06 = 29888,04\text{ J}$

#### Problema 2
En el ciclo termodinámico $A \to B \to C \to D \to A$ para $25,0\text{ g}$ de un gas ideal: en A ($V_A = 2\text{ L}$, $P_A = 6\text{ atm}$), $T_A = 200^\circ\text{C} = 473\text{ K}$. En B ($V_B = 9\text{ L}$, $P_B = 4,5\text{ atm}$). En C ($V_C = 9\text{ L}$, $P_C = 2,5\text{ atm}$). $c_v = 0,150\text{ cal/g}\cdot^\circ\text{C}$. Determinar: a) $T_B$; b) $\Delta U_{AB}$; c) $W_{AB}$; d) $Q_{AC}$ (por trayectoria $A \to B \to C$).

> [!note] Resolución
> **a) Temperatura en el punto B ($T_B$):**
> $$\frac{P_A V_A}{T_A} = \frac{P_B V_B}{T_B} \implies T_B = T_A \frac{P_B V_B}{P_A V_A} = 473 \cdot \frac{4,5 \cdot 9}{6 \cdot 2} = 473 \cdot 3,375 = 1596,38\text{ K} = 1323,38^\circ\text{C}$$
>
> **b) Variación de energía interna $\Delta U_{AB}$:**
> $$\Delta U_{AB} = m c_v (T_B - T_A) = 25 \cdot 0,150 \cdot (1596,38 - 473) = 4212,68\text{ cal} \cdot 4,186 = 17634,26\text{ J}$$
>
> **c) Trabajo en la porción rectilínea $A \to B$ (área del trapecio bajo AB):**
> $$W_{AB} = \left(\frac{P_A + P_B}{2}\right) (V_B - V_A) = \left(\frac{6 + 4,5}{2}\right) \cdot (9 - 2) = 5,25 \cdot 7 = 36,75\text{ atm}\cdot\text{L}$$
> En el SI ($1\text{ atm}\cdot\text{L} = 101,325\text{ J}$):
> $$W_{AB} = 36,75 \cdot 101,325 = 3723,69\text{ J}$$
>
> **d) Calor $Q_{AC}$ (a través de $A \to B \to C$):**
> * Hallamos $T_C$:
>   $$T_C = T_A \frac{P_C V_C}{P_A V_A} = 473 \cdot \frac{2,5 \cdot 9}{6 \cdot 2} = 886,88\text{ K}$$
> * Variación de energía interna total $\Delta U_{AC}$:
>   $$\Delta U_{AC} = m c_v (T_C - T_A) = 25 \cdot 0,150 \cdot (886,88 - 473) = 1552,05\text{ cal} \cdot 4,186 = 6496,88\text{ J}$$
> * Trabajo total $W_{AC} = W_{AB} + W_{BC} = 3723,69 + 0 = 3723,69\text{ J}$ ($B \to C$ es isocórico).
> * Calor total:
>   $$Q_{AC} = \Delta U_{AC} + W_{AC} = 6496,88 + 3723,69 = 10220,57\text{ J}$$

#### Problema 3
Un gas ideal se expande lentamente desde $2,00\text{ m}^3$ hasta $3,00\text{ m}^3$ a temperatura constante de $30^\circ\text{C}$ ($303\text{ K}$). El cambio de entropía fue $+47\text{ J/K}$. a) ¿Cuánto calor se agregó? b) ¿Cuánto trabajo realizó el gas?

> [!note] Resolución
> **a) Calor agregado (proceso isotérmico reversible):**
> $$\Delta S = \frac{Q}{T} \implies Q = T \cdot \Delta S = 303\text{ K} \cdot 47\text{ J/K} = 14241\text{ J} \approx 14,24\text{ kJ}$$
>
> **b) Trabajo realizado ($\Delta U = 0$):**
> $$W = Q = 14241\text{ J} \approx 14,24\text{ kJ}$$

---

## 25. Segundo Examen Parcial - Prof. Fernando Méndez (03/06/2026)

### Problemas

#### Problema 1
Una máquina térmica recibe calor de una fuente a $1200^\circ\text{C}$ ($1473\text{ K}$) y tiene eficiencia de $40\%$. Realiza un trabajo máximo igual a $500\text{ kJ}$. Determine: a) calor suministrado a la máquina; b) calor rechazado al depósito frío; c) temperatura del depósito frío (si operara reversiblemente con esa eficiencia).

> [!note] Resolución
> **a) Calor suministrado ($Q_A$):**
> $$e = \frac{W}{Q_A} \implies Q_A = \frac{500\text{ kJ}}{0,40} = 1250\text{ kJ}$$
>
> **b) Calor rechazado ($Q_B$):**
> $$Q_B = Q_A - W = 1250 - 500 = 750\text{ kJ}$$
>
> **c) Temperatura del depósito frío ($T_B$):**
> $$e = 1 - \frac{T_B}{T_A} \implies T_B = T_A (1 - e) = 1473 \cdot (1 - 0,40) = 883,8\text{ K} = 610,8^\circ\text{C}$$

#### Problema 2
Determine el cambio de entropía de $200\text{ g}$ de hielo que pasan de $-3^\circ\text{C}$ a $45^\circ\text{C}$. ($c_h = 2090\text{ J/kg}\cdot\text{K}$, $c_a = 4186\text{ J/kg}\cdot\text{K}$, $L_f = 334000\text{ J/kg}$).

> [!note] Resolución
> * $m = 0,2\text{ kg}$, $T_1 = 270\text{ K}$, $T_{\text{fusión}} = 273\text{ K}$, $T_2 = 318\text{ K}$.
> $$\Delta S = m c_h \ln\left(\frac{273}{270}\right) + \frac{m L_f}{273} + m c_a \ln\left(\frac{318}{273}\right)$$
> $$\Delta S = 0,2 \cdot 2090 \ln\left(\frac{273}{270}\right) + \frac{0,2 \cdot 334000}{273} + 0,2 \cdot 4186 \ln\left(\frac{318}{273}\right)$$
> $$\Delta S = 4,62 + 244,69 + 127,76 = 377,07\text{ J/K}$$

#### Problema 3
Una muestra de gas ideal sigue el ciclo $A \to B \to C \to D \to A$: $A \to B$ adiabático, $B \to C$ isobárico con $100\text{ kJ}$ de flujo de calor hacia el sistema, $C \to D$ isotérmico, $D \to A$ isocórico con $150\text{ kJ}$ de calor hacia fuera del sistema. Datos de la gráfica: $P_A = 1,0\text{ atm}$, $V_A = 0,20\text{ m}^3$; $P_B = 3,0\text{ atm}$, $V_B = 0,09\text{ m}^3$; $P_C = 3,0\text{ atm}$, $V_C = 0,40\text{ m}^3$; $V_D = 1,2\text{ m}^3$. Determine: a) $\Delta U_{AB}$; b) $Q_{AB}$; c) $W_{BC}$; d) $\Delta U_{DC}$.

> [!note] Resolución
> **a) Diferencia de energía interna entre B y A ($\Delta U_{AB}$):**
> En todo ciclo cerrado $\Delta U_{\text{ciclo}} = \Delta U_{AB} + \Delta U_{BC} + \Delta U_{CD} + \Delta U_{DA} = 0$.
> * Proceso $C \to D$ (isotérmico): $\Delta U_{CD} = 0$.
> * Proceso $D \to A$ (isocórico, $W_{DA} = 0$): $\Delta U_{DA} = Q_{DA} = -150\text{ kJ}$.
> * Proceso $B \to C$ (isobárico):
>   $$W_{BC} = P_B (V_C - V_B) = (3,0 \cdot 101,325\text{ kPa}) \cdot (0,40 - 0,09)\text{ m}^3 = 303,975 \cdot 0,31 = 94,23\text{ kJ}$$
>   $$\Delta U_{BC} = Q_{BC} - W_{BC} = 100\text{ kJ} - 94,23\text{ kJ} = +5,77\text{ kJ}$$
> * Despejando $\Delta U_{AB}$:
>   $$\Delta U_{AB} + 5,77 + 0 - 150 = 0 \implies \Delta U_{AB} = +144,23\text{ kJ}$$
>
> **b) Calor de A a B ($Q_{AB}$):**
> Como $A \to B$ es un proceso adiabático: $Q_{AB} = 0\text{ kJ}$.
>
> **c) Trabajo de B a C ($W_{BC}$):**
> Calculado previamente: $W_{BC} = +94,23\text{ kJ}$.
>
> **d) Variación de energía interna entre D y C ($\Delta U_{DC}$):**
> Como $C \to D$ es un proceso isotérmico de un gas ideal: $\Delta U_{DC} = 0\text{ kJ}$.

---

## 26. Primer Examen Final - Turno Mañana (24/06/2026)

### Tema 1: Selección Múltiple

1. La densidad de una sustancia depende de: **d) La temperatura.** (Es intensiva, no depende de masa, volumen ni peso).
2. La presión atmosférica: **e) Las opciones a) y c) satisfacen** (debida al peso del aire y disminuye con la altura).
3. De los procesos experimentados por un sistema termodinámico, no es correcto afirmar que: **e) Todos los procesos cuasiestáticos son reversibles.** (Si hay fricción, es cuasiestático pero irreversible).
4. En un proceso isotérmico del gas ideal: **a) La temperatura se mantiene constante.**
5. Dos sistemas termodinámicos intercambiarán calor hasta que: **c) Lleguen al equilibrio térmico.**
6. La energía interna de un gas ideal no varía: **e) Las opciones b) y d) satisfacen** (proceso isotérmico y proceso cíclico).
7. Afirmaciones sobre transferencia de calor (A: conducción $\propto A$; B: convección natural o forzada; C: radiación $\propto T$): **d) A y B.** *(Nota: en la hoja marcada figura "Solo A" por error de impresión en las opciones d/e, pero físicamente tanto A como B son verdaderas).*
8. Un refrigerador: **e) Las opciones a) y c) satisfacen** (extrae calor de fuente fría a caliente y necesita entrada de energía).
9. Con respecto a la eficiencia de las máquinas térmicas no es correcto afirmar que: **b) Para una máquina ideal alcanza la unidad.**
10. Enunciado de imposibilidad de convertir todo el calor de una única fuente en trabajo: **c) Al enunciado de Kelvin - Planck del Segundo Principio de la Termodinámica.**

### Tema 2: Problemas

#### Problema 1
La presión atmosférica normal es de $1,013 \times 10^5\text{ Pa}$. La aproximación de una tormenta hace que la altura del barómetro de mercurio disminuya $20\text{ mm}$ a partir de la altura normal. ¿Cuál es la presión atmosférica? ($\rho_{Hg} = 13,59\text{ g/cm}^3 = 13590\text{ kg/m}^3$).

> [!note] Resolución
> $$\Delta P = \rho_{Hg} \cdot g \cdot \Delta h = 13590\text{ kg/m}^3 \cdot 9,8\text{ m/s}^2 \cdot 0,020\text{ m} = 2663,64\text{ Pa}$$
> $$P_{\text{tormenta}} = P_0 - \Delta P = 101300 - 2663,64 = 98636,36\text{ Pa} \approx 9,86 \times 10^4\text{ Pa}$$

#### Problema 2
Una caja de espuma de poliestireno ($k = 0,010\text{ W/m}\cdot\text{K}$) tiene un área total de $0,80\text{ m}^2$ y un espesor de pared de $2\text{ cm}$, llena de hielo y agua a $0^\circ\text{C}$. Temperatura exterior $30^\circ\text{C}$. Calcule la tasa de flujo de calor hacia el interior y cuánto hielo se derrite en un día. ($L_f = 80\text{ cal/g} = 334880\text{ J/kg}$).

> [!note] Resolución
> * **Tasa de flujo de calor:**
>   $$H = \frac{k A \Delta T}{L} = \frac{0,010 \cdot 0,80 \cdot (30 - 0)}{0,02} = \frac{0,24}{0,02} = 12\text{ W}$$
> * **Calor entrante en un día ($t = 86400\text{ s}$):**
>   $$Q = H \cdot t = 12 \cdot 86400 = 1036800\text{ J}$$
> * **Masa de hielo derretida:**
>   $$m = \frac{Q}{L_f} = \frac{1036800\text{ J}}{334880\text{ J/kg}} = 3,10\text{ kg}$$

#### Problema 3
Un frigorífico doméstico mantiene el congelador a $-18^\circ\text{C}$ ($255\text{ K}$) y funciona con un coeficiente de rendimiento igual a la tercera parte del máximo posible. Potencia consumida $2\text{ kW}$, ambiente a $20^\circ\text{C}$ ($293\text{ K}$).
a) ¿A qué potencia se extrae energía del congelador?
b) ¿Cuál es el costo del funcionamiento en un día ($1000\text{ Gs/kWh}$)?
c) Variación de entropía del universo en 2 horas.

> [!note] Resolución
> **a) Potencia de extracción ($\dot{Q}_B$):**
> * $CDR_{\text{Carnot}} = \frac{255}{293 - 255} = \frac{255}{38} = 6,7105$
> * $CDR_{\text{real}} = \frac{6,7105}{3} = 2,2368$
> * $\dot{Q}_B = CDR_{\text{real}} \cdot P = 2,2368 \cdot 2\text{ kW} = 4,47\text{ kW}$
>
> **b) Costo en un día (24 horas):**
> * Energía eléctrica consumida: $E = 2\text{ kW} \cdot 24\text{ h} = 48\text{ kWh}$
> * Costo: $48\text{ kWh} \cdot 1000\text{ Gs/kWh} = 48000\text{ Gs}$
>
> **c) Variación de entropía del universo en 2 horas ($t = 7200\text{ s}$):**
> * Calor extraído del foco frío: $Q_B = 4473,68\text{ W} \cdot 7200\text{ s} = 32,21 \times 10^6\text{ J}$
> * Trabajo eléctrico: $W = 2000\text{ W} \cdot 7200\text{ s} = 14,40 \times 10^6\text{ J}$
> * Calor cedido al ambiente: $Q_A = Q_B + W = 46,61 \times 10^6\text{ J}$
> * Variación de entropía del universo (el frigorífico opera en ciclos, $\Delta S_{\text{máq}} = 0$):
>   $$\Delta S_{\text{univ}} = \Delta S_{\text{frío}} + \Delta S_{\text{ambiente}} = -\frac{Q_B}{T_B} + \frac{Q_A}{T_A}$$
>   $$\Delta S_{\text{univ}} = -\frac{32,21 \times 10^6}{255} + \frac{46,61 \times 10^6}{293} = -126315,79 + 159080,29 = +32764,5\text{ J/K} \approx 32,76\text{ kJ/K}$$

#### Problema 4
La presión de $0,5\text{ moles}$ de un gas ideal diatómico ($C_v = \frac{5}{2} R$, $C_p = \frac{7}{2} R$) varía linealmente con el volumen desde $(V_1; P_1)$ hasta $(3V_1; 3P_1)$. Calcule la variación de entropía que experimenta el gas.

> [!note] Resolución
> La entropía es una función de estado, por lo que no depende de que el proceso sea lineal; solo depende de los estados inicial (1) y final (2):
> * Estado 1: $(P_1, V_1, T_1)$
> * Estado 2: $(P_2 = 3P_1, V_2 = 3V_1, T_2)$
> * Relación de temperaturas:
>   $$\frac{T_2}{T_1} = \frac{P_2 V_2}{P_1 V_1} = \frac{(3P_1)(3V_1)}{P_1 V_1} = 9$$
> * Fórmula general de variación de entropía para un gas ideal entre dos estados:
>   $$\Delta S = n C_v \ln\left(\frac{T_2}{T_1}\right) + n R \ln\left(\frac{V_2}{V_1}\right)$$
> * Sustituyendo $C_v = \frac{5}{2} R$, $\frac{T_2}{T_1} = 9$ y $\frac{V_2}{V_1} = 3$:
>   $$\Delta S = n \left(\frac{5}{2} R\right) \ln(9) + n R \ln(3)$$
>   Como $\ln(9) = \ln(3^2) = 2\ln(3)$:
>   $$\Delta S = n R \left(\frac{5}{2} \cdot 2\ln(3) + \ln(3)\right) = n R (5\ln(3) + \ln(3)) = 6 n R \ln(3)$$
> * Evaluando numéricamente con $n = 0,5\text{ mol}$ y $R = 8,314\text{ J/mol}\cdot\text{K}$:
>   $$\Delta S = 6 \cdot 0,5 \cdot 8,314 \cdot \ln(3) = 24,942 \cdot 1,0986 = 27,40\text{ J/K}$$

---

## 27. Primer Examen Final - Turno Tarde / Lic. Rodi Álvarez (24/06/2026)

### Tema 1: Verdadero o Falso
1. La variación de temperatura en la escala Fahrenheit es la misma que la de Kelvin. **(F)** -> Escala **Celsius**.
2. En un sistema abierto la masa permanece constante pero no así el volumen. **(F)** -> **La masa y la energía** pueden entrar o salir del sistema.
3. Propiedades extensivas son aquellas que no dependen de la masa del sistema. **(F)** -> **Sí dependen** de la masa.
4. En una bomba de calor la eficiencia se mide por la relación entre el calor a baja temperatura y el trabajo efectuado. **(F)** -> Calor a **alta** temperatura y trabajo efectuado.
5. Si dos sistemas A y B están en equilibrio térmico entre sí, estarán en equilibrio térmico con un tercero C. **(F)** -> Si A y B están en equilibrio térmico **con un tercero C, lo estarán entre sí**.
6. Para que un gas ideal, en un sistema cerrado, efectúe trabajo sobre su entorno es necesario que varíe su temperatura. **(F)** -> No es necesario; puede efectuar trabajo en una **expansión isotérmica** ($\Delta T = 0$).
7. La variación de Entalpía equivale al calor intercambiado en un proceso a volumen constante. **(F)** -> A **presión** constante.
8. Las funciones de estado tales como el calor y el trabajo sólo dependen de los estados inicial y final. **(F)** -> **Calor y trabajo no son funciones de estado**.
9. La entropía es una magnitud termodinámica que mide el grado de desorden de un sistema a nivel microscópico y la cantidad de energía que **no** se puede utilizar para realizar trabajo. **(V)** *(Nota: en el texto escaneado dice "se se puede", corrigiendo el error tipográfico a "no se puede" es Verdadero).*

### Tema 2: Selección Múltiple
1. Señala la afirmación incorrecta sobre el ciclo de Carnot: **b) Consta de dos procesos isotérmicos y dos procesos isobáricos.**
2. Respecto a la variación de energía interna para un proceso cíclico se tiene: **b) La variación de energía interna es cero en un ciclo.**

### Tema 3: Problemas
* **Problema 1 (Tanque rígido con aire $10\text{ kg}$):** Resuelto en Final 18/06/2025, Problema 10. Respuesta: $6,12\text{ kg}$.
* **Problema 2 (Ciclo con Helio $A \to B \to C \to A$):** Resuelto en Final 18/06/2025, Problema 11. Respuestas: $e = 20,33\%$, $e_{\text{Carnot}} = 37\%$.
* **Problema 3 (Entropía de $200\text{ g}$ de hielo de $-3^\circ\text{C}$ a $45^\circ\text{C}$):** Resuelto en Parcial 03/06/2026 (Méndez), Problema 2. Respuesta: $377,07\text{ J/K}$.
* **Problema 4:** Una máquina absorbe $3000\text{ J}$ de un depósito caliente y expulsa $800\text{ J}$ hacia un depósito frío en cada ciclo.
  a) ¿Cuál es la eficiencia de la máquina?
  b) ¿Cuánto trabajo efectúa en cada ciclo?
  c) ¿Cuál es la salida de potencia si cada ciclo dura $0,15\text{ minutos}$?

> [!note] Resolución
> **b) Trabajo por ciclo:**
> $$W = Q_A - Q_B = 3000 - 800 = 2200\text{ J}$$
>
> **a) Eficiencia de la máquina:**
> $$e = \frac{W}{Q_A} = \frac{2200}{3000} = 0,7333 \quad (73,33\%)$$
>
> **c) Salida de potencia ($t = 0,15\text{ min} = 9\text{ s}$):**
> $$P = \frac{W}{t} = \frac{2200\text{ J}}{9\text{ s}} = 244,44\text{ W}$$