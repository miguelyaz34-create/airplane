# Baterías para componentes RC | Tipos, uso y administración,

- Video: https://www.youtube.com/watch?v=0BlnyIl7x4A
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### Aclaración previa sobre el contenido del video
El video **no trata ni enseña** sobre aerodinámica teórica, diseño estructural, impresión 3D, materiales de construcción de fuselajes ni técnicas de pilotaje. 

Toda la lección está centrada de manera exclusiva y técnica en **sistemas de alimentación eléctrica e integración electrónica para modelos radiocontrolados (aviones y multirotores)**: tipos de baterías, especificaciones eléctricas, física del peso en vuelo, fórmulas y cálculos de descarga, dimensionamiento para aeronaves, seguridad, mantenimiento y protocolos de carga equilibrada y en paralelo.

---

### 1. Tipos de baterías y químicas utilizadas en radiocontrol (RC)
* **LiPo (Polímero de Litio)** [00:30-00:50]: Es la tecnología principal utilizada para alimentar motores eléctricos sin escobillas (*brushless*). Destaca por su alta densidad energética y capacidad de descarga.
* **LiHV (Lithium High Voltage)** [01:50-02:10]: *(Se observa en pantalla una batería verde Turnigy SpecImp 4S 4000 mAh)*. Diseñada para cargarse a un voltaje por celda superior al estándar de las LiPo comunes, ofreciendo mayor energía en el mismo tamaño.
* **NiMH (Níquel-Metal Hidruro)** [01:10-01:40]: *(Se observa un paquete cilíndrico verde marca FrSky de 7.2 V)*. Construida con celdas en serie; se emplea para alimentar emisoras/radios RC (como la FrSky Taranis) [01:15].
* **LiPo 1S (1 celda)** [14:00-15:00]: Entrega 3.2 V a 4.2 V nominal/máximo. Ideal para aviones o cuadricópteros micro/ultraligeros.
* **LSD / NiCd (Receptor / Planeadores tradicional)** [15:10-17:20]: Paquetes de 4 celdas en serie que proporcionan ~4.8 V. Tradicionalmente usados en planeadores sin motor o aviones nitro para alimentar directamente el receptor y los servomotores sin necesidad de regulador BEC ni motor eléctrico.

---

### 2. Parámetros eléctricos, celdas y voltajes
* **Rango de voltaje por celda LiPo** [04:30-04:45]:
  * Voltaje máximo seguro: **4.20 V a 4.22 V**. Superarlo causa sobrecalentamiento, hinchazón o explosión [04:40].
  * Voltaje mínimo seguro: **3.0 V**. Descargar por debajo de 3.0 V destruye químicamente la celda de forma irreversible [04:35].
* **Configuración en serie (S)** [05:00-05:15]: Las celdas se conectan internamente en serie sumando sus voltajes nominales.
  * *1S*: ~3.7 V (4.2 V máx)
  * *3S*: ~11.1 V (12.6 V máx)
  * *4S*: ~14.8 V (16.8 V máx) [03:14]
* **Conectores** [00:50-01:00]:
  * *Puerto principal* (p. ej. conector XT60): Transmite la corriente de alta intensidad al variador de velocidad (ESC) o PDB.
  * *Puerto de balanceo* (JST-XH): Permite monitorear y balancear individualmente el voltaje de cada celda [05:15-05:25].

---

### 3. Tasa de descarga (C-Rating) y cálculos matemáticos de corriente
* **Concepto físico** [10:30-11:40]: *(En el minuto 11:00 se muestra una animación esquemática de electrones fluyendo por un cable)*. A mayor coeficiente $C$, la batería es capaz de entregar más corriente (amperios) en un menor intervalo de tiempo a motores de alto consumo.
* **Fórmula de corriente continua de descarga**:
  $$\text{Corriente Máxima (A)} = \text{Capacidad (Ah)} \times \text{Tasa de Descarga (C)}$$

* **Ejemplos concretos calculados en el video**:
  1. *Batería Turnigy 1000 mAh (1.0 Ah) a 40C* [12:20-12:50]:
     $$1.0\text{ Ah} \times 40\text{C} = 40\text{ A de descarga continua}$$
  2. *Batería Turnigy Graphene 1300 mAh (1.3 Ah) a 65C* [13:10-13:40]: *(En el minuto 13:20 aparece en pantalla el cálculo $1.3 \times 65 = 84.5$)*:
     $$1.3\text{ Ah} \times 65\text{C} = 84.5\text{ A de descarga máxima de pico/instante}$$

---

### 4. Dinámica de peso en vuelo: Eléctrico vs. Combustión
* **Efecto de "peso muerto" en aeronaves eléctricas** [08:15-09:00]: *(Se aprecia un gráfico animado de un avión)*. A diferencia de un avión a combustible que se vuelve más ligero a medida que quema gasolina (mejorando su eficiencia durante el vuelo), el avión eléctrico mantiene exactamente el mismo peso de batería desde el despegue hasta el aterrizaje. Esto limita la eficiencia y el rango operativo en trayectos largos.

---

### 5. Reglas prácticas de dimensionamiento y selección para aeronaves RC
* **Balance peso/capacidad para cuadricópteros y aviones** [06:40-07:50]:
  * *(El presentador muestra el montaje físico sobre un chasis de dron de carreras [05:40-06:00])*.
  * Usar una batería excesivamente grande de **2200 mAh 3S** [06:50] incrementa drásticamente el peso, obligando a los motores a trabajar a mayor régimen solo para sostener el vuelo. A pesar de tener más miliamperios, solo otorga ~1 minuto extra de vuelo a costa de perder agilidad y maniobrabilidad.
  * Baterías de **1300 mAh - 1400 mAh 3S/4S** [03:30, 06:20] ofrecen el punto óptimo entre peso, tiempo de vuelo y agilidad.
  * Baterías de **850 mAh 3S** [09:50-10:20] son livianas, permiten un vuelo muy ágil de ~3 minutos y compensan el peso extra de una cámara a bordo.
* **Peligro de sobredimensionar el voltaje (S)** [05:50-06:15]: Conectar una batería de 4S a un dron u ordenador de vuelo/ESC diseñado para 3S puede quemar los ESCs o motores sin escobillas si se aplica máxima potencia por más de 20 segundos.

---

### 6. Precauciones de seguridad y errores comunes
* **Riesgo químico e incendio** [17:50-18:40]: Perforar o sobrecargar una celda LiPo desencadena una reacción violenta con humo tóxico denso y llamas intensas.
* **Regla de oro durante la carga** [25:10-25:50]: **Nunca dejar baterías cargando sin supervisión personal**.

---

### 7. Configuración de cargadores y modos de carga
* **Equipos recomendados**:
  * Cargador profesional balanceador *HobbyKing C3* [19:00].
  * Cargador simple de pared *Turnigy B4* [25:55-26:30] *(se ven LEDs e interfaz básica)*.
  * Placa de carga en paralelo (*Parallel Charging Board*) [26:50-29:30].
* **Modos de programa en el cargador C3** [20:10-21:20]:
  1. **LiPo Balance Charge (Recomendado)** [20:55, 21:15]: Mide y equilibra automáticamente el voltaje celda por celda a través del conector JST-XH hasta alcanzar los 4.20 V por celda [24:45-25:05].
  2. **LiPo Storage (Almacenamiento)** [20:15-20:40]: Carga/descarga la batería hasta aproximadamente un 50% de capacidad (~3.85 V por celda) para evitar degradación o fatiga al guardarse por semanas o meses.
  3. **LiPo Discharge** [20:40-20:50]: Descarga las celdas de forma controlada hasta su voltaje mínimo seguro.
  4. **LiPo Charge (Carga Estándar)** [20:50-21:00]: Carga rápida por cable principal sin balancear celdas *(Desaconsejado por riesgo de desequilibrio)*.
* **Regla práctica de velocidad de carga (Regla 1C)** [22:40-23:50]:
  * Configurar siempre la intensidad a **1C** de la capacidad nominal (p. ej., para 1000 mAh seleccionar **1.0 A**; para 1300 mAh seleccionar **1.3 A**).
  * Cargar a corrientes superiores acelera el proceso pero reduce drásticamente la vida útil de las celdas.

---

### 8. Protocolo técnico para Carga en Paralelo
* **Equipamiento** [26:50-27:20]: *(Se observa en pantalla una tabla multiplaca conectada al cargador con conectores XT60 y puertos de balanceo múltiplos)*.
* **Reglas estrictas de seguridad e integración** [27:40-28:40]:
  1. Todas las baterías conectadas simultáneamente deben ser de la **misma cantidad de celdas (mismo S)** y **misma capacidad (mAh)**.
  2. El voltaje entre cada batería previa a la conexión no debe diferir en más de **0.1 V por celda** [28:05-28:20]. Conectar baterías con diferencias de 0.2 V o 0.3 V provocará un flujo destructivo de corriente entre ellas que dañará los paquetes o causará un incendio inmediatamente.
