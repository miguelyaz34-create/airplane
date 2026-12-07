# Como calibrar el ESC de tu aeromodelo / drone de carreras [Extracto curso de aeromodelismo]

- Video: https://www.youtube.com/watch?v=r-N7ryC4ePA
- Resumen generado por Gemini (vio el video completo); puede contener errores.

### Claración previa sobre el contenido del video

Aunque la consulta menciona conceptos generales de aeromodelismo RC (como aerodinámica, fórmulas de sustentación, impresión 3D, física estructural o maniobras de vuelo), **este video en específico no contiene información sobre aerodinámica, ecuaciones físicas, parámetros de impresión 3D, cálculo de carga alar ni técnicas de pilotaje en vuelo**. 

El video es un fragmento instructivo del curso de *Joyplanes.com* enfocado exclusivamente de forma técnica en la **configuración y calibración del variador de velocidad (ESC)** para motores eléctricos *brushless* en modelos de radiocontrol.

---

### Resumen técnico detallado del contenido del video

#### 1. Equipamiento y Componentes Observados
* **Visto en pantalla [00:22 - 00:30]:**
  * **Transmisor (Radio Emisora):** *FlySky FS-i6* [00:22].
  * **Receptor:** Marca *FlySky* (modelo FS-iA6) alimentado por el ESC [00:22 - 00:26].
  * **Variador de Velocidad (ESC):** Marcado comercialmente como **30A LV** (JoyPlanes) [00:24 - 00:28].
  * **Motor:** Motor eléctrico sin escobillas (*brushless* trifásico) conectado al ESC por tres cables [00:22].
  * **Batería:** Batería LiPo conectada mediante un conector **XT60** [00:28 - 00:46].
* **Escenario:** Mesa de trabajo con alfombrilla de corte graduada azul [00:22].
* **Texto en pantalla [00:04 - 00:12, 04:54 - 05:05]:** Overlays con el texto *"MUESTRA DEL CURSO DE AEROMODELISMO MÁS INFO EN JOYPLANES.COM"*.

---

#### 2. Procedimiento Técnico de Calibración del ESC (Paso a Paso)

* **Oído / Explicación [00:00 - 00:20]:** La calibración sincroniza el rango de señal del stick de aceleración (*throttle*) de la emisora con los límites mínimo (0%) y máximo (100%) que reconoce el microcontrolador del ESC.

**Pasos para una calibración correcta:**
1. **Preparación sin energía [00:22 - 00:30]:** El ESC debe estar conectado al motor y al canal de acelerador del receptor, pero con la batería desenganchada (sin corriente en el sistema).
2. **Acelerador al máximo [00:32 - 00:40]:** Se enciende la radio y se desplaza el *stick* de aceleración manualmente hasta la posición superior máxima (100%).
3. **Conexión de alimentación [00:42 - 00:48]:** Se conecta la batería LiPo al conector XT60 del ESC.
4. **Tono de entrada y bajada del stick [00:50 - 00:56]:** El motor emite unos pitidos iniciales (*beeps*). Tan pronto como suenan, se baja inmediatamente la palanca del acelerador al mínimo absoluto (0%).
5. **Guardado y reinicio [01:00 - 01:13, 03:58 - 04:12]:** 
   * **Oído:** El presentador explica que algunos ESCs guardan el rango de forma directa, pero este modelo específico requiere **desconectar la batería y volverla a conectar** para almacenar la configuración en memoria y reiniciar.
   * **Visto [01:02 - 01:13]:** Se desconecta el conector XT60 y se vuelve a enchufar. El motor emite el tono de confirmación final que indica que está listo para operar.

---

#### 3. Errores Comunes, Descalibración y Consecuencias

* **Causa del problema [01:30 - 02:10]:** Si un ESC viene descalibrado de fábrica o desajustado, suele fijar el mínimo real por encima del tope inferior físico del stick, o el máximo por debajo del tope superior.
* **Consecuencias [01:30 - 02:00]:**
  * **Pérdida de resolución:** Reducción drástica en la precisión para controlar las RPM del motor.
  * **Zona muerta inicial:** Se sube el stick de la radio y el motor no arranca hasta llegar a un punto intermedio del recorrido.
  * **Tope prematuro:** El motor alcanza su velocidad máxima a mitad de recorrido del stick, haciendo inútil el resto del movimiento superior.

**Demostración práctica de mala calibración (Experimento en vivo):**
* **Visto [02:16 - 02:35]:** El presentador fuerza una calibración errónea colocando el *stick* al máximo, conectando la batería y bajándolo únicamente hasta la mitad (50% de recorrido) en lugar del punto mínimo real.
* **Resultado comprobado [02:41 - 03:22]:** Al volver a encender, el motor permanece inmóvil durante todo el trayecto inferior del stick (desde 0% hasta 50%). El motor solo inicia el giro cuando la palanca supera el punto medio, demostrando la pérdida de control y respuesta.
* **Solución [03:40 - 04:15]:** Repetir la calibración completa llevando el *stick* desde el 100% hasta el 0% real y reiniciando la alimentación.

---

#### 4. Reglas Prácticas, Seguridad y Multimotores

* **Aviones Bimotores o Multimotores [04:40 - 05:00]:**
  * **Regla práctica / Problema habitual:** Si dos o más ESCs instalados en un avión bimotor no están calibrados exactamente con el mismo rango, un motor arrancará antes que el otro o girará a RPM desiguales para una misma posición del acelerador, generando un empuje asimétrico que desestabiliza el vuelo.
  * **Solución:** Calibrar cada ESC individualmente con la misma emisora antes de instalarlos o sincronizarlos.
* **Banda Muerta de Seguridad (*Deadband*) [04:22 - 04:30]:**
  * **Oído / Visto:** El ESC deja por diseño una pequeña zona muerta al inicio del recorrido inferior del *stick* para garantizar que el motor no se active accidentalmente por ruido de señal o pequeñas variaciones del acelerador cuando se encuentra en reposo.
