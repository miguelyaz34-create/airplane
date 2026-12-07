# RC airplane design and calculations. Power and thrust. Minimum power speed.

- Video: https://www.youtube.com/watch?v=WgCm0oo5LBQ
- Resumen generado por Gemini (vio el video completo); puede contener errores.

A continuación se presenta un análisis detallado del contenido del video, atendiendo a todas tus preguntas y aclarando lo que el video muestra y explica realmente.

---

### ⚠️ Aclaración importante sobre las reglas de diseño geométrico
El video **no incluye ni menciona las reglas geométricas de diseño** solicitadas en la premisa (tales como la longitud del fuselaje, el brazo de cola, el volumen de cola, las dimensiones o porcentajes de los estabilizadores horizontal/vertical, las superficies de control en % de cuerda, el ángulo de diedro, el ángulo de incidencia, la posición exacta del ala o del Centro de Gravedad [CG], la elección de perfil alar, ni la inclinación/ángulo del motor [empuje lateral/descendente]).

Tal como aclara el autor al inicio [00:00 - 00:11], este video se titula *"La potencia en el diseño mecánico de un avión de radiocontrol"* y se enfoca exclusivamente en **fórmulas de potencia, empuje, resistencia aerodinámica (arrastre), alargamiento alar, carga alar y velocidades de vuelo**.

---

### 1. Recurso / Video anterior recomendado por el autor
- **Lo que se escucha [00:00 - 00:11]:** El narrador explica que este video es una continuación o complemento de **"un vídeo publicado anteriormente en este canal sobre fórmulas y tablas para el diseño mecánico y electrónico de un avión de radiocontrol"**.
- **Lo que se ve [00:00 - 00:10]:** La diapositiva del título muestra: *"La potencia en el diseño mecánico de un avión de radiocontrol"*, creado por el canal *Física y Química Canal* (CC 2018).

---

### 2. Principios físicos y fórmulas de potencia y empuje

#### Potencia Eléctrica vs. Potencia Mecánica
- **Lo que se escucha [00:11 - 00:54]:** La potencia comercial informada por los fabricantes es potencia eléctrica ($P_{eléctrica} = I \cdot V$). Esta energía no se transforma al 100% en potencia mecánica útil para el avión: una parte se disipa en calor en el motor y otra parte se disipa en la hélice.
- **Lo que se ve [00:15 - 00:54]:** Diapositiva *"De potencia eléctrica a potencia mecánica"* con las fórmulas:
  $$P_{eléctrica} = I \cdot V$$
  $$P_{mecánica} = P_{eléctrica} \cdot \eta_{motor} \cdot \eta_{hélice}$$
  *(donde $\eta_{motor}$ y $\eta_{hélice}$ son los coeficientes de eficiencia del motor y de la hélice)*.

#### Fuerza de empuje estático
- **Lo que se escucha [00:54 - 01:09]:** El empuje estático depende de la potencia eléctrica, las eficiencias, el diámetro de la hélice y la densidad del aire. Físicamente, el empuje es proporcional a la potencia elevada al exponente $0{,}67$ ($P^{2/3}$).
- **Lo que se ve [00:55 - 01:09]:** Diapositiva *"Fuerza de empuje y potencia"*:
  $$F_{empuje} = \sqrt[3]{P_{eléctrica}^2 \cdot \eta_{hélice}^2 \cdot \eta_{motor}^2 \cdot \pi \cdot \frac{d_{hélice}^2}{2} \cdot \rho}$$
  $$F_{empuje} \propto P^{2/3} \quad \Rightarrow \quad F_{empuje} \propto P^{0{,}67}$$

#### Variaciones del empuje según el voltaje y hélice
- **Lo que se escucha y se ve [01:10 - 02:08]:**
  - Si se **duplica la potencia**, el empuje aumenta **1,6 veces** ($2^{0{,}67} = 1{,}6$) [01:10].
  - De **2S (7,4 V) a 3S (11,1 V)**: El empuje aumenta un **30%** ($1{,}3 \cdot F_{empuje}$) [01:21].
  - De **3S (11,1 V) a 4S (14,8 V)**: El empuje aumenta un **20%** ($1{,}2 \cdot F_{empuje}$) [01:30].
  - Al descargarse una batería **3S de 12,6 V a 9,0 V**: El empuje cae al **80%** del inicial ($0{,}8 \cdot F_{empuje}$) [01:40].
  - **Diámetro de hélice [02:05 - 02:08]:** El empuje también es proporcional al diámetro elevado a 0,67 ($F_{empuje} \propto d^{0{,}67}$).

---

### 3. Porqué físico del consumo de energía en vuelo

- **Lo que se escucha [02:09 - 02:35]:** La potencia es el producto escalar de la fuerza por la velocidad ($\vec{F} \cdot \vec{v} = F \cdot v \cdot \cos\alpha$). 
  - **Razón física:** Las fuerzas perpendiculares al desplazamiento ($\alpha = 90^\circ$, $\cos 90^\circ = 0$) **no realizan trabajo físico ni consumen potencia/energía**. 
  - La **sustentación** (hacia arriba) y el **peso** (hacia abajo) son perpendiculares al avance del avión, por lo que no consumen potencia del motor.
  - Toda la potencia consumida por el motor se destina exclusivamente a **vencer la fuerza de arrastre (resistencia aerodinámica)**.
- **Lo que se ve [02:25 - 02:35]:** Esquema de un avión con 4 vectores: Sustentación (No trabaja), Peso (No trabaja), Empuje (Adelante), Arrastre (Atrás - Sí trabaja).

---

### 4. Componentes del arrastre y física involucrada

- **Lo que se ve [02:36 - 03:19]:** Diapositiva *"Componentes de la fuerza de arrastre"*:
  $$F_{arrastre} = F_{arrastre\ inducido} + F_{arrastre\ parásito}$$
  $$F_{arrastre} = \frac{1}{2} \frac{m^2 \cdot g^2}{\rho \cdot A \cdot v^2} \left( \frac{1}{\Lambda \cdot \epsilon \cdot \pi} \right) + \frac{1}{2} \rho \cdot v^2 \cdot A \cdot C_{D,0}$$

#### Explicación física de cada componente:
1. **Arrastre Inducido ($F_{arrastre\ inducido} \propto 1/v^2$):**
   - **Lo que se escucha [03:10 - 03:55]:** Disminuye al aumentar la velocidad. Físicamente es la **componente horizontal de la fuerza de sustentación** [03:31]. Para generar una cantidad fija de sustentación que soporte el peso, a mayor velocidad se requiere un **menor ángulo de ataque** [03:40]. Al ser el arrastre inducido proporcional al seno del ángulo de ataque, disminuye conforme aumenta la velocidad [03:50].
   - **Lo que se ve [03:20 - 03:55]:** Diagrama de un perfil alar que muestra la deflexión del aire (*Induced Downwash Angle*), la inclinación del vector de sustentación efectiva ($L_{eff}$) y la componente de *Induced Drag*.
2. **Arrastre Parásito ($F_{arrastre\ parásito} \propto v^2$):**
   - **Lo que se escucha [03:58 - 04:05]:** Es la resistencia superficial y de forma del avión contra el aire, y aumenta de forma cuadrática con la velocidad.

---

### 5. Curva de potencia requerida y velocidades de vuelo

- **Lo que se ve [04:25 - 04:39]:** Diapositiva de *"Potencia requerida"* ($P_{requerida} = F_{arrastre} \cdot v$):
  $$P_{requerida} = \frac{1}{2} \frac{m^2 \cdot g^2}{\rho \cdot v \cdot A} \left( \frac{1}{\Lambda \cdot \epsilon \cdot \pi} \right) + \frac{1}{2} \rho \cdot v^3 \cdot A \cdot C_{D,0}$$
  *(Término inducido $\propto 1/v$, término parásito $\propto v^3$)*.

- **Velocidad de Potencia Mínima ($V_{potencia\ mínima}$) [04:40 - 05:40]:**
  - **Lo que se escucha:** Es el punto donde el avión consume la **menor cantidad de energía/potencia por unidad de tiempo** (máximo tiempo de vuelo o autonomía) [04:45 - 05:35]. 
  - **Mito desmentido [05:00 - 05:15]:** Es **falso** que para gastar menos energía se deba volar a la mínima velocidad posible (velocidad de pérdida / *stall*). La velocidad de potencia mínima es significativamente superior a la velocidad de entrada en pérdida.
  - **Fórmula en pantalla [05:20 - 05:40]:**
    $$V_{potencia\ mínima} = \sqrt[4]{ \frac{4}{3} (\text{Carga Alar} \cdot 9{,}8)^2 \frac{1}{\rho^2 \cdot C_{D,0}} \frac{1}{\Lambda \cdot \epsilon \cdot \pi} }$$

- **Velocidad de Máximo Alcance ($V_{máximo\ alcance}$) [05:40 - 06:05]:**
  - **Lo que se escucha:** Es la velocidad para recorrer la **mayor distancia posible** con la energía disponible. Corresponde al punto de máxima eficiencia aerodinámica ($L/D_{máx}$) o mínimo arrastre [05:45 - 06:00].

- **Relación de velocidades [06:05 - 06:24]:**
  - **Lo que se escucha y se ve:**
    $$V_{potencia\ mínima} = 0{,}76 \cdot V_{máximo\ alcance} \quad (76\%)$$
    $$V_{entrada\ en\ pérdida} < V_{potencia\ mínima} < V_{máximo\ alcance}$$

---

### 6. Parámetros de ala mencionados en el video

#### Alargamiento Alar ($\Lambda$ / Aspect Ratio)
- **Lo que se ve [06:25 - 06:29]:** Diapositiva *"Alargamiento del ala"*:
  $$\Lambda = \frac{\text{envergadura}}{\text{cuerda media}} = \frac{\text{largo del ala}}{\text{ancho del ala}}$$
  *(Compara un planeador Schleicher ASH 31 con $AR = 33{,}5$ vs. una Piper Cherokee con $AR = 5{,}6$)*.
- **Efecto físico [06:20 - 06:30]:** Un **alargamiento alto ($\Lambda$)** disminuye el arrastre inducido, lo que reduce tanto la velocidad de entrada en pérdida como la velocidad de potencia mínima.

#### Carga Alar
- **Lo que se ve [06:30 - 06:35]:** Diapositiva *"Carga alar"*:
  $$\text{Carga Alar} = \frac{\text{masa (kg)}}{\text{superficie alar (m}^2\text{)}}$$
- **Efecto físico [06:30 - 06:38]:** Una **carga alar alta** aumenta tanto la velocidad de entrada en pérdida como la velocidad de potencia mínima, haciendo que el avión requiera mayor velocidad constante para sustentarse.
