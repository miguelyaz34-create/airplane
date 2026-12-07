# Flysky FS-i6 Mix Setup Tutorial - Dual Rates and More | Ultimate Guide

- Video: https://www.youtube.com/watch?v=0lhONdqWsP4
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video es una guía tutorial técnica orientada exclusivamente a la **configuración y programación del radiocontrol FlySky FS-i6** para aeromodelos RC (mezclas de mando, canales, binding, reversa, recorridos, exponenciales y flaperones). 

---

### 1. Aclaración Importante sobre el Contenido del Video
El video **NO enseña ni menciona**:
* **Fórmulas ni física aerodinámica** (cálculo de sustentación, carga alar, número de Reynolds, perfil alar, etc.).
* **Diseño ni impresión 3D** (parámetros de impresión, materiales como LW-PLA/PLA, software CAD).
* **Cálculos de dimensionamiento eléctrico/mecánico** (vatios/kg, elección de motor brushless, ESC, hélice o cálculo de C-rating/mAh de batería LiPo).
* **Construcción física del avión** (pegado de fuselaje, varillajes, bisagras, refuerzos de carbono) ni técnicas de vuelo en campo.

---

### 2. Componentes, Marcas y Especificaciones Eléctricas Mencionadas

* **Emisoras de Radiocontrol:**
  * **FlySky FS-i6** [00:20]: Emisora económica de 6 canales por defecto (ampliable por firmware no oficial a 10 canales [00:50]). Cuenta con un máximo de 3 mezclas programables independientes [26:10, 36:50].
  * **Turnigy 9X** [36:55]: Emisora de 9 canales recomendada para mayor libertad de mezclas.
  * **FrSky Taranis** [37:05]: Emisora profesional totalmente programable de 16 canales.
* **Receptor (FS-iA6 / FS-iA6B) y Alimentación:**
  * Voltaje de operación del receptor: Nominal ~5 V [01:50]. Soporta hasta un máximo de **8,4 V** [02:00].
  * **Advertencia de seguridad eléctrica:** **OÍDO** en [02:05] y **VISTO** la batería en mesa [01:55]: No conectar directamente baterías LiPo de 3 celdas (3S ~11,1 V–12,6 V) al receptor, ya que se quemará. Debe alimentarse con un BEC/ESC o batería dedicada de máximo 8,4 V.
* **Servos:** Servos estándar micro (demostrados en mesa sobre soporte) [01:25].

---

### 3. Guía Técnica Paso a Paso: Configuración del Radiocontrol

#### A. Vinculación (Binding) del Receptor [03:20 – 04:20]
1. **OÍDO/VISTO** [03:21]: Insertar el puente de vinculación (*bind plug/key*) en el puerto **`B/VCC`** del receptor (último puerto superior).
2. Conectar la batería de alimentación (5 V) en cualquiera de los puertos de canales del receptor [03:50]. El LED del receptor parpadeará rápidamente.
3. Mantener presionado el botón **`BIND KEY`** en la emisora y encender el radiocontrol [04:00].
4. La pantalla mostrará brevemente *"RX Binding"* [04:15] y el LED del receptor quedará fijo, indicando que el proceso ha concluido.

#### B. Mapa de Canales Estándar y Regla Práctica de Seguridad para Servos
* **Mapeo de canales por defecto:**
  * **Canal 1:** Alerones (*Aileron*) [05:15].
  * **Canal 2:** Elevador / Profundidad (*Elevator*).
  * **Canal 3:** Motor / Gas (*Throttle*) [05:20].
  * **Canal 4:** Timón de cola (*Rudder*) [05:25].
  * **Canales 5 y 6:** Auxiliares (asignados originalmente a los potenciómetros/perillas `VRA` y `VRB`) [05:30].
* **Regla de seguridad mecánica [05:00]:** Antes de conectar o configurar los servos a las varillas de mando/superficies del avión, **desmontar los brazos del servo (*servo horns*)**. Esto permite que el servo busque su punto neutro/inicial sin forzar los engranajes o romper la estructura.

---

#### C. Configuración de Alerones Independientes (Canal 1 + Canal 5) [05:40 – 09:30]
Para controlar dos servos de alerón independientes desde la palanca derecha (Canal 1):
1. **Desactivar perilla auxiliar [06:50]:** Ir a `Functions setup` -> `Auxiliary channels`. Cambiar el Canal 5 (y Canal 6) a `None` para liberar el servo de la perilla superior y centrarlo [07:30].
2. **Programar Mezcla 1 (Mix 1) [07:45]:**
   * Menu: `Functions setup` -> `Mix` -> `Mix 1` -> **`ON`**.
   * **Master:** Channel 1.
   * **Slave:** Channel 5.
   * **Pos. mix / Neg. mix:** **+100% / +100%** [08:10].
   * **Offset:** `0` [08:35].

---

#### D. Inversión de Canales (*Reverse*) y Ajuste de Recorrido (*Endpoints*)
* **Inversión de sentido (*Reverse*) [10:30 – 11:20]:** Si los alerones se mueven en la dirección incorrecta o en el mismo sentido al virar, ir a `Functions setup` -> `Reverse` e invertir el Canal 1 o el Canal 5 (`REV`) [10:50].
* **Ajuste de puntos finales (*Endpoints*) [11:25 – 13:30]:** Para corregir asimetrías mecánicas en el recorrido máximo del servo:
  * Ir a `Functions setup` -> `Endpoints`.
  * Mover la palanca al extremo para seleccionar la dirección y reducir/aumentar el porcentaje (demostrado ajustando valores a ~35%, 64% u 80% [12:20, 12:55]) hasta que ambas superficies tengan exactamente la misma deflexión máxima.

---

#### E. Mezcla para Ala Volante / Delta (*Elevons*) [13:31 – 15:00]
Para modelos sin cola donde las superficies actúan como alerones y elevadores simultáneamente:
1. Conectar los dos servos en el **Canal 1** y **Canal 2** del receptor [14:11].
2. Ir a `Functions setup` -> `Elevon` -> Seleccionar **`ON`** [14:10].
3. Ajustar el porcentaje de deflexión deseado (ej. 70%) [14:35]. Presionar *Cancel* sostenido para guardar.

---

#### F. Mezcla para Cola en V (*V-Tail*) [15:05 – 18:40]
Para aviones con empenaje en V donde dos alerones traseros combinan elevador y timón de cola:
1. Conectar los servos en el **Canal 2** y **Canal 4** del receptor [15:40].
2. Ir a `Functions setup` -> `Vtail` -> Seleccionar **`ON`** [15:30].
3. Si la respuesta de dirección/profundidad está invertida, cambiar de posición los conectores 2 y 4 en el receptor o ir al menú `Reverse` e invertir el Canal 4 o el Canal 2 [17:10].

---

#### G. Dual Rates (D/R) y Exponenciales (EXP) [18:50 – 24:50]
* **Conceptos:**
  * **Dual Rates (D/R) [19:00]:** Permite limitar el recorrido máximo del servo mediante un interruptor. Sirve para alternar entre modo *Normal* (100% de mando a baja velocidad) y modo *Sport* (menor recorrido para evitar sobre-reacciones a alta velocidad) [20:40].
  * **Exponenciales (EXP) [22:00, 23:50]:** Modifica la sensibilidad del stick alrededor del centro creando una curva en "S". Suaviza las entradas del piloto para evitar vuelo brusco/nervioso sin reducir el recorrido total al llegar al tope.
* **Configuración:**
  1. **Asignar interruptor [19:45]:** Ir a `Switches assign` -> Asignar `Fly mode` a un interruptor de palanca (ejemplo: `SWD`) [20:10].
  2. **Configurar curva [20:30 – 23:40]:** En `D/R Exponential`:
     * Disminuir el **`Rate`** (ej. 50%) para reducir el recorrido máximo en el modo activado [21:40].
     * Ajustar **`EXP`** en valores **negativos** (demostrado en -92% [23:05]): cerca del centro el servo apenas se mueve [23:35], pero responde al 100% en los extremos del stick.

---

#### H. Subtrims y Trims [24:50 – 26:00]
* **Subtrim (`Subtrim`) [24:55]:** Ajuste fino electrónico desde el menú para centrar el punto neutro absoluto del servo durante la configuración inicial en mesa.
* **Trims físicos [25:35]:** Botones deslizantes junto a los sticks de la emisora, empleados en pleno vuelo para corregir desviaciones constantes del avión.

---

#### I. Configuración Avanzada de Flaperones en 2 Etapas [26:05 – 35:50]
Para usar los alerones como flaps descendentes sin perder el control de alabeo, consumiendo las 3 mezclas de la emisora:

1. **Asignación de control [29:45]:** En `Auxiliary channels`, asignar el Canal 6 al interruptor de 3 posiciones **`SWC`** [30:05].
2. **Programación de las 3 mezclas:**
   * **Mix 1 [30:25]:** Mezcla base de alerones (Master: Ch 1 / Slave: Ch 5 / Pos: -100% / Neg: -100%).
   * **Mix 2 [30:30]:** Master: **Ch 6** / Slave: **Ch 1** / `ON`. Ajustar el valor positivo para definir el ángulo de deflexión del primer flap [31:00].
   * **Mix 3 [31:35]:** Master: **Ch 6** / Slave: **Ch 5** / `ON`. Ajustar el valor positivo para igualar la deflexión del segundo alerón [31:45].
3. **Truco del Offset para Flaps en 2 Etapas (Despegue y Aterrizaje) [33:40 – 35:10]:**
   * Incrementando el parámetro **`Offset`** en Mix 2 y Mix 3 [34:10, 34:25], se desplaza el punto neutro para lograr:
     * **Posición arriba de `SWC`:** Alerones neutros (0° de flap) [34:35].
     * **Posición central de `SWC`:** Flaps Etapa 1 (Despegue, deflexión media) [34:40].
     * **Posición abajo de `SWC`:** Flaps Etapa 2 (Aterrizaje, deflexión completa) [34:45].
4. **Variante Spoilers / Spoilerones [30:20, 33:05]:** Si en lugar de valores positivos se usan valores negativos, los alerones suben hacia arriba al activar el switch. Esto destruye la sustentación rápidamente (se advierte usar con extrema precaución para evitar caídas bruscas) [33:10].
5. **Variante para Planeadores sin Motor [29:10, 35:50]:** Se sustituye el Canal 6 por el **Canal 3 (Palanca de Gas)** como Master en Mix 2 y Mix 3. Esto permite desplegar los flaperones de forma progresiva bajando la palanca del acelerador [36:20].
6. **Limitación técnica destacada [35:20]:** La emisora FlySky FS-i6 **NO posee función de retardo (*delay*) para servos**, por lo que los flaperones se despliegan de golpe al accionar el interruptor [35:40].
