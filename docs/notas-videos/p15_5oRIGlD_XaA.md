# How to set up a twin-engine RC plane step by step | For multi-engine RC planes

- Video: https://www.youtube.com/watch?v=5oRIGlD_XaA
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### 1. Aclaración importante sobre el alcance del video

* **Lo que NO enseña el video:** El video **no incluye** conceptos de aerodinámica (perfiles alares, sustentación, resistencia, centro de gravedad), fórmulas de física aeronáutica, técnicas de impresión 3D ni tipos de filamentos/materiales de construcción, cálculos de dimensionamiento mecánico de estructuras, ni técnicas de pilotaje en vuelo.
* **Lo que SÍ enseña el video:** Se enfoca de manera detallada y técnica en la **electrónica y la programación de emisoras de radiocontrol (RC) para controlar dos (o más) motores brushless simultáneamente mediante mezclas de canales (*mixes*)**, explicando las conexiones eléctricas, la alimentación de potencia, precauciones de seguridad para no dañar el receptor y la configuración paso a paso en las emisoras **FlySky FS-i6** y **FrSky Taranis X9D Plus (OpenTX)**.

---

### 2. Electrónica, Conexiones Eléctricas y Reglas de Seguridad

#### A. Regla fundamental de ESC por motor
* **Configuración obligatoria [00:48 - 01:00]:** *(Escuchado)* Se requiere un variador electrónico de velocidad (ESC, *Electronic Speed Controller*) independiente para cada motor brushless.
* **Error común a evitar [01:00 - 01:36]:** *(Escuchado)* No se deben conectar dos motores a un solo ESC. Aunque se intente usar un ESC de mayor amperaje como experimento, provocará errores de sincronización y fallos de funcionamiento [01:05 - 01:25].

#### B. Distribución de Potencia y Alimentación
* **Conexión a batería [01:40 - 01:50, 06:55 - 07:15]:** *(Visto y escuchado)* Ambos ESCs deben alimentarse desde la misma batería principal de LiPo. Para facilitar el cableado, el video utiliza una tarjeta de distribución de potencia (PDB, *Power Distribution Board*) verde con conector XT60 [06:45 - 07:10].

#### C. Seguridad Eléctrica con el Bec (5V) del Receptor (Peligro de Quemado)
* **Regla del cable rojo (5V) [07:20 - 07:50]:**
  * *(Escuchado y visto)* Si los ESCs cuentan con circuito BEC integrado (conector servo de 3 hilos: señal blanca/amarilla, positivo rojo y negativo negro), **NO se deben conectar dos cables rojos de 5V al receptor simultáneamente**.
  * **Solución práctica [07:30 - 07:50]:** Se utiliza el conector completo de 3 hilos de un solo ESC (o del BEC externo) para alimentar el receptor. En el segundo ESC, **se debe cortar o retirar el cable rojo (positivo)**.
  * **Consecuencia de no seguir la regla [07:35 - 07:45]:** *(Escuchado)* Introducir dos líneas de 5V distintas al receptor puede generar interferencias, errores o quemar la placa del receptor.
* **Uso de BEC / Regulador externo [07:50 - 08:20]:** *(Visto)* Si se usan ESCs tipo *OPTO* (sin BEC incorporado), se conecta un regulador/conversor de voltaje a 5V desde la PDB al receptor para suministrarle corriente [07:55 - 08:15].

---

### 3. Configuración Paso a Paso en Emisora FlySky FS-i6

#### A. Identificación de canales por defecto
* *(Escuchado y visto [02:00 - 03:00])* En el sistema FlySky, el canal principal del acelerador (*Throttle*) es el **Canal 3 (Ch3)** [02:09 - 02:35].
* Para accionar el segundo motor, se escoge un canal libre, como el **Canal 5 (Ch5)** [02:40 - 03:00].

#### B. Desactivación de controles auxiliares asignados
1. *(Visto [03:10 - 03:30, 06:05 - 06:25])* Entrar al menú principal -> `Functions` -> `Aux. channels`.
2. *(Visto y escuchado)* Por defecto, el `Channel 5` suele estar asignado a la perilla física `VrA`. Se debe cambiar la configuración a **`None`** para liberar el canal y evitar que el potenciómetro interfiera con la mezcla [06:10 - 06:25].
3. Mantener presionado el botón **CANCEL** para guardar los cambios [06:15 - 06:22].

#### C. Programación del Mix (Mezcla de Canales)
1. *(Visto [03:35 - 03:50])* Entrar a `Functions` -> `Mix` -> Seleccionar `Mix #1`.
2. Ajustar los siguientes valores *(Visto y escuchado [03:55 - 05:35])*:
   * **`Mix is`:** `On` (Activa la mezcla) [03:55 - 04:02].
   * **`Master`:** `Ch3` (Canal origen/maestro de aceleración) [04:05 - 04:15].
   * **`Slave`:** `Ch5` (Canal destino/esclavo del segundo motor) [04:18 - 04:35].
   * **`Pos. mix`:** `100%` (Copia el 100% del rango de aceleración positiva) [04:40 - 05:05].
   * **`Neg. mix`:** `100%` (Copia el 100% del rango negativo) [05:06 - 05:22].
   * **`Offset`:** `0%` (Sin desfase inicial) [05:23 - 05:32].
3. **Guardar configuración [05:35 - 05:42]:** *(Escuchado y visto)* Mantener presionado el botón **CANCEL** hasta retornar al menú previo. Si se presiona solo una vez sin mantenerlo presionado, los ajustes se perderán.

#### D. Comprobación y Prueba Física
* **Verificación en pantalla [05:45 - 06:35]:** *(Visto)* En el submenú `Display`, mover el stick izquierdo (acelerador). La barra gráfica de Ch3 y Ch5 debe moverse de forma perfectamente simultánea al 100%.
* **Conexión al receptor [08:25 - 08:45]:** *(Visto)* Conectar el ESC 1 en la posición `Ch3` del receptor (FS-iA6B), el ESC 2 en `Ch5` y la alimentación del BEC de 5V.
* **Prueba física de motores [08:50 - 09:34]:** *(Visto y escuchado)* Al conectar la batería y elevar el stick de aceleración, ambos motores giran exactamente a la misma velocidad y responden al unísono.

---

### 4. Configuración Paso a Paso en Emisora FrSky Taranis X9D Plus (OpenTX)

#### A. Asignación y Programación de Mezcla
1. *(Visto [09:35 - 10:00])* Encienda la emisora, presione el botón `MENU` y luego `PAGE` hasta llegar a la pantalla **`MIXER`**.
2. *(Visto y escuchado [10:05 - 10:20])* En OpenTX, el canal principal de aceleración suele ser el **CH1** (`Thr`).
3. Navegar hasta una línea libre, como **CH5** [10:00 - 10:15].
4. Mantener presionado `ENT` para editar la línea de mezcla y configurar *(Visto y escuchado [10:20 - 10:40])*:
   * **`Source`:** `Thr` (Acelerador).
   * **`Weight`:** `100%` (Ganancia del 100% por defecto).
5. *(Mención técnica avanzada [10:40 - 10:55])*: *(Escuchado)* El locutor indica que en OpenTX es posible agregar mezclas avanzadas adicionales en este menú (por ejemplo, combinar el acelerador con el timón de dirección `Rudder` para lograr empuje diferencial y virar el avión con los motores).

#### B. Prueba Física con Taranis
* **Monitor de canales [11:05 - 11:15]:** *(Visto)* Comprobar en pantalla que la salida gráfica de CH1 y CH5 responde de forma idéntica al stick de aceleración.
* **Prueba real de motores [11:20 - 11:45]:** *(Visto)* Conectar los ESCs a las salidas CH1 y CH5 del receptor FrSky (V8FR-II). Al accionar la palanca, ambos motores brushless aceleran sincronizadamente.
