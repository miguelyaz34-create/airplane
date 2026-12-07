# RC Airplane Blueprints | Masterclass (Interpretation, Digitization, AutoCAD, Printing, and More)

- Video: https://www.youtube.com/watch?v=q58a8w3HFHA
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### ⚠️ Clarificación previa sobre el contenido del video vs. la consulta

El video se centra exclusivamente en el **estudio, obtención, interpretación, conversión de unidades/escalas, digitalización (GIMP/CAD) e impresión/ploteo de planos de aeromodelismo**, así como en la identificación de **materiales estructurales** (madera balsa, contrachapado, fibra de carbono) y partes anatómicas de la aeronave en los planos.

**Lo que el video NO enseña ni contiene:**
* **No contiene:** Fórmulas de física/aerodinámica de vuelo (sustentación, arrastre, números de Reynolds), cálculo de potencia motriz o dimensionamiento de electrónica (motores *brushless*, ESC, baterías LiPo, transmisores/receptores), configuración de variadores ni emparejamiento de servos.
* **No contiene:** Configuración ni parámetros de software/hardware para impresión 3D de modelos.
* **No contiene:** Reglas de seguridad de campo ni técnicas de pilotaje/vuelo real.

---

### 1. Obtención de Planos y Formatos Digitales (00:00 - 08:30)

* **Concepto tradicional del aeromodelismo (00:40):** El aeromodelismo de construcción pura consiste en trabajar sobre un plano de mesa, cortando manualmente cada pieza de balsa y contrachapado según las cotas indicadas. *(Escuchado)*.
* **Ventajas del formato vector `.DXF` (01:45 - 02:10):** A diferencia de un PDF rasterizado, el formato `.DXF` es un dibujo vectorial para CAD que permite editar, reescalar o modificar cualquier elemento del avión de forma directa sin perder calidad.
* **Repositorios y fuentes recomendadas:**
  * **JoyPlains.com (Sección Descargas) (01:10 - 02:30):** Repositorio gratuito con más de 120 planos en formato `.DXF`, sin publicidad ni registros obligatorios. *(Visto en pantalla e informado en audio)*.
  * **AeroFred.com (07:50 - 08:15):** Plataforma web con más de 23,000 planos categorizados en formatos PDF, CAD, vectores, mapa de bits e inclusive modelos para impresión 3D. *(Escuchado/Visto en pantalla)*.
  * **Revistas especializadas de aeromodelismo (05:00 - 05:40):** Publicaciones impresas (ej. hechas en Inglaterra) que adjuntan pliegos de planos desglosables en su centro.
  * **Kits de madera balsa (06:00):** Traen el plano impreso como guía de ensamblaje.
* **Formatos de planos y papel (07:20 - 08:35):**
  * **Imágenes rasterizadas (Bitmap):** No conservan información de líneas vectoriales, dificultando su edición.
  * **Vectores (PDF/DXF):** Permiten edición directa en software de dibujo asistido.
  * **Tamaños de papel estándar:** Se imprimen en pliegos A3, A2, A1 o A0 según la envergadura de la aeronave.

---

### 2. Software CAD Recomendado y Licencias (08:50 - 11:10, 27:00 - 32:50)

* **AutoCAD (Autodesk) (09:10 - 09:40, 11:00):** El programa estándar industrial. Se puede obtener una **licencia gratuita de estudiante** registrándose en la web oficial de Autodesk y activando el número de licencia asignado. *(Visto en pantalla)*.
* **Fusion 360 (Autodesk) (09:40):** Disponible bajo la misma cuenta de estudiante de Autodesk para modelado 3D avanzado de piezas complejas.
* **NanoCAD (09:50 - 10:20, 27:10 - 29:30):** Alternativa *freeware* de CAD 2D muy completa y similar a AutoCAD. Tras un registro simple, envían la licencia gratuita que no vence jamás. Posee menús e interfaz de trazado idénticos a los de AutoCAD. *(Visto en pantalla)*.
* **LibreCAD (10:20, 29:45 - 32:50):** Software de código abierto (*Open Source*). Sirve para visualizaciones rápidas de archivos DXF, pero el autor demuestra que presenta fallos desplegando capas de texto y carece de herramientas avanzadas/estandarizadas para exportación e impresión a escala real 1:1. *(Visto en pantalla)*.

---

### 3. Verificación de Escalas, Conversión de Unidades e Impresión en CAD (11:30 - 26:50, 54:40 - 62:00)

#### Verificación de Escala y Creación de Regla de Referencia
* **Comprobación de la escala en CAD (11:50 - 12:30):** Seleccionar una pieza con medida conocida (ej. costilla de balsa marcada como $2\text{ mm}$) y medir la distancia entre sus bordes con la herramienta de cota. Si marca `2.0000`, el archivo conserva la escala 1:1 real. *(Visto en pantalla)*.
* **Dibujo de barra de graduación física (12:50 - 14:20):** Como regla práctica antes de imprimir, se dibuja en el dibujo CAD una regla de referencia de $50\text{ mm}$ de largo con marcas cada $10\text{ mm}$ y $5\text{ mm}$. Al imprimir el papel, se mide esa barra con una regla metálica para comprobar que la impresora no deformó la escala. *(Visto en pantalla)*.

#### Conversión de Sistema Imperial a Métrico
* **Problema:** Los planos tradicionales estadounidenses están acotados en fracciones de pulgada (ej. $3/32"$, $1/4"$, $1/16"$).
* **Cálculos y equivalencias concretas (23:00 - 25:10, 54:40 - 59:50):**
  * $3/32" = (3 \div 32) \times 25.4\text{ mm} = 2.38\text{ mm} \approx 2.3\text{ mm}$ (listones de balsa cuadrados) [24:50].
  * $1/4" = (1 \div 4) \times 25.4\text{ mm} = 6.35\text{ mm} \approx 6.3\text{ mm}$ (listón o enchapado) [55:00].
  * $1/16" = (1 \div 16) \times 25.4\text{ mm} = 1.5875\text{ mm} \approx 1.5\text{ mm} - 1.6\text{ mm}$ (espesor estándar de costillas de balsa) [59:30].
* **Comando para cambiar unidades en AutoCAD (25:20 - 25:50):** Escribir `-dwgunits` (o `UNITS`) en la línea de comandos, seleccionar `3` (Milímetros) y mantener el formato decimal.

#### Configuración de Ploteo / Impresión en PDF a Escala Real (1:1)
* **Pasos en AutoCAD / NanoCAD (15:10 - 21:30, 28:20, 60:00):**
  1. Abrir menú *Plot* o *Page Setup Manager*.
  2. Seleccionar trazador: `DWG to PDF` o `AutoCAD PDF (High Quality Print)` [60:20].
  3. Elegir formato de pliego: **A0** ($841 \times 1189\text{ mm}$) o **A1** ($594 \times 841\text{ mm}$) [16:40].
  4. **REGLA CRÍTICA:** Desmarcar la casilla *"Fit to Paper"* (Ajustar al papel), ya que esta opción destruye la escala dimensional del avión [20:30, 60:35].
  5. Ajustar **Plot Scale (Escala de ploteo)** exactamente en **1:1** ($1\text{ mm} = 1\text{ unidad}$) [15:55, 20:40, 28:45].
  6. Orientación: *Landscape* (Horizontal) [20:50].
  7. En *Plot Area*, elegir la opción **Window (Ventana)** y encuadrar manualmente la sección del plano a exportar [19:50, 60:45].

---

### 4. Interpretación de Planos Estructurales y Materiales (33:00 - 46:40)

* **Vistas bidimensionales estándar (35:20, 44:40):**
  * *Side View* (Vista lateral): Muestra el perfil longitudinal del fuselaje, la altura del estabilizador vertical y la ubicación del tren de aterrizaje.
  * *Plan View* (Vista de planta/superior): Muestra el ancho del fuselaje y la planta alar.
  * *Section / Formers View* (Vistas transversales): Dibujos de cada cuaderna y perfil alar cortado en vista frontal.
* **Identificación de Componentes en Plano:**
  * **Cuadernas del fuselaje (`F1`, `F2`, `F8`, etc.) [35:50, 38:40, 45:00]:** Piezas transversales que dan forma y resistencia al fuselaje.
  * **Costillas de ala (`W1`, `W2`, `W3`, etc.) [40:15, 41:20]:** Placas con el perfil aerodinámico. Se indica el uso de *semi-costillas* en el borde de ataque para evitar que la película termORRetráctil (Monokote/Oracover) se hunda entre las costillas principales, manteniendo la forma aerodinámica del perfil alar [41:45 - 42:20]. *(Visto en plano e informado en audio)*.
  * **Travesaños / Listones (`Spars`) [36:20]:** Tiras longitudinales de balsa (ej. $3\text{ mm} \times 4\text{ mm}$).
  * **Largueros de refuerzo [40:55]:** Tubos de fibra de carbono de $4\text{ mm}$ de diámetro que atraviesan transversalmente las costillas.
* **Simbología y Convenciones del Plano:**
  * **Líneas punteadas (37:50, 44:30):** Indican elementos ubicados por detrás de la superficie o componentes internos ocultos (ej. servos de dirección/elevador, soportes del tren de aterrizaje, mamparos internos).
  * **Centro de Gravedad (CG) (35:45):** Identificado con su símbolo de círculo dividido en la costilla raíz para la colocación del balance del avión.
  * **Orientación del grano de la madera balsa (37:00 - 37:40):** El plano grafica la dirección de la fibra de la madera mediante líneas finas paralelas. Es indispensable cortar la pieza respetando la orientación indicada por la fibra; de lo contrario, la pieza sufrirá fatiga estructural o se romperá fácilmente ante impactos.
  * **Representación gráfica de materiales (39:20 - 40:00):**
    * *Madera Balsa:* Representada con texturas de grano recto alargado.
    * *Contrachapado / Lite Ply / Plywood:* Representado con dibujos de vetas de madera dura/pino o tramas tupidas.
* **Diedros y Polidiedros (42:30 - 43:35):**
  * **Ángulo de Diedro:** El plano especifica la plantilla de inclinación angular en grados y la altura de elevación en milímetros respecto a la mesa plana de montaje para pegar las costillas raíz de los paneles exteriores.
  * **Polidiedro:** Ejemplificado en el planeador *RES-Eagle* ($2\text{ m}$ de envergadura), el cual cuenta con dos quiebres de diedro por semiala (sección central plana, sección intermedia inclinada y punta con inclinación acentuada) para brindar autoestabilidad aerodinámica en modelos de 2 o 3 canales sin alerones (solo timón, elevador y *spoilers*/aerofrenos) [34:05, 43:10 - 43:35]. *(Visto en plano desplegado)*.

---

### 5. Digitalización de Planos Físicos de Papel a Archivo CAD (46:45 - 62:00)

Cuando no se dispone de un escáner industrial de gran formato, el proceso técnico para digitalizar un plano impreso comprende tres etapas:

#### Paso 1: Captura Fotográfica (47:00 - 49:40)
* Extender el plano completamente estirado sobre una superficie plana (mesa o pared), fijando los bordes con cinta o Blu-Tack.
* Asegurar una iluminación uniforme sin sombras ni destellos.
* Posicionar la lente de la cámara a 90° (completamente perpendicular) orientada al centro del plano.
* **Regla óptica imprescindible (48:40):** Alejarse físicamente del plano y aplicar zoom óptico para eliminar la distorsión de lente (efecto barril/ojo de pez) que alteraría las líneas rectas.

#### Paso 2: Procesamiento y Limpieza de Imagen en GIMP (49:50 - 53:25)
1. Importar la imagen en el programa gratuito GIMP.
2. Recortar bordes sobrantes (`Crop Tool`) [50:15].
3. Eliminar el color: `Colors -> Hue-Saturation -> Saturation = 0` (Convertir a escala de grises) [50:45].
4. Ajuste de niveles de tono y contraste: `Colors -> Levels` (o `Exposure`) [51:10 - 52:40]:
   * Deslizar el indicador de tonos negros hacia la derecha para oscurecer las líneas de tinta o lápiz.
   * Deslizar el indicador de tonos blancos hacia la izquierda para blanquear el fondo del papel amarillento o deslucido.
5. Exportar la imagen tratada como archivo `.JPG` en máxima calidad [53:25]. *(Visto en pantalla)*.

#### Paso 3: Importación y Escalado por Referencia en AutoCAD (53:30 - 60:00)
1. Insertar la imagen en un lienzo nuevo de AutoCAD (`Insert -> Attach`) [54:15].
2. Ubicar en la imagen una cota explícita con medida física conocida (ej. la medida de un listón de $1/4" = 6.35\text{ mm}$ o una costilla de $1/16" = 1.58\text{ mm}$).
3. Ejecutar el comando **`SCALE` (Escala)** [56:20]:
   * Seleccionar el marco de la imagen y presionar Enter.
   * Hacer clic en un punto base inicial [56:50].
   * Escribir la letra **`R`** para activar la opción **`Reference` (Referencia)** y presionar Enter [56:55].
   * Hacer clic en el punto de inicio de la cota conocida y luego en el punto final de dicha cota sobre la imagen [57:20].
   * Escribir el valor real en milímetros (ej. `6.35`) y presionar Enter [57:40].
4. **Verificación dimensional de tolerancia (57:50 - 59:50):** Utilizar la herramienta de medición de AutoCAD (`DIST` o `DIM`) sobre otras partes del plano. La diferencia de margen de error del escalado digital es de $\pm 0.1\text{ mm} - 0.2\text{ mm}$, lo cual es insignificante y despreciable frente al margen de error del corte manual de balsa con bisturí (el cual ronda entre $0.5\text{ mm}$ y $1\text{ mm}$) [59:00 - 59:20].
5. Exportar finalmente el plano vectorizado/escalado a un PDF listo para trazado a escala 1:1 en plotter [60:00 - 62:00].
