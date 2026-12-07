# Two brushless motors conected to a single ESC

- Video: https://www.youtube.com/watch?v=d_PfMP2pv30
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### 1. Alcance del contenido del video (Lo que SÍ y NO enseña)

* **Lo que NO incluye el video:** El video **no enseña** diseño aerodinámico, geometría o cálculo de alas, impresión 3D (parámetros de filamento, perímetros, relleno), materiales de construcción de fuselajes (balsa, foam, carbono) ni fórmulas de física de vuelo/sustentación.
* **Lo que SÍ enseña:** Es un análisis teórico y experimental dedicado exclusivamente a la **electrónica y física de propulsión RC**: funcionamiento interno de motores *brushless* (sin escobillas) de tipo *outrunner*, conmutación trifásica, detección de fase por fuerza electromotriz (Back-EMF), comportamiento al conectar dos motores en paralelo a un solo ESC (variador de velocidad), cálculos de corriente/amperaje, seguridad en aviones bimotores y fallas comunes.

---

### 2. Física y Electrónica de Motores *Brushless* y ESC

* **Estructura del motor *outrunner* [01:08 - 01:21]:**
  * *Visto:* Se muestra el despiece de un motor Turnigy D2205-2300KV.
  * *Oído:* El rotor externo lleva los imanes permanentes adheridos a la campana giratoria, mientras que el estator interno está compuesto por bobinas de cobre enrolladas sobre núcleos de hierro divididas en fases y polos [01:08 - 01:21].
* **Conmutación trifásica y lectura de fase por Back-EMF [01:21 - 01:59]:**
  * *Visto:* Gráficos en pantalla [01:28 - 01:58] muestran las tres señales trifásicas ($A, B, C$) alternando voltajes y señalando las fases "Activa", "Activa" y "Neutra".
  * *Oído:* En cada cambio de fase, dos líneas están energizadas (activas) alimentando las bobinas y **una tercera fase permanece desconectada (neutra/inactiva)** [01:40 - 01:48]. La fase inactiva se utiliza como sensor magnético para captar la fuerza electromotriz inducida (Back-EMF) del imán que pasa. De este modo, un ESC *sensorless* sabe el momento exacto en que debe conmutar a la siguiente fase, ocurriendo cientos o miles de veces por segundo según las RPM del motor [01:48 - 01:59].
* **Problema teórico de desincronización con dos motores [02:00 - 02:22]:**
  * *Oído:* Si dos motores se conectan a las mismas 3 salidas de un solo ESC, cualquier pequeña variación de velocidad o desalineación magnética genera señales corruptas en la tercera fase desconectada. El ESC detecta esto como un error de lectura de fase y pierde la sincronización [02:08 - 02:20].

---

### 3. Cálculos de Dimensionamiento y Reglas Prácticas de Amperaje

* **Regla de suma de amperaje en paralelo [05:25 - 06:00]:**
  * *Oído:* Al conectar motores en paralelo a un mismo ESC, el consumo de corriente (amperaje) de cada motor se suma.
  * *Cálculo y cifra concreta:* Si cada motor consume un máximo de **30 A** (amperios), el consumo total en paralelo es de **60 A** ($30\text{ A} + 30\text{ A} = 60\text{ A}$) [05:50 - 05:58].
* **Margen de seguridad para el ESC [05:55 - 06:00]:**
  * *Oído:* El ESC debe sobredimensionarse para evitar quemarlo por sobrecalentamiento. Para una carga total de 60 A, se debe utilizar un ESC de al menos **65 A** o más [05:55 - 06:00].
* **Pérdida de potencia y respuesta de aceleración [06:41 - 07:45]:**
  * *Visto:* Al mover la perilla del probador de servos [06:45], se observa una latencia visible en la aceleración de los motores.
  * *Oído:* Alimentar dos motores desde un solo juego de cables trifásicos distribuye el amperaje y reduce la potencia total obtenida por motor [07:33 - 07:45], además de causar un retardo Sluggish en la respuesta al acelerador [06:41 - 06:55].

---

### 4. Componentes, Marcas y Configuración de Conexión

* **Componentes utilizados en el experimento:**
  * **Motores:** Motores *brushless outrunner* Turnigy D2205-2300KV CCW [01:08] y motor EMAX 2205 [09:05]. *(En texto en pantalla a los [09:10] se aclara que "2205" refiere a las dimensiones físicas del motor: 22 mm de diámetro del estator por 5 mm de altura).*
  * **Batería:** Batería LiPo de 3 celdas (3S) [02:52 - 02:55].
  * **Controlador:** Probador manual de servos (Servo Tester) azul con potenciómetro rotatorio [02:46, 03:23].
  * **Cableado:** Conexión en paralelo del mazo trifásico saliente del ESC hacia los dos motores usando conectores de "caimán" / puenteado de cables [02:30 - 02:45].

---

### 5. Pruebas Experimentales: Resultados Vistos vs. Oídos

1. **Prueba con 2 motores idénticos (Turnigy D2205) [03:20 - 04:10]:**
   * *Visto:* Ambos motores con hélices azules giran al accionar el potenciómetro [03:40].
   * *Oído:* Sorprendentemente, los dos motores logran girar juntos a baja/media potencia, aunque el ESC comienza a calentarse ligeramente [04:00].
2. **Prueba de fricción / frenado mecánico (Brocha) [04:14 - 05:00] y [07:48 - 08:20]:**
   * *Visto:* El presentador acerca el mango de una brocha de pintar a la tuerca del eje de uno de los motores en movimiento para frenarlo manualmente [04:30 - 04:40].
   * *Oído:* Al aplicar fricción y frenar un motor, **el segundo motor también se frena y se detiene inmediatamente** [04:42 - 04:55, 07:50 - 08:05]. Esto sucede porque el ESC recibe señales confusas/corruptas de conmutación de fase y corta la energía para proteger el sistema [04:48 - 04:58, 08:00 - 08:15].
3. **Prueba con motores de distintas marcas/especificaciones (Turnigy vs. EMAX) [08:35 - 10:45]:**
   * *Visto:* Al conectar dos motores distintos al mismo ESC, solo un motor gira mientras el otro permanece estático o vibra violentamente sin arrancar [08:45 - 09:00, 09:24 - 09:40].
   * *Oído:* Motores con distinta resistencia interna, inductancia o número de polos imantados no pueden funcionar simultáneamente con un solo ESC porque sus frecuencias de conmutación no coinciden [08:50 - 09:10, 10:10 - 10:25].

---

### 6. Seguridad, Errores Comunes y Recomendación para Aviones RC

* **Error común:** Intentar conectar dos motores a un solo ESC para ahorrar peso, espacio o dinero en aeronaves bimotor [00:22, 05:40 - 05:50].
* **Riesgo de seguridad (Single Point of Failure / Único punto de falla) [06:05 - 06:30, 11:15 - 11:40]:**
  * *Oído:* Depender de un solo ESC en un avión bimotor crea un peligro crítico. Si el ESC se quema o si una hélice toca una rama/obstáculo en vuelo y se frena, **ambos motores se apagarán al mismo tiempo**, provocando la pérdida total de empuje y el choque inevitable del avión [06:05 - 06:30, 11:20 - 11:35].
* **Regla de oro/Recomendación práctica para equipar aviones bimotor [06:00, 10:55 - 11:15]:**
  * *Oído:* **Utilizar siempre 1 ESC dedicado para cada motor**. Si falla un variador o un motor en pleno vuelo, el otro motor continuará funcionando independientemente, permitiendo mantener el control de la aeronave y realizar un aterrizaje de emergencia seguro [06:10 - 06:22].
