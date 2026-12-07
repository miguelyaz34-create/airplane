# Electronic Speed Controllers (ESC) | Beginner's Guide

- Video: https://www.youtube.com/watch?v=kO9a3F0jGsc
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video está dedicado exclusivamente a la electrónica del sistema de propulsión de los modelos radiocontrolados (RC), centrándose de forma completa en los **variadores de velocidad o ESC (*Electronic Speed Controllers*)**. 

A continuación se presenta un resumen detallado y técnico con todo lo explicado en la sesión.

---

### ⚠️ Aclaración previa sobre el alcance del video
El video **no incluye ni aborda**:
* Fórmulas aerodinámicas, física de perfil alar, carga alar o cálculo del centro de gravedad.
* Parámetros de impresión 3D ni comparación de materiales sintéticos o estructurales (PLA, PETG, Foamboard, fibra de carbono, etc.).
* Mecánica de superficies de control de vuelo (alerones, timones, elevones).
* Fórmulas matemáticas de empuje-peso para la elección de motores/hélices.

Toda la enseñanza se enfoca en la **electrónica del variador de velocidad (ESC), regulación de voltaje (BEC/UBEC), amperaje, programaciones, cableado y seguridad eléctrica**.

---

### 1. Concepto y Funcionamiento del ESC (*Electronic Speed Controller*)
* **Definición [00:20]**: El ESC (*Electronic Speed Controller*) es la tarjeta electrónica encargada de regular la velocidad y sentido de rotación de motores eléctricos *brushless* (sin escobillas) utilizados en aviones y drones RC.
* **Procesamiento de señal y potencia [01:40 - 03:00]**:
  * *Lo que se ve*: Un ESC sin recubrimiento plástico mostrando su microprocesador central y transistores MOSFET [01:31].
  * *Lo que se escucha*: El variador recibe energía en corriente continua (DC) directamente de la batería principal (sin regular) por sus dos cables de entrada principales (positivo y negativo).
  * Recibe la señal PWM de control enviada por el receptor de radio o por la controladora de vuelo [02:30].
  * El microprocesador commuta la corriente secuencialmente a través de **3 cables de salida (fases)** conectados al motor *brushless* para controlar con precisión el campo magnético y la velocidad de rotación [02:00 - 02:20].

---

### 2. Tipos de ESC: Con BEC integrados vs. OPTO

#### A. ESC con BEC (*Battery Eliminator Circuit*)
* **Concepto y función [01:00 - 01:20, 03:10 - 03:50]**:
  * Integra un regulador interno que reduce el voltaje total de la batería principal a **5V de salida constante**.
  * Suministra energía de 5V al receptor (*RX*), servomotores o a la controladora de vuelo a través del **cable rojo del conector tipo servo** de 3 pines [03:15, 03:30].
  * **Ventaja práctica [03:40, 07:25]**: Evita tener que montar una batería dedicada para el receptor o un regulador externo, reduciendo peso innecesario en aeronaves RC.

#### B. ESC tipo OPTO (Aislado Ópticamente / Sin BEC)
* **Concepto y función [03:00 - 03:10, 03:50 - 04:10, 07:35 - 07:55]**:
  * Carece de regulador de voltaje interno.
  * *Lo que se ve*: En el conector de señal de 3 pines hacia el receptor, **falta el cable rojo de 5V**, contando únicamente con 2 cables: el de señal (verde/blanco) y el de masa/tierra (negro) [03:20, 05:31, 09:31].
  * *Consecuencia*: Si se conecta un ESC OPTO directamente al receptor sin alimentación auxiliar, el sistema no encenderá ni responderá [05:50 - 06:15].
  * **Requisito de alimentación externa [04:00 - 04:50, 08:00 - 08:40]**:
    * En drones multirotores se suele alimentar la electrónica mediante una placa de distribución de potencia (PDB) con salida de 5V [04:20 - 04:40].
    * En aviones RC, requiere el uso de un **UBEC externo (*Ultimate Battery Eliminator Circuit*)** [08:10] o una batería dedicada para el receptor [06:42, 08:00].
    * *Cifras del UBEC mostrado [08:30 - 08:40]*: Acepta voltajes de entrada LiPo de **2S a 6S** y regula a una salida de **5V y hasta 3 Amperios** (3A).

#### C. Truco de cableado unificado para UBEC externo + ESC OPTO [09:40 - 11:20, 13:40 - 15:15]
* Para no gastar dos canales/puertos en el receptor (uno para el cable de señal del ESC y otro para alimentar energía con el UBEC):
  1. *Lo que se ve [13:40 - 14:15]*: Levantando con cuidado la pestaña plástica de retención del conector hembra del servo, se extrae el terminal metálico del cable de 5V (positivo) e incluso el de masa del UBEC.
  2. Se inserta ese pin de alimentación de 5V directamente dentro de la carcasa del conector del ESC (que carecía de cable rojo) [14:20 - 14:35].
  3. De esta forma, en un único conector servo de 3 pines se combinan: **Señal del ESC + Positivo de 5V (UBEC) + Masa unificada (GND)** [10:30 - 11:10].

---

### 3. Inversión del Sentido de Giro del Motor
* **Regla práctica [11:35 - 11:55, 12:40 - 12:55]**:
  * *Lo que se ve*: Demostración práctica donde el motor gira originalmente en el sentido de las agujas del reloj (CW) [12:30].
  * Se desconectan dos de los tres cables de fase entre el ESC y el motor, y se conectan en posición invertida [11:40, 12:45].
  * Al encender nuevamente, el motor pasa a girar en sentido contrario (CCW) [12:50].

---

### 4. Dimensionamiento de Amperaje y Reglas Prácticas de Selección

| Componente / Escenario | Especificación / Valor de Corriente | Regla Práctica y Consideraciones Técnicas |
| :--- | :--- | :--- |
| **Consumo del Motor** | Ejemplo: 15A continuos [16:05] | Usar un ESC de **mínimo 20A** [16:15] para garantizar operación a pleno acelerador continua por más de 30 segundos sin sobrecalentamiento [16:25]. |
| **Capacidad Burst (Pico)** | Sobrecarga de +5A por max **10 segundos** [16:40 - 17:15, 18:20] | Los ESCs toleran picos transitorios por encima de su valor nominal etiquetado, pero solo durante un máximo de 10 segundos continuos antes de sufrir riesgo de avería. |
| **Margen de Seguridad Recomendado** | **+5A por encima del consumo máximo del motor** [17:55 - 18:05, 21:15 - 21:25] | Si un motor llega a picos de 21A, no elegir un ESC de 20A al límite; elegir uno de **30A**. Si el motor consume 30A, utilizar un ESC de **35A** [21:15 - 21:25]. |
| **Drones de Carreras / Performance** | Estándar actual de **30A a 35A** [17:18, 18:40, 19:30] | Los motores de alto rendimiento sobrepasan con frecuencia los 30A continuos. |
| **Aviones Pequeños RC** | Consumos de ~18A pico [18:55] | Un ESC pequeño de **10A a 15A/20A** responde bien si la demanda media es contenida [19:00 - 19:40]. |
| **ESC 4 en 1 (Multirotores)** | Integre 4 variadores en 1 sola PCB [19:50 - 20:50] | Reduce el peso, elimina lío de cables de fase en los brazos y centraliza conexiones a la placa controladora mediante un único mazo [20:25 - 20:50]. |

---

### 5. Firmware y Métodos de Programación del ESC

#### A. Opciones de Firmware [21:50 - 22:10, 23:45 - 24:00]
* **BLHeli** y **SimonK**: Código de software/firmware grabado en el microcontrolador del ESC.
* **Parámetros configurables vía software [23:05 - 23:35]**:
  * Frecuencia de respuesta (PWM).
  * Comportamiento al soltar el acelerador (rodamiento libre o freno activo/*active braking*).
  * Protocolo de comunicación digital (DShot, OneShot, Multishot).
  * Umbral de corte por alta temperatura (*thermal protection*).

#### B. Métodos de Conexión para Programar [22:20 - 25:10]
1. **Paso a través por Controladora de Vuelo (FC Pass-Through) [24:42 - 25:10]**: Conectando el dron por USB a la PC y usando software como Betaflight/BLHeliSuite para calibrar los 4 ESCs simultáneamente.
2. **Programador dedicado USB / Interfaz ESC [24:20 - 24:35]**: Conexión física directa del variador a una herramienta programadora ligada a la computadora.
3. **Placa Arduino (Arduino Uno / Nano) [22:20 - 22:50, 24:35]**: Programar la placa Arduino para que sirva de puente de interfaz entre la PC y el microprocesador del ESC.

#### C. Programación Manual mediante la Emisora (Stick de Acelerador) [28:45 - 30:50]
* Para ESCs sencillos de avión que no se conectan a PC:
  1. Con la batería desconectada del avión, poner el palito/stick de acelerador al **100% (arriba)** en la emisora [28:45].
  2. Encender la emisora y luego conectar la batería principal al ESC [28:55].
  3. El motor emitirá una serie de secuencias de pitidos (tonos musicales o patrones de beeps) que corresponden al menú interno de opciones [29:00 - 29:15].
  4. Mover el stick de acelerador al **0% (abajo)** justo al escuchar el patrón de pitidos de la función deseada (por ejemplo, el menú 2 para activar el freno o *brake*) [29:15 - 30:00].
  5. Desconectar la batería para guardar la configuración en la memoria del ESC [29:20, 29:55].
  6. *Nota*: Es necesario consultar el manual del ESC específico para saber qué significa cada patrón numérico de pitidos [30:10 - 30:50].

---

### 6. Normas de Seguridad y Errores Comunes

* **Prevención de cortocircuitos (Aislamiento térmico/eléctrico) [08:45 - 09:25]**:
  * *Lo que se ve*: ESCs desnudos expuestos a contactos accidentales [08:50].
  * *Recomendación*: Es obligatorio recubrir cualquier soldadura o placa expuesta con **tubo termocontraíble (termoencogible)** o cinta aislante para prevenir contacto accidental con superficies metálicas o fibra de carbono [09:00 - 09:20].
* **Bloqueo de Seguridad por Acelerador Alto al Arrancar [25:40 - 28:30]**:
  * **Error común**: Conectar la batería del avión mientras el cable del ESC está insertado en un canal incorrecto del receptor (p. ej. alerón o elevador) o cuando la palanca del acelerador no está abajo por completo [26:00 - 27:30].
  * **Comportamiento del firmware**: Al detectar señal de aceleración alta durante el inicio, el ESC entra en estado de bloqueo preventivo emitiendo un sonido de alerta continuo [26:50 - 27:20]. No arrancará hasta que la palanca de aceleración descienda al 0% absoluto, evitando heridas graves con la hélice o accidentes repentinos de giro [27:20 - 28:30].
