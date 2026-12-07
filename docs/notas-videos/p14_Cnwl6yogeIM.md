# Guía básica de sistemas FPV | Cámaras, transmisores, antenas, gafas, y como funcionan

- Video: https://www.youtube.com/watch?v=Cnwl6yogeIM
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video pertenece a la serie **«RC para principiantes»** [00:00] y se centra **exclusivamente en los sistemas de video FPV (First Person View)** para modelos radiocontrolados. 

---

### ⚠️ Aclaración importante sobre el alcance del video
El video **NO enseña ni muestra**:
* Aerodinámica de alas, cálculo de sustentación ($C_L$), resistencia ($C_D$) o perfiles alares.
* Parámetros de impresión 3D (extrusión, materiales PLA/PETG, densidad de relleno o patrones de laminado).
* Selección de materiales estructurales del avión (balsa, depron, fibra de carbono).
* Fórmulas o cálculos de dimensionamiento del tren motriz (motor *brushless*, KV, ESC, diámetro/paso de hélice o descarga de batería LiPo).
* Maniobras de acrobacia ni dinámica de vuelo aerodinámico.

---

### 1. Conceptos y Física de Transmisión de Radiofrecuencia (RF)
* **Elección de bandas de frecuencia:**
  * **5.8 GHz:** Es la frecuencia estándar para FPV de corto/medio alcance [04:30]. Se utiliza para evitar interferencias con el control de radio (mando RC), que opera habitualmente en **2.4 GHz** [04:35-04:50].
  * **Comportamiento físico de la onda (Atenuación vs. Frecuencia):** Las frecuencias más altas (5.8 GHz) tienen menor longitud de onda, menor penetración ante obstáculos (paredes, vegetación) y menor alcance efectivo en comparación con frecuencias más bajas (2.4 GHz, 1.3 GHz, 900 MHz) [13:10-14:05]. *(Se escucha la analogía con el sonido: las frecuencias graves/bajas atraviesan paredes con menor dificultad que las agudas [13:30-13:50]).*
* **Configuración para Vuelo de Largo Alcance (*Long Range*):**
  * Para volar a varios kilómetros de distancia, se debe cambiar la frecuencia del mando RC a **900 MHz** (o 800 MHz mediante módulos transmisores externos) [15:40-16:00] y la transmisión de video FPV a **2.4 GHz** o **1.3 GHz** [14:30, 15:30].
  * *Inconveniente práctico:* Las antenas para 2.4 GHz o 1.3 GHz son considerablemente más grandes y voluminosas [14:40-15:10].
  * *Precaución:* Frecuencias muy cercanas (ej. 900 MHz de RC y 1.3 GHz de video) requieren pruebas de rango previas para descartar armónicos o interferencias mutuas [16:05].
* **Selección de canales en la banda de 5.8 GHz:**
  * En las tablas de canales FPV (48CH) [10:50, 16:20], elegir los canales de menor frecuencia dentro del espectro (ej. ~5399 MHz en lugar de ~5725+ MHz) proporciona un margen superior de alcance y estabilidad de señal [16:20-16:55].

---

### 2. Especificaciones de Componentes y Marcas Mostradas

#### **Transmisor de Video (VTX):**
* **Modelo mostrado:** *TS5828S 48CH 5G8 mini 600mW* [04:05].
* **Potencia RF:** 600 mW fijos en este modelo [04:05, 04:20]. *(Se menciona que existen VTX configurables entre 25 mW, 200 mW y 600 mW [04:15]).*
* **Alimentación VTX:** Rango de entrada de 7 V a 24 V DC (permite conexión directa a baterías LiPo de 2S a 5S/6S) [05:30].
* **Interfaz de control:** Botón único para cambiar banda y canal (mantener presionado 5 segundos para cambiar de modo) [12:35-12:55], indicado por una pantalla LED de 7 segmentos en la placa [10:30, 12:40].

#### **Cámara FPV:**
* **Modelo mostrado:** Microcámara CCD 600TVL [00:15, 07:05, 07:40] (también se muestran cámaras tipo *RunCam* [00:15]).
* **Formatos de video:** Selector físico/interruptor para alternar entre **PAL** y **NTSC** [07:10].
* **Alimentación cámara:** 5 V DC ($\pm 2\text{ V}$ según especificación del fabricante) [07:30].
* **Precio de referencia:** ~10 € en tiendas como Banggood para iniciación [06:50].

#### **Tipos de Antenas:**
* **Bipolar / Monopolo (Rubber Duck):** Antena lineal omnidireccional convencional [02:11].
* **Polarizada Circular (Skew-Planar / Cloverleaf):** Transmite/recibe en todos los ángulos reduciendo el *multipath* (rebotes de señal); marca *AOMWAY* mostrada en pantalla [00:10, 02:21].
* **Patch (Plana):** Antena direccional con ganancia concentrada hacia el frente [02:35].
* **Helicoidal (Espiral de cobre sobre placa reflectora):** Antena direccional con mayor alcance que la Patch (se muestra imagen técnica en pantalla en [02:55]).

#### **Receptor Externo (VRX Diversity) y Gafas:**
* **Gafas FPV:** Modelo *VR-009* (gafas tipo caja de bajo coste) [00:10, 00:45, 11:10].
* **Receptor con Diversidad:** Modelo *RD40 5.8G FPV Receiver* [19:20, 20:00].
  * *Funcionamiento:* Posee 2 entradas de antena (ej. una omnidireccional y una direccional Patch). Su electrónica commuta automáticamente a la antena que reciba mejor potencia de señal en cada instante [19:30-20:00].
  * *Salidas:* Posee 2 salidas A/V para enviar señal simultáneamente a las gafas y a un monitor externo [20:15]. Permite montaje en mástil o trípode elevado [20:30].

#### **Grabador Digital (DVR):**
* **Modelo mostrado:** Módulo externo *HMDVR* [17:35, 17:40].
* **Funcionamiento:** Graba la señal analógica recibida en una tarjeta MicroSD [18:05]. *(Se advierte que los módulos DVR analógicos económicos sufren de caídas a pantalla negra con señal débil [18:20]).*

---

### 3. Esquema de Conexión Electrónica y Configuración

#### **Pinout del VTX (TS5828S) [05:05-05:35]:**
1. **GND** (Masa / Negativo)
2. **+5V Out** (Salida regulada de 5V para alimentar la cámara si se requiere)
3. **GND** (Audio)
4. **AUDIO** (Entrada de audio)
5. **VIDEO** (Entrada de video - cable amarillo/blanco)
6. **GND** (Video)
7. **VIN (7V-24V)** (Entrada de alimentación principal - cable rojo)

#### **Pinout de la Cámara CCD [07:20-07:40]:**
1. **VID** (Salida de video - cable amarillo)
2. **GND** (Masa - cable negro)
3. **+5V** (Alimentación - cable rojo)

#### **Regla Crítica de Cableado (Masa Común / Common Ground):**
* Si el VTX y la cámara se alimentan de fuentes o baterías independientes, **todos los cables de tierra (GND / polo negativo) deben unirse en un único punto común** [05:25, 08:00]. De lo contrario, la señal de video analógica no se cerrará correctamente y causará pérdida de imagen o ruido.

---

### 4. Seguridad y Errores Comunes en el Taller

* 🔴 **ERROR CRÍTICO (Destrucción del VTX):** **NUNCA encender o dar energía al transmisor de video (VTX) sin tener la antena correctamente enroscada** [08:25-08:50].
  * *Causa física:* Sin antena, la energía de radiofrecuencia (600 mW) no puede radiarse al espacio. La onda se refleja por completo hacia los transistores de potencia internos, destruyendo el circuito por sobrecalentamiento extremo en cuestión de segundos [08:35-08:55].
* **Disparidad de Antenas:** Verificar que la antena sea específicamente de **5.8 GHz** [08:55]. Conectar una antena de 2.4 GHz en un VTX de 5.8 GHz destruirá la calidad de transmisión y sobrecalentará el equipo [09:05].
* **Conexiones sueltas vs. Soldadura:** Aunque en el video se muestra un montaje de prueba con cables sueltos [09:30], se especifica que en la aeronave real **todos los empalmes deben soldarse con estaño y cautín** para evitar desconexiones en vuelo por vibración [10:00].

---

### 5. Óptica y Campo de Visión (FOV) en Vuelo

* **Intercambiabilidad de lentes:** Las roscas de las microcámaras permiten sustituir la lente [21:00].
* **Lentes Gran Angular (Wide FOV):** Deforman la perspectiva espacial. Las cosas parecen estar mucho más lejos de lo que realmente están, dificultando juzgar la distancia real contra obstáculos (árboles, postes, suelo) hasta estar excesivamente cerca [21:25-21:45].
* **Lentes Normales (Estándar):** Ofrecen un ángulo de visión más natural, facilitando la estimación de distancias y el control preciso del avión durante el vuelo [21:50-22:00].
* **Latencia:** El sistema de video analógico presenta una latencia imperceptible de pocos microsegundos [03:40], lo que permite pilotar aviones en tiempo real y realizar maniobras rápidas a alta velocidad [19:00].
