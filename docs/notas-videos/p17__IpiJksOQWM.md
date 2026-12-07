# Programmable RC LED Lights for Planes and Drones

- Video: https://www.youtube.com/watch?v=_IpiJksOQWM
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### 1. Clarificación previa sobre el alcance del video
**Lo que NO enseña el video:** El video **no incluye** contenidos sobre diseño aerodinámico, física de vuelo, cálculos de carga alar o centro de gravedad, fórmulas de dimensionamiento de motor/hélice/ESC, ni técnicas de impresión 3D para modelos de aviones de ala fija. Si buscas información sobre el diseño estructural o aerodinámico de un avión RC, el video no abarca estos temas.

**Lo que SÍ enseña el video:** Es una guía técnica sobre el diseño, programación, cableado, gestión térmica y montaje de **sistemas de iluminación LED personalizados controlados por microcontroladores (Arduino/ATtiny85)** para modelos RC (drones y aeronaves), activados mediante las señales PWM del receptor radiocontrol.

---

### 2. Componentes, hardware y marcas mencionadas
* **Emisora / Transmisor RC:** Se observa en pantalla [00:05-00:10, 06:55-07:03] una emisora marca **FlySky** (modelo tipo FS-i6/FS-i6X) utilizando interruptores (*switches*) auxiliares para cambiar los modos de luz.
* **Microcontroladores:**
  * **Arduino Nano:** Elección final recomendada [02:22-02:27, 08:24-08:44] debido a que funciona a **5 V de lógica**, entregando el voltaje de puerta (*gate*) necesario para el MOSFET.
  * **Arduino Pro Mini (versión 3.3 V):** Utilizado temporalmente para ahorrar espacio y peso [07:03-07:40], pero descartado por incompatibilidad de voltaje con el MOSFET.
  * **ATtiny85 / Placa PCB personalizada:** Se presenta una microtarjeta diseñada por el creador [01:00-01:10, 12:08-12:40] como la opción más ligera y compacta para sustituir al Arduino Nano en modelos RC.
  * **DigiSpark:** Mostrado en pantalla [12:57-13:05] para comparar dimensiones con el ATtiny85 y el Arduino Pro Mini.
* **Entornos de desarrollo y software:**
  * **Arduino IDE:** Mostrado en pantalla [01:50-02:15, 04:30-05:15] para la carga y explicación del código C++.
  * **Fritzing:** Visto en pantalla [12:10-12:15] para el diseño del esquema de la placa PCB.
  * **Betaflight / Cleanflight:** Mencionados en audio [11:28-11:35] para el control de tiras LED RGB directamente desde la controladora de vuelo del dron.

---

### 3. Electrónica, conexiones y circuito de potencia
* **Conexión al receptor RC (Entradas PWM):**
  * Los cables de señal PWM de los canales auxiliares del receptor se conectan directamente a los pines de entrada del Arduino [02:11-02:21, 03:05-03:25]. En el código se definen los pines digitales `3` (`pwm`) y `5` (`pwm2`) [03:05-03:25].
  * *(Nota gráfica en pantalla [02:22-02:27]):* Los pines compatibles con lecturas/salidas PWM en la mayoría de placas Arduino son los pines `3`, `5`, `6`, `9`, `10` y `11`.
* **Control de LED de alta potencia mediante Transistor MOSFET:**
  * El microcontrolador no puede alimentar directamente un módulo LED de alta potencia debido a limitaciones de corriente y voltaje [04:00-04:10, 06:16-06:30].
  * Se intercala un **transistor MOSFET** [04:00-04:10, 06:10-06:30] configurado como conmutador electrónico. La patilla *Gate* (puerta) del MOSFET se conecta a la salida del Arduino (pin `11` en la prueba) [04:11-04:20, 06:10-06:20].
  * El MOSFET commuta la corriente suministrada directamente por la batería principal del dron (LiPo de hasta **16 V** / 4S) [06:28-06:35], adaptando el voltaje a **12 V** (el requerido por el módulo LED de alta potencia) o utilizando una resistencia de potencia [06:30-06:42].
* **Conexión de LED de baja potencia:**
  * Para LED indicadores estándar, se conectan directamente a las salidas digitales del Arduino (pines `11`, `12` y `13` en el código) con resistencias limitadoras en serie, sin necesidad de MOSFET [03:40-03:48, 06:43-06:51].

---

### 4. Programación en Arduino y lógica de control PWM
* **Lectura de la señal radiocontrol:**
  * Se utiliza la función `pulseIn(pin, HIGH)` [05:04-05:15] para medir la anchura del pulso en microsegundos que envía el receptor RC.
* **Rangos de pulso y selección de modos:**
  * Los valores PWM típicos del receptor varían entre **~1000 µs** (mínimo) y **~2000 µs** (máximo) [02:53-03:04, 03:28-03:40].
  * Combinando dos canales (por ejemplo, un interruptor de 3 posiciones y uno de 2 posiciones), el código evalúa los rangos y permite seleccionar hasta 5 o 6 modos/patrones de iluminación distintos [02:21-02:50, 03:28-03:40].
* **Rutina de inicialización y prueba visual (`setup`):**
  * Durante la fase de inicio (`setup()`), el programa ejecuta un bucle `for` con la función `analogWrite` generando un efecto de desvanecimiento (*fade*) progresivo [04:30-05:00].
  * Esto confirma visualmente que la placa ha arrancado correctamente antes de empezar a procesar las señales del transmisor [04:41-05:00].

---

### 5. Gestión térmica y ensamblaje mecánico
* **Uso de pasta térmica:**
  * El módulo LED de alta potencia genera un calor intenso que lo quemaría en vuelo si no se disipa adecuadamente [01:15-01:25].
  * Se aplica **pasta térmica para procesadores de PC** entre el sustrato del LED y el disipador de aluminio [01:20-01:38].
  * *(Aclaración en audio [01:25-01:42]):* La pasta térmica no es pegamento ni se seca; su función es llenar las imperfecciones del contacto metal con metal para garantizar la máxima transferencia de calor hacia las aletas del disipador.
* **Sujeción mecánica resistente al calor:**
  * Inicialmente se probó pegamento epoxi [05:32-05:40], pero se descartó porque no soporta las elevadas temperaturas que alcanza el conjunto LED-disipador.
  * **Solución técnica [05:41-05:58]:** Se realizaron perforaciones con taladro en la base del disipador y se fijó el módulo LED mediante **tornillos**, ofreciendo una unión rígida, resistente al calor y fácilmente sustituible.

---

### 6. Errores comunes, fallos detectados y seguridad
* **Fallo por incompatibilidad de voltaje de lógica (3.3 V vs. 5 V):**
  * **Problema:** Al sustituir el Arduino Nano por un Arduino Pro Mini de 3.3 V [07:03-07:40], la señal de 3.3 V enviada a la puerta del MOSFET no alcanzaba la zona de saturación (que requiere ~5 V) [07:33-07:55]. Por ello, el LED no brillaba a su máxima potencia [07:48-07:55].
  * **Intento de corrección fallido:** Se instaló un adaptador de nivel lógico (*Logic Level Shifter* 3.3 V a 5 V) [07:58-08:12], pero invirtió la lógica del circuito (cuando el pulso enviaba encendido, el sistema lo registraba como apagado y viceversa) [08:05-08:15].
  * **Solución:** Volver al **Arduino Nano de 5 V** [08:24-08:44] para garantizar la saturación completa del transistor MOSFET.
* **Estado por defecto al encender (Seguridad):**
  * El código está programado para que el `Modo 0` (estado al encender el dron) mantenga las luces **apagadas** [02:41-02:51], evitando destellos no deseados o consumos elevados antes del armado.
* **Construcción para vuelo:**
  * Usar una protoboard en un dron/avión no es viable por peso y conexiones sueltas [07:10-07:22]. Todos los componentes deben soldarse en una tarjeta perfboard o en una placa PCB diseñada a medida [07:22-07:32, 11:53-12:05].

---

### 7. Tiras LED RGB e integración con controladoras de vuelo
* **Luces RGB en la parte trasera:**
  * En el dron se observa una tira de LED RGB [11:23-11:32] cuyo color y comportamiento se configuran directamente desde el firmware de la controladora de vuelo usando **Betaflight** o **Cleanflight** [11:28-11:35].
* **Fabricación de tiras caseras:**
  * Se muestran módulos LED SMD RGB (tipo WS2812B) [00:52-00:58, 11:35-12:05] soldándose sobre placas PCB hechas a medida [11:53-12:05], las cuales pueden ser controladas individualmente mediante microcontroladores Arduino o por la propia tarjeta de vuelo.
