# RC Transmitters | Which is best to start with, which one to buy, and how do they work?

- Video: https://www.youtube.com/watch?v=Q4wC6hDtl8Y
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### 1. Aclaración preliminar (Lo que el video SÍ y NO incluye)

* **Lo que NO aborda el video:** El video no explica ni muestra fórmulas de física o aerodinámica (como coeficientes de sustentación $C_L$, arrastre $C_D$ o perfiles alares), ni materiales físicos de construcción (madera balsa, EPP, fibra de carbono), ni impresión 3D (PLA/PETG), ni cálculos de dimensión/empuje del motor/batería en relación con el peso del fuselaje.
* **Lo que SÍ enseña el video:** Está enfocado exclusivamente en los **sistemas de radiocontrol (emisoras/transmisores y receptores)**: cómo se configuran electrónicamente, asignación de canales, modos de palancas (sticks), curvas de respuesta, mezclas de superficies de control, marcas, precios, alcance de señal, telemetría y seguridad.

---

### 2. Conceptos de Radiocontrol y Sistema Failsafe

* **Rol de la Emisora y Receptor [00:40 - 01:10]:** La emisora (radio transmisor) es el "cerebro" donde reside toda la configuración y programación. El receptor únicamente ejecuta las órdenes recibidas.
* **Failsafe (Modo a prueba de fallos) [01:11 - 01:50]:** Es la única función programable dentro del receptor (en receptores compatibles). Define la posición fija que adoptarán los servos o el acelerador al perder la señal (por ejemplo, cortar el motor o meter alabeo suave) para no perder el modelo.
* **Advertencia de encendido (Throttle Warning) [31:50 - 32:30]:** *(Escuchado en el video)* La emisora emite una alarma de voz/sonora e impide la transmisión de señal si al encenderla detecta que la palanca de aceleración o algún switch de seguridad está fuera de su posición neutra o segura.

---

### 3. Asignación de Canales Básicos en Aviones RC

* **Concepto de Canal [02:30 - 03:05]:** Cada canal transmite el valor de una función o movimiento independiente del modelo.
* **Avión estándar de 4 canales [03:30 - 04:00]:** *(Se observa una animación 3D de un avión a partir de 03:28)*:
  * **Canal 1:** Alerones (*Ailerons*) *(visto en la animación en 03:34)*.
  * **Canal 2:** Elevador / Profundidad (*Elevator*) *(visto en 03:42)*.
  * **Canal 3:** Timón de dirección / Cola (*Rudder*) *(visto en 03:48)*.
  * **Canal 4:** Potencia / Gas / Motor (*Throttle*) *(visto en 03:52)*.
* **Canales adicionales (5, 6 o más) [04:50 - 05:00, 19:40 - 21:00]:** Se usan para activar *flaps*, cambiar modos de vuelo o mover cámaras/perillas auxiliares. *(Se observa en pantalla en 20:45 cómo la perilla giratoria VR controla el canal 5)*.

---

### 4. Modos de Palancas (Sticks) [10:30 - 13:00]

El video detalla la diferencia entre los 4 modos de vuelo disponibles:

1. **Modo 2 (El más utilizado y recomendado por el autor) [10:40 - 11:30]:**
   * *Stick Izquierdo:* Acelerador/Gas (eje vertical, libre sin resorte de retorno) y Timón de dirección (eje horizontal).
   * *Stick Derecho:* Elevador (eje vertical) y Alerones (eje horizontal). *(Se menciona que simula el bastón/joystick de un avión real)*.
2. **Modo 1 [11:30 - 12:00]:** Stick Izquierdo (Elevador y Timón); Stick Derecho (Acelerador y Alerones). Requiere modificar físicamente los resortes internos de los sticks.
3. **Modo 3 [12:05 - 12:15]:** Stick Izquierdo (Elevador y Alerones); Stick Derecho (Acelerador y Timón).
4. **Modo 4 [12:16 - 12:25]:** Stick Izquierdo (Acelerador y Alerones); Stick Derecho (Elevador y Timón).
5. **Formato Pistola [13:05 - 13:30]:** Emisoras específicas para autos o barcos con gatillo de acelerador y rueda de dirección.

---

### 5. Comparativa de Componentes, Marcas y Precios

*(Se observan físicamente en mesa dos emisoras durante el video a partir de 02:00)*:

* **FlySky FS-i6 (Gama económica / Principiantes) [02:10 - 03:20, 04:40 - 05:20, 07:15 - 07:30]:**
  * **Marca/Modelo:** FlySky FS-i6 *(vista a la izquierda)*.
  * **Especificaciones:** 6 canales en 2.4 GHz, pantalla LCD gráfica, ajuste por botones directos.
  * **Precio aproximado:** ~50 € (aprox. 60 USD).
  * **Alimentación [43:55 - 44:20]:** 4 baterías AA estándar. Duración estimada: 1 semana de uso continuo moderado.
* **FrSky Taranis X9D Plus (Gama intermedia/avanzada) [04:00, 07:10, 08:00 - 08:30, 32:00 - 38:50]:**
  * **Marca/Modelo:** FrSky Taranis X9D Plus *(vista a la derecha)*.
  * **Especificaciones:** 16 canales, sistema OpenTX, alertas por voz en altavoz [36:20], telemetría nativa, zócalo trasero para módulos JR externos [37:30], puerto mini-USB para programar en PC/simuladores [38:40].
  * **Precio aproximado:** ~200 €.
  * **Alimentación [42:40 - 43:50]:** Baterías recargables dedicadas NiMH, LiPo o LiFe. Duración estimada: 2 a 3 semanas de uso diario.
* **Otras marcas mencionadas [04:10, 06:30, 09:50]:** Futaba, HiTec, JR (marcas tradicionales con sistemas costosos en el pasado).
* **Módulos de largo alcance (LRS) [38:00 - 40:40]:** DragonLink y TBS (Team BlackSheep), adaptables a la emisora FrSky Taranis para operar en frecuencias más bajas (ej. 900 MHz) con mayor potencia.

---

### 6. Configuración Técnica en la Emisora (Menús y Parámetros)

* **Memorias de modelos [14:10 - 15:30, 38:30]:** *(Se muestra en pantalla)* La FlySky FS-i6 permite almacenar hasta 20 aviones distintos sin reconfigurar receptores.
* **Inversión de canal (Reverse) [16:05 - 16:25]:** Invierte la dirección de giro del servo desde el menú si las superficies se mueven en sentido contrario.
* **Puntos finales (Endpoints / Travel Adjust) [16:25 - 16:50]:** Define el porcentaje límite del recorrido del servo para no forzar los varillajes mecánicos.
* **Trims y Subtrims [16:50 - 18:15, 21:00 - 21:30]:**
  * *Trims físicos:* Botones junto a los palancas para pequeñas correcciones de nivelación durante el vuelo.
  * *Subtrim:* Ajuste fino permanente desde el menú raíz antes de volar.
* **Ajuste del ESC (Acelerador) [18:15 - 18:30]:** El autor recomienda calibrar el rango del acelerador directamente en el ESC/software y no alterar excesivamente el trim del gas en la emisora.
* **Dual Rates (D/R) [22:00 - 22:40, 26:00 - 27:50]:** Limita el recorrido total del servo (ej. al 50%). Asignable a un switch (*FlyMode*) para alternating entre movimientos suaves en velocidad crucero y respuesta al 100% al despegar o aterrizar.
* **Curvas Exponenciales (EXPO) [22:50 - 25:50]:**
  * *(Se muestra en la pantalla de la emisora FlySky)*: Al aplicar valores exponenciales negativos (en la FlySky), la respuesta del servo se vuelve lenta y suave cerca del centro del stick, pero rápida cerca de los extremos.
  * **Utilidad:** Evita descontrolar el avión por movimientos bruscos o involuntarios de los dedos (error muy común en principiantes).
* **Mezclas de control (Mixers) [28:35 - 30:30]:**
  * *Mezcla Master-Slave:* Un canal principal controla parcialmente a otro.
  * *Mezcla Elevón (Elevons) [19:00 - 19:20, 29:45 - 30:10]:* Imprescindible para **alas volantes**. Combina las señales de alerones (Canal 1) y elevador (Canal 2) en los 2 únicos alerones traseros del ala.
  * *Mezcla Cola en V (V-Tail) [30:15 - 30:30]:* Combina elevador y timón en empenajes inclinados en V.
* **Switches lógicos y Telemetría [34:30 - 36:10]:** *(Demostrado en OpenTX en 35:00)* Programación condicional en la Taranis (ej. `Si el voltaje telemétrico de la batería < 13.0 V`, emitir la alerta de voz *"Warning 1"*).

---

### 7. Distancia de Vuelo, Antenas y Radiofrecuencia

* **Evolución tecnológica [05:30 - 06:15]:** Antiguos radios FM de frecuencia fija (35, 72, 75 MHz) requerían cristales intercambiables y antenas telescópicas muy largas. La tecnología actual de 2.4 GHz digital evita interferencias entre emisoras.
* **Alcance estimado en 2.4 GHz:**
  * FrSky Taranis X9D (antena integrada de 2.4 GHz): **~1.5 km** de alcance [39:10].
  * FlySky FS-i6: **~1.0 km** de alcance [41:30].
  * Vuelo visual en directo (LOS): **Máximo 600 metros** [39:45]; más allá de esa distancia, la silueta del avión se ve como un punto y se pierde la orientación visual.
  * Enlace de video FPV analógico básico: Pierde señal hacia los **300 metros** [41:50], desconectándose el video mucho antes que la señal de radio.
* **Módulos Long Range (LRS) en 900 MHz [40:00 - 41:00]:** Con módulos como DragonLink o TBS montados en el puerto posterior de la Taranis se pueden alcanzar **100 km o más**.
* **Interferencias [42:00 - 42:40]:** Routers Wi-Fi y redes urbanas en 2.4 GHz reducen el rango; se recomienda volar en campos abiertos.

---

### 8. Errores Comunes y Consejos Prácticos

1. **Mover los sticks bruscamente:** Tratar el radio como si fuera un videojuego hace perder el control [23:00 - 23:30]. Se debe suavizar la respuesta activando exponencial (*EXPO*).
2. **No configurar el Failsafe:** Volar sin un procedimiento de emergencia grabado en el receptor incrementa el riesgo de perder el avión por desconexión de señal [01:15 - 01:50].
3. **Encender la emisora con el acelerador arriba:** Puede activar el motor por accidente; de ahí la importancia del bloqueo e indicación de seguridad de la emisora [31:50 - 32:20].
4. **Volar demasiado lejos a simple vista:** Alejarse a más de 600 m sin sistema FPV imposibilita diferenciar si el avión asciende, desciende o viró [39:40 - 39:50].
