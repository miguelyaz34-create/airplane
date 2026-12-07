# How to set the center of gravity of an RC airplane. Longitudinal static stability. Neutral point.

- Video: https://www.youtube.com/watch?v=Ha-ExwhufWo
- Resumen generado por Gemini (vio el video completo); puede contener errores.

A continuación se presenta la explicación detallada de lo expuesto en el video, distinguiendo entre lo que se **escucha** (audio) y lo que se **observa en pantalla** (imágenes/texto), con sus respectivas marcas de tiempo y justificaciones físicas.

---

### 1. Aclaración inicial sobre los parámetros no incluidos en el video
El video **no proporciona reglas, datos ni cifras** sobre los siguientes aspectos solicitados:
* **Envergadura, superficie alar total, carga alar, peso total y perfil alar específico:** No se dan valores ni fórmulas directas para calcularlos (solo se muestra la variable de alargamiento $\Lambda$ en la fórmula de eficiencia aerodinámica en pantalla [10:10]).
* **Porcentaje de superficie de control respecto a la cuerda:** No se menciona.
* **Diedro:** No se trata en el video.
* **Empuje lateral (*side thrust*):** No se menciona (solo se aborda el empuje vertical / *downthrust*).

El contenido del video se centra principalmente en la **posición del Centro de Gravedad (CG)**, la **estabilidad estática longitudinal**, el **Punto Neutro**, la **línea de empuje del motor** y la **estabilidad ante viento lateral**.

---

### 2. Reglas de diseño geométrico, fórmulas, cifras y física asociada

#### A. Posición del Centro de Gravedad (CG) Longitudinal
* **Lo que se ve [00:10, 08:50]:** Se ilustra un perfil alar indicando la regla empírica clásica que sitúa el CG entre el **1/4 (25%) y el 1/3 (33%)** de la cuerda desde el borde de ataque.
* **Lo que se escucha [00:00 - 00:20, 08:50 - 09:05]:** El autor aclara que esa regla habitual es solo una aproximación simple y no es universalmente válida.
* **Explicación física [00:21 - 01:50]:**
  * El **CG** es el punto donde el momento resultante del peso de todas las partes del avión es cero [00:40].
  * La fuerza de sustentación se aplica en el **Centro de Presiones (CP)**, el cual se desplaza según el ángulo de ataque [01:10].
  * Por diseño, el CG se ubica por **delante del CP** [01:20]. Esto hace que la sustentación del ala genere un momento de cabeceo hacia abajo (signo negativo / picado) [01:25].
  * Para mantener un vuelo recto y nivelado, el estabilizador horizontal (la cola) debe ejercer una fuerza hacia abajo que genere un momento estabilizador positivo de igual magnitud (cabeceo hacia arriba) para lograr el equilibrio de momentos ($\sum M = 0$) [01:30 - 01:50].

#### B. Ángulo de incidencia y decalaje de la cola
* **Lo que se escucha y se ve [01:50 - 02:15]:** Hay dos formas físicas de lograr el momento estabilizador en la cola:
  1. **Decalaje geométrico/aerodinámico [01:55]:** Inclinando el estabilizador horizontal unos grados hacia abajo con respecto a la línea de la cuerda del ala principal.
  2. **Trimado del timón de profundidad [02:05]:** Mantener el estabilizador sin inclinación y deflectar ligeramente el timón de profundidad hacia arriba para generar la sustentación descendente necesaria.

#### C. Estabilidad Estática Longitudinal y Punto Neutro ($PN$)
* **Lo que se escucha [02:15 - 03:30]:**
  * **Estable:** Si ante una perturbación que altera el ángulo de ataque, al soltar el mando el avión vuelve por sí solo a la posición horizontal [02:20].
  * **Inestable:** Si ante una perturbación, la tendencia natural del avión es acentuar la desviación [02:55].
* **Lo que se ve y se escucha sobre el Punto Neutro [05:00 - 07:15]:**
  * **Regla fundamental:** El avión es **longitudinalmente estable si el CG está POR DELANTE del Punto Neutro ($PN$)** [05:00]. Si el CG está por detrás del $PN$, el avión es inestable [05:05].
  * **Definición de Punto Neutro:** Es el punto límite donde, si se coloca ahí el CG, la resultante de momentos no cambia al variar el ángulo de ataque ($\frac{\partial M_{cg}}{\partial \alpha} = 0$) [05:15, 06:30]. Representa la posición más retrasada posible del CG para conservar estabilidad estática [05:30].
  * **Condición matemática de estabilidad [06:40]:** 
    $$\frac{\partial M_{cg}}{\partial \alpha} < 0$$
    *Física:* Ante un incremento del ángulo de ataque ($\partial \alpha > 0$), la aeronave debe generar espontáneamente un momento restaurador negativo (hacia abajo) [06:45].

#### D. Margen Estático y Eficiencia Aerodinámica
* **Lo que se escucha y se ve [09:05 - 10:15]:**
  * Se define el **Margen Estático** como la distancia entre el CG y el Punto Neutro [09:05].
  * **Física del exceso de estabilidad (CG demasiado adelantado):**
    1. **Oscilaciones dinámicas:** Produce un momento recuperador tan fuerte que el avión sobrepasa el punto de equilibrio y oscila arriba y abajo como un muelle [09:10 - 09:40].
    2. **Pérdida de eficiencia:** Cuanto más adelantado esté el CG del PN, mayor deflexión hacia arriba se exige al timón de profundidad, generando un **arrastre aerodinámico (*drag*) adicional** indeseado [09:45 - 10:10].
* **Lo que se ve en pantalla [10:10] (Fórmula de eficiencia):**
  $$L/D = \frac{F_{\text{sustentación}}}{F_{\text{arrastre}}}$$
  $$(L/D)_{\text{máximo}} = \frac{1}{2} \sqrt{\frac{\Lambda \cdot e \cdot \pi}{C_{D,0}}}$$
  *(Donde $\Lambda$ es el alargamiento del ala, $e$ el factor de eficiencia de Oswald y $C_{D,0}$ el coeficiente de arrastre a sustentación nula).*

#### E. Posición Vertical del Motor y Ángulo de Empuje (*Downthrust*)
* **Lo que se escucha y se ve [10:20 - 11:25]:**
  * **Motor por encima del CG:** La línea de empuje genera un momento constante que tiende a hacer cabecear el avión hacia abajo [10:25].
  * **Motor por debajo del CG:** Genera un momento que hace cabecear el avión hacia arriba [10:35].
  * **Regla física / Solución:** Para evitar tener que corregir con el timón de profundidad (lo que añadiría resistencia), la **línea de empuje debe pasar exactamente por el CG** [10:45].
  * En aviones de motor trasero (*pusher*), se le debe dar al motor una inclinación hacia abajo (*downthrust*) para que el vector de empuje apunte al CG [11:15 - 11:25].

#### F. Estabilidad ante Viento Lateral (Equilibrio de Áreas Proyectadas)
* **Lo que se escucha y se ve [11:25 - 12:15]:**
  * Para evitar guiñadas indeseadas por viento lateral, el área lateral del perfil por delante del CG debe equilibrar el área por detrás del CG [11:40].
  * **Física / Método:** La fuerza ejercida por el viento lateral es proporcional a las áreas proyectadas. Se calcula multiplicando las **áreas laterales por la distancia desde el baricentro (centroide) de dichas áreas hasta el CG**, buscando una resultante de momentos nula [11:45 - 12:05].

---

### 3. Método práctico recomendado para ajustar el CG en aeromodelismo
El autor recomienda un procedimiento empírico en lugar de fórmulas complejas [07:42 - 08:50]:
1. Colocar inicialmente el CG cerca del **primer tercio ($1/3$)** del ala [07:45].
2. Volar el avión en trayectoria horizontal y ajustar el timón de profundidad (*trim*) para lograr vuelo rectilíneo [07:55].
3. Inducir una perturbación de cabeceo con el mando, soltarlo y observar la velocidad con la que recupera la horizontalidad [08:10].
4. Si la recuperación es demasiado lenta, desplazar el CG hacia adelante (aumentar estabilidad) y re-trimar [08:20].
5. Fijar el CG en el punto donde la respuesta de estabilidad resulte más cómoda para el piloto [08:45].

---

### 4. Libros y recursos recomendados por el autor

Durante las diapositivas explicativas, el autor muestra y recomienda las siguientes fuentes bibliográficas:

1. **Libro en español (Diapositiva en [07:20]):**
   * **Título:** *Mecánica del Vuelo* (Segunda Edición, 2012).
   * **Autores:** Miguel Ángel Gómez Tierno, Manuel Pérez Cortés y César Puentes Márquez.
   * **Editorial:** Editorial Garceta, Madrid (España).
   * *Muestra la fórmula del Punto Neutro ($N_0$):*
     $$N_0 = x_{ac,wb} + a_t \left(1 - \frac{d\epsilon}{d\alpha}\right) \frac{S_t}{S} x_{ac,t}$$

2. **Libro en inglés / Referencia de aeromodelismo (Diapositiva en [07:35]):**
   * **Título:** *Model Aircraft Aerodynamics*.
   * **Autor:** Martin Simons.
   * *Contenido mostrado en pantalla:* Excluye ecuaciones complejas y proporciona la fórmula simplificada del **Volumen de Cola ($V_t$)** para aeromodelos:
     $$V_t = \frac{S_t \cdot L_t}{S_w \cdot c}$$
     *Donde:*
     * $S_t$: Superficie del estabilizador horizontal (*tail area*).
     * $L_t$: Brazo de cola (*tail arm length*, distancia entre el ala y la cola).
     * $S_w$: Superficie alar (*wing area*).
     * $c$: Cuerda media del ala (*average chord of the wing*).
