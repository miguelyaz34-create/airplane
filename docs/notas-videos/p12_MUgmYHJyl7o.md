# Power Distribution Boards (PDB)

- Video: https://www.youtube.com/watch?v=MUgmYHJyl7o
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### Aclaración sobre el contenido del video
El video titulado *«RC para principiantes: Tarjetas PDB»* (00:02) está centrado **exclusivamente en las Tarjetas de Distribución de Poder (PDB, por sus siglas en inglés)**, la regulación de voltaje, el cableado y las pruebas eléctricas para modelos RC (multirotores y aviones multimotor).

**Lo que NO enseña ni muestra el video:**
El video **no incluye** conceptos de aerodinámica (sustentación, resistencia, perfiles alares), física de vuelo, cálculo de centro de gravedad, técnicas de impresión 3D ni materiales para fabricación aditiva (PLA, PETG, LW-PLA), ni técnicas de pilotaje.

---

### 1. Conceptos y Función Técnica de una PDB
* **Diferencia entre monomotor y multimotor:** En un avión RC monomotor sencillo, la batería se conecta directamente al ESC (controlador electrónico de velocidad) que maneja un solo motor (00:15-00:35). Cuando el diseño requiere de 2 a 8 motores (drones o aviones multimotor), el cableado directo punto a punto resulta pesado, voluminoso y tedioso (00:40-02:05).
* **Función de la PDB (Power Distribution Board):** Es una placa de circuito impreso (PCB) compacta que toma la entrada principal de la batería y distribuye la energía hacia múltiples puertos/salidas de forma ordenada (00:50-01:20, 13:30-13:45).
* **Regulación de Voltaje (BEC / Buck Converters):** La batería entrega un voltaje nominal elevado (ej. 12V a 16.8V). Como el receptor RC y los servos suelen funcionar a **5 V máximos**, conectar el voltaje directo quemaría el receptor y los servos (02:30-02:40). Las PDBs modernas integran reguladores de voltaje descendentes (*step-down* / *buck converters*) para entregar salidas reguladas de 5 V y 12 V (01:20-01:35, 05:00-06:05).
* **Filtrado LC contra ruido electromagnético:** Las PDBs avanzadas incluyen filtros LC con condensadores integrados para suprimir el ruido electromagnético que generan los motores al girar, impidiendo que aparezcan interferencias o "rayas" en la señal de video FPV (08:50-09:05).

---

### 2. Modelos, Marcas y Especificaciones Concretas
* **PDB pasiva básica con módulo Buck externo:**
  * *Visto en video (02:45-03:10):* Una placa verde básica sin reguladores SMD integrados.
  * *Solución (02:10-03:00):* Se le añadió un módulo externo regulador *buck converter* soldado directamente para convertir el voltaje de entrada a 5 V para el receptor.
* **Matek Systems PDB-XT60:**
  * *Visto en pantalla (04:05):* Placa con serigrafía explícita **«Matek Systems PDB-XT60»**.
  * *Especificación de Batería (04:12, 06:25):* Soporta baterías LiPo de **3S a 4S** (no conectar superior a 4S).
  * *Conector directo (04:10-04:35):* Dispone de dos lengüetas de cobre masivas donde se suelda directamente el conector amarillo **XT60** hembra/macho sin usar cables intermedios.
  * *Salidas reguladas (05:00-05:55):* Salidas fijas reguladas de **5 V** y **12 V** (capaces de entregar hasta 3 A de corriente).
  * *Pad de sensor de voltaje (05:15-05:35):* Incluye pads pequeños GND y VCC (voltaje directo de batería) para llevar un cable de señal hacia la controladora de vuelo y medir la telemetría del estado de carga.
* **PDB Avanzada FPV con selector por soldadura:**
  * *Visto en pantalla (06:45-08:50):* Placa con serigrafía para hasta 6 ESCs (12 pads principales de potencia + y -) (06:45-07:05).
  * *Conexiones FPV/OSD (07:20-08:00):* Puntos dedicados para la Cámara (`FROM IN`), Transmisor de Video (`VTX`) y Telemetría OSD (`OSD`). Se distingue la señal (`S`), positivo (`+`) y tierra (`-`).
  * *Configuración por puentes de soldadura (08:05-08:45):* Dos pequeños pads adyacentes etiquetados como 5V / 12V. Al aplicar una gota de estaño entre ellos (*solder bridge*), se selecciona si se alimentará la cámara y el VTX a 5 V o a 12 V.
  * *Filtro (08:50-09:05):* Incluye un condensador electrolítico SMD de **35 V 47 µF** visible en placa.

---

### 3. Mediciones Técnicas Realizadas en el Video
En la demostración práctica con multímetro (09:10-11:10):
* **Voltaje de batería LiPo 4S de entrada:** Medido en **15.24 V** (10:19, 10:52).
* **Voltaje en la línea de salida de 5 V:** Medido en **4.93 V** (10:31).
* **Voltaje en la línea de salida de 12 V:** Medido en **12.36 V** (10:38).

---

### 4. Seguridad, Diagnóstico con Multímetro y Errores Comunes
* **Prueba de Continuidad antes de encender (11:15-12:08):**
  * *Procedimiento (escuchado y visto 11:20-11:45):* Configurar el multímetro en modo continuidad (icono de diodo/zumbador). Tocar con las puntas de prueba entre el pad Positivo (+) y el Negativo (-).
  * *Criterio de seguridad:* **Si pita, existe un cortocircuito.** Conectar la batería en este estado destruirá la placa, los componentes o incendiará la batería.
  * *Verificación de pistas (11:50-12:05):* Probar continuidad entre dos pads del mismo polo (+) para confirmar que la pista interna conduce correctamente.
* **Límite de Voltaje en Reguladores (06:25-06:40):**
  * *Error común:* Conectar una batería 5S o 6S en una PDB diseñada para 3S-4S destruye la electrónica reguladora por sobretensión.
* **Sobrevoltaje en Receptores y Servos (02:30-02:40):**
  * *Error común:* Entregar más de 5 V directos al receptor RC quema el circuito del receptor y los servos conectados.
* **Umbral de descarga de Batería LiPo (06:10-06:20):**
  * Si el voltaje total de una LiPo 4S cae por debajo de los **12 V** (3.0 V por celda), se debe haber aterrizado previamente para evitar arruinar la batería.

---

### 5. Montaje y Configuración en la Estructura (Stack)
* **Soldadura del conector XT60:** Colocar bastante soldadura en las pestañas principales del XT60 alineando correctamente la polaridad positiva `+` y negativa `-` señaladas en la serigrafía (04:20-04:35).
* **Apilado con Separadores de Nailon (*Nylon Standoffs*):**
  * *Visto/Escuchado (13:10-13:25):* La PDB se atornilla al chasis del drone/avión. Directamente encima de la PDB se instala la Tarjeta Controladora de Vuelo (*Flight Controller*) separada mediante postes/separadores de nailon para mantener un diseño vertical (*stack*) compacto y protegido.
* **Cable de Telemetría para Batería:** Se conecta un cable desde el pad `BAT` / `VCC` de la PDB hacia el sensor de voltaje de la controladora de vuelo (12:50-13:05) para enviar la lectura por radio-telemetría a la emisora del piloto.
