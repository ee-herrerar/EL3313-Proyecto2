## Diagrama de Bloques
---
### Diagrama de primer nivel
<p align="center">
  <img src="./Imagenes/DiagramaNivel-N1.svg" alt="Diagrama de Bloques de Primer Nivel" width="75%" />
</p>


**Objetivo**: Proveer una plataforma digital interactiva que ejecute la lógica completa del juego de Ahorcado y coordine la comunicación con el usuario.

**Entradas**:

-CLK (reloj del sistema, 100 MHz).

-RST (señal de reinicio general).

-VDC (alimentación de la tarjeta).

Referencia / Mandos (en este contexto, pulsaciones de botones físicos: BTN_SEL, BTN_OK).

**Salidas**:

-i(t) /  datos seriales UART enviados a la PC.

-Indicadores (señales hacia el LCD, displays de 7 segmentos y buzzer).

**Explicación general**: El sistema representa la tarjeta FPGA como el núcleo que concentra toda la inteligencia del juego. Recibe comandos locales a través de botones y comandos remotos a través de una PC, procesa la lógica del Ahorcado y devuelve la retroalimentación visual (LCD, 7-seg) y sonora (Buzzer).

---

### Diagrama de Segundo Nivel

<p align="center">
  <img src="./Imagenes/DiagramaNivel-N2.svg" alt="Diagrama de Bloques de Segundo Nivel" width="75%" />
</p>

--Bloque: Interfaz de usuario

**Objetivo**: Gestionar la entrada de datos por parte del jugador y la visualización local del estado del juego.

**Entradas**: CLK, RST, pulsaciones de botones físicos.

**Salidas**: Señales de control hacia el bloque de Control Digital; datos para los displays y LCD.

**Explicación general**: Agrupa los periféricos de interacción física (botones, LCD, displays de 7 segmentos). Traduce los pulsos eléctricos en señales lógicas y muestra el estado del juego de forma local.

--Bloque: Control Digital

**Objetivo**: Ejecutar la máquina de estados principal, la lógica de validación de palabras, el temporizador y el protocolo de comunicación.

**Entradas**: Señales de la interfaz de usuario, datos recibidos por UART (desde la PC), CLK, RST.

**Salidas**: Señales de control hacia la interfaz, datos para transmitir por UART, activación de sonido.

**Explicación general**: Es el "cerebro" de la FPGA. Aquí se aloja la FSM (Máquina de Estados Finitos), el generador pseudoaleatorio (LFSR) y la ROM de palabras. Toma todas las decisiones lógicas del juego.

Bloque: Accionamiento y puente H

**Objetivo**: (Para este proyecto) Actuar como la interfaz de comunicación remota y acondicionamiento de señales externas.

**Entradas**: Datos de transmisión UART del control digital; VDC.

**Salidas**: Datos seriales hacia la PC (Aplicación Python).

**Explicación general**: En el contexto del Ahorcado, este bloque abarca el transceptor UART y los drivers eléctricos necesarios para comunicar la FPGA con la computadora (actuando como puente entre ambos).

--Bloque: Sensor de corriente y Carga RL

**Objetivo**: (Para este proyecto) Representar el terminal remoto del jugador (PC) y la retroalimentación del entorno.

**Entradas**: Datos seriales enviados desde la FPGA.

**Salidas**: Letras ingresadas por el usuario (datos recibidos por la FPGA).

**Explicación general**: Representa la Aplicación de PC en Python. Es la carga final del sistema de comunicación, la cual procesa los datos recibidos y genera la entrada del usuario (las letras a adivinar) que vuelven al sistema.


---

### Diagrama de Tercer Nivel

<p align="center">
  <img src="./Imagenes/DiagramaNivel-N3.svg" alt="Diagrama de Bloques de Tercer Nivel" width="75%" />
</p>


En este nivel se detalla la arquitectura interna del sistema de control. A diferencia de una arquitectura basada en software, la lógica del juego "Ahorcado" está implementada en hardware mediante una Máquina de Estados Finitos (FSM) que orquesta a los periféricos y módulos funcionales.

A continuación, se detalla cada bloque que compone este nivel:

--Bloque: FSM (Control Principal)

**Objetivo**: Dirigir el flujo del juego (selección de modo, partida activa, fin de partida) y coordinar el intercambio de datos entre todos los módulos.

**Entradas**: CLK, RESET, datos recibidos desde la PC (vía UART), señales de confirmación/selección (Botones), señal de tiempo agotado (Timer).

**Salidas**: Señales de control para habilitar la ROM, el LFSR, el Timer y los módulos de visualización (LCD, Displays 7-Seg, Sistema de Sonido).

**Explicación general**: Es el cerebro del sistema. Utiliza un diagrama de estados para validar letras, controlar los intentos y determinar el fin del juego. Gobierna cuándo se lee un carácter, cuándo se actualiza la pantalla y cuándo suena el buzzer.

--Bloque: PC APP (Entorno Externo)

**Objetivo**: Proveer la interfaz remota para que el jugador ingrese letras y visualice el estado del juego.

**Entrada**s: Datos UART enviados desde la FPGA.

**Salidas**: Letras ingresadas por el usuario (en formato ASCII).

**Explicación genera**l: Aplicación en Python que actúa como terminal "tonta"; no tiene lógica de juego, solo se comunica con la FPGA.

--Bloque: UART Wrapper / UART MM (Periférico Mapeado en Memoria)

**Objetivo**: Adaptar la comunicación serial asíncrona al bus síncrono del sistema (32 bits).

**Entradas**: Dato RX (desde la PC), write_enable (desde FSM).

**Salidas**: Dato TX (hacia la PC), Dato RX (hacia la FSM).

**Explicación general**: Recibe los bytes de la PC de forma serial y los entrega en paralelo a la FSM. Además, toma los datos que la FSM quiere enviar y los serializa hacia la PC.

--Bloque: ROM (Banco de Palabras)

**Objetivo**: Almacenar de forma permanente el diccionario de palabras secretas disponibles para el juego.

**Entradas**: Índice de palabra (enviado por el LFSR).

**Salidas**: Palabra seleccionada (hacia la FSM para su validación y comparación).

**Explicación general**: Memoria de solo lectura sintetizable que contiene las cadenas de texto (palabras) que el juego puede elegir. No cambia durante la ejecución.

--Bloque: LFSR (Generador Pseudoaleatorio)

**Objetivo**: Generar un número pseudoaleatorio para seleccionar la palabra secreta de la ROM de forma impredecible para el jugador.

**Entradas**: CLK, Habilitación (desde FSM).

**Salidas**: Índice (dirección para la ROM).

**Explicación general**: Utiliza registros de desplazamiento con retroalimentación lineal. Avanza cada vez que inicia una nueva partida para elegir una palabra distinta.

--Bloque: Validación Letras

**Objetivo**: Comparar la letra recibida por UART con las letras de la palabra secreta actual.

**Entradas**: Palabra de la ROM, Letra de la PC.

**Salidas**: Bandera de acierto/error, Posiciones a revelar.

**Explicación general**: Lógica combinacional y secuencial que verifica si la letra ya fue adivinada, si está en la palabra y genera la nueva máscara de visualización (guiones y letras descubiertas).

--Bloque: Timer (Temporizador)

**Objetivo**: Llevar la cuenta regresiva del tiempo límite de la partida (60s fácil / 45s difícil).

**Entradas**: CLK, Reset (desde FSM).

**Salida**: Tiempo restante (hacia Displays), Time_out (hacia FSM).

**Explicación general**: Un contador descendente. Cuando llega a cero, envía una señal a la FSM para declarar la derrota por tiempo.

--Bloques de Salida: LCD, Displays 7-Segmentos y Sistema de Sonido

**Objetivo**: Mostrar la interfaz de usuario y retroalimentar al jugador de forma visual y auditiva.

**Entradas**: Datos y comandos de control (desde FSM).

**Salidas**: Señales físicas (pines del LCD, señales de multiplexación para 7-seg, PWM para buzzer).

**Explicación general**:

---LCD: Muestra la palabra oculta/revelada y los intentos.

---7-Segmentos: Muestra el tiempo restante y el contador de victorias.

---Sistema de Sonido (Buzzer): Emite tonos distintos según si la letra fue correcta, incorrecta o si el juego terminó.

-Bloque: Botones (Entrada de usuario local)

**Objetivo**: Capturar las acciones del jugador (BTN_SEL, BTN_OK).

**Entradas**: Pulsaciones físicas.

**Salidas**: Señal limpia (sin rebotes) hacia la FSM.

**Explicación general**: Permite alternar entre dificultad Fácil/Difícil y confirmar el inicio de la partida.

**Explicación del sistema completo (Nivel 3)**:
El sistema se inicializa esperando la selección de modo (FSM leyendo los Botones). Al confirmar con BTN_OK, la FSM habilita el LFSR, que genera una dirección para extraer una palabra de la ROM. Con la palabra en memoria, el Timer comienza la cuenta regresiva.
Cuando la FSM detecta un dato disponible en el UART MM, toma la letra y la envía al bloque Validación Letras, que compara contra la palabra de la ROM. El resultado actualiza la FSM, que a su vez instruye al LCD para mostrar los aciertos, a los 7-Segmentos para mostrar el tiempo, y al Sistema de Sonido para dar retroalimentación. Si el tiempo llega a cero o se adivina la palabra, la FSM detiene el flujo y notifica por UART a la PC APP.



### PC App

Entradas: letra seleccionada por el jugador y datos recibidos mediante UART desde la FPGA

Salidas: letra validada enviada hacia la FPGA e información mostrada al jugador

Aplicación desarrollada en Python encargada de recibir las letras ingresadas por el jugador, verificar que correspondan a una entrada válida y enviarlas hacia la FPGA mediante la comunicación UART. También recibe desde la FPGA mensajes relacionados con el desarrollo de la partida, como la dificultad seleccionada, si una letra fue correcta o incorrecta y el resultado final del juego, mostrando esta información al jugador.

---

El subsistema de juego es el encargado de manejar la lógica principal del juego, además de gestionar la aplicación utilizada remotamente desde la PC. Este subsistema también se encarga de la comunicación entre la FPGA y la PC App mediante el periférico UART, permitiendo el envío y recepción de información a través de una conexión física por cable.

### FSM del Juego
---
![Diagrama FSM](./Imagenes/FSMDiagrama.png)


|  **Estado Actual**   |                               **Condición de Salto**                               |                                                      **Accion a Realizar**                                                       |                **Salto a Realizar**                 |
| :------------------: | :--------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------: |
| Selección Dificultad |           Se ha iniciado el juego o se ha presionado el botón de RESET.            |                          Se tiene que elegir alguno de los niveles de dificultad: fácil <br>o difícil.                           |                   LlamadaPalabra                    |
|    LlamadaPalabra    |                       Se selecciono el nivel de dificultad.                        |                                    Se realiza una lectura de la palabra desde el modulo ROM.                                     |                    PalabraActiva                    |
|    PalabraActiva     |                    Se recibió correctamente la palabra a usar.                     |                            Se espera la selección de una letra del jugador o que el tiempo se acabe.                             |         ComprobarLetras/<br>GameOver(Lose)          |
|   ComprobarLetras    | El juego se ha iniciado o se ha realizado el procesamiento de la letra presionada. | Se tiene que comprobar que la cantidad de letras restantes sean iguales o diferentes a cero, lo mismo con la cantidad de fallos. | SeleccionLetra/<br>GameOver(LOSE)/<br>GameOver(Win) |
|    LetraCorrecta     |                  La letra presionada se encuentra en la palabra.                   |  Se procesa la letra, desde mostrar la letra en el LCD en los espacios que corresponde hasta bajar el numero de LetrasRestante.  |                   ComprobarLetras                   |
|   LetraIncorrecta    |                 La letra presionada no se encuentra en la palabra.                 |      Se procesa la letra, desde mostrar la letra en el LCD en los espacios que corresponde hasta bajar el numero de Fallos.      |                   ComprobarLetras                   |
|    GameOver(LOSE)    |     El jugador se ha quedado sin Fallos disponibles o se ha acabado el tiempo      |     Se tiene que permanecer en este estado por 3 segundos, seguido de las acciones correspondientes al estado GameOver(LOSE)     |                 SeleccionDificultad                 |
|    GameOver(WIN)     |           El jugador ha logrado adivinar todas las letras de la palabra            |     Se tiene que permanecer en este estado por 3 segundos, seguido de las acciones correspondientes al estado GameOver(WIN)      |                 SeleccionDificultad                 |

---

#### ROM

Entradas: word_index[5:0]

Salidas: palabra[95:0] y largo[4:0]

Módulo encargado de almacenar las 50 palabras disponibles para el juego. A partir del índice recibido selecciona una palabra y entrega tanto sus caracteres como su longitud. Cada palabra utiliza un ancho fijo de 96 bits, suficiente para almacenar hasta 12 caracteres ASCII de 8 bits.

---

#### LFSR

Entradas: clk y rst

Salidas: op[5:0]

Módulo encargado de generar una secuencia pseudoaleatoria de 6 bits utilizada para variar la selección de palabras entre partidas. El registro avanza en cada ciclo de reloj utilizando una realimentación obtenida mediante una operación XOR entre dos bits del registro. Durante el reinicio se utiliza una semilla distinta de cero para evitar que el LFSR permanezca bloqueado en el estado 000000.

---

#### Random_index

Entradas: clk, rst, enable y hardmode

Salidas: word_index[5:0]

Módulo encargado de convertir el valor generado por el LFSR en un índice válido para la ROM. Cuando enable se activa, selecciona y almacena un nuevo índice. En modo fácil permite seleccionar cualquiera de las 50 palabras disponibles, mientras que en modo difícil utiliza únicamente los índices correspondientes a palabras con más de cinco caracteres.

---

#### LetraVali

Entradas: palabra[95:0], largo[4:0] y letra[7:0]

Salidas: acierto y coincidencias[11:0]

Módulo encargado de comparar la letra recibida con cada una de las posiciones válidas de la palabra seleccionada. La salida acierto indica si la letra aparece al menos una vez, mientras que coincidencias[11:0] indica específicamente las posiciones donde fue encontrada.

Por ejemplo, para la palabra CASA, si se recibe la letra A, las posiciones correspondientes a ambas letras A son activadas en coincidencias, permitiendo revelar simultáneamente todas sus apariciones en el LCD.

---

#### Timer

Entradas: clk, rst, hardmode, GameOn y Active

Salidas: TimerS[5:0] y TimeOut

Módulo encargado de controlar el tiempo disponible durante cada partida. Al comenzar una nueva partida carga 60 segundos en modo fácil o 45 segundos en modo difícil. Mientras Active se mantenga activo, realiza la cuenta regresiva una vez por segundo.

Cuando el tiempo llega a cero activa TimeOut, señal utilizada por la máquina de estados para finalizar la partida con una derrota. TimerS contiene el tiempo restante y también es utilizado por el sistema de periféricos para mostrarlo en los displays de 7 segmentos.


### UART
#### Comunicación Serial (UART)
Para establecer el enlace de comunicación bidireccional entre la FPGA y la PC (a través de la aplicación en Python), el sistema utiliza un periférico UART de 32 bits mapeado a memoria. Este bloque integra los núcleos de transmisión (`UART_tx`) y recepción (`UART_rx`) en VHDL con una interfaz SystemVerilog estandarizada.

---

#### UART_GENERADOR_BAUDIOS
Entradas: clk y reset

Salidas: s_tick

Genera el pulso utilizado para la temporalización de los módulos de transmisión y recepción de la UART, utilizando específicamente 115200 baudios. 

---

#### UART_RX

Entradas: clk, reset, rx y s_tick

Salidas: dout[7:0] y rx_done_tick

Recibe la trama de la UART y convierte los datos serializado es el byte paralelo de 8 bits, de esta manera, detecta el bit de inicio y realiza el muestreo de los 8 bits de la información y verifica cuando se recibe el bit que indica la parada. 

---

#### UART_TX

Entradas: clk, reset, tx_start, s_tick y din[7:0]

Salidas: tx y tx_done_tick

Recibe el byte paralelo de 8 bits y se encarga de convertirlo en la trama serializada.

---

#### UART_WRAPPER

Entradas: clk, reset, rx, tx_start y din[7:0]

Salida: tx, dout[7:0], rx_done_tick y tx_done_tick

Es el encargado de integrar los 3 modulos anteriores en un solo dispositivo, proporcionando lo necesario para que se pueda realizar correctamente el enlace serial.

---

#### UART_PERIPH

Entradas: clk, reset, rx, addr, write_data y write_enable

Salidas: tx y read_data

Proporciona una interfaz de registros para el control de la UART

---

#### UART_RX_CONTROL

Entradas: clk, reset y uart_rdata

Salidas: LetraUART[7:0] y NuevaLetra

Consulta de manera constante el periférico de la UART para determinar si se recibió un nuevo byte. Cuando se recibe un dato nuevo, se almacena, limpia la flag y genera un pulso de aviso.

---

#### UART_TX_CONTROL

Entradas: clk, reset, data_byte y interfaz UART

Salidas: Interfaz UART y done

Convierte el identificador de mensaje en una secuencia de caracteres ASCII y los envia

---

#### UART_MM_ARBITER

Entradas: Interfaz de UART_TX_CONTROL y UART_RX_CONTROL, Datos del Periferico

Salidas: Interfaz de UART_PERIPH

Controla el acceso compartido a UART_PERIPH, ademas de determinar si el bus deberia ser utilizado por el RX o TX/

---

#### UART_EVENTOS

Entrdas: clk, reset, GameOn, hardmode, Fallos[2:0], LetrasReveladas[11:0], GameWin, GameLose y mensaje_busy

Salidas: mensaje_start y mensaje_id[2:0]

Detecta los eventos que el mismo juego produce y determina que mensaje tiene que ser enviado a la aplicación de la PC.

---

#### UART_CONTROL

Entradas: clk, reset, rx, mensaje_start y mensaje_id[2:0]

Salidas: tx, LetraUART[7:0], NuevaLetra, mensaje_busy y mensaje_done

Modulo principal de todo el sistema UART, el cual integra todo el resto de los módulos en un solo dispositivo, permitiendo asi la comunicación entre la PC y la FPGA

---

## Subsistema Periféricos
---
---

### Displays 7 Segmentos
---
El módulo `Display7seg` controla cuatro displays de siete segmentos mediante multiplexación. Utiliza un divisor de reloj parametrizable para activar cada dígito de forma secuencial, con una frecuencia de refresco predeterminada de 1000 Hz por dígito.

Los cuatro dígitos muestran dos valores en formato BCD: las unidades y decenas de victorias (`wins_ones` y `wins_tens`), y las unidades y decenas del tiempo restante (`time_ones` y `time_tens`). El módulo también incluye un decodificador BCD a siete segmentos para representar los valores del 0 al 9. Los ánodos y segmentos trabajan con lógica activa en bajo, mientras que el punto decimal permanece apagado.

Controlador de los 4 digitos de 7 segmentos propios de la Basys3 (activos en bajo, tanto segmentos como anodos). Multiplexa los 4 digitos a una tasa de refresco fija derivada del reloj de 100 MHz, de forma imperceptible al ojo humano (sin parpadeo).

Asignacion sugerida (documentar en el informe si se cambia):
-an[3] (mas a la izquierda) -> time_tens   (decenas de segundos restantes)
-an[2]                      -> time_ones   (unidades de segundos restantes)
-an[1]                      -> wins_tens   (decenas de partidas ganadas)
-an[0] (mas a la derecha)   -> wins_ones   (unidades de partidas ganadas)

Cada entrada de digito es un valor BCD de 0 a 9 (4 bits).
seg[6:0] = {g,f,e,d,c,b,a}, activo en bajo (patron estandar deanodo comun). dp se deja siempre apagado (activo en bajo -> '1').

<img width="1026" height="415" alt="Captura de pantalla 2026-09-16 180624" src="https://github.com/user-attachments/assets/baa5b6f9-7490-4831-9d48-fcf6db43c812" />
Diagrama tercer nivel

---------------------------------------------------------
A continuación se procede con el diagrama de cuarto nivel:

a) Nombre del módulo: seven_seg_mux

b) Diagrama modular:

<img width="1026" height="415" alt="Captura de pantalla 2026-09-16 180624" src="https://github.com/user-attachments/assets/baa5b6f9-7490-4831-9d48-fcf6db43c812" />


C) Objetivo: Multiplexar 4 dígitos BCD sobre el único bus de segmentos y las 4 líneas de ánodo de los displays físicos de la Basys3, refrescando a una tasa suficientemente alta para que el ojo humano perciba los 4 dígitos encendidos de forma simultánea.

D) Entradas: 

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| clk | 1 | 	Reloj de sistema|
| rst | 1 | reset sincrono |
| times_tens, times_ones | 4 | 	Dígitos BCD del tiempo restante |
| wins_tens, wins_ones | 4 | 	Dígitos BCD de las partidas ganadas |

E) Salidas: 

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| seg[6:0] | 7 | 	Patrón de segmentos activo en bajo |
| dp | 1 | Punto decimal (siempre apagado) |
| an[3:0] | 4 | Selector de ánodo activo en bajo |

f) Relación con otros módulos: Recibe sus 4 entradas BCD directamente de la FSM de control principal (temporizador de cuenta regresiva y contador de partidas ganadas). No depende de ningún otro periférico local; es un bloque de solo salida hacia el hardware físico de la tarjeta.

g) Explicación de funcionamiento: Un contador de refresco genera un pulso de habilitación (tick_en) cada CLK_FREQ_HZ / REFRESH_HZ ciclos. Ese pulso avanza un contador módulo 4 (digit_sel) que recorre cíclicamente los 4 dígitos. Según el valor de digit_sel, un multiplexor 4:1 selecciona cuál de los 4 valores BCD mostrar y, en paralelo, un decodificador binario a one-hot activa la línea de ánodo correspondiente. El valor BCD seleccionado pasa a un decodificador combinacional que lo traduce al patrón de 7 segmentos.

h) Diseño: Este es el único bloque puramente combinacional de diseño propio del módulo (el resto son contadores y un multiplexor estándar). Segmentos activos en bajo, orden seg = {g,f,e,d,c,b,a}:

<img width="415" height="483" alt="Captura de pantalla 2026-09-16 182059" src="https://github.com/user-attachments/assets/bc659bbe-f4e5-4cb4-a1a1-466ded5da806" />

No requiere simplificación booleana adicional: es una ROM combinacional de 10 entradas válidas, implementada como case en SystemVerilog; el sintetizador la mapea directamente a LUTs.

### Sonido Y LEDs
---
El módulo `Buzzer` genera una onda cuadrada para producir sonidos asociados a los eventos principales del juego. Sus entradas `Acierto`, `Fallo` y `GameOver` activan, respectivamente, los siguientes tonos:

| Evento | Frecuencia | Duración |
| :---: | :---: | :---: |
| Acierto | 2000 Hz | 150 ms |
| Fallo | 500 Hz | 250 ms |
| Game Over | 300 Hz | 1000 ms |

El módulo permite que solo un tono esté activo a la vez y devuelve la salida `buzzer` a cero al finalizar la duración configurada.

El módulo `status_led` utiliza una entrada de dos bits (`game_state`) para indicar visualmente el estado general del juego mediante un banco de 16 LEDs. En el estado de selección de modo se enciende `led[0]`, durante la partida se enciende `led[1]` y al mostrar el resultado final se enciende `led[2]`. Los demás LEDs permanecen apagados.

<img width="1456" height="679" alt="Captura de pantalla 2026-12-08 172206" src="https://github.com/user-attachments/assets/99fef334-acce-47aa-9f3e-e6f947add551" />

Diagrama cuarto  nivel buzzer.


------------------------------------------------------------

<img width="270" height="222" alt="Captura de pantalla 2026-09-16 182416" src="https://github.com/user-attachments/assets/8265f647-53bd-4cef-90d6-a7638f443d8c" />

Diagrama terecer nivel leds.

------------------------------------------------------------

A continuación se procede con el diagrama de cuarto nivel del buzzer:

A) Nombre del módulo: buzzer_driver

B) Diagrama modular:

<img width="1456" height="679" alt="Captura de pantalla 2026-12-08 172206" src="https://github.com/user-attachments/assets/6e4e65e7-3630-481f-b356-ce322793d76b" />


c) Objetivo: Generar una onda cuadrada de frecuencia y duración distintas según el evento del juego recibido (letra correcta, letra incorrecta, victoria, derrota), para alimentar un buzzer pasivo.

D) Entradas: 

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| clk | 1 | 	Reloj de sistema|
| rst | 1 | reset sincrono |
| correct_pulse, incorrect_pulse | 1 | 	pulso de 1 ciclo desde la fsm control |
| win_pulse, lose_pulse | 1 | 	Dpulso de 1 ciclo desde la fsm control |


E) Salidas: 

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| buzzer_pwm  | 1 | 	Onda cuadrada hacia el buzzer pasivo  |


F) Relación con otros módulos: Los 4 pulsos de entrada provienen de la FSM de control principal, generados en el mismo ciclo en que se valida una letra o se determina el resultado de la partida. No depende de ningún otro periférico local.


G) Explicación de funcionamiento: El selector de evento decide, con prioridad fija (correct > incorrect > win > lose), cuál frecuencia (semiperiodo) y duración cargar; también reinicia el tono si llega un nuevo evento mientras uno anterior aún suena. El contador de duración cuenta hacia atrás desde el valor cargado y, al llegar a cero, desactiva el tono. En paralelo, el contador de ciclos cuenta hasta el semiperiodo cargado y, al alcanzarlo, dispara al biestable de salida para que alterne buzzer_pwm, generando así la onda cuadrada de la frecuencia deseada

H9 Diseño: Este bloque no tiene lógica combinacional de diseño propio que amerite una tabla de verdad: es un conjunto de contadores y comparadores numéricos parametrizados. El diseño se documenta en su lugar mediante las fórmulas usadas para calcular los parámetros de cada tono a partir de la frecuencia y duración deseadas:

semiperiodo (ciclos) = CLK_FREQ_HZ / (2 × frecuencia_Hz)


duración   (ciclos) = CLK_FREQ_HZ × (duración_ms / 1000)

<img width="596" height="225" alt="Captura de pantalla 2026-09-16 183833" src="https://github.com/user-attachments/assets/5baf08f6-7f79-41f5-9917-4cdd32c70d73" />

------------------------------------------------------------

A continuación se procede con el diagrama de cuarto nivel del led:

a) Nombre del módulo: status_led

b) Diagrama modular:

<img width="270" height="222" alt="Captura de pantalla 2026-09-16 182416" src="https://github.com/user-attachments/assets/8265f647-53bd-4cef-90d6-a7638f443d8c" />

c) objetivo: indicar, mediante un LED distinto y de forma mutuamente excluyente, en cuál de las 3 fases se encuentra el sistema: selección de modo, partida activa, o resultado final.

d) entradas:

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| game_state | 2 | Código de fase actual del juego |


e) salidas: 

| Señal | Ancho | Descripcion |
| :---: | :---: | :---: |
| led[15:0] | 16 | 		LEDs de la Basys3; solo led[2:0] se usan  |


f) Relación con otros módulos: game_state proviene directamente de la FSM de control principal del juego (Ahorcado); es un bloque puramente de despliegue, sin retroalimentación hacia el resto del sistema.

g) Explicación de funcionamiento:  tres comparadores combinacionales evalúan en paralelo si game_state es igual a cada uno de los 3 códigos válidos, y cada resultado se conecta directamente a un bit distinto de led. Al ser mutuamente excluyentes por construcción, nunca hay más de un LED encendido a la vez.


h) 

<img width="597" height="219" alt="Captura de pantalla 2026-09-16 184250" src="https://github.com/user-attachments/assets/d98fee16-a407-42de-88bc-314821eea4b0" />



### LCD
El subsistema LCD se encarga de mostrar mensajes en la pantalla. Durante la primera etapa de selección de dificultad, alterna entre los mensajes de “FACIL” y “DIFICIL”, permitiendo al usuario elegir entre ambas opciones, al finalizar esta etapa el subsistema se encarga de escribir guiones bajos que representen cada letra de la palabra escogida pseudoaleatoriamente. En la segunda etapa el juego ya ha empezado, aquí el sistema recibe una letra e información referente a la palabra y fallos, de esta forma se va formando la palara conforme el usuario acierte. Finalmente, una vez el juego ha terminado, se le indica al usuario si perdió o gano.

#### Maquinas de estados 
#### Máquina de estados HD44780
Para este diseño se plantea una maquina de estados que se divide en dos secciones importantes. La primera parte es la etapa de configuración del LCD tras el encendido, esta se realiza como prevención en caso de que el circuito interno que se encarga de la configuración inicial no funcione como se espera. La primera etapa inicia en POWER ON y termina en WAIT, durante este recorrido la LCD se configura de la siguiente forma:
-	operación de 8 bits
-	dos líneas
-	cursor apagado
-	incremento a la derecha del cursor
-	fuente de 5x8 puntos
Este proceso es parte del encendido por instrucciones que se indica en la pagina 5 de la hoja de datos del HD44780. La segunda parte inicia al llegar al WAIT, a partir de acá la maquina puede tomar tres caminos, el primero es el de limpiar la pantalla, el segundo es de escritura y el ultimo de enviar el cursor a inicio (home).

<div align="center">
<img src="./Imagenes/FSM LCD.png" width="500" height="700">
</div>

#### Máquina de estados control 
La siguiente máquina de estados se encarga de escribir en la interfaz la información que le envía el top, respetando los tiempos de la LCD.

<div align="center">
<img src="./Imagenes/FSM CONTROL.png" width="500" height="700">
</div>

#### Máquina de estado Top
La siguiente maquina de estados es la que se encarga de la coordinación de todas las secciones del subsistema LCD. A continuación se muestra una breve descripción de los estados: 

| ESTADO | Función |
| :--- | :--- |
| WAIT_INIT | Esta sección espera la finalización de la inicialización por instrucciones e inicia |
| DIFF_CLEAR_SEND | Verifica que el módulo de control se encuentre listo y limpia la pantalla |
| DIFF_CLEAR_WAIT | Inicializa el índice de escritura en la primera posición |
| DIFF_CHAR_SEND | Verifica que el módulo de control se encuentre listo y configura el envío al LCD del carácter correspondiente |
| DIFF_CHAR_WAIT | Una vez completado el envío del carácter anterior, verifica que no se haya terminado de escribir la palabra y selecciona el siguiente carácter a enviar. En caso de haber terminado, se continúa con el flujo de la partida |
| SELECT_WAIT | Espera el inicio de la partida o el cambio de selección de dificultad |
| GAME_CLEAR_SEND | Verifica que el módulo de control se encuentre listo y limpia la pantalla |
| GAME_CLEAR_WAIT | Espera a que finalice la limpieza |
| WORD_ADDR_SEND | Se coloca el cursor al inicio de la pantalla |
| WORD_ADDR_WAIT | Se espera que esté listo el módulo de control, se selecciona el primer carácter y se coloca el cursor al inicio |
| WORD_CHAR_SEND | Se verifica que el LCD no esté ocupado y se envía el carácter correspondiente |
| WORD_CHAR_WAIT | Espera que se escriba el carácter y repite el proceso anterior hasta finalizar la escritura |
| ATT_ADDR_SEND | Envía el cursor a la segunda línea del LCD |
| ATT_ADDR_WAIT | Espera que se finalice la tarea anterior |
| ATT_CHAR_SEND | Envía los caracteres para indicar la cantidad de intentos restantes |
| ATT_CHAR_WAIT | Espera que se finalice la tarea anterior y la repite hasta finalizar la escritura |
| PLAY_WAIT | Se esperan nuevas letras, fallos o el fin de la partida |
| RESULT_CLEAR_SEND | Limpia la pantalla |
| RESULT_CLEAR_WAIT | Se espera la finalización del proceso anterior y se selecciona un nuevo primer carácter |
| RESULT_CHAR_SEND | Se envía el resultado de la partida carácter por carácter |
| RESULT_CHAR_WAIT | Espera que se finalice la tarea anterior y la repite hasta finalizar la escritura |
| RESULT_WAIT | Espera y regresa a la pantalla de dificultad |

<div align="center">
<img src="./Imagenes/FSM TOP.png" width="500" height="500">
</div>

#### Nivel  1
Objetivo: El subsistema de LCD debe recibir las entradas necesarias para cumplir con las funciones que permiten mostrar en la pantalla la dificultad, los intentos, los guiones, las letras acertadas y el resultado de la partida, en este nivel se consideran las entradas y salidas del subsistema como se muestra en la imagen.
Explicación general: para la primera etapa de elección de dificultad el sistema general deberá proveer al subsistema LCD con el estado actual de la dificultad, esto para que el periférico puede mostrar las opciones a elegir. Una vez inicia el juego es necesaria información relacionada a la palabra como el largo y las letras acertadas, también se recibe información de los fallos que cometa el usuario y una señal de inicio. Finalmente, se le comunica al subsistema si el usuario gano o perdió. Esta información deberá ser procesada y convertida en un bus de datos o comandos para ser enviado al LCD junto a un pulso de enable. 

<div align="center">
<img src="./Imagenes/Primer nivel LCD.png" width="500" height="500">
</div>

#### Nivel 2
Para el nivel 2 se muestra un diagrama simplificado del nivel 3 puesto que sus objetivos y construcción es similar. 

<div align="center">
<img src="./Imagenes/Segundo nivel LCD.png" width="500" height="700">
</div>

#### Nivel 3
Objetivo: el subsistema debe procesar las entradas de forma que se sea capaz de mostrar opciones de juego, el flujo de este y el resultado final, además, se solicita que este tenga una interfaz de 32 bits que permita la lectura y escritura según el registro seleccionado. El subsistema también debe lograr respetar los tiempos de ejecución de instrucciones de la pantalla.
Explicación general: este subsistema esta conformado por varias máquinas de estados las cuales se explican más a detalle en la sección anterior. En conjunto se encargan del procesamiento y control de los datos para que puedan ser enviados a la salida, ordenando y coordinando la información que necesita la LCD para procesar datos e instrucciones. 

<div align="center">
<img src="./Imagenes/Tercer nivel LCD.png" width="500" height="700">
</div>

#### Nivel 4
##### Modulo Top
Este modulo se encarga de recibir las entradas del sistema del juego y pasarlas a la pantalla carácter por carácter, también se encarga de enviar la información al controlador para que se realice posteriormente la espera entre instrucciones. Este modulo decide cuando y que se realizara posteriormente, ya que sigue el flujo del juego desde la selección de dificultada hasta la muestra de resultado.
##### Modulo FSM
El siguiente modulo se encarga de la inicialización por instrucciones del dispositivo y de realizar la espera entre instrucciones, además de que las recibe desde la interfaz y las envía al modulo top. Este puede recibir instrucciones de borrado de pantalla, escritura y regresar el cursor a inicio, también inicializa los contadores para que generen una señal enable. Al ser una FSM su diseño se baso principalmente en las instrucciones y funcionalidad mostrada en la hoja de datos.
##### Modulo control 
Este modulo se encarga de empaquetar la información en registros de 32 bits para ser enviados a la interfaz, además de controlar sus entradas como el addr o el write_enable. Este recibe las instrucciones o datos del modulo top y coordina su almacenamiento en los registros. También se comunica con la interfaz para cerciorarse de que se puede continuar con la escritura.
##### Módulo interfaz
Este módulo permite la lectura y escritura de los registros para conectar el módulo de control con la FSM. Para realizar estas operaciones se utiliza la dirección addr, que permite seleccionar el registro correspondiente, mientras que las señales de escritura y los datos determinan la operación que se desea realizar.

<div align="center">
<img src="./Imagenes/Tercer nivel LCD.png" width="500" height="500">
</div>

### Botones
---
El módulo `Botones` recibe las entradas físicas de los botones de selección (`BTN_SEL`) y confirmación (`BTN_OK`). Antes de generar las señales de control, las entradas pasan por una etapa de sincronización para reducir el riesgo de metaestabilidad y por un filtro antirrebote implementado mediante el módulo `Debouncer`.

Después del filtrado, el módulo detecta el flanco de subida de cada botón y genera un pulso de un ciclo de reloj. Las salidas `btn_sel_pulsado` y `btn_ok_pulsado` corresponden, respectivamente, a los botones de selección y confirmación.

## Estrategia de implementación

El desarrollo del sistema se plantea mediante una metodología modular e incremental. Esta estrategia permite implementar y verificar cada subsistema de manera independiente antes de realizar la integración completa en la FPGA. De esta forma, se facilita la identificación de errores y se reduce la complejidad de depuración durante las etapas de integración.

La implementación se divide en las siguientes etapas:

### 1. Diseño de la arquitectura general

Inicialmente se define la arquitectura del sistema y la distribución de responsabilidades entre los diferentes subsistemas. Se identifican las interfaces entre la lógica principal del juego, el módulo de comunicación UART, la aplicación de PC y los periféricos físicos de la FPGA.

A partir de esta arquitectura se establecen los diagramas de bloques de primer, segundo y tercer nivel, que permiten representar progresivamente la estructura y las conexiones del diseño.

### 2. Implementación de la lógica principal del juego

Se desarrolla el subsistema encargado de administrar las reglas del Ahorcado. Para ello, se implementan la máquina de estados principal, la ROM de palabras, el generador pseudoaleatorio LFSR, el selector de índices, el comparador de letras y el temporizador.

La implementación debe permitir seleccionar la dificultad, obtener una palabra, procesar las letras ingresadas, actualizar los intentos disponibles y determinar las condiciones de victoria o derrota.

### 3. Implementación de la comunicación UART

Se desarrolla la interfaz de comunicación serial entre la FPGA y la aplicación de PC. Esta etapa comprende los módulos de transmisión y recepción, el generador de baudios, la interfaz de registros y los módulos de control de mensajes y eventos.

Se establece una velocidad de comunicación de 115200 baudios y se define el intercambio de información necesario para recibir letras desde la aplicación y transmitir los eventos del juego hacia la computadora.

### 4. Implementación de los periféricos

Se desarrollan los módulos encargados de interactuar con los dispositivos físicos de la Basys 3. Se incluyen el controlador LCD, los displays de siete segmentos, los LEDs, el buzzer y el procesamiento de los botones.

Cada periférico debe contar con una interfaz definida para recibir la información correspondiente desde la lógica principal y mostrar o representar el estado del juego.

### 5. Desarrollo de la aplicación de PC

Se implementa una aplicación en Python encargada de proporcionar la interfaz de interacción con el jugador. Esta aplicación permite ingresar letras, establecer la comunicación serial con la FPGA y mostrar los mensajes recibidos durante el desarrollo de la partida.

También se contempla la validación de las entradas del usuario para evitar el envío de caracteres que no correspondan a las condiciones establecidas por el juego.

### 6. Integración del sistema

Una vez desarrollados los subsistemas, se realiza su conexión mediante las interfaces previamente definidas. Se integran la lógica principal del juego, la comunicación UART, los periféricos y la aplicación de PC.

En esta etapa se verifica especialmente la correcta transferencia de información entre módulos, la sincronización de las señales de control y la correspondencia entre los eventos del juego y las acciones realizadas por los periféricos.

### 7. Validación final

Finalmente, se realizan pruebas de funcionamiento sobre el sistema integrado. Se comprueba que el jugador pueda desarrollar una partida completa desde la aplicación de PC, que la FPGA procese correctamente las letras recibidas y que los periféricos representen los estados y resultados correspondientes.

Las pruebas se complementan con simulaciones de los módulos individuales y testbenches autoverificables, permitiendo comprobar tanto el comportamiento interno como la integración general del diseño.

## Plan de pruebas y validación

La validación del sistema se organiza en dos niveles: pruebas individuales de los módulos y pruebas de integración. Las primeras permiten comprobar el funcionamiento de cada bloque de manera independiente, mientras que las segundas verifican que los subsistemas intercambien correctamente la información durante una partida completa.

### 1. Pruebas de los módulos individuales

| Módulo | Prueba | Resultado esperado |
|---|---|---|
| ROM | Aplicar diferentes valores de `word_index`. | Entregar la palabra correspondiente y su longitud correcta. |
| LFSR | Observar la secuencia generada después del reinicio. | Generar una secuencia pseudoaleatoria que no permanezca bloqueada en cero. |
| Random_index | Probar la selección en modo fácil y difícil. | Obtener índices válidos para la dificultad seleccionada. |
| LetraVali | Comparar letras presentes y ausentes en una palabra. | Indicar correctamente los aciertos y las posiciones coincidentes. |
| Timer | Iniciar partidas en ambas dificultades. | Cargar 60 segundos en fácil y 45 segundos en difícil, y activar `TimeOut` al llegar a cero. |
| FSM del juego | Aplicar diferentes secuencias de entradas. | Realizar correctamente las transiciones entre selección, partida, comprobación y resultado. |
| UART_RX | Enviar tramas seriales con diferentes caracteres. | Recuperar correctamente los bytes recibidos. |
| UART_TX | Solicitar la transmisión de diferentes bytes. | Generar tramas seriales válidas. |
| UART_PERIPH | Realizar operaciones de lectura y escritura. | Acceder correctamente a los registros de la interfaz. |
| Display7seg | Aplicar diferentes valores BCD. | Mostrar correctamente los dígitos mediante multiplexación. |
| Buzzer | Activar las entradas correspondientes a cada evento. | Generar los tonos y duraciones establecidos. |
| status_led | Aplicar los diferentes estados del juego. | Encender el indicador correspondiente a cada fase. |
| LCD | Enviar comandos y caracteres de escritura. | Inicializar correctamente la pantalla y mostrar la información solicitada. |
| Botones | Aplicar pulsaciones con rebote. | Generar un único pulso de control por pulsación válida. |

### 2. Pruebas de integración

Una vez verificados los módulos individuales, se realizan pruebas para comprobar el funcionamiento conjunto de los subsistemas.

| Prueba | Procedimiento | Resultado esperado |
|---|---|---|
| Selección de dificultad | Iniciar el juego y seleccionar cada dificultad. | Configurar correctamente el modo fácil o difícil y mostrar la selección en el LCD. |
| Selección de palabra | Iniciar una partida en cada dificultad. | Obtener una palabra válida de la ROM de acuerdo con el modo seleccionado. |
| Letra correcta | Enviar una letra que aparezca en la palabra seleccionada. | Revelar todas las coincidencias y actualizar los intentos restantes. |
| Letra incorrecta | Enviar una letra que no aparezca en la palabra. | Incrementar el contador de fallos y actualizar los indicadores correspondientes. |
| Letra repetida | Enviar nuevamente una letra previamente procesada. | Ignorar la repetición sin penalizar al jugador. |
| Victoria | Ingresar todas las letras necesarias para completar la palabra. | Finalizar la partida y mostrar el mensaje de victoria. |
| Derrota | Acumular seis letras incorrectas. | Finalizar la partida y mostrar el mensaje de derrota. |
| Temporizador | Mantener una partida activa hasta agotar el tiempo. | Finalizar la partida cuando el contador llegue a cero. |
| Comunicación UART | Intercambiar letras y mensajes entre la aplicación de PC y la FPGA. | Recibir correctamente las entradas y mostrar los eventos correspondientes. |
| Periféricos | Ejecutar diferentes eventos durante una partida. | Actualizar correctamente el LCD, los displays, los LEDs y el buzzer. |
| Reinicio | Reiniciar el juego después de una partida finalizada. | Regresar al estado de selección de dificultad y permitir una nueva partida. |

### 3. Criterios de aceptación

Se considera que una prueba es satisfactoria cuando el módulo o sistema produce el comportamiento esperado para las entradas aplicadas y no presenta errores en las condiciones verificadas.

Para las pruebas individuales se comprueba la correspondencia entre las entradas, las salidas y las transiciones de estado. Para las pruebas de integración se verifica que la información se transmita correctamente entre la FPGA, sus periféricos y la aplicación de PC.

La validación se respalda mediante simulaciones, testbenches autoverificables, observación de señales y pruebas funcionales sobre la tarjeta Basys 3. Los resultados obtenidos se documentan mediante mensajes de aprobación, formas de onda y evidencias de funcionamiento, según corresponda.
