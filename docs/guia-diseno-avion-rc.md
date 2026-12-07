# Guía de diseño: avión RC impreso en 3D

Lo aprendido de 32 videos, ordenado para diseñar en CAD, imprimir, equipar y volar nuestro avión.
Cada video tiene su resumen completo, con marcas de tiempo, en [`notas-videos/`](notas-videos/README.md).

> **De dónde sale cada cosa.** Gemini vio los videos y los resumió; en esta guía se citan como `[video, mm:ss]`.
> Lo marcado como **(propio)** no sale de los videos: son cálculos o criterios nuestros para llenar huecos.
> Conviene comprobarlo todo antes de imprimir.

---

## 1. Reglas geométricas (punto de partida del CAD)

Las reglas empíricas de Flite Test, explicadas por Física y Química Canal [`02_reglas_generales`, `c_nzeO38yMZqE`]:

| Parámetro | Regla |
|---|---|
| Envergadura / cuerda raíz | **5 a 6** |
| Espesor máximo del perfil | **12–14 %** de la cuerda raíz |
| Área de cada alerón | **10–12 %** del área de su semiala |
| Longitud del fuselaje | **70–75 %** de la envergadura |
| Borde de ataque del ala → parte trasera de la hélice | **15 %** de la envergadura |
| Borde de ataque del ala → estabilizador horizontal | **3 × cuerda raíz** (otra versión: 2,5 × cuerda media, CMA) |
| Área del estabilizador horizontal | **25 %** del área del ala |
| Área del timón de profundidad | **25 %** del estabilizador horizontal |
| Área del estabilizador vertical | **10 %** del área del ala (el dibujo de Flite Test dice 33 % del horizontal) |
| Área del timón de dirección | **25 %** del vertical (el dibujo dice entre 1/3 y 1/2) |
| Altura del fuselaje | **10–15 %** de su longitud (solo en el dibujo) |
| Empuje hacia abajo del motor | **2–3°** (solo en el dibujo); en el Joytrainer de foamboard, unos 5° [`p26`] |
| Centro de gravedad (CG) | **25–33 %** de la cuerda, medido desde el borde de ataque. Vale para alas rectangulares, no para deltas |

**Volumen de cola** (Martin Simons, *Model Aircraft Aerodynamics*) [`c_Ha-ExwhufWo, 07:35`]:
`Vh = (S_cola × brazo_cola) / (S_ala × cuerda_media)`. Valores habituales: 0,35–0,7 **(propio)**.

### Estabilidad, la física detrás [`c_Ha-ExwhufWo`]
- El CG va **por delante del punto neutro (PN)**; si queda detrás, el avión es inestable. La distancia entre los dos es el *margen estático*.
- Con el CG delante del centro de presiones, el ala tiende a bajar el morro. La cola lo compensa empujando hacia abajo, ya sea por **decalaje** (estabilizador unos grados en negativo respecto al ala) o por trim de profundidad.
- Un CG demasiado adelantado hace que el avión oscile y gaste más, porque exige más profundidad y eso añade arrastre.
- **Ajuste en vuelo:** empieza con el CG en 1/3 de la cuerda, trima, da un golpe de profundidad y mira cuánto tarda en recuperarse. Si recupera lento, adelanta el CG [07:42–08:50].
- **Línea de empuje:** debe pasar por el CG. Un motor por encima del CG baja el morro; por debajo, lo sube.
- **Área lateral:** la que queda delante y detrás del CG tiene que estar equilibrada para que el viento cruzado no haga guiñar al avión.
- Si dudas, mejor morro pesado que cola pesada [`p26, 21:40`].

## 2. Cálculos: carga alar, velocidades y potencia [`c_0tI1IKe4G4c`, `c_WgCm0oo5LBQ`]

- **Carga alar** = masa (kg) / superficie (m²).
- **Carga alar cúbica**: `WCL = masa / S^1.5`. Despejando la superficie: `S = (masa / WCL)^(2/3)`.
  - 2–3 velero térmico · 3–5 motovelero o biplano · **5–7 entrenador o vuelo lento** · 7–10 acrobático deportivo · 10–13 acrobacia avanzada · 13–17 bimotores o carreras · >17 3D/EDF.
- **Velocidad de pérdida**: `Vs = √(2·m·g / (ρ·S·CL))`. Con CL = 1 queda `Vs ≈ 4·√(carga alar)` en m/s.
  - Despegue ≈ 1,2·Vs · aterrizaje ≈ 1,3·Vs.
- **Alargamiento** `Λ = envergadura / cuerda media`. Cuanto mayor, más eficiencia: `(L/D)máx = ½·√(Λ·e·π / CD0)`.
- **Potencia**:
  - Mecánica = eléctrica × η_motor × η_hélice. Con 0,6 × 0,6 sale solo un **36 %**.
  - El empuje crece como `P^0,67`: el doble de potencia da 1,6 veces el empuje. Pasar de 2S a 3S da un 30 % más; de 3S a 4S, un 20 % más.
- **Potencia por kilo**: 110–150 W/kg motoveleros · **150–200 W/kg entrenadores** · 200–240 deportivos · 240–290 acrobacia · 290–440 3D/EDF.
- **Empuje / peso**: 0,3 motovelero · **0,3–1 entrenador** · 0,8–1,3 deportivo · 1–1,8 acrobático · 1,5–2,5 3D.
- **Velocidad de máxima autonomía** ≈ 0,76 × velocidad de máximo alcance. Las dos son mayores que la de pérdida: volar lentísimo no ahorra batería.
- **Velocidad de la hélice** (*pitch speed*, en m/s) ≈ 0,75 × RPM × paso (pulgadas) × 0,0254 / 60.
  - La velocidad en la punta de la pala debe quedar por debajo de ~213 m/s.
  - Hay que respetar el límite de RPM de las hélices APC.
  - Las hélices de plástico flexible son "basura": usa nylon con carbono, APC o carbono.

## 3. Diseño base propuesto **(propio, aplicando las reglas de arriba)**

Es un entrenador de ala alta, de 1,2 m y 800 g en orden de vuelo. Son los números de partida para el CAD:

| Elemento | Valor |
|---|---|
| Envergadura × cuerda (ala rectangular) | **1200 × 220 mm** → S = 0,264 m², Λ ≈ 5,5 |
| Masa objetivo | **800 g** → carga alar 3,0 kg/m², WCL ≈ 5,9 (entrenador) |
| Velocidad de pérdida (CL 1) | ≈ 7 m/s (25 km/h); despegue ≈ 8,4 m/s; aterrizaje ≈ 9 m/s |
| Perfil | Espesor del 12–14 % (26–31 mm). Opción **(propio)**: Clark Y o NACA 2412, de fondo casi plano y fácil de imprimir |
| Alerones | ≈ 0,013–0,016 m² cada uno → p. ej. 450 × 32 mm |
| Fuselaje | 840–900 mm de largo · 85–130 mm de alto |
| Borde de ataque → hélice | 180 mm |
| Borde de ataque del ala → borde de ataque del estabilizador | 660 mm |
| Estabilizador horizontal | 0,066 m² → p. ej. 440 × 150 mm; profundidad de ~38 mm de cuerda (25 %) |
| Estabilizador vertical | 0,026 m² → p. ej. 180 mm de alto × 147 mm de cuerda media; timón de ~37 mm |
| Volumen de cola resultante | Vh ≈ 0,73 (estable, típico de entrenador) |
| CG | **55–73 mm** detrás del borde de ataque; empezar en ~60 mm |
| Empuje del motor | 2–3° hacia abajo; línea de empuje cerca del CG |
| Diedro | Algunos grados, para estabilidad lateral en un entrenador [`p26`, `p24`]; los videos de diedro no se pudieron analizar |

## 4. Impresión 3D y construcción

Del video del **Stallion de Flightory** [`01_cad_main`]. Es un avión de 1340 mm de envergadura y 990 mm de largo. El video **no enseña el modelado CAD** ni da los parámetros exactos del laminador; muestra el montaje:

- **Materiales:**
  - El fuselaje, las alas y la cola van en **LW-PLA** (PLA espumado, ligero).
  - Las piezas que soportan carga van en **PLA, PETG o PLA con carbono**: anclaje del ala, soporte de la cola, bandeja de batería, cierres, refuerzo de la raíz y placa frontal.
- **Impresora:** cama mínima de **220 × 220 × 200 mm**.
  - El fuselaje va partido en segmentos, y a lo largo en mitades izquierda y derecha.
  - Las alas van en segmentos a lo largo de la envergadura.
  - Laminado en Cura con paredes finas y **nervios internos integrados en el diseño**.
- **Alineación entre piezas:** agujeros de **2 mm** con trozos de filamento como pasadores. Se pega con **CA espeso + acelerador**.
- **Carbono:**
  - Larguero del ala: **tubo de 6 mm**.
  - Cola: tubo de **16 mm** cortado a 430 mm.
  - Refuerzos de la cola en V: 2 tubos de 4 mm.
  - Usa **mascarilla** al cortar carbono.
- **Uniones:**
  - Insertos térmicos **M3** (5 mm de diámetro exterior) colocados con el soldador, y tornillos M3.
  - Nariz intercambiable con 4 tornillos M3.
  - Usa **epoxi** (no CA) en las uniones largas para tener tiempo de alinear. Pega sobre una mesa plana para que la cola no quede torcida.
- **Bisagras:** de poliéster en ranuras ya previstas en el diseño. Mueve la superficie mientras seca el CA.
- **Fijación de las alas:** encaje rápido con muelles de pinza de pelo.
- **Mandos:** varilla roscada M2 con codo en Z en el servo y horquilla (*clevis*) metálica en la superficie.
- **Acabado:** imprimación en spray.
- **Electrónica del Stallion:**
  - Motores: 2 × T-Motor F60.
  - Controladora: SpeedyBee F405 WING con ArduPilot.
  - GPS Matek M10Q y receptor ExpressLRS.
  - FPV: Walksnail (cámara de 19 × 19 mm).
  - LEDs WS2812.

Otros puntos:
- **Uso del plástico impreso:** no es ideal para cargas grandes ni fatiga, porque las capas se adhieren peor. Por eso conviene reforzarlo con carbono [`p03, 18:40`].
- **Pegamentos:**
  - Epoxi para uniones estructurales.
  - CA cuando hace falta rapidez.
  - Silicona caliente solo para amortiguar o aislar, porque pesa [`p03`].
- **Planos y CAD** [`p24`]:
  - Trabaja a escala 1:1 en mm.
  - Usa DXF vectorial.
  - **Desmarca "ajustar al papel"** al imprimir.
  - Dibuja una regla de 50 mm de control.
  - Se pueden digitalizar planos (GIMP y luego `SCALE → Reference`).
  - Hay planos gratis en JoyPlanes y AeroFred.
  - Programas: Fusion 360 (licencia gratuita para estudiantes), NanoCAD o LibreCAD.
- **Parámetros de LW-PLA (propio; ajustar al fabricante):**
  - Boquilla de 0,4 mm.
  - Una sola pared.
  - Sin relleno, o con nervios del propio diseño.
  - Calibra la temperatura, porque el LW-PLA espuma más cuanto más caliente se imprime: baja más el flujo cuanto más caliente.
  - Retracción mínima.

## 5. Electrónica y propulsión

Para el diseño base, **3S y unos 120–160 W** **(propio, con las tablas de §2)**:

- **Motor brushless** [`p06`, `p16`]:
  - KV = RPM por voltio sin carga.
  - **KV bajo**: más par y hélice grande, para entrenadores. **KV alto**: hélice pequeña.
  - El código "2212" o "2216" son los mm del estator (o de la campana, según la marca).
  - Ejemplos de los videos:
    - 2205 a 2300 KV con hélice de 7×4 en el Joytrainer [`p26`].
    - Sunnysky X2216 a 1400 KV con hélice de 8×6: 36,5 A en 4S, así que pide ESC de 40 A [`p16`].
  - La tuerca de la hélice debe roscar en sentido contrario al giro.
  - Tornillos de montaje cortos, para no tocar el bobinado [`p26`].
  - Para invertir el giro, cruza dos fases [`p10`].
- **Hélice:** respeta la que indica el fabricante. Una hélice demasiado grande quema motor o ESC; una demasiado pequeña desaprovecha el motor. Compara combinaciones por g/W en las tablas de empuje [`p16`].
- **ESC** [`p10`, `p16`, `c_0tI1`]:
  - Corriente máxima del motor + 5 A, o la siguiente decena: para 21 A, un ESC de 30 A.
  - Que tenga **BEC** de 5 V para el receptor y los servos, o un UBEC externo (5 V / 3 A) si el ESC es OPTO.
  - Aísla todo con termorretráctil.
  - El ESC no arranca si el acelerador no está a cero.
  - Calibra los extremos del acelerador [`p27`].
- **Batería LiPo** [`p07`]:
  - 3,0 V mínimo y 4,20 V máximo por celda; 3,85 V para almacenaje.
  - Corriente máxima = Ah × C. Por ejemplo, 1,3 Ah × 65C = 84,5 A.
  - Carga balanceada a **1C**, **siempre vigilada**.
  - En paralelo, solo baterías iguales y con menos de 0,1 V de diferencia por celda.
  - Para el diseño base: **3S de 1300–2200 mAh**. Su posición fija el CG, así que deja hueco para moverla.
- **Servos** [`p08`]:
  - Micro de 9 g en un avión ligero. Con engranajes metálicos (MG) para superficies grandes o rápidas.
  - Señal de 1000–2000 µs, con 1500 µs al centro.
  - Cables: marrón o negro = GND · rojo = + · amarillo o blanco = señal.
  - Aprieta siempre el tornillo del brazo.
  - Pon los servos cerca del CG y lleva el mando a la cola por varilla o *pull-pull*, para no meter peso atrás.
- **Receptor y emisora** [`p11`, `p04`, `p09`, `p18`]:
  - Ejemplo de entrada: FlySky FS-i6.
  - Canales: CH1 alerón · CH2 profundidad · CH3 gas · CH4 dirección.
  - Usa **un servo por alerón** y mézclalos (o haz *flaperones*).
  - El receptor aguanta 6,5 V como máximo: nunca le conectes la LiPo directa.
  - Antenas a **90°** entre sí, lejos del carbono y del metal.
  - El *bind* se hace con el puente del receptor.
  - Los *dual rates* ayudan a empezar.
- **Controladora de vuelo (opcional)** [`p13`, `01_cad_main`]:
  - Estabiliza el vuelo; con GPS añade RTH y misiones (iNAV o ArduPilot).
  - Con varios ESC con BEC, solo uno debe alimentar la controladora.
- **Extras:**
  - Placa de distribución (PDB) [`p12`].
  - FPV [`p14`].
  - LEDs [`p17`].
  - Bimotor, ya sea con dos ESC o con un ESC para dos motores [`p15`, `p20`].

## 6. Vuelo

[`p23`, `p26`, `p22`, `p02`]

- Primero el simulador (Modo 2: gas y dirección en el stick izquierdo). Ojo al efecto espejo cuando el avión viene hacia ti.
- **En tierra** se corrige con el timón de dirección. El despegue debe ser suave, no vertical.
- **En los giros**, alerón más un poco de profundidad.
- **Pérdida:** baja el morro y da gas.
- **Aterrizaje:** gas mínimo, descenso constante y recogida (*flare*) al final.
- Vuela en días sin viento y comprueba el CG cada vez que cambies la batería.
- Revisa la normativa local (en España, AESA) y el seguro.

## 7. Pendiente

Estos videos **no se pudieron analizar**, por el límite diario de la clave gratuita de Gemini: diedro (`2SXphZYK17U`, `X5qQ-m2AkfA`), morro pesado y cola pesada (`G4jN-zmyC18`), sustentación de la cola (`KKZ7VlUrkv8`), biplano casero (`LBNhenLlzG0`) y simuladores (`dBq2YwUjJSg`). Se pueden repetir otro día.

Los videos complementarios `c_` se eligieron por tema dentro del canal Física y Química, porque YouTube bloqueó la lectura de la descripción del video de reglas generales. Puede que no coincidan exactamente con los que enlaza el autor.

**Siguientes pasos para el CAD:**
1. Fijar el tamaño de la cama de la impresora.
2. Elegir el perfil y exportar sus coordenadas.
3. Modelar ala, fuselaje y cola en Fusion 360 o FreeCAD con las cotas de §3.
4. Partir las piezas según la cama, con pasadores y alojamientos para los tubos de carbono.
5. Pesar las piezas impresas y recalcular el CG.
