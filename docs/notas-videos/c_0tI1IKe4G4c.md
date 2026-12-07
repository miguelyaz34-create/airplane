# Formulas, Tables, Calculations, and Design Rules for RC Aircraft

- Video: https://www.youtube.com/watch?v=0tI1IKe4G4c
- Resumen generado por Gemini (vio el video completo); puede contener errores.

A continuación se detallan todas las reglas, fórmulas, proporciones y conceptos expuestos en el vídeo para el diseño y cálculo de un avión de radiocontrol, especificando el fundamento físico de cada una, diferenciando lo que se ve en pantalla de lo que se escucha, e indicando qué elementos **no son abordados** por el vídeo.

---

### 1. Elementos NO mencionados en el vídeo
El vídeo **no menciona ni muestra reglas geométrico-dimensionales** para los siguientes parámetros solicitados en la consulta:
* **Longitud del fuselaje**
* **Brazo de cola**
* **Coeficiente o volumen de cola** (horizontal y vertical)
* **Tamaño/superficie de estabilizadores horizontal y vertical**
* **Superficies de control en porcentaje (%) de la cuerda**
* **Ángulo de diedro**
* **Ángulo de incidencia del ala**
* **Posición exacta del ala y ubicación del Centro de Gravedad (CG)**
* **Posición del motor, empuje lateral (*side thrust*) y empuje descendente (*down thrust*)**

---

### 2. Reglas, fórmulas, cifras y física presentadas en el vídeo

#### A. Carga Alar y Carga Alar Cúbica (WCL)
* **Fórmula de Carga Alar**: 
  $$\text{Carga Alar} = \frac{\text{Masa (kg)}}{\text{Superficie alar (m²)}}$$ [00:30]
  * **Fundamento físico**: La fuerza de sustentación es proporcional al cuadrado de la velocidad [00:30]. Por ello, un avión rápido necesita poca superficie alar para sustentarse (carga alar alta), mientras que un avión lento necesita mucha superficie alar (carga alar baja) [00:35-00:45].
* **Fórmula de Carga Alar Cúbica (WCL)**: 
  $$\text{WCL} = \frac{\text{Masa (kg)}}{\sqrt{(\text{Superficie alar (m²)})^3}}$$ [01:00]
  * Permite calcular la superficie alar óptima despejando:
    $$\text{Área alar (m²)} = \sqrt[3]{\left(\frac{\text{Masa (kg)}}{\text{WCL}}\right)^2}$$ [01:30]
* **Clasificación por WCL (Tabla en pantalla)** [01:10]:
  * **2 a 3**: Planeadores termales, velero térmico.
  * **3 a 5**: Planeadores con motor, biplanos o triplanos.
  * **5 a 7**: Aviones de entrenamiento y modelos de vuelo lento.
  * **7 a 10**: Vuelo acrobático deportivo, modelos de vuelo rápido.
  * **10 a 13**: Vuelo acrobático avanzado, réplicas de combate y modelos de alta velocidad.
  * **13 a 17**: Aviones bimotor, réplicas de combate, aviones de carreras.
  * **> 17**: Vuelo 3D sin limitaciones, aviones EDF Jet (ventilador tubular).

#### B. Geometría del Ala: Envergadura, Cuerda, Alargamiento y Perfil Alar
* **Alargamiento del ala ($\Lambda$ / Aspect Ratio)**:
  $$\Lambda = \frac{\text{Envergadura}}{\text{Cuerda media estándar}} = \frac{\text{Largo del ala}}{\text{Ancho del ala}}$$ [12:20]
  *(En pantalla se compara el planeador Schleicher ASH 31 con $\text{AR}=33.5$ y la avioneta Piper Cherokee con $\text{AR}=5.6$ [12:20]).*
  * **Fundamento físico**: La eficiencia aerodinámica ($L/D$) es proporcional a la raíz cuadrada del alargamiento [12:30-12:55]:
    $$\left(\frac{L}{D}\right)_{\text{máx}} = \frac{1}{2} \sqrt{\frac{\Lambda \cdot e \cdot \pi}{C_{D,0}}}$$
  * **Beneficios de un alto alargamiento**: Menor velocidad de pérdida, mayor tasa de ascenso, mayor duración de la batería o menor consumo de combustible [13:10-13:20]. *(En pantalla se muestra el planeador Eta con $\Lambda=51.33$ y $L/D=70$ [13:00]).*
* **Perfiles Alares (Airfoils)** [18:40-19:25]:
  * *(Se observa en pantalla un diagrama con varios perfiles)* [18:40]:
    * **Gran curvatura (Deep Camber)** en intradós y extradós: Para vuelo lento, ya que proporcionan la mayor capacidad/coeficiente de sustentación [18:45].
    * **Baja curvatura (Low Camber, Low Drag)**: Aviones rápidos / de carreras [18:40].
    * **Simétricos**: Aviones acrobáticos [18:40].
    * **Reflex (S-camber)**: Proporcionan estabilidad longitudinal [18:40].
  * **Fundamento físico (Imitación a las aves)**: Aviones comerciales despliegan flaps y slats al despegar/aterrizar para imitar el perfil curvado de un ave [19:00], logrando altos coeficientes de sustentación ($C_L \approx 2.8$) y reduciendo la velocidad de pérdida [19:10-19:25].

#### C. Velocidades Teóricas de Operación
* **Velocidad de Entrada en Pérdida ($V_{\text{pérdida}}$)**:
  $$V_{\text{pérdida}} = \sqrt{\frac{2 \cdot \text{Masa(kg)} \cdot 9.8}{\rho \cdot A \cdot C_L}} = \sqrt{\frac{19.6 \cdot \text{Carga alar (kg/m²)}}{\rho \cdot C_L}}$$ [10:40]
  * **Simplificación común ($C_L = 1$)**: $V_{\text{pérdida}} (\text{m/s}) = 4 \cdot \sqrt{\text{Carga alar (kg/m²)}}$ (o $14.5 \cdot \sqrt{\text{Carga alar}}$ en km/h) [11:20-11:35].
  * **Fundamento físico**: Es la velocidad mínima en la que la fuerza de sustentación iguala al peso del avión [10:05].
* **Velocidad de Aterrizaje ($V_{\text{aterrizaje}}$)**:
  $$V_{\text{aterrizaje}} = 1.3 \cdot V_{\text{pérdida}} \quad \text{o} \quad V_{\text{aterrizaje}} (\text{km/h}) = V_{\text{pérdida}} + 12 \text{ km/h}$$ [11:40-12:00]
  * **Fundamento físico**: Margen de seguridad del 30% sobre la velocidad de pérdida para evitar un desplome inadvertido antes de tocar tierra.
* **Velocidad de Despegue ($V_{\text{despegue}}$)**:
  $$V_{\text{despegue}} = 1.2 \cdot V_{\text{pérdida}}$$ [12:05-12:15]
* **Velocidad Máxima Teórica ($V_{\text{máx}}$)**:
  $$V_{\text{máx}} = \sqrt{\frac{2 \cdot \text{Empuje(kg)} \cdot 9.8}{\rho \cdot A \cdot C_D}}$$ [07:30]
  * **Pitch Speed (Velocidad de avance por hélice)**:
    $$V (\text{m/s}) = \frac{3}{4} \cdot \omega(\text{rpm}) \cdot \text{paso(pulgadas)} \cdot 0.0254 \cdot \frac{1}{60}$$ [08:40-09:40]
  * **Fundamento físico**: Se alcanza cuando la resistencia aerodinámica ($F_{\text{arrastre}} = \frac{1}{2} \rho v^2 A C_D$) iguala al empuje del motor [06:15-06:30]. Como la resistencia aumenta con el cuadrado de la velocidad, duplicar la velocidad cuadruplica la fuerza de arrastre [06:40-07:00]. El factor $\frac{3}{4}$ asume que la hélice cargada rinde al 75% de sus RPM en vacío [09:05].

#### D. Potencia, Peso y Relación Empuje/Peso
* **Potencia Eléctrica por Kilogramo** ($P_{\text{eléctrica}} / m$):
  $$P_{\text{eléctrica}} = I \cdot V$$ [01:40]
  * **Tabla de desempeño por W/kg** (vista en pantalla) [02:20]:
    * **110 a 150 W/kg**: Planeadores con motor, biplanos, aviones de EPP.
    * **150 a 200 W/kg**: Entrenadores y vuelo lento.
    * **200 a 240 W/kg**: Acrobáticos deportivos, modelos rápidos, réplicas.
    * **240 a 290 W/kg**: Acrobático avanzado, alta velocidad.
    * **290 a 330 W/kg**: Vuelo 3D con poca carga.
    * **330 a 440 W/kg**: Vuelo 3D sin limitaciones, EDF Jets.
* **Eficiencia Electromecánica Real**:
  $$P_{\text{mecánica}} = P_{\text{eléctrica}} \cdot \eta_{\text{motor}} \cdot \eta_{\text{hélice}}$$ [02:40]
  * **Fundamento físico**: La potencia eléctrica no se convierte 100% en potencia mecánica útil. Considerando eficiencias conservadoras del 60% ($\eta=0.6$) para el motor y 60% para la hélice, solo el **36%** de la potencia eléctrica de la batería se dispone como potencia mecánica [03:20-03:40].
* **Relación Empuje a Peso ($E/P$)**:
  $$\frac{E}{P} = \frac{\text{Empuje (kg)}}{\text{Masa (kg)}}$$ [05:20]
  * **Tabla en pantalla** [05:40]:
    * **0.3**: Planeadores con motor.
    * **0.3 a 1**: Entrenador.
    * **0.8 a 1.3**: Vuelo deportivo.
    * **1 a 1.8**: Vuelo acrobático.
    * **1.5 a 2.5**: Vuelo 3D.
  * **Fundamento físico**: Cuando $E/P > 1$, el avión tiene la facultad de ascender verticalmente [05:35].

#### E. Reglas de Hélices y Variador (ESC)
* **Elección de la Hélice**: Respetar la recomendada por el fabricante para evitar sobrecalentar el motor o la electrónica por exceso de consumo eléctrico [13:30-14:15].
* **Materiales de Hélices**:
  * **Plástico flexible**: Etiquetado explícitamente como "BASURA" en pantalla [14:50]. *Fundamento físico*: Consume parte de la energía disponible en deformarse elásticamente en lugar de generar empuje [14:50-15:20].
  * **Materiales recomendados**: Nylon mezclado con fibra de carbono, APC o fibra de carbono pura [14:55-15:00]. *(El locutor menciona que los manuales de aeronáutica dan 65-70% de eficiencia a las de madera y 70-75% a las de metal [15:05]).*
* **Límite de velocidad en la punta de la hélice**:
  $$V_{\text{punta}} (\text{m/s}) = \omega(\text{rpm}) \cdot \left(\frac{\pi}{30}\right) \cdot \text{radio (pulgadas)} \cdot 0.0254$$ [16:10]
  * **Fundamento físico**: La eficiencia cae drásticamente a velocidades próximas a Mach 0.62 ($\sim 213 \text{ m/s}$) por efectos de compresibilidad aerodinámica [15:30-15:45].
  * **Vórtices de punta**: Para reducir la pérdida de eficiencia por vórtices en las puntas a altas revoluciones, se recomienda usar **hélices recortadas en las puntas** [17:20-17:35].
* **Dimensionamiento del Variador (ESC)**:
  * El variador debe soportar la intensidad del motor **redondeada a la decena superior** (ej. para un motor de 34 A máximo, usar variador de 40 A) [17:40-17:50].
  * **Fundamento físico**: Debe dimensionarse siempre en base a la **intensidad máxima de pico** (no constante) para asegurar un margen de trabajo seguro que evite fallos electrónicos [18:10-18:40].

---

### 3. Recursos, documentos y referencias citados por el autor

Aunque el autor del vídeo no deja enlaces directos en la narración para descargar archivos externos, cita expresamente las siguientes fuentes de información técnica:
1. **Tabla de Límites de RPM Máximas del fabricante APC (ACP en el vídeo)** [16:45]: Muestra las revoluciones máximas permitidas según la tipología de hélice (*Glow Engine*, *Thin Electric*, *Multi-Rotor*, *Slow Flyer*, *Racing Propellers*) para prevenir fallos por fatiga del material [16:40-17:15].
2. **Manuales generales de Aeronáutica** [15:05]: Citados para comparar los porcentajes de eficiencia entre hélices de madera (65-70%) y metálicas (70-75%).
3. **Datos de Túnel de Viento de modelos reales** [07:10, 10:20]: Se muestran gráficos comparativos del coeficiente de arrastre ($C_D$) y sustentación ($C_L$) frente al ángulo de ataque extraídos de ensayos para aviones como la **Cessna 172** y el **BAC Lightning**.
