# How to Connect Electronics to an RC Airplane | Make Anything RC

- Video: https://www.youtube.com/watch?v=jsm7vC0oyFo
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video es una **guía práctica de electrónica básica y configuración de radio control (RC)** para aeromodelos. A continuación se presenta una síntesis técnica y detallada con marcas de tiempo, separando lo que se ve en pantalla de lo que se explica oralmente.

---

### ⚠️ Aclaración importante sobre los contenidos del video
Para el diseño, impresión 3D, cálculos estructurales y de vuelo de un avión RC propio, debe tenerse en cuenta que **este video NO enseña ni aborda**:
* **Aerodinámica y física**: No se mencionan ecuaciones de sustentación, resistencia, carga alar ni perfiles aerodinámicos.
* **Cálculos de dimensionamiento técnico**: No se muestran fórmulas para calcular el KV del motor, el tamaño de la hélice, el consumo de corriente según el peso del avión ni la tasa de descarga (C-rating) de las baterías (el autor indica en [07:14] y [08:58] que esto se trata en otros videos de la serie).
* **Impresión 3D y materiales de construcción**: No se habla de PLA, PETG, balsa, desmoldeo ni técnicas de montaje físico de la estructura.

**Lo que SÍ enseña en detalle el video** son todos los componentes electrónicos, su voltaje seguro, su conexión física, la vinculación (*binding*), la programación de mezclas en la emisora y la colocación de antenas.

---

### 1. Equipos de Radio Control (Transmisores y Receptores)
* **Emisora FlySky FS-i6** [00:20 - 00:45]: 
  * *Escuchado*: Recomendada para principiantes por su bajo costo y disponer de 6 canales programables (alerones, elevador, timón, flaps, etc.).
  * *Visto*: Emisora con pantalla LCD digital, potenciómetros e interruptores superiores.
* **Emisora FrSky Taranis (Taranis X9D Plus)** [00:55 - 01:30]:
  * *Escuchado*: Gama intermedia/profesional, muy popular en drones de carreras y aviones avanzados. Altamente programable en OpenTX, con telemetría avanzada y mayor cantidad de *switches*.
  * *Visto*: Se muestra en la mesa junto a la FlySky para comparar acabados y controles.
* **Receptor y Telemetría** [00:45 - 03:40]:
  * *Escuchado*: El receptor (como el FlySky FS-iA6B mostrado) es el enlace bidireccional entre la emisora y el modelo. Si cuenta con telemetría, envía en tiempo real a la pantalla del radio datos como el voltaje de la batería, temperatura o datos de sensores externamente conectados [03:20].

---

### 2. Esquema Electrónico de Superficies de Control
En un esquema dibujado a mano sobre papel [01:50 - 02:50], el instructor detalla la función de cada elemento:
* **Elevador (Profundidad)** [03:50 - 04:00]: Controla el cabeceo (subir/bajar). Se conecta a un servo mediante una varilla rígida/alambre [04:40].
* **Timón de cola (Dirección)** [04:00 - 04:20]: Controla el guiño (izquierda/derecha).
* **Alerones y Flaperones** [02:11 - 02:30, 05:10 - 05:50]:
  * *Regla práctica*: Es preferible instalar **un servo individual por cada alerón** (2 servos en total para las alas) en lugar de usar un solo servo central con varillaje mecánico complejo. Esto permite configurar individualmente cada alerón y mezclarlos en la emisora como **Flaperones** (funcionan simultáneamente como alerones y flaps).

---

### 3. Gestión de Alimentación, Límites de Voltaje y Seguridad (ESC y BEC)
* **Límite de voltaje del receptor** [09:20 - 09:35]: 
  * *Visto/Escuchado*: El receptor tolera un máximo de **6.5V**.
* **Peligro de conexión directa de LiPo** [08:30 - 09:50]:
  * *Escuchado*: Las baterías LiPo de 3 celdas (3S ~ 11.1V / 12.6V cargada) o 4 celdas (4S ~ 14.8V / 16.8V) entregan un voltaje que **quemará el receptor al instante** si se conecta directamente a sus pines de alimentación.
  * *Visto*: El conector de descarga de la batería (XT60/T-Plug) no entra físicamente en los pines del receptor [09:50], lo que previene errores catastróficos.
* **Controlador Electrónico de Velocidad (ESC) con BEC Integrado** [10:25 - 11:15]:
  * *Escuchado*: El ESC debe tener un **BEC** (*Battery Eliminator Circuit*) o regulador integrado que reduzca el voltaje de la LiPo a **5V**. Este voltaje seguro se transmite al receptor a través del cable rojo del servo conector del ESC [10:55].
* **BEC Externo / UBEC (Switching)** [11:10 - 12:15]:
  * *Visto*: Se enseña un módulo regulador con envoltorio termoencongible azul en paralelo a los cables principales [11:45].
  * *Escuchado*: Si el ESC carece de BEC (ESC de tipo OPTO), se instala un UBEC externo de 5V / 3A para alimentar el receptor desde la misma LiPo principal sin requerir una batería extra.
* **Alimentación en Planeadores sin Motor** [06:10 - 06:40]:
  * *Visto/Escuchado*: Los veleros sin motor no usan ESC; basta con conectar directamente un paquete de batería dedicado para receptores (4.8V - 6.0V NiMH o LiFe regulada).

---

### 4. Procedimiento de Vinculación (*Binding*) Paso a Paso
El error común entre principiantes es pensar que el receptor está defectuoso cuando no responde; en la mayoría de los casos solo falta realizar el *binding* [15:05 - 15:20].

**Pasos en FlySky FS-i6 / FS-iA6B** [15:25 - 17:15]:
1. **Insertar Bind Plug**: Colocar el conector puente (*Bind Loop*) en el puerto `BIND / VCC` del receptor [15:25 - 16:35].
2. **Alimentar el receptor**: Conectar la batería o BEC; el LED del receptor parpadeará rápidamente [16:35 - 16:45].
3. **Encender emisora en modo Bind**: Mantener presionado el botón `BIND KEY` (abajo a la izquierda) mientras se enciende el interruptor de encendido de la emisora [16:10 - 16:25].
4. **Confirmación**: El LED del receptor pasa de parpadear a quedar **rojo fijo**. En la pantalla de la emisora cambia el estado [16:45 - 16:55].
5. **Finalizar**: Desconectar alimentación del receptor, retirar el puente *bind plug* y apagar la emisora. La vinculación queda guardada permanentemente [17:00 - 17:15].

---

### 5. Cableado Físico y Mapeo Estándar de Canales
* **Pines Estándar de 3 Hilos (Servo / ESC)** [19:50 - 20:10, 25:50]:
  * **Fila inferior (-)**: Cable Marrón o Negro (Tierra / Gnd).
  * **Fila central (+)**: Cable Rojo (+5V).
  * **Fila superior (S)**: Cable Blanco o Amarillo (Señal PWM).
* **Asignación por defecto en FlySky FS-i6** [17:40 - 20:45]:
  * **Canal 1**: Alerón principal.
  * **Canal 2**: Elevador (Profundidad).
  * **Canal 3**: Acelerador / ESC (*Throttle*).
  * **Canal 4**: Timón de cola (*Rudder*).
  * **Canales 5 y 6**: Auxiliares (interruptores o potenciómetros VRA/VRB).

---

### 6. Programación de Mezclas en la Emisora (Mezcla de Alerones)
Para controlar dos servos de alerones en canales separados desde el mismo *stick* [21:10 - 24:00]:
1. Entrar al menú de la emisora: `System` / `Functions` -> `Mix` -> Seleccionar `Mix 1` [21:30 - 21:50].
2. Ajustar `Mix is`: `On` [21:45].
3. Establecer `Master`: `Ch1` (Canal de palanca de alerones) [21:55 - 22:15].
4. Establecer `Slave`: `Ch2` o `Ch5` (Segunda superficie/servo) [22:15 - 22:25].
5. Configurar `Pos. mix`: `100%` y `Neg. mix`: `100%` para respuesta completa en ambos sentidos [22:30 - 23:05].
6. Ajustar `Offset`: Mantener en `0%` (el centrado neutro debe hacerse ajustando mecánicamente el brazo del servo) [23:05 - 23:30].
7. **Guardar cambios**: Mantener presionado el botón `CANCEL` hasta que la emisora emita un pitido de confirmación [13:50 - 14:00, 23:35 - 23:45]. *(Si solo se presiona "Cancel" rápidamente, los cambios no se guardan)*.

---

### 7. Posicionamiento de Antenas e Interferencias
* **Regla de los 90°** [24:55 - 25:10]:
  * *Visto/Escuchado*: En receptores con doble antena (*diversity*), las dos puntas del cable de antena deben montarse en un **ángulo de 90 grados entre sí** para cubrir todos los planos de orientación del avión en vuelo.
* **Evitar blindaje por materiales conductores** [25:20 - 25:35]:
  * *Escuchado*: Nunca colocar las antenas pegadas a **Fibra de Carbono** ni **Metales**, ya que bloquean las ondas de radiofrecuencia (2.4 GHz). La madera (balsa/contrachapado) y la espuma permiten el paso limpio de la señal.
