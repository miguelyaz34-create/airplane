# How to Choose the Propeller, Battery, and ESC for My Brushless Motor

- Video: https://www.youtube.com/watch?v=u5w9MBuPr-Y
- Resumen generado por Gemini (vio el video completo); puede contener errores.

A continuación se presenta un resumen detallado y técnico del contenido impartido en el video del canal **"Your Planes"**, organizado temáticamente para servir de guía en el equipamiento y dimensionamiento de la propulsión de un avión RC. 

---

### 1. Alcance real del video y aclaración de contenidos omitidos
* **Lo que SÍ enseña el video:** Se enfoca exclusivamente en la **electrónica y física de propulsión eléctrica**, explicando cómo seleccionar la combinación idónea de **motor brushless, batería LiPo, variador de velocidad (ESC) y hélice** mediante la interpretación de tablas de datos técnicos del fabricante y pruebas comunitarias de empuje.
* **Lo que NO enseña el video:**
  * **Aerodinámica:** No menciona perfiles alares, coeficiente de sustentación/arrastre ($C_L, C_D$), carga alar ni ubicación del centro de gravedad (CG).
  * **Impresión 3D y materiales:** No trata sobre tipos de filamento (PLA, LW-PLA, PETG), densidad de relleno, refuerzos de fibra de carbono ni construcción de estructuras de espuma o balsa.
  * **Construcción y conexionado físico:** No muestra diagramas de cableado, técnicas de soldadura ni tipos de conectores físicos (XT60, T-Plug, etc.).
  * **Técnicas de vuelo:** No aborda el pilotaje en campo, la mezcla de canales en la emisora ni los ajustes de control (trim/PID).

---

### 2. Conceptos técnicos, fórmulas y cálculos de dimensionamiento

#### A. Relación de KV del motor
* **Lo que se escucha (06:47 - 07:05):** El valor KV indica las revoluciones por minuto (RPM) que gira el motor por cada voltio aplicado sin carga. 
  * **Motores con bajo KV:** Desarrollan más par (torque) y permiten rotar hélices de mayor diámetro.
  * **Motores con alto KV:** Giran a mayor velocidad de rotación, pero requieren hélices más pequeñas para no sobrecalentarse o demandar corriente excesiva.

#### B. Cálculos de voltaje en baterías LiPo
* **Lo que se ve en pantalla (08:36 - 08:44):** El creador abre la calculadora de Windows para realizar la multiplicación del voltaje de celda.
* **Lo que se escucha y calcula (08:15 - 08:52):** 
  * Se toma como referencia un voltaje promedio por celda LiPo a carga parcial de **$3.8\text{ V}$**.
  * **Batería de 3 celdas (3S):** $3.8\text{ V} \times 3 = 11.4\text{ V}$ (en las tablas de prueba equivale a los ensayos nominales de $11.1\text{ V} - 11.4\text{ V}$) [08:40].
  * **Batería de 4 celdas (4S):** $3.8\text{ V} \times 4 = 15.2\text{ V}$ (corresponde a las pruebas bajo tensión nominal de $14.8\text{ V}$) [08:45 - 08:52].

#### C. Potencia eléctrica y eficiencia
* **Fórmula de potencia ($P = I \times V$):** 
  * **Lo que se escucha (09:25 - 09:35):** La potencia eléctrica absorbida por el motor expresada en vatios (Watts) equivale a multiplicar el amperaje consumido ($I$) por el voltaje suministrado ($V$).
* **Eficiencia motor-hélice ($\text{g/W}$):** 
  * **Lo que se ve y escucha (09:40 - 10:45):** Se mide en **gramos de empuje por vatio consumido ($\text{g/W}$)**.
  * **Regla práctica de aceleración:** 
    * A aceleración mínima (mínimo consumo de corriente), la eficiencia es máxima ($\approx 9\text{ g/W}$ produciendo $100\text{ g}$ de empuje con $2.3\text{ A}$) [10:10 - 10:22].
    * A aceleración máxima (100% *throttle*), la eficiencia disminuye drásticamente ($\approx 3.9\text{ g/W}$ produciendo $1230\text{ g}$ de empuje con $28.2\text{ A}$) [10:25 - 10:30].
    * **Recomendación para autonomía:** Para aviones de vuelo prolongado (FPV, reconocimiento o larga distancia), se debe ajustar el crucero al punto medio de la tabla donde la eficiencia g/W se mantiene elevada sin sacrificar sustentación [09:40 - 09:50].

---

### 3. Reglas de seguridad, sizing del ESC y errores comunes

#### A. Margen de seguridad para el ESC (Variador de velocidad)
* **Regla práctica principal (04:20 - 04:30):** El variador de velocidad DEBE tener una capacidad de amperaje nominal superior al consumo máximo absoluto de corriente del motor registrado en la tabla.
* **Riesgo y error común (03:45 - 04:25):** Si el motor demanda un pico de $54\text{ A}$ y se instala un ESC de $50\text{ A}$, al mantener el acelerador a fondo durante unos segundos el variador se quemará inevitablemente.

#### B. Ejemplos concretos de dimensionamiento expuestos
1. **Motor Turnigy SK3-3542 (1250KV):**
   * **Lo que se ve en la ficha (03:30 - 03:55):** Carga máxima (*Max Loading*) de $54\text{ A}$ y potencia máxima de $755\text{ W}$.
   * **Recomendación (04:05 - 04:15):** Instalar un ESC de **$55\text{ A}$ a $60\text{ A}$**.
2. **Motor Sunnysky X2216-7 (1400KV):**
   * **Lo que se ve en la tabla (11:15 - 11:25):** Configurado con hélice **APC 8x6 en 4S ($14.8\text{ V}$)**, registra un consumo máximo de **$36.5\text{ A}$**.
   * **Recomendación (11:28 - 11:40):** Requiere un ESC de al menos **$40\text{ A}$**. Si el mismo motor se vuela únicamente en **3S ($11.1\text{ V}$)**, basta con un ESC de **$30\text{ A}$**.
3. **Límite de sobrevoltaje (08:55 - 09:02):** Superar el número máximo de celdas LiPo recomendado por el fabricante (por ejemplo, aplicar 5S a un motor especificado para máximo 4S) sobrepasará la resistencia térmica de los devanados y quemará el motor.
4. **Límite de temperatura:** La tabla del fabricante Sunnysky especifica una temperatura máxima soportada por el motor de **$62\text{ ^\circ C}$** (10:55 - 11:02).

---

### 4. Componentes, marcas y especificaciones físicas de compra

#### A. Tiendas online y marcas recomendadas
* **Banggood (01:50):** Recomendada para adquirir motores y componentes económicos desde China cuando el presupuesto es ajustado y se puede esperar el tiempo de envío.
* **HobbyKing (02:10 - 02:40):** Destacada por disponer de almacenes regionales en Europa y EE. UU. (envíos más rápidos) y por contar con un sistema formal de garantía y servicio al cliente.
* **EMAX (06:23):** Marca resaltada en pantalla como opción de mayor calidad constructiva y costo superior.
* **Sunnysky / DYS / Turnigy (03:17, 07:08, 07:54):** Marcas mostradas y analizadas detalladamente a través de sus hojas de datos.

#### B. Especificaciones mecánicas de montaje mostradas en pantalla
* **Diámetro del eje del motor (*Shaft Dia*):** $5.0\text{ mm}$ (04:35 - 04:40).
* **Rosca de tornillos de fijación (*Bolt thread*):** M3 ($3\text{ mm}$) con patrón de orificios a $25\text{ mm}$ (04:40 - 04:45).
* **Conectores de motor recomendados:** Conectores de banana (*Bullet Connector*) de $3.5\text{ mm}$ (04:48 - 04:50).
* **Medidas de hélices evaluadas en las tablas:** APC 10x5, APC 9x6, APC 9x4.7, APC 9x4.5, APC 8x6 y APC 7x6 (05:35, 08:08, 08:49, 11:25).
