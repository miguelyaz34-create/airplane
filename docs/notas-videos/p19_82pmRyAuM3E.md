# How to Connect RC Electronics | A Beginner's Guide to Model Aircraft

- Video: https://www.youtube.com/watch?v=82pmRyAuM3E
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Esta es una guía detallada y técnica basada en el contenido explícito del video (`video_1.mp4`), especificando lo que se enseña y aclarando técnicamente lo que el video no cubre.

---

### **Aclaración previa sobre el alcance del video (Lo que NO incluye)**
El video es un **tutorial práctico sobre electrónica y configuración de radio RC**. Por lo tanto:
* **Aerodinámica y Física:** NO enseña ecuaciones de sustentación, cálculo de arrastre, perfiles alares ni ubicación del centro de gravedad (CG).
* **Impresión 3D y Construcción:** NO enseña parámetros de impresión (PLA, LW-PLA, etc.), cálculo de carga alar ni técnicas de corte de espuma/balsa. Solo menciona de pasada a los [02:07] haber construido previamente un modelo *FT Mini Speedster* de Flitetest.
* **Técnicas de vuelo:** NO enseña maniobras de vuelo ni pilotaje (solo muestra breves clips de un plano general volando en segundo plano a los [02:20] y [18:20]).

---

### **Resumen técnico completo del video (Electrónica, Conexiones y Configuración)**

#### **1. Emisoras (Radios) y Receptores ([00:21] - [03:10])**
* **Canales mínimos:** Para volar un avión convencional se requieren **mínimo 4 canales** (Acelerador, Alerones, Elevador, Timón) [00:26].
* **Radios mostradas:**
  * **FlySky FS-i6** ([00:33], [00:50]): Radio de 6 canales, muy económica y recomendada para principiantes [14:00].
  * **FrSky Taranis X9D Plus** ([00:40], [00:45]): Radio profesional programable de gama alta con sistema OpenTX.
* **Compatibilidad de receptores:** Cada marca utiliza su propio protocolo de transmisión (un receptor FlySky solo se enlaza con emisoras FlySky, etc.) [01:15].
* **Receptores mostrados:**
  * *FlySky FS-iA6B* ([02:55], [04:00]): Receptor de 6 canales (rango de voltaje operativo: 4.0 V a 8.4 V DC).
  * *FrSky X8R* ([01:30], [02:55]): Receptor con puerto de telemetría.
  * Receptores micro para drones/tarjetas de vuelo ([01:35] - [01:50]) y micro receptores FlySky de 4 canales ultra livianos [01:55] ideales para aviones pequeños.
* **Pinout / Distribución de pines del receptor ([02:35] - [03:10], [15:20]):**
  * *(Audio/Vista en pantalla)*: Los conectores de servo/ESC usan 3 pines verticales:
    * **Fila inferior (`-`):** Tierra / Negativo (cable negro o marrón).
    * **Fila central (`+` / VCC):** Positivo (+5 V) (cable rojo). Todos los pines centrales comparten la línea de alimentación interna común.
    * **Fila superior (`S`):** Señal PWM (cable blanco o amarillo). Cada canal tiene su pin individual.

---

#### **2. Procedimiento de Enlace / Vinculación (*Binding*) ([03:15] - [05:35])**
Pasos específicos explicados para el sistema FlySky:
1. **Insertar la llave de enlace (*Bind Plug*):** Es un puente que conecta el pin superior de señal con el inferior de tierra [03:50]. Se inserta en el puerto del receptor marcado como `VCC` / `BAT` [04:00].
2. **Alimentar el receptor:** Conectar una fuente de 4.8 V - 5 V (como una batería de 4 celdas NiMH/AA) respetando la polaridad (negativo abajo, positivo al centro) [04:10]. El LED del receptor parpadeará rápidamente [04:20].
3. **Activar la emisora:** En el radio FlySky FS-i6, mantener presionado el botón `BIND KEY` mientras se enciende el interruptor de encendido [04:35].
4. **Confirmación:** La pantalla mostrará que el *binding* fue exitoso y el LED del receptor pasará a luz fija [04:48]. Retirar el *Bind Plug*.

---

#### **3. Componentes Electrónicos Principales ([05:35] - [07:35])**
* **Motor Brushless (sin escobillas) ([05:50]):** Requiere 3 cables para la alimentación trifásica del variador.
* **ESC (Electronic Speed Controller / Variador) ([05:55]):**
  * **Función del BEC (Battery Eliminator Circuit) ([06:05] - [07:15]):** Regulador de voltaje integrado en el ESC que convierte el voltaje de la batería principal (ej. LiPo 3S de 11.1 V - 12.6 V) a un voltaje seguro de **5 V** a través del cable servo para alimentar el receptor y todos los servos sin necesidad de una batería adicional.
* **Baterías ([06:20] - [07:10]):**
  * Pack NiMH de 4x AA (4.8 V nominal, ~5 V cargada) [06:25] para pruebas o receptores sin BEC.
  * Batería LiPo (Litio Polímero) de 3 celdas (3S) de 11.1 V (ej. *Turnigy Nanotech 1.3 Ah*) [06:45] para el motor del avión.
* **Servos ([07:20]):** Muestra micro servos de 9 g (como *TowerPro SG90*) y servos digitales estándar con engranajes metálicos (como *JX PDI-6222MG* / *DC6015*).

---

#### **4. Mapeo de Canales ([08:00] - [09:30])**
Asignación estándar de canales en emisoras **FlySky**:
* **Canal 1:** Alerones (*Ailerons*)
* **Canal 2:** Elevador / Timón de profundidad (*Elevator*)
* **Canal 3:** Acelerador / Motor (*Throttle*)
* **Canal 4:** Timón de dirección (*Rudder*)
* **Canales 5 y 6:** Canales auxiliares (asignables a selectores de palanca o potenciómetros).
* *(Diferencia técnica [08:50]):* En radios como FrSky o Futaba, el acelerador (*Throttle*) suele estar asignado por defecto al **Canal 1**.

---

#### **5. Calibración del Rango de Aceleración del ESC ([11:00] - [11:25])**
Procedimiento universal de calibración paso a paso:
1. Con la emisora encendida, subir la palanca del acelerador al **100% (máximo)** [11:00].
2. Conectar la batería LiPo al ESC [11:08]. El motor emitirá una secuencia inicial de beeps/pitidos.
3. Inmediatamente después de los tonos, bajar la palanca del acelerador al **0% (mínimo)** [11:12].
4. El ESC emitirá una secuencia de pitidos de confirmación. El acelerador queda calibrado en su recorrido total.

---

#### **6. Configuración en Software de Emisora (FlySky FS-i6) ([11:35] - [12:50])**
Entrar al menú manteniendo presionado el botón `OK`:
* **Reverse ([11:58]):** Invierte el sentido de giro de un servo si la superficie de control responde al revés al mover el *stick*.
* **End Points ([12:05]):** Permite ajustar el límite máximo y mínimo del recorrido mecánico de cada servo para no forzar las bisagras o varillajes.
* **Subtrim, Aux Channels, Dual Rate / Expo ([12:15]):** Para ajustar centrado fino y suavizar curvas de respuesta de los mandos.

---

#### **7. Extensiones y Conexiones en "Y" ([14:10] - [16:20])**
* **Extensiones de Servo ([14:30] - [15:20]):**
  * Para llevar la señal a servos alejados (ej. en las alas).
  * **Cables trenzados/entrelazados ([14:40]):** Se recomienda usarlos en tramos largos para mitigar la interferencia y el ruido electromagnético.
  * **Códigos de color de cables ([15:10]):** 
    * Marrón/Rojo/Naranja (Tierra/VCC/Señal).
    * Negro/Rojo/Blanco (Tierra/VCC/Señal).
* **Cable o Arnés en "Y" (*Y-Harness*) ([15:25] - [16:20]):**
  * Divide la salida de un solo canal del receptor en dos conectores idénticos.
  * Permite operar dos servos de alerones de manera simultánea usando un solo canal sin consumir mezclas de software en la emisora [15:45].

---

#### **8. Motores de Combustión e Inversión de Giro Brushless ([16:20] - [17:50])**
* **Inversión de giro en Motor Brushless ([16:25] - [16:45]):**
  * Para cambiar el sentido de rotación del motor (horario a antihorario), basta con **intercambiar la posición de dos cualesquiera de los 3 cables** entre el ESC y el motor.
* **Motores de Combustión Interna (Glow/Gasolina) ([16:45] - [17:20]):**
  * No requieren ESC. Se usa un servo mecánico conectado directamente a la mariposa del carburador.
  * La electrónica de la emisora se alimenta con un pack pequeño de 4.8 V NiMH [17:15] o usando un **UBEC / Regulador de voltaje externo** ([17:30] - [17:50]) capaz de bajar el voltaje de baterías de hasta 6S LiPo a **5 V a 3 A** directo al receptor.

---

#### **9. Advertencias de Seguridad y Errores Comunes**
* **REGLA DE ORO DE SEGURIDAD ([07:45]):** Retirar o no instalar la hélice en el motor durante las pruebas en mesa y la calibración del ESC. Evita accidentes por arranques accidentales [07:50].
* **Polaridad Inversa ([10:15] - [10:25]):** *(Visto en aviso en pantalla a los 10:17)*: Conectar la batería LiPo al ESC con la polaridad invertida destruirá el ESC de forma instantánea.
* **Conectores de Potencia ([09:40] - [10:10]):** Se recomienda soldar conectores de alta corriente adecuados (como **XT60**) e aislar las soldaduras con tubo termocontráctil.
