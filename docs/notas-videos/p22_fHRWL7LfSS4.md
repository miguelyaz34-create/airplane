# RC glider repair, modification, and flight

- Video: https://www.youtube.com/watch?v=fHRWL7LfSS4
- Resumen generado por Gemini (vio el video completo); puede contener errores.

A continuación se presenta un resumen técnico y detallado de todo lo que enseña el video sobre el mantenimiento, calibración, física, electrónica y vuelo de un avión de radiocontrol (RC), organizado por áreas clave para el diseño, impresión 3D, ensamblaje y vuelo.

---

### 1. Modelo de Avión y Datos Generales
* **Modelo:** Planeador a escala **DG 505 Orion** (escuchado en 00:31; visto en taller y vuelo entre 00:02 y 00:44).
* **Envergadura alar:** 2.5 metros (escuchado en 00:31).
* **Estado previo:** Presentaba deterioro por múltiples aterrizajes/golpes, requiriendo reparación del soporte del motor y realineación del estabilizador horizontal (escuchado en 01:00-01:20).

---

### 2. Aerodinámica y Física de Vuelo

#### A. Definición de Cuerda Alar y Ángulo de Ataque
* **Cuerda del ala (Wing Chord):** Línea recta imaginaria trazada desde el centro del borde de ataque (*leading edge*) hasta el borde de fuga (*trailing edge*) (escuchado en 02:10-02:20; mostrado en plano esquemático azul en 02:10-02:18).
* **Procedimiento de Medición:** 
  1. Fijar el fuselaje rígidamente a la mesa de trabajo (escuchado en 01:31-01:40; visto en 01:26-01:41).
  2. Calibrar la superficie de trabajo a 0° (cero de referencia) usando un inclinómetro digital o la app móvil *"Angle meter"* (escuchado en 01:40-02:00; visto en 01:43-02:05).
  3. Ajustar el ángulo de ataque de las alas a 0° para tomarlo como referencia base (escuchado en 02:51-03:00; visto en 02:40-02:53).

#### B. Decalaje (*Decalage*) y Estabilidad Longitudinal
* **Concepto de Decalaje:** Es la diferencia angular entre el ángulo de ataque de las alas principales y el ángulo del estabilizador horizontal (escuchado en 03:40-03:50; diagramado visualmente en 03:48-04:02 en esquemas de *aerodynamic decalage* y *geometric decalage*).
* **Efecto en el Vuelo:**
  * Si el ángulo del estabilizador horizontal es excesivo (en el video se midió inicialmente en 6° o -6°, cuando lo máximo adecuado eran 3°), el avión tiende a **encabritarse / subir automáticamente** al aumentar la velocidad (escuchado en 01:10-01:20 y 03:10-03:20; mostrado en gráfico azul en 03:00-03:22).
  * **Aviones rápidos:** El decalaje recomendado suele ser cercano a **0°** (escuchado en 03:45-03:50).
  * **Aviones lentos / Planeadores:** Se permite un decalaje mayor (aprox. **2° como máximo**) para aumentar el ángulo de ataque relativo de las alas y generar mayor sustentación a bajas velocidades (escuchado en 03:25-04:00).
* **Corrección Práctica:** Lijar o añadir material en el asiento del estabilizador horizontal (visto usando un minitaladro/Dremel en 03:32-03:36) hasta ajustar el ángulo objetivo a aprox. 2° (escuchado en 03:25-03:40).

#### C. Verificación de Alabeo / Deformación de las Alas
* **Regla Práctica:** Tomar mediciones del ángulo de ataque en múltiples puntos a lo largo de ambas alas para detectar desalineaciones o torsión de la estructura (escuchado en 04:05-04:15; visto en 04:05-04:22).
* **Tolerancia:** Las variaciones en fracciones de grado son aceptables; discrepancias **mayores a 1°** indican un ala virada/deformada que requiere corrección (escuchado en 04:15-04:20).

---

### 3. Herramientas, Materiales e Impresión 3D

* **Medidor de Incidencia Impreso en 3D:** Se utiliza un soporte o medidor de ángulo de ataque diseñado e impreso en 3D que se desliza sobre un listón de madera para alinearse paralelamente a la cuerda alar (escuchado en 02:20-02:30; visto en 02:20-02:30). El autor indica que los archivos STL se descargan desde la descripción de su video (escuchado en 02:30).
* **Medición de Ángulos:** 
  * Inclinómetro digital de taller (visto en 01:43-01:47).
  * Aplicación gratuita para smartphone *"Angle meter"* (escuchado en 01:50; vista en pantalla en 01:48-02:08).
* **Materiales de Construcción y Reparación:** 
  * Madera contrachapada (*plywood*) trazada y cortada a mano para fabricar la nueva pared de fuego / base del motor en el morro (visto en 04:26-04:50).
  * Pegamento/epoxi para fijar la base del motor al fuselaje de fibra/plástico (visto en 04:56-05:00).
  * Herramientas de corte (segueta de mano, minitaladro rotativo Dremel, lijas) (visto en 03:32, 04:32-04:38).

---

### 4. Mecánica, Electrónica y Errores Comunes

#### A. Problema del "Doble Neutral" (*Double Neutral*)
* **Definición del Fenómeno:** Ocurre cuando se mueve la palanca (*stick*) del mando de radiocontrol y, al soltarla al centro, la superficie de control no regresa exactamente a la posición cero neutral, quedando desviada por al menos 1° (escuchado en 05:30-05:50; mostrado detalladamente en primer plano del elevador en 05:28-05:52).
* **Causa Identificada:** El varillaje flexible (*pushrod*) de plástico que controla el elevador es muy largo y no está pegado o fijado a lo largo de la pared interna del fuselaje, generando flexión y holgura en el movimiento (escuchado en 05:55-06:20; visto por el interior del fuselaje en 05:54-06:16).
* **Solución Técnica Recomendada:** Instalar el servo de elevador directamente en la parte posterior (cola) del avión para eliminar el varillaje largo (escuchado en 06:25).

#### B. Motorización y Conjunto Propulsor
* **Montaje del Motor:** Motor brushless montado en la pared de fuego de madera en la nariz del fuselaje con 4 tornillos (visto en 04:45-05:08).
* **Hélice:** Hélice plegable (*folding propeller*) con *spinner* cónico para planeadores, fijada al eje del motor (visto en 05:10-05:20).
* **Radioemisora:** Se observa en banco y en campo una emisora **FrSky Taranis X9D** (visto en 01:26, 02:35, 06:34).

---

### 5. Técnicas y Modalidades de Vuelo
* **Lanzamiento Manual:** Lanzamiento a mano desde pendiente (*slope soaring*) (visto en 00:30, 06:50-06:56).
* **Vuelo en Laderas y Playa:** Vuelo dinámico aprovechando corrientes ascendentes en laderas costeras y volando sobre playa/mar (visto en 00:02-00:28, 07:24-09:58).

---

### 6. Lo que NO Enseña ni Detalla el Video (Límites Explícitos)

Para fines de diseño y equipamiento desde cero, el video **no proporciona ni menciona**:
1. **Formulas Matemáticas:** No se muestra ninguna fórmula algebraica o aerodinámica escrita (como ecuaciones de sustentación $L$, velocidad de pérdida $V_{stall}$ o cálculo de centro de gravedad).
2. **Especificaciones de Electrónica Concretas:** No menciona el valor KV del motor brushless, la capacidad de corriente (Amperios) del ESC, el voltaje/número de celdas (S) o capacidad (mAh) de la batería LiPo, ni los gramos/torque de los servos.
3. **Cálculos de Dimensionamiento Eléctrico:** No hay cálculos de consumo de potencia (Watts), tiempo de vuelo en función de batería, ni empuje vs. peso (*thrust-to-weight ratio*).
4. **Marcas Recomendadas de Componentes:** Aparte de mostrar la radio Taranis y nombrar la app *"Angle meter"*, no recomienda marcas específicas de motores, ESC, servos o hélices.
