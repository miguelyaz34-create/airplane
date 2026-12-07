# Brushless Motors | RC for Beginners

- Video: https://www.youtube.com/watch?v=KFbSPnJ7CXc
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este resumen técnico detalla todos los conceptos, mediciones, cifras, reglas de diseño y recomendaciones explicadas en el video.

---

### 1. Alcance y aclaración previa sobre el contenido
* **Observación sobre la temática:** Aunque la serie se titula *«RC para Principiantes»*, este episodio en particular está enfocado de manera casi exclusiva en **motores eléctricos *brushless* (sin escobillas)** [00:02-00:10].
* **Aspectos no cubiertos en el video:** El video **no incluye** fórmulas de aerodinámica pura (como cálculo de sustentación o coeficiente de arrastre), parámetros específicos de impresión 3D (densidades de relleno, filamentos) ni técnicas de pilotaje en vuelo. Si vas a diseñar o imprimir en 3D un avión RC, este video aporta los fundamentos clave para la **selección, dimensionamiento y cableado del sistema de propulsión**.

---

### 2. Física y electrónica de los motores *brushless*

#### Comparación: *Brushed* (con escobillas) vs. *Brushless* (sin escobillas)
* **Motores *Brushed* (con escobillas):** 
  * *Oído:* Usan contactos físicos de carbón (escobillas) que frotan contra el colector para conmutar la polaridad mecánicamente [01:00-01:40]. Tienen un desgaste rápido y requieren mantenimiento frecuente.
* **Motores *Brushless*:** 
  * *Vista:* Constan de un estator fijo con bobinas de cobre y un rotor/campana móvil con imanes permanentes alternados Norte/Sur [01:40-02:10, 07:50-08:30].
  * *Oído:* No requieren mantenimiento continuo de piezas de fricción (solo cambio eventual de rodamientos/cojinetes) [00:40-00:55].

#### Experimento práctico del electroimán (Física de funcionamiento)
* **Demostración:** 
  * *Vista:* El autor muestra un tornillo metálico envuelto en hilo de cobre barnizado aislado, conectado a una batería LiPo [02:54-03:50]. Textos en pantalla aclaran que el hilo de cobre debe tener recubrimiento aislante para forzar el flujo de corriente por las espiras [03:50]. Al aplicar corriente brevemente, atrae una tuerca de hierro [06:20-06:50].
* **Seguridad y física eléctrica:** 
  * *Oído:* Conectar una bobina directa a la batería genera un cortocircuito y sobrecalentamiento extremo en cables y batería [05:50-06:05]. En un motor RC real, el controlador alterna la corriente en pulsos ultrarrápidos (miles de veces por segundo) para no quemar los componentes y disipar temperatura [06:10-06:20].

#### Control trifásico y función del ESC (*Electronic Speed Controller*)
* **Mecanismo de conmutación:**
  * *Vista:* Esquema animado superpuesto que muestra la activación secuencial de polos [02:12-02:30, 09:20].
  * *Oído:* Los motores *brushless* poseen **3 cables/fases** [02:25-02:45]. En cada instante, el ESC energiza **2 cables** (positivo y negativo) para atraer/repeler los imanes del rotor [08:50-09:30]. 
  * **Uso del 3.ᵉʳ cable (fuerza electromotriz de retorno / *back-EMF*):** El cable neutro que no está energizado actúa temporalmente como sensor de variación magnética; el ESC lee la tensión inducida para saber la posición exacta del rotor y conmutar la polaridad en el milisegundo preciso [09:30-10:30].

---

### 3. Nomenclatura, cifras concretas y mediciones de dimensionamiento

#### Lectura de códigos de motor (ej. 3530, 1806, 2205)
* **Formato estándar:** Cuatro dígitos donde los primeros 2 corresponden al **diámetro** y los 2 siguientes a la **altura** (en milímetros) [12:20-12:40].
* **Diferencia entre fabricantes (medida externa vs. estator):**
  * *Vista:* El presentador mide con calibrador digital (*pie de rey*) varios motores [13:00-16:30].
  * *Turnigy D3530/14:* Mide 35 mm de diámetro externo y 30 mm de altura total (base a extremo del eje) [12:50-13:40].
  * *Estándar moderno (ej. 1806 y 2205):* Fabricantes actuales miden las dimensiones **del estator interno** y no de la campana exterior [15:00-16:30].
    * Motor 1806: Estator de ~18 mm de diámetro por 6 mm de alto [15:20-16:05].
    * Motor 2205: Estator de ~22 mm de diámetro por 5 mm de alto [16:15-16:35].

#### Nomenclatura de polos magnéticos (ej. 12N14P)
* *Vista/Oído:* Se explica la especificación `12N14P`: **12N** = 12 núcleos/brazos (*nuclei*) en el estator; **14P** = 14 polos magnéticos/imanes (*poles*) en la campana [21:30-21:50].

#### Definición de la constante KV (RPM / Voltio)
* **Fórmula / Concepto:** $KV = \frac{\text{RPM}}{\text{Voltio}}$ alcanzadas **sin carga** (sin hélice instalada) [13:40-14:40].
* **Ejemplo práctico en el video:**
  * Motor de **1100 KV**: A 1 V gira a ~1100 RPM; a 2 V alcanza ~2200 RPM, y así sucesivamente [14:00-14:30].

---

### 4. Reglas prácticas para la selección de motor, hélice y tipo de avión

#### Relación KV vs. Torque y Tamaño de Hélice
* **Bajo KV (ej. 1100 KV):** 
  * *Oído/Vista:* Menor velocidad angular por voltio, pero **mucho mayor torque** [17:20-18:10]. Permite mover hélices grandes (de 10 pulgadas o más) [18:40-18:50]. Ideal para aviones de entrenamiento, escala, motoplaneadores o plataformas de largo vuelo.
* **Alto KV (ej. 2300 KV - 2600 KV):** 
  * *Oído/Vista:* Alta velocidad angular con menor torque [16:40-17:10, 18:15-18:35]. Diseñado para hélices pequeñas: máximo **6 pulgadas** (2 palas) o **5 pulgadas** (3 a 4 palas) [18:20-18:40]. Utilizado en drones de carreras o aviones muy veloces (*pushers* / alas de combate).

#### Errores comunes al elegir la hélice
* **Sobredimensionar la hélice (hélice demasiado grande):** Sobrecarga el motor al exigirle un torque para el que no fue diseñado, elevando drásticamente el amperaje consumido y **quemando el motor o el ESC** [18:15-18:25, 24:00-24:30].
* **Subdimensionar la hélice (hélice demasiado pequeña):** Consume poco amperaje y protege la batería, pero pierde empuje y **no aprovecha la potencia del motor** [24:30-24:50].

#### Montaje físico en la estructura (Avión vs. Dron)
* **Outrunner estándar:** Montaje exterior donde la campana rota expuesta en el frontal [19:00-19:20].
* **Motor para planeadores/fuselajes cerrados:** Se atornilla por dentro de la mampara (*firewall*) sobresaliendo únicamente el eje para sostener el salva-hélices o cono, rotando la carcasa dentro del fuselaje [18:50-19:40].

---

### 5. Dirección de rosca (CW / CCW) y recomendaciones de componentes/marcas

#### Rosca de ajuste CW (*Clockwise*) vs. CCW (*Counter-Clockwise*)
* *Vista:* Muestra un motor EMAX grabado con marcas de dirección y flechas de giro [22:00-23:10].
* *Oído:* CW indica apretar a favor de las agujas del reloj; CCW en contra [22:50-23:10]. 
* **Regla de seguridad:** El sentido de la rosca debe oponerse al sentido de rotación del motor para que la inercia aprete continuamente la tuerca. Si giran en el mismo sentido, la tuerca se desenrosca en vuelo y la hélice sale disparada [22:15-22:55].

#### Marcas y modelos mostrados en el video
1. **Turnigy Aerodrive D3530/14 1100KV:** Gran tamaño, recomendado para planeadores y aviones de escala media [12:00, 18:55].
2. **EMAX RS2205 (2300KV / 2600KV) "Red Bottom":** 
   * *Vista:* Presentación en caja rígida con accesorios y herramienta Allen [20:30-21:10].
   * *Oído:* Recomendado por el autor para construcciones de alto rendimiento / drones [20:30-20:45].
3. **Racerstar BR2205:** Motor económico para drones y alas voladoras pequeñas [16:40].

---

### 6. Tablas de rendimiento, selección de ESC y cálculo de eficiencia

#### Interpretación de hojas de datos (*datasheets*)
* *Vista:* Superposición gráfica de una tabla de rendimiento [23:50-24:10, 24:50-25:10, 26:40].
* **Columnas evaluadas:** Voltaje (V / celdas LiPo 3S vs 4S), Tamaño de hélice (ej. HQ4045 BN), Consumo de corriente (A), Empuje (*Thrust* en gramos), Potencia (W), Eficiencia (g/W) y RPM.

#### Regla de dimensionamiento seguro del ESC
* **Criterio de selección:** El ESC siempre debe tener un amperaje nominal **mayor** que el consumo máximo de corriente registrado por el motor en la tabla [25:10-26:00].
* **Ejemplo práctico:**
  * Si el motor consume un pico máximo de **25 A**, instala un ESC de al menos **30 A** [25:15-25:30].
  * Si el motor consume **30 A**, usa un ESC superior a **30 A** [25:25-25:35].
  * *Riesgo:* Usar un ESC dimensionado exactamente al límite del motor terminará por sobrecalentar y quemar el ESC con el uso prolongado [25:40-26:00].

#### Indicador de eficiencia ($g/W$)
* **Fórmula:** $\text{Eficiencia} = \frac{\text{Empuje (gramos)}}{\text{Potencia (Watts)}}$ [26:30-26:50].
* **Regla práctica:** Cuanto mayor sea la cifra de $g/W$, más eficiente es la combinación motor-hélice-batería y mayor será el tiempo de vuelo [26:25-26:45].
* Las configuraciones con baterías de **3 celdas (3S)** suelen dar una relación $g/W$ más eficiente para mayor autonomía en comparación con baterías **4S**, que priorizan potencia sobre eficiencia [26:15-26:30].

---

### 7. Construcción, reparación y rebobinado manual de motores
* **Rebobinado artesanal:**
  * *Vista/Oído:* El autor enseña dos motores reparados por él mismo bobinando el estator a mano [10:40-11:20].
  * *Recomendación técnica:* Es fácil rebobinar motores grandes [19:50-20:00]. En motores pequeños, desarmar y extraer el estator requiere aplicar calor previamente y utilizar extractores mecánicos especiales; de lo contrario, se dañan las piezas [20:05-20:30].
  * *Error común:* Utilizar un alambre de cobre demasiado grueso impide realizar las espiras apretadas y correctas en las ranuras del estator [10:40-10:50].
