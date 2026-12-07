# Flight Controllers | Basic operation explained for beginners

- Video: https://www.youtube.com/watch?v=9vvuh7TVVgI
- Resumen generado por Gemini (vio el video completo); puede contener errores.

Este video se centra **exclusivamente en las tarjetas controladoras de vuelo (*Flight Controllers / FC*)**, sus componentes electrónicos, conexiones, sensores, puertos y su aplicación para estabilizar y automatizar el vuelo de drones y aviones RC.

---

### ⚠️ Lo que el video NO contiene
Para el diseño, cálculo e impresión 3D de un avión RC, **el video NO enseña ni menciona**:
* Fórmulas de aerodinámica o física (sustentación, arrastre, carga alar, centro de gravedad).
* Cálculos de dimensionamiento (relación empuje-peso, elección de KV de motor, tamaño de hélice o batería).
* Materiales ni técnicas de construcción/impresión 3D (balsa, Foam, filamentos PLA/LW-PLA).

---

### 1. Modelos de Tarjetas Controladoras de Vuelo y Procesadores
* **Naze32**: *(Visto montado en el dron en [01:10])* Placa de tecnología más antigua y velocidad de procesamiento de ciclo (*looptime*) de aproximadamente **1000 Hz (1 kHz)** [01:25, 06:45]. Aunque los softwares modernos avanzan hacia procesadores más rápidos, se recomienda para principiantes por su bajo costo [01:40, 02:05].
* **F3**: *(Visto en empaque cerrado en [00:30])* Generación con mayor poder de cálculo y velocidad de ciclo superior a los 1000 Hz, capaz de procesar algoritmos más complejos [00:40, 01:50, 06:40].
* **CC3D Mini**: *(Visto en [07:55] dentro de su carcasa plástica protectora blanca)* Tarjeta de tamaño muy compacto y económica, aunque no cuenta con los orificios estándar de montaje en separadores de nylon [08:10, 08:25].
* **Montaje Estándar**: Las placas estándar usan perforaciones idénticas para montarse apiladas sobre separadores de nylon negro justo encima de la placa de distribución de potencia (*PDB*) [07:25 - 07:45].

---

### 2. Sensores e Inteligencia de Vuelo
* **Giroscopio y Acelerómetro**: La placa integra sensores microscópicos que detectan la inclinación (ángulos de pabeo/alabeo) y la aceleración en los ejes [05:58 - 06:25].
* **Cálculo de Estabilización**: El giroscopio informa la orientación a la placa miles de veces por segundo; el microprocesador procesa estos datos junto con las órdenes de la emisora para enviar correcciones a los motores/servos y mantener la aeronave estable [06:30 - 07:10].

---

### 3. Conexiones Eléctricas, Seguridad y Errores Comunes
* **Conexión de los Variadores (ESC)**: La placa dispone de salidas numeradas del 1 al 6 para enviar señales de control a los ESCs de los motores [03:35 - 03:50].
* **⚠️ Regla Crítica de Alimentación y BEC (Error común)**:
  * *Lo que se escucha [04:30 - 04:45]*: Si utilizas ESCs que cuentan con regulador de voltaje (*BEC* integrado con 3 cables: señal, positivo y negativo), **SOLO UN ESC debe suministrar energía positiva a la tarjeta controladora de vuelo**. Conectar los cables de alimentación positiva de múltiples ESCs simultáneamente a la FC puede provocar un **cortocircuito o dañar internamente la placa**.
  * *Recomendación*: Utilizar ESCs de tipo **OPTO** (sin salida de voltaje/BEC) [04:50] y alimentar la tarjeta mediante un cable dedicado/independiente con voltaje regulado desde la PDB [03:55, 04:45].

---

### 4. Receptores, Protocolos y Puertos de Comunicación
* **Receptor FrSky XSR y Protocolo S.BUS**: *(Visto en [02:21])* Se conecta a la FC utilizando el protocolo **S.BUS**, el cual permite transmitir la señal de todos los canales de la emisora hacia la tarjeta a través de **un solo cable de datos** [02:25 - 02:40].
* **Puertos UART (Hardware Serial)**: Puertos físicos integrados con pines **RX** (Receptor) y **TX** (Transmisor) [10:05]. El UART1 suele reservarse para la conexión USB a la computadora, mientras que otros UARTs conectan el receptor S.BUS/iBUS o módulos GPS [08:55 - 09:20].
* **SoftSerial (Software Serial)**: Puertos serie emulados mediante el software de la placa. Tienen una velocidad de transmisión menor que los UART y son recomendables para enviar datos de telemetría [09:25 - 09:55].
* **Telemetría y Monitor de Voltaje**: Un cable conectado directamente a la toma de corriente/batería en la PDB mide el voltaje y lo transmite por telemetría a la pantalla de la emisora del piloto [02:45 - 03:05].

---

### 5. Componentes Auxiliares y Flasheo de Firmware
* **Buzzer (Zumbador)**: *(Visto en [03:08])* Pequeño altavoz que indica estados (armado/modos de vuelo). Su función principal de seguridad es servir como **localizador de modelo perdido**: se activa manualmente desde la emisora o de forma automática si la aeronave pierde la señal del radiocontrol (*Failsafe*) [03:10 - 03:30].
* **Pads/Botón de Boot (Reboot)**: *(Pads metálicos vistos en [11:10])* Puentes metálicos o botón físico que se deben cortocircuitar al conectar el cable USB a la computadora si la tarjeta pierde la configuración o se desprograma, permitiendo forzar el modo DFU para flashear/recuperar el firmware [11:15 - 11:45].
* **Software de Configuración**: Programas de código abierto como **Betaflight** o **Cleanflight** permiten ajustar la programación desde la PC y guardarla en la memoria del microprocesador de la placa [05:20 - 05:45].

---

### 6. Aplicación Directa para Aviones RC
Aunque las tarjetas FC son populares en multirrotores, al instalarse en un avión RC aportan las siguientes ventajas [11:50 - 12:30]:
1. **Estabilización Automática**: Corrige turbulencias de viento de forma automática [11:50].
2. **Piloto Automático y Navegación**: Si se le añade un **GPS** y un **Magnetómetro (brújula digital)** conectados a los puertos UART, la tarjeta se puede configurar por software para ejecutar vuelo autónomo [12:00 - 12:15].
3. **Regreso a Casa (*Return to Home / RTH*)**: Permite que el avión regrese y aterrice de forma segura en el punto de despegue al activar un interruptor o al perder señal de radio [12:20].
