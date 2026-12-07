# Building a Fixed-Wing Drone with 3D Printing | Stallion (FLIGHTORY)

- Video: https://www.youtube.com/watch?v=wAYwlVW0USQ
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Aquí tienes una explicación detallada y estructurada de todo lo que muestra y explica el video sobre el diseño, impresión 3D y ensamblaje del avión RC **Stallion** (desarrollado por Flightory).

---

### 1. Software CAD y Flujo de Trabajo
* **Aclaración sobre el CAD (Lo que NO se muestra en el video):** El video **no enseña el proceso de modelado 3D paso a paso dentro de ningún software CAD** (como Fusion 360 o SolidWorks), ni muestra cómo se dibujaron los perfiles alares o los cortes internos (`00:00`-`01:10`). 
* **Flujo de trabajo mostrado:**
  * **Descarga de archivos:** Los archivos pre-diseñados (STL) y componentes modificables (en formato **STEP**, como la nariz) se obtienen desde la web oficial (`00:46`, `24:28`).
  * **Laminado (Slicing):** En la pantalla (`01:10`-`01:26`) se observa el uso del programa **Ultimaker Cura** para procesar los módulos antes de la impresión.
  * **Documentación:** Se incluye un manual de usuario ilustrado (`01:04`) con la lista completa de componentes.

---

### 2. Cifras y Datos Técnicos Mencionados
* **Dimensiones del avión:**
  * **Envergadura (Wingspan):** 1340 mm (algo más de 130 cm) (`00:32`, `00:46`).
  * **Longitud (Length):** 990 mm (algo menos de 1 m) (`00:32`, `00:46`).
* **Varillas / Tubos de carbono:**
  * **Tubo principal de cola (Tail boom):** Diámetro de **16 mm**, cortado a una longitud de **430 mm** (`11:15`).
  * **Tubos de refuerzo de cola en V:** 2 tubos de carbono de **4 mm** de diámetro (`09:40`, `10:17`).
  * **Varillas / Tubos principales del ala (Spars):** Tubo de carbono de **6 mm** (`13:21`, `19:46`).
* **Tornillería e Insertos Roscados:**
  * **Insertos térmicos (Heat-set inserts):** Insertos roscados M3 de **5 mm de diámetro externo** (`07:31`, `18:01`, `22:08`).
  * **Tornillos:** Tornillos M3 para fijar la nariz (`07:35`, `24:41`), tapas de servos (`21:49`) y soportes de motor (`22:20`).
  * **Varillas de mando (Pushrods):** Varillas roscadas **M2** con clevis metalicos (`22:45`).
  * **Guías de alineación del fuselaje:** Agujeros de **2 mm** utilizando trozos de filamento como pasadores (`02:35`).
* **Cámara FPV:** Alojamiento frontal compatible con cámaras estándar de **19 x 19 mm** o el gimbal **Caddx GM3** (`24:06`).
* **Requisitos e Impresora 3D:**
  * **Volumen mínimo de cama necesario:** 220 x 220 x 200 mm (`01:11`).
  * **Impresora utilizada:** **Elegoo Neptune 4 Max** (`01:34`), volumen masivo de 420 x 420 x 480 mm, velocidad máxima de 500 mm/s (`02:00`) y temperatura de boquilla de hasta 300 °C (`01:54`).
  * **Valores vistos en pantalla (`02:10`):** Boquilla a 246 °C, Cama a 60 °C, velocidad de 30 mm/s.
* **Cifras NO mencionadas en el video:** No se especifica el nombre exacto del perfil alar (p. ej., número NACA), la cuerda aerodinámica en mm, el espesor de pared exacto en mm, la posición exacta del Centro de Gravedad (CG) en mm (aunque el ajuste por batería se menciona en ArduPilot) ni el peso exacto final pesado en báscula (la web muestra rango general de 1100 a 3000 g).

---

### 3. Parámetros de Impresión y Materiales
* **Material Principal (LW-PLA):** Estructuras principales de fuselaje, alas y cola impresas en **LW-PLA** (PLA de bajo peso) para reducir la carga alar (`00:15`, `02:15`).
* **Componentes Rígidos (PLA / PETG / Carbon Fiber PLA):**
  * Soporte de cola en el fuselaje (`03:45`).
  * Refuerzos de unión ala-fuselaje (`05:25`).
  * Bandeja de la batería (Battery pad) (`05:55`).
  * Cierres de escotilla (`06:48`).
  * Refuerzo frontal de fuselaje (`07:50`).
  * Refuerzos en la raíz del ala (`14:50`).
  * Cubiertas de luces LED (PLA transparente) (`23:46`).
* **Modo de Impresión:** En Ultimaker Cura (`01:10`-`01:26`) se aprecia el laminado en paredes finas (thin-wall) con nervaduras internas de refuerzo integradas geométricamente.

---

### 4. División de Piezas para Impresión
* **Fuselaje:** Diseñado para dividirse en segmentos longitudinales e integrarse en camas estándar. Para simplificar, el fuselaje se divide opcionalmente en secciones izquierda y derecha (`01:25`, `02:28`). En impresoras grandes (como la Neptune 4 Max) se puede imprimir la sección entera en una sola pieza con soportes (`02:04`).
* **Alas y Cola:** Las alas se dividen en varios segmentos a lo largo de la envergadura (`13:25`). Los alerones y timones se pueden imprimir en una sola pieza o divididos en dos mitades (`15:15`).
* **Nariz:** Módulo independiente e intercambiable mediante 4 tornillos M3 (`07:35`, `24:41`).

---

### 5. Flujo de Trabajo y Método de Ensamblaje Paso a Paso

1. **Ensamblaje del Fuselaje (`02:28` - `08:00`):**
   * *Visto y Escuchado:* Se pegan las mitades izquierda/derecha usando cianocrilato denso (CA glue) y acelerador en spray (`02:40`). Se insertan trozos de filamento de 2 mm en las ranuras como pasadores de alineación (`02:35`).
   * *Pieza de soporte de cola:* Se pega en el segmento posterior una pieza de PLA/PETG con la base aplanada que contiene la rosca de fijación del tubo (`03:45`).
   * *Refuerzos e interiores:* Se pegan los refuerzos de PLA para la unión del ala (`05:25`), la bandeja de batería en la parte frontal (`05:55`) y las escotillas delantera y trasera (`06:46`) con sus cierres de PLA (`06:51`).
   * *Insertos M3:* Con un soldador caliente (`07:40`), se incrustan insertos roscados M3 de 5 mm en la parte frontal para sujetar la nariz (`07:31`). Se añade la placa frontal de refuerzo (`07:50`).
   * *Lijado:* Se realiza un lijado suave en las uniones de las piezas (`08:00`).

2. **Ensamblaje de la Cola en V (`08:11` - `11:10`):**
   * *Visto:* Se pegan las 3 secciones de la estructura central de la cola (`08:15`).
   * *Servos de cola:* Se pasan los cables de los servos usando una varilla fina con gancho (`08:40`), se aplica una gota de silicona caliente (opcional) (`08:52`) y se atornillan.
   * *Estabilizadores:* Se inserta el primer tubo de carbono de 4 mm (`09:40`), se deslizan los paneles y se pegan. Luego se inserta el segundo tubo de 4 mm (`10:17`) y finalmente las puntas de la cola en V (`10:30`).

3. **Preparación del Tubo de Cola (Tail Boom) (`11:14` - `13:15`):**
   * *Audio/Video:* Se corta un tubo de 16 mm a 430 mm (`11:15`). Se pegan los soportes de extremo y el mando central. Como tienen la base plana, se apoyan sobre una mesa plana para asegurar una alineación perfecta (`11:30`). Se recomienda epoxi en lugar de CA por su tiempo de curado más lento (`11:40`).
   * *Corte de cables:* Con una herramienta rotativa (Dremel) se hace un rebaje en el tubo para la salida de los cables de los servos (`12:00`).

4. **Ensamblaje de Alas y Superficies de Control (`13:21` - `20:20`):**
   * *Varilla principal:* Se inserta la varilla de carbono de 6 mm cruzando los segmentos del ala y pegándolos (`13:21`). Se pega el refuerzo de la raíz del ala (`14:50`).
   * *Pintura:* Se aplica una capa de imprimación gris (primer) en aerosol sobre todas las partes para emparejar la superficie (`15:58`).
   * *Bisagras:* Se instalan bisagras de poliéster flexible ("Finca") en las ranuras pre-diseñadas fijándolas con CA (`16:10`).
   * *Insertos M3 en alas:* Se derriten insertos roscados en los puntos de montaje de los servos del ala (`18:01`).
   * *Sistema de Bloqueo Rápido (Snap-Fit Lock):* Utiliza muelles de torsión extraídos de pinzas para el pelo (`18:35`). Se pegan los mecanismos en las raíces de las alas, permitiendo encajar y desencajar las alas al fuselaje con un solo clic (`20:14`).

5. **Instalación Mecánica Final y Luces (`20:28` - `25:00`):**
   * Se fija la cola al fuselaje mediante la guía y el pomo roscado (`20:38`).
   * Se pegan los cuernos de mando (control horns) (`20:50`).
   * Se instalan los servos de alerones en sus tapas y se cierran con tornillos M3 (`21:11`, `21:49`).
   * Se montan los motores gemelos **T-Motor F60** en sus soportes con tornillos M3 (`22:04`).
   * Se ajustan las varillas de mando M2 (con codo en Z en el servo y clevis metálico en el cuerno) (`22:45`).
   * Se instalan tiras LED 2812 en las puntas de las alas cubiertas con tapas de PLA transparente (`23:36`).
   * Se atornilla la nariz elegida (con sistema FPV Walksnail) usando 4 tornillos M3 (`24:15`, `24:41`).

---

### 6. Electrónica Utilizada
* **Motores:** 2x T-Motor F60 (configuración bimotor) (`22:04`).
* **Hélices:** Hélices bipala fijadas a los motores (`00:04`, `25:30`).
* **Servos:** Servos micro (Emax micro servos visibles en `09:05`).
* **Controladora de Vuelo (FC):** SpeedyBee F405 WING (`25:05`).
* **Módulo GPS:** Matek M10Q (`25:07`).
* **Receptor RC:** Sistema ExpressLRS (ELRS) (Matek ELRS en el configurador `25:20`).
* **Sistema FPV:** Walksnail HD FPV (cámara 19x19 mm / VTX) o gimbal Caddx GM3 (`24:15`).
* **Luces:** LEDs direccionables WS2812 / 2812 en los extremos alares (`23:36`).
* **Firmware:** ArduPilot (se ofrecen archivos de parámetros pre-configurados para SpeedyBee F405 WING en su Discord) (`25:25`, `25:50`).

---

### 7. Resultados del Vuelo y Consejos / Errores a Evitar
* **Pruebas de Vuelo:** Se muestran tomas del Stallion en vuelo plano como avión de ala fija (`00:38`, `26:20`), así como la versión de conversión a **VTOL tricóptero** despegando verticalmente y haciendo transición (`00:42`, `26:23`).
* **Consejos y Lecciones Importantes:**
  1. *Alineación de la cola:* Al pegar los soportes al tubo de carbono de 16 mm, apoyarlos siempre sobre una superficie plana para no revirar la cola (`11:30`).
  2. *Uso de pegamento lento (Epoxi):* Al unir el tubo de cola a la cola o al fuselaje, el pegamento rápido CA puede fraguar antes de haber pasado todos los cables. Es preferible usar resina epoxi (`11:40`, `13:00`).
  3. *Seguridad al cortar carbono:* Usar mascarilla de protección obligatoria al cortar o desbastar tubos de fibra de carbono para no inhalar el polvo nocivo (`12:00`).
  4. *Orden de tubos en la cola en V:* Dado que los tubos internos de 4 mm no son paralelos entre sí, deben insertarse en un orden estricto uno detrás de otro (`10:17`).
  5. *Curado de bisagras:* Mover continuamente la superficie de control (alerón/timón) mientras seca el cianocrilato para evitar que el pegamento bloquee la articulación (`16:37`).
  6. *Insertos roscados:* Aplicar calor suave con el soldador de estaño para incrustar los insertos de latón sin deformar la pared de plástico adyacente (`07:40`).
