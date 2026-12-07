# Servos | Funcionamiento, reparación, control de superficies de aviones RC

- Video: https://www.youtube.com/watch?v=T01aXvKUA8Y
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video está dedicado **exclusivamente a los servomotores (servos) para aeromodelismo y vehículos RC**. A continuación se presenta un resumen detallado y técnico organizado por categorías clave para diseñar, equipar, reparar y volar aeronaves radiocontroladas (incluyendo modelos impresos en 3D), distinguiendo lo que se observa visualmente en pantalla de lo que se explica oralmente.

---

### 1. Función General y Mecanismos de Transmisión (00:08 - 04:10)
* **Función principal (00:08 - 01:40):** Convertir las señales eléctricas del receptor en movimiento mecánico directo para accionar superficies de control (alerones, timón de profundidad/elevador, timón de dirección, *flaps*), dirección de ruedas o timón de barcos.
* **Rango de rotación (00:40):** Típicamente hasta ~180° (según especificaciones del fabricante).
* **Mecanismos de acople y mandos mecánicos (01:40 - 04:00):**
  * **Varillas metálicas (*pushrods*):** Se realiza un doblez en "Z" o a 90° en la punta del alambre de acero para fijarlo al brazo del servo (*servo horn*) sin que se suelte (02:30). Transforma el movimiento rotacional en empuje/tracción lineal.
  * **Anclas / *Clevis* (03:00 - 03:40):** Se muestran en pantalla conectores plásticos de nylon y de metal que se enganchan en las perforaciones del brazo del servo y en las hornas de mando (*control horns*) pegadas a las superficies móviles.
  * **Hornos de mando DIY (04:05):** Pueden fabricarse manualmente usando tarjetas de plástico o madera balsa/terciada.
  * **Sistemas traccionados por hilo (*Pull-Pull*) (02:45):** Alternativa ligera usando hilos/cuerdas en tracción.

---

### 2. Clasificación por Tamaño y Peso (04:10 - 05:50)
* **Estándar (04:15):** Servos de tamaño completo con motores voluminosos para alto torque.
* **Mini / Intermedios (04:40):** Tamaño medio entre estándar y micro.
* **Micro Servos (04:50 - 05:50):** Se clasifican y seleccionan técnicamente por su **peso en gramos**:
  * Micro servos comunes de **~8 g** o **~5 g**.
  * Ultra-micro servos (de peso inferior a 5 g) provistos de conectores especiales miniaturizados, adecuados para aviones de madera balsa o ultraligeros de interior (05:30).

---

### 3. Servos Analógicos vs. Digitales (06:00 - 07:00, 15:10 - 20:30)
* **Servos Analógicos (06:10, 19:10):**
  * Procesan la posición mecánicamente mediante un potenciómetro interno en contacto con el eje.
  * *Comportamiento*: Al ser sometidos a fuerza externa, ceden suavemente o permiten mayor juego mecánico antes de corregir.
* **Servos Digitales (06:25, 18:30):**
  * Procesamiento digital interno sin dependencia del filtrado analógico.
  * **Ventajas:** Mayor precisión de centrado, velocidad de procesamiento superior y retención de posición de alta firmeza.
  * *Observación visual y auditiva (18:35 - 18:50):* Al intentar desplazar manualmente el brazo de un servo digital energizado, este reacciona inmediatamente emitiendo un zumbido de alta frecuencia mientras ejerce fuerza opuesta para mantener el ángulo exacto.

---

### 4. Anatomía Interna y Tren de Engranajes (07:00 - 09:40, 20:40 - 23:40)
* **Componentes internos desensamblados (07:10 - 08:40):**
  1. **Placa de Circuito (PCB):** Regula la potencia del motor DC y decodifica la señal PWM enviada por el receptor.
  2. **Motor DC con piñón primario.**
  3. **Tren de engranajes reductor:** Múltiples piñones escalonados que reducen las RPM del motor para incrementar proporcionalmente el **torque**.
  4. **Potenciómetro de posición:** Encajado en el fondo del eje principal con una muesca en forma de llave (22:20).
  5. **Topes mecánicos (09:25):** Limitadores físicos en la carcasa superior para evitar sobre-rotación.

---

### 5. Materiales de los Engranajes: Nylon vs. Metal (09:40 - 12:50, 20:40 - 23:40)
* **Engranajes de Nylon / Plástico (09:45):**
  * Ligeros y económicos, pero vulnerables al colapso por impacto o estrés.
  * *Error común / Riesgo (09:55 - 10:20):* Aterrizar un planeador en zonas rocosas con *flaps* desplegados o forzar violentamente la superficie con la mano rompe los dientes del engranaje de nylon (demostrado en directo a los 19:30 y 21:10).
  * *Procedimiento de reparación (20:50 - 23:40):* Desarmar la cubierta superior, retirar los piñones con dientes barridos, limpiar los residuos plásticos, alinear el nuevo conjunto de piñones con la muesca del potenciómetro y atornillar el conjunto.
* **Engranajes Metálicos (MG - Metal Gear) / Carbono (10:45 - 12:15):**
  * Recomendados para *flaps*, aeronaves de alta velocidad, grandes alerones o acrobáticos.
  * Soportan mayor estrés sin barrerse. Se identifican con la sigla **MG** en la caja y suelen incluir cabezales de salida y brazos de aluminio anodizado azul (12:10).

---

### 6. Cifras Concretas, Fórmulas y Lectura de Especificaciones (11:40 - 13:50)
* **Componente y Marca mostrada en empaque (12:00 - 12:35):** **Turnigy TGY-778MG** (MG Mini Wing Servo / Servo Digital).
* **Ficha técnica concreta mostrada en la caja (12:22 - 12:35):**
  * **Voltaje de operación:** 5.0 V / 6.0 V (algunos modelos aceptan desde 4.8 V hasta 10 V).
  * **Velocidad de operación:** 0.14 s / 60° (a 5.0 V) | 0.12 s / 60° (a 6.0 V).
  * **Torque:** 4.5 kg·cm (a 5.0 V) | 5.5 kg·cm (a 6.0 V).
  * **Peso:** 23 g.
* **Concepto técnico de Torque (12:35 - 13:10):** Representa la fuerza ejercida a una distancia del eje (ej. kg·cm). Determina cuánta carga aerodinámica o peso directo puede empujar el brazo del servo sobre la balanza/superficie de control.

---

### 7. Criterios de Dimensionamiento y Centro de Gravedad (CG) (13:10 - 15:00, 25:40 - 26:45)
* **Cálculo práctico de selección:**
  * **Avión pequeño/ligero:** Utilizar micro servos (5g–9g). Montar un servo pesado añade peso inútil que afecta el rendimiento de vuelo (13:25).
  * **Avión grande/rápido:** Requiere servos de mayor torque y engranaje metálico. Un servo pequeño en un alerón grande cederá ante la presión aerodinámica (*flutter* o bloqueo) (13:40).
  * **Avión acrobático:** Exige priorizar **velocidad de respuesta** y **precisión digital** (14:40).
* **Regla práctica para el Centro de Gravedad (CG) (25:40 - 26:45):**
  * Las extensiones de cable y servomotores ubicados en la cola añaden peso desfavorable en el empenaje.
  * Para evitar colocar contrapesos inútiles de plomo en el morro, se recomienda **ubicar los servos cerca del CG (centro del fuselaje)** y accionar la cola mediante **cuerdas/hilos (*pull-pull*)** o varillas delgadas ultraligeras.

---

### 8. Electrónica, Conexión, Cables y Señal PWM (15:20 - 18:50, 26:45 - 28:50)
* **Señal de Control PWM (Pulse-Width Modulation) (15:20 - 16:30):**
  * Ancho de pulso del estándar RC: **1000 µs (1 ms)** a **2000 µs (2 ms)**, correspondiendo a los límites de recorrido (1500 µs es el centro/neutro).
* **Probador de Servos (*Servo Tester*) (15:25 - 17:40):** Generador de onda PWM para probar servos sin conectar un receptor o emisora. Posee tres modos: Manual, Neutral/Centro y Barrido automático (*Sweep*).
* **Código de Colores en Cables y Conectores (26:45 - 28:50):**
  * **Estándar JR / Universal:**
    * **Negro / Marrón:** Tierra / Negativo (`-`).
    * **Rojo:** Alimentación Positiva (`+` VCC, 4.8V–6V).
    * **Blanco / Amarillo:** Señal PWM.
  * **Estándar Futaba:**
    * Cable: Marrón (GND), Rojo (+), Amarillo (Señal).
    * *Conector Futaba:* Incluye una muesca/pestaña plástica lateral guía (*polarizing key*) para impedir que se conecte con la polaridad invertida en receptores compatibles (27:30–28:00).
* **Extensiones de Servo (24:40 - 25:40):** Utilizadas para conectar servos alojados a larga distancia en las alas (ej. extensiones de 60 cm).

---

### 9. Seguridad y Errores Comunes Aclarados en el Video (09:10, 19:30, 23:25)
1. **No forzar manualmente el servo de forma rápida (09:10):** Mover el brazo con la mano a alta velocidad daña o rompe los dientes del tren de engranajes.
2. **Asegurar el brazo con el tornillo central (23:25 - 23:45):** Una vez instalado el brazo (*horn*) y centrado el servo, es obligatorio colocar y apretar el tornillo central metálico para evitar que el brazo se salga en pleno vuelo por vibraciones.

---

### ⚠️ Aclaración de contenido no incluido en el video
El video se enfoca **exclusivamente en servomotores y sus mandos mecánicos**. Por lo tanto, el video **NO enseña ni menciona**:
* Fórmulas aerodinámicas generales (sustentación, arrastre, perfiles alares).
* Parámetros de impresión 3D (densidad de relleno, espesores de pared, temperaturas para PLA/PETG/LW-PLA).
* Dimensionamiento de motores *brushless* (KV, Watts, corriente), reguladores ESC/BEC ni fórmulas de cálculo de capacidad/C-rating para baterías LiPo.
