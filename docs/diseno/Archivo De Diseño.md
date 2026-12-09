## Diagrama de Bloques
---
### Diagrama de primer nivel
<p align="center">
  <img src="./Imagenes/P2C-DN1.png" alt="Diagrama de Bloques de Primer Nivel" width="75%" />
</p>


##### Objetivo del bloque general

Implementar el juego de Ahorcado en la FPGA Basys 3, concentrando en ella la lógica de la partida y coordinando la interacción local con la comunicación serial con la aplicación de PC.

##### Entradas

| Entrada | Origen | Función |
|---|---|---|
| CLK | Oscilador de la Basys 3 | Reloj principal de 100 MHz del sistema. |
| RST | Señal de reinicio de la FPGA | Inicializa el sistema y la lógica de la partida. |
| BTN_SEL y BTN_OK | Pulsadores de la Basys 3 | Permiten seleccionar la dificultad y confirmar el inicio de la partida. |
| UART RX | Aplicación de PC | Recibe las letras enviadas al juego. |

##### Salidas

| Salida | Destino | Función |
|---|---|---|
| UART TX | Aplicación de PC | Envía mensajes con el estado y los resultados de la partida. |
| LCD | Pantalla LCD | Muestra información de la partida, como la palabra y los intentos. |
| Display de 7 segmentos | Basys 3 | Presenta información numérica del juego, incluido el tiempo y el contador de victorias. |
| LED | Basys 3 | Indica estados de la partida. |
| Buzzer | Basys 3 | Proporciona retroalimentación sonora durante el juego. |

##### Explicación general

El diagrama de primer nivel representa el sistema completo como una FPGA que ejecuta la lógica del Ahorcado. El jugador puede seleccionar la dificultad e iniciar la partida mediante los pulsadores, mientras que ingresa letras y recibe mensajes mediante la aplicación de PC conectada por UART. La FPGA administra la partida y actualiza los periféricos locales, sin detallar todavía la organización interna de sus módulos.

---

### Diagrama de Segundo Nivel

<p align="center">
  <img src="./Imagenes/P2C-DN2.png" alt="Diagrama de Bloques de Segundo Nivel" width="75%" />
</p>

##### Objetivo del bloque general

Descomponer el sistema en bloques funcionales que separan la interacción local, el control del juego, la comunicación UART y la aplicación de PC.

##### Entradas

| Entrada | Origen | Función |
|---|---|---|
| CLK | Oscilador de la Basys 3 | Sincroniza los módulos digitales del sistema. |
| RST | Señal de reinicio de la FPGA | Inicializa el control del juego y los periféricos. |
| BTN_SEL y BTN_OK | Interfaz de usuario local | Permiten seleccionar la dificultad y confirmar el inicio de la partida. |
| Datos UART RX | Aplicación de PC, a través del bloque de Comunicación UART | Entrega al Control Digital las letras recibidas. |

##### Salidas

| Salida | Destino | Función |
|---|---|---|
| Datos UART TX | Aplicación de PC, a través del bloque de Comunicación UART | Transmite mensajes generados por el Control Digital. |
| Señales de visualización | LCD y display de 7 segmentos de la interfaz de usuario | Presentan información del estado de la partida. |
| Señal de sonido | Buzzer de la interfaz de usuario | Emite retroalimentación sonora asociada al juego. |
| Señales de estado | LED de la Basys 3 | Indican estados de la partida. |

##### Explicación general

En el segundo nivel, la FPGA se organiza en una Interfaz de usuario, un bloque de Control Digital y un bloque de Comunicación UART, conectados con la aplicación de PC. La interfaz agrupa la interacción y la presentación local; el Control Digital ejecuta la lógica de la partida; y la Comunicación UART intercambia datos con la aplicación. La aplicación funciona como terminal para el jugador, mientras que las reglas del juego permanecen en la FPGA.

#### Descripción de los bloques

#### Bloque: Interfaz de usuario

Este bloque gestiona la entrada de datos del jugador y la visualización local del estado del juego. Agrupa los periféricos de interacción física (botones, LCD y displays de 7 segmentos), recibe CLK, RST y las pulsaciones de los botones físicos, traduce los pulsos eléctricos en señales lógicas y genera señales de control para el bloque de Control Digital, además de datos para los displays y el LCD. De esta manera, muestra localmente el estado del juego.

#### Bloque: Control Digital

Este bloque es el "cerebro" de la FPGA y ejecuta la máquina de estados principal, la lógica de validación de palabras, el temporizador y el protocolo de comunicación. Aloja la FSM (Máquina de Estados Finitos), el generador pseudoaleatorio (LFSR) y la ROM de palabras. Recibe señales de la interfaz de usuario, datos recibidos por UART desde la PC, CLK y RST; con ellos toma las decisiones lógicas del juego y genera señales de control hacia la interfaz, datos para transmitir por UART y la activación del sonido.

#### Bloque: Comunicación UART

Este bloque permite la comunicación serial bidireccional entre la FPGA y la PC. Recibe datos seriales enviados desde la aplicación de PC y los entrega al Control Digital; también recibe los datos que este debe transmitir y los envía hacia la PC.

#### Bloque: PC App

Este bloque representa la aplicación de PC en Python, que actúa como terminal remoto del jugador. Recibe los datos seriales enviados desde la FPGA y devuelve las letras ingresadas por el usuario para que el juego las procese.


---

### Diagrama de Tercer Nivel

<p align="center">
  <img src="./Imagenes/P2C-DN3.png" alt="Diagrama de Bloques de Tercer Nivel" width="75%" />
</p>


##### Objetivo del bloque general

Detallar la arquitectura interna del Control Digital y mostrar cómo la FSM coordina los módulos que seleccionan la palabra, validan las letras, controlan el tiempo y actualizan las interfaces del juego.

##### Entradas

| Entrada | Origen | Función |
|---|---|---|
| CLK | Oscilador de la Basys 3 | Sincroniza la FSM y los módulos secuenciales. |
| RESET | Señal de reinicio | Lleva la FSM y los módulos al estado inicial. |
| BTN_SEL y BTN_OK | Bloque de Botones | Permiten seleccionar la dificultad y confirmar el inicio de la partida. |
| Datos UART RX | UART Wrapper / UART MM | Proporciona a la FSM las letras recibidas desde la aplicación de PC. |
| `TimeOut` | Timer | Informa a la FSM que el tiempo de la partida llegó a cero. |

##### Salidas

| Salida | Destino | Función |
|---|---|---|
| Índice de palabra | ROM | Selecciona la palabra que se utilizará en la partida. |
| Palabra y letra recibida | Bloque Validación Letras | Permite determinar si la letra ingresada coincide con la palabra secreta. |
| Señales de control y estado | Timer, LCD, displays, sistema de sonido y LED | Controlan el tiempo y actualizan los indicadores según el desarrollo de la partida. |
| Datos UART TX | UART Wrapper / UART MM y aplicación de PC | Notifica el estado y el resultado de la partida. |

##### Explicación general

La lógica del juego está implementada en hardware y coordinada por una Máquina de Estados Finitos (FSM). La FSM procesa las entradas de los botones y de UART, obtiene una palabra de la ROM mediante el LFSR y utiliza el bloque de Validación Letras para evaluar cada intento. También coordina el Timer y los módulos de salida para reflejar el avance y el resultado de la partida.

#### Descripción de los bloques

A continuación, se detalla cada bloque que compone este nivel:

#### Bloque: FSM (Control Principal)

La FSM dirige el flujo del juego (selección de modo, partida activa y fin de partida) y coordina el intercambio de datos entre todos los módulos. Utiliza un diagrama de estados para validar letras, controlar los intentos y determinar el fin del juego. Recibe CLK, RESET, datos desde la PC vía UART, señales de confirmación y selección de los botones, y la señal de tiempo agotado del Timer; con estas entradas controla la habilitación de la ROM, el LFSR, el Timer y los módulos de visualización (LCD, displays de 7 segmentos y sistema de sonido). También gobierna cuándo se lee un carácter, cuándo se actualiza la pantalla y cuándo suena el buzzer.

#### Bloque: PC APP (Entorno Externo)

Este bloque provee la interfaz remota para que el jugador ingrese letras y visualice el estado del juego. Es una aplicación en Python que actúa como terminal "tonta": no tiene lógica de juego y solo se comunica con la FPGA. Recibe datos UART enviados desde la FPGA y devuelve las letras ingresadas por el usuario en formato ASCII.

#### Bloque: UART Wrapper / UART MM (Periférico Mapeado en Memoria)

Este bloque adapta la comunicación serial asíncrona al bus síncrono del sistema (32 bits). Recibe los bytes de la PC de forma serial y los entrega en paralelo a la FSM: recibe el dato RX desde la PC y write_enable desde la FSM, y entrega el dato TX hacia la PC y el dato RX hacia la FSM. Además, toma los datos que la FSM quiere enviar y los serializa hacia la PC.

#### Bloque: ROM (Banco de Palabras)

La ROM es una memoria de solo lectura sintetizable que almacena de forma permanente el diccionario de palabras secretas disponibles para el juego. Recibe el índice de palabra enviado por el LFSR y entrega la palabra seleccionada a la FSM para su validación y comparación. Contiene las cadenas de texto que el juego puede elegir y no cambia durante la ejecución.

#### Bloque: LFSR (Generador Pseudoaleatorio)

El LFSR genera un número pseudoaleatorio para seleccionar la palabra secreta de la ROM de forma impredecible para el jugador. Utiliza registros de desplazamiento con retroalimentación lineal y recibe CLK y la habilitación desde la FSM. Produce el índice (dirección para la ROM) y avanza cada vez que inicia una nueva partida para elegir una palabra distinta.

#### Bloque: Validación Letras

Este bloque contiene lógica combinacional y secuencial que compara la letra recibida por UART con las letras de la palabra secreta actual. Recibe la palabra de la ROM y la letra de la PC, verifica si la letra ya fue adivinada y si está en la palabra, y produce una bandera de acierto o error junto con las posiciones que se deben revelar y la nueva máscara de visualización (guiones y letras descubiertas).

#### Bloque: Timer (Temporizador)

El Timer es un contador descendente que lleva la cuenta del tiempo límite de la partida (60 s en modo fácil y 45 s en modo difícil). Recibe CLK y Reset desde la FSM; sus salidas son el tiempo restante, enviado a los displays, y `TimeOut`, enviado a la FSM. Cuando llega a cero, envía una señal a la FSM para declarar la derrota por tiempo.

#### Bloques de Salida: LCD, Displays 7-Segmentos y Sistema de Sonido

Estos bloques muestran la interfaz de usuario y ofrecen retroalimentación visual y auditiva. Reciben datos y comandos de control desde la FSM, y generan las señales físicas correspondientes: pines del LCD, señales de multiplexación para los displays de 7 segmentos y PWM para el buzzer. El LCD muestra la palabra oculta/revelada y los intentos; los displays de 7 segmentos muestran el tiempo restante y el contador de victorias; y el sistema de sonido (buzzer) emite tonos distintos según si la letra fue correcta, incorrecta o si el juego terminó.

#### Bloque: Botones (Entrada de usuario local)

Este bloque captura las acciones del jugador mediante BTN_SEL y BTN_OK. Recibe las pulsaciones físicas y envía a la FSM una señal limpia, sin rebotes. Permite alternar entre dificultad Fácil/Difícil y confirmar el inicio de la partida.

**Explicación del sistema completo (Nivel 3)**:
El sistema se inicializa esperando la selección de modo (FSM leyendo los Botones). Al confirmar con BTN_OK, la FSM habilita el LFSR, que genera una dirección para extraer una palabra de la ROM. Con la palabra en memoria, el Timer comienza la cuenta regresiva.
Cuando la FSM detecta un dato disponible en el UART MM, toma la letra y la envía al bloque Validación Letras, que compara contra la palabra de la ROM. El resultado actualiza la FSM, que a su vez instruye al LCD para mostrar los aciertos, a los 7-Segmentos para mostrar el tiempo, y al Sistema de Sonido para dar retroalimentación. Si el tiempo llega a cero o se adivina la palabra, la FSM detiene el flujo y notifica por UART a la PC APP.

### Diagrama de Cuarto Nivel

<p align="center">
  <img src="./Imagenes/P2-D4.drawio.png" alt="Diagrama de Bloques de Cuarto Nivel" width="75%" />
</p>

Las conexiones de las tablas siguientes se basan en las instancias y señales de `TOP_GLOBAL`, `Top_Juego` y `TOP_PERI`; los espacios de diagrama quedan reservados para incorporar los dibujos modulares. Los nombres de módulos y señales se mantienen como aparecen en SystemVerilog.

#### Conexiones entre bloques

| Bloque de origen | Señales/conexión | Bloque de destino | Módulos SystemVerilog involucrados |
|---|---|---|---|
| Botones físicos | `BTN_SEL_RAW`, `BTN_OK_RAW` | Botones, y luego FSM | `TOP_PERI` instancia `Botones`; conecta `BTN_SEL` y `BTN_OK` a `Top_Juego` y `FSM_Juego`. |
| PC App | UART serial de entrada y salida | Control UART | `uart_rx` y `uart_tx` de `TOP_GLOBAL` conectan con `UART_CONTROL`; la PC App utiliza el puerto serie. |
| Control UART | `LetraUART`, `NuevaLetra` | FSM | `UART_CONTROL` entrega estos puertos a `Top_Juego`, que los conecta a `FSM_Juego`. |
| FSM | `SeleccionarPalabra`, `hardmode` | Selección de palabra | `FSM_Juego` controla `Random_index` a través de `Top_Juego`. |
| Selección de palabra | `word_index` | ROM | `Random_index` entrega `word_index` a `ROM`. |
| ROM | `PalabraActual`, `LargoPalabra` | FSM y Validación Letras | `Top_Juego` conecta las salidas de `ROM` a `FSM_Juego` y `LetraVali`. |
| FSM | `LetraActual` | Validación Letras | `Top_Juego` conecta la letra almacenada por `FSM_Juego` a `LetraVali`. |
| Validación Letras | `Acierto`, `Coincidencias` | FSM | `Top_Juego` conecta estas salidas de `LetraVali` a `FSM_Juego`. |
| FSM | `GameOn`, `Active`, `hardmode` | Timer | `Top_Juego` conecta estas señales, junto con `clk` y `RESET`, a `Timer`. |
| Timer | `TimerS`, `TimeOut` | Periféricos y FSM | `TimerS` sale de `Top_Juego` hacia `TOP_PERI`; `TimeOut` vuelve a `FSM_Juego`. |
| FSM / estado del juego | `Fallos`, `GameOn`, `GameWin`, `GameLose`, `PalabraActual`, `LargoPalabra`, `LetrasReveladas` | LCD, display, sonido y LEDs | `TOP_GLOBAL` pasa estas salidas de `Top_Juego` a `TOP_PERI`, que las distribuye a los periféricos. |
| LCD | `lcd_rs`, `lcd_rw`, `lcd_e`, `lcd_data` | Pines del LCD | `TOP_LCD`, instanciado en `TOP_PERI`. |
| Display 7 segmentos | `seg`, `dp`, `an` | Pines del display | `Display7seg`, instanciado en `TOP_PERI`. |
| Sistema de sonido | `buzzer_pwm` | Buzzer físico | `buzzer_driver`, instanciado en `TOP_PERI`. |

#### Estructura de integración comprobada

| Módulo de integración | Módulos instanciados directamente | Función en la integración |
|---|---|---|
| `TOP_GLOBAL` | `Top_Juego`, `UART_EVENTOS`, `UART_CONTROL`, `TOP_PERI` | Conecta la lógica del juego, el protocolo UART y los periféricos de la tarjeta. |
| `Top_Juego` | `Random_index`, `ROM`, `LetraVali`, `Timer`, `FSM_Juego` | Interconecta la selección de palabra, la validación, el temporizador y la FSM. |
| `TOP_PERI` | `Botones`, `TOP_LCD`, `CONTADOR_VICTORIAS`, `Display7seg`, `buzzer_driver`, `status_led` | Conecta entradas físicas y señales del juego a los periféricos de salida. |

`CONTADOR_VICTORIAS` y `status_led` aparecen en la implementación de `TOP_PERI`, aunque no se muestran como bloques independientes en el diagrama de tercer nivel. `CONTADOR_VICTORIAS` entrega los dígitos de victorias al display; `status_led` recibe `game_state` y controla las salidas LED.

#### FSM (Control Principal)

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `FSM_Juego` (`modulos/src/Juego/FSM_Juego.sv`). |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el módulo FSM copiado del diagrama de tercer nivel y detallar sus conexiones internas. |
| c) Objetivo | Dirigir los estados del juego, procesar las entradas del jugador, controlar los intentos y comunicar las condiciones de victoria, derrota y selección de palabra. |
| d) Entradas | `clk`, `RESET`, `BTN_SEL`, `BTN_OK`, `NuevaLetra`, `LetraUART[7:0]`, `LargoPalabra[4:0]`, `Acierto`, `Coincidencias[11:0]`, `TimeOut`. |
| e) Salidas | `hardmode`, `SeleccionarPalabra`, `GameOn`, `Active`, `LetraActual[7:0]`, `Fallos[2:0]`, `LetrasRestantes[4:0]`, `LetrasReveladas[11:0]`, `GameWin`, `GameLose`. |
| f) Relación con otros módulos | Recibe controles de `Botones` y datos del UART; usa `LargoPalabra`, `Acierto`, `Coincidencias` y `TimeOut` de los módulos del juego. Sus salidas coordinan `Random_index`, `Timer` y los periféricos mediante `Top_Juego` y `TOP_GLOBAL`. |
| g) Funcionamiento | La FSM declara nueve estados: selección de dificultad, llamada de palabra, palabra activa, comprobación de letras, selección de letra, letra correcta, letra incorrecta, fin por derrota y fin por victoria. Actualiza letras reveladas e intentos, y mantiene el estado final durante el intervalo definido antes de volver a seleccionar dificultad. |
| h) Diseño | El código separa el registro de estado, la lógica combinacional de transición y la actualización secuencial de datos. Incluye parámetros `CLK_FREQ` y `GAMEOVER_SECONDS`, un contador para el estado final, un contador de coincidencias y el registro de letras usadas. La justificación de arquitectura y las tablas de transición/verdad deben completarse en el diseño. |

#### PC App (Entorno Externo)

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | Aplicación Python (`pc_app.py`); no es un módulo SystemVerilog. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque PC App copiado del diagrama de tercer nivel y representar la conexión serial con la FPGA. |
| c) Objetivo | Permitir que el jugador envíe letras y reciba información del juego mediante el puerto serie. |
| d) Entradas | Letra escrita por el jugador; datos recibidos desde la FPGA por UART. |
| e) Salidas | Letra validada y enviada como ASCII por el puerto serie; información del estado del juego presentada en la consola. |
| f) Relación con otros módulos | Se comunica con la FPGA a través del puerto UART conectado a `UART_CONTROL` en `TOP_GLOBAL`. |
| g) Funcionamiento | Busca puertos serie, permite seleccionar uno, valida que la entrada sea una letra A-Z, la convierte a mayúscula y la transmite. Un hilo de recepción procesa los datos entrantes y muestra los mensajes reconocidos. |
| h) Diseño | La aplicación usa `pyserial`, una configuración serial de 115200 baudios, ocho bits de datos, sin paridad y un bit de parada, además de un hilo de recepción. No aplica diseño RTL ni tablas de verdad. |

#### UART MM / UART Wrapper

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | Integración UART: `UART_CONTROL`, `UART_EVENTOS`, `UART_PERIPH`, `UART_WRAPPER`, `UART_GENERADOR_BAUDIOS`, `UART_RX`, `UART_TX`, `UART_RX_CONTROL`, `UART_TX_CONTROL`, `UART_MENSAJE` y `UART_MM_ARBITER`. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque UART copiado del diagrama de tercer nivel y desarrollar el diagrama interno con la jerarquía de módulos indicada debajo. |
| c) Objetivo | Adaptar la comunicación serial de la PC para recibir letras y transmitir mensajes del juego. `UART_PERIPH` presenta una interfaz de registros de 32 bits y utiliza datos de 8 bits para la comunicación serial. |
| d) Entradas | En la interfaz de sistema: `clk`, `reset`, `rx`, `mensaje_start`, `mensaje_id[2:0]`. `UART_CONTROL` también recibe estas señales desde los módulos conectados. |
| e) Salidas | En la interfaz de sistema: `tx`, `LetraUART[7:0]`, `NuevaLetra`, `mensaje_busy`, `mensaje_done`. |
| f) Relación con otros módulos | `TOP_GLOBAL` conecta `UART_CONTROL` con la PC, `Top_Juego` y `UART_EVENTOS`. `UART_CONTROL` instancia los controladores de recepción y transmisión, el generador de mensajes, el árbitro y el periférico. `UART_PERIPH` instancia `UART_WRAPPER`, que a su vez instancia el generador de baudios, `UART_RX` y `UART_TX`. |
| g) Funcionamiento | La ruta de recepción obtiene un byte UART, lo expone como `LetraUART` y genera `NuevaLetra`. `UART_EVENTOS` detecta cambios del juego y proporciona un identificador de mensaje; `UART_MENSAJE` genera los bytes del mensaje y la ruta de transmisión los envía por UART. |


| Módulo UART | Conexiones identificadas en el código |
|---|---|
| `UART_EVENTOS` | Recibe `GameOn`, `hardmode`, `Fallos`, `LetrasReveladas`, `GameWin`, `GameLose` y `mensaje_busy`; produce `mensaje_start` y `mensaje_id`. |
| `UART_RX_CONTROL` | Lee el dato recibido del periférico y genera `LetraUART` y `NuevaLetra`; se conecta con el árbitro para seleccionar registros y limpiar la indicación de recepción. |
| `UART_TX_CONTROL` | Recibe `start` y `data_byte`; interactúa con el árbitro para escribir el byte y activar la transmisión. |
| `UART_MENSAJE` | Recibe `start`, `mensaje_id`, `tx_busy` y `tx_done`; produce `tx_start`, `tx_data`, `busy` y `done` hacia el controlador de transmisión. |
| `UART_MM_ARBITER` | Selecciona las señales de acceso RX o TX y conecta direcciones, datos y habilitación de escritura con `UART_PERIPH`. |
| `UART_PERIPH` | Recibe `rx`, dirección, datos de escritura y habilitación; entrega `tx` y datos de lectura. Incluye registros para byte TX, byte RX y sus indicadores de control. |
| `UART_WRAPPER` | Conecta el generador de baudios, el receptor `UART_RX` y el transmisor `UART_TX`. |

#### ROM (Banco de Palabras)

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `ROM` (`modulos/src/Juego/ROM.sv`). |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque ROM copiado del diagrama de tercer nivel y señalar sus conexiones con `Random_index` y `FSM_Juego`. |
| c) Objetivo | Almacenar las palabras disponibles para el juego y entregar la palabra elegida junto con su longitud. |
| d) Entradas | `word_index[5:0]`. |
| e) Salidas | `palabra[95:0]`, `largo[4:0]`. |
| f) Relación con otros módulos | Recibe `word_index` de `Random_index` a través de `Top_Juego`. Entrega palabra y longitud a `LetraVali` y `FSM_Juego`. |
| g) Funcionamiento | Selecciona una palabra y su longitud según el índice de entrada; el código incluye un caso `default` para índices no especificados. |
| h) Diseño | Está descrita con lógica combinacional (`always_comb`) y una selección `case` sobre `word_index`. La justificación de codificación y posibles simplificaciones no están especificadas en el código. |

#### LFSR y selección de índice

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `Random_index` y su submódulo `Lfsr` (`modulos/src/Juego/Random_index.sv`, `modulos/src/Juego/Lfsr.sv`). |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque LFSR copiado del diagrama de tercer nivel; mostrar `Random_index` y el LFSR que instancia. |
| c) Objetivo | Generar y seleccionar el índice que se envía a la ROM. `Random_index` aplica la selección según `hardmode`. |
| d) Entradas | `Random_index`: `clk`, `rst`, `enable`, `hardmode`. `Lfsr`: `clk`, `rst`. |
| e) Salidas | `Random_index`: `word_index[5:0]`. `Lfsr`: `op[OUTPUT_BITS-1:0]` (instanciado con `OUTPUT_BITS=6`). |
| f) Relación con otros módulos | `FSM_Juego` controla `enable` mediante `SeleccionarPalabra` y entrega `hardmode`; `Random_index` instancia `Lfsr` y envía `word_index` a `ROM`. |
| g) Funcionamiento | `Lfsr` produce una secuencia pseudoaleatoria. `Random_index` transforma su valor en un índice y, en modo difícil, selecciona entre los índices escritos explícitamente en el `case`. |
| h) Diseño | `Lfsr` guarda un registro de desplazamiento y calcula la realimentación con XOR de sus dos bits más significativos; el reset carga un estado distinto de cero. `Random_index` usa lógica combinacional para determinar el próximo índice y un registro habilitado para almacenarlo. |

#### Validación Letras

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `LetraVali` (`modulos/src/Juego/LetraVali.sv`). |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque Validación Letras copiado del diagrama de tercer nivel y mostrar sus señales de entrada y salida. |
| c) Objetivo | Comparar la letra recibida con los caracteres válidos de la palabra seleccionada. |
| d) Entradas | `palabra[95:0]`, `largo[4:0]`, `letra[7:0]`. |
| e) Salidas | `acierto`, `coincidencias[11:0]`. |
| f) Relación con otros módulos | Recibe palabra y longitud de `ROM`, y la letra actual del flujo controlado por `FSM_Juego`; devuelve acierto y posiciones coincidentes a la FSM mediante `Top_Juego`. |
| g) Funcionamiento | Revisa hasta 12 posiciones, limita la búsqueda según `largo`, activa las posiciones coincidentes y `acierto` cuando encuentra la letra. |
| h) Diseño | Lógica combinacional con un ciclo `for` y comparaciones de bytes sobre `palabra`. La tabla de casos de comparación puede completarse en el diagrama modular. |

#### Timer (Temporizador)

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `Timer` (`modulos/src/Juego/Timer.sv`). |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque Timer copiado del diagrama de tercer nivel y mostrar las señales de control y estado. |
| c) Objetivo | Llevar la cuenta regresiva de la partida y generar la señal de tiempo agotado. |
| d) Entradas | `clk`, `rst`, `hardmode`, `GameOn`, `Active`. |
| e) Salidas | `TimerS[5:0]`, `TimeOut`. |
| f) Relación con otros módulos | Recibe modo e indicaciones de partida desde `FSM_Juego` mediante `Top_Juego`. Devuelve `TimeOut` a la FSM y `TimerS` a `TOP_PERI`. |
| g) Funcionamiento | Al detectar el inicio de una partida carga 60 segundos en modo fácil o 45 en modo difícil. Mientras `Active` está activo, cuenta ciclos y milisegundos para actualizar el tiempo; cuando llega a cero activa `TimeOut`. |
| h) Diseño | Implementado con registros para detectar el inicio (`GameOnPrev`), contar ciclos y milisegundos, almacenar `TimerS` y mantener `TimeOut`. El código usa los límites `99999` y `999` para acumular un segundo con el reloj de 100 MHz indicado en la configuración del proyecto. |

#### Bloques de salida: LCD

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `TOP_LCD` (`modulos/src/Perifericos/TOP_LCD.sv`), con `LCD_CONTROL`, `LCD_PERIPH`, `FSM_LCD_HD44780` y módulos de temporización. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque LCD copiado del diagrama de tercer nivel y dibujar los submódulos que lo componen. |
| c) Objetivo | Mostrar en el LCD el modo, la palabra, los intentos y el resultado del juego. |
| d) Entradas | `clk`, `reset`, `hardmode`, `GameOn`, `GameWin`, `GameLose`, `Fallos[2:0]`, `PalabraActual[95:0]`, `LargoPalabra[4:0]`, `LetrasReveladas[11:0]`. |
| e) Salidas | `lcd_rs`, `lcd_rw`, `lcd_e`, `lcd_data[7:0]`. |
| f) Relación con otros módulos | Recibe el estado del juego desde `TOP_PERI` y entrega las señales conectadas a los pines del LCD. Dentro de `TOP_LCD`, la FSM de visualización usa `LCD_CONTROL`, `LCD_PERIPH` y los contadores de temporización. |
| g) Funcionamiento | El código prepara y envía caracteres para mostrar la dificultad, la palabra con letras reveladas, los intentos y el resultado final. |
| h) Diseño | `TOP_LCD` contiene una FSM de visualización, funciones para seleccionar caracteres y registros de estado. Instancia contadores de 100 ms, 5 ms, 200 us y habilitación de 60 us, además de los módulos de control y periférico LCD. |

#### Bloques de salida: Display 7 Segmentos

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `Display7seg` (`modulos/src/Perifericos/Display7seg.sv`), con conversión de tiempo realizada en `TOP_PERI`. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque Display 7 Segmentos copiado del diagrama de tercer nivel y dibujar el flujo de los cuatro dígitos. |
| c) Objetivo | Mostrar el tiempo restante y el contador de victorias en cuatro dígitos. |
| d) Entradas | `clk`, `rst`, `time_tens[3:0]`, `time_ones[3:0]`, `wins_tens[3:0]`, `wins_ones[3:0]`. |
| e) Salidas | `seg[6:0]`, `dp`, `an[3:0]`. |
| f) Relación con otros módulos | `TOP_PERI` calcula las decenas y unidades del tiempo desde `TimerS`, recibe los dígitos de `CONTADOR_VICTORIAS` y conecta los cuatro valores a `Display7seg`. |
| g) Funcionamiento | Multiplexa cuatro dígitos: unidades y decenas de victorias, y unidades y decenas de tiempo. Produce señales de segmentos y ánodos para los pines físicos. |
| h) Diseño | Usa un contador para generar el refresco, un selector de dígito, un multiplexor BCD y una tabla `case` para decodificar los valores de 0 a 9. `dp` se mantiene apagado. |

#### Bloques de salida: Sistema de Sonido

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `buzzer_driver` (`modulos/src/Perifericos/buzzer_driver.sv`) y lógica de detección de eventos en `TOP_PERI`. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque Sistema de Sonido copiado del diagrama de tercer nivel y dibujar señales de eventos y salida PWM. |
| c) Objetivo | Generar tonos de retroalimentación para eventos de letra correcta, letra incorrecta, victoria o derrota. |
| d) Entradas | `clk`, `rst`, `correct_pulse`, `incorrect_pulse`, `win_pulse`, `lose_pulse`. |
| e) Salidas | `buzzer_pwm`. |
| f) Relación con otros módulos | `TOP_PERI` detecta cambios en las letras reveladas, fallos y señales de victoria/derrota; convierte esos cambios en pulsos para `buzzer_driver`, cuya salida se conecta al buzzer. |
| g) Funcionamiento | Ante cada pulso selecciona los parámetros de tono y duración correspondientes y genera una señal PWM mientras el evento está activo. |
| h) Diseño | Implementado con contadores de medio período y duración, valores parametrizables de frecuencia/duración y lógica secuencial para generar el PWM. Los valores están definidos por parámetros en el módulo. |

#### Botones (Entrada de usuario local)

| Apartado | Información para el cuarto nivel |
|---|---|
| a) Nombre del módulo | `Botones` (`modulos/src/Perifericos/Botones.sv`), con submódulos `Sync` y `Debouncer`. |
| b) Diagrama modular | **Espacio reservado:** insertar aquí el bloque Botones copiado del diagrama de tercer nivel y mostrar sincronización, antirrebote y detección de flanco. |
| c) Objetivo | Acondicionar BTN_SEL y BTN_OK y producir pulsos de selección y confirmación para el juego. |
| d) Entradas | `clk`, `reset`, `btn_async_in[NUM_BOTONES-1:0]` (dos botones en la instancia de `TOP_PERI`). |
| e) Salidas | `btn_sel_pulsado`, `btn_ok_pulsado`. |
| f) Relación con otros módulos | `TOP_PERI` forma `botones_raw` con `BTN_OK_RAW` y `BTN_SEL_RAW`; `Botones` entrega `BTN_SEL` y `BTN_OK` a `Top_Juego` y la FSM. |
| g) Funcionamiento | Sincroniza las entradas, filtra los rebotes y genera un pulso de un ciclo de reloj al detectar la pulsación de cada botón. |
| h) Diseño | `Botones` instancia `Sync` y `Debouncer`, guarda el estado previo y detecta el flanco ascendente mediante `btn_debounced & ~btn_previos`. |





### PC App

La PC App recibe la letra seleccionada por el jugador y los datos enviados desde la FPGA mediante UART. Valida la letra ingresada y la envía hacia la FPGA; además, muestra información al jugador. La aplicación, desarrollada en Python, recibe mensajes de la FPGA sobre el desarrollo de la partida (Como la dificultad seleccionada, si una letra fue correcta o incorrecta y el resultado final) y presenta esta información al jugador.

---

El subsistema de juego es el encargado de manejar la lógica principal del juego, además de gestionar la aplicación utilizada remotamente desde la PC. Este subsistema también se encarga de la comunicación entre la FPGA y la PC App mediante el periférico UART, permitiendo el envío y recepción de información a través de una conexión física por cable.

### FSM del Juego
---
![Diagrama FSM](./Imagenes/FSMDiagrama.png)


|  **Estado Actual**   |                               **Condición de Salto**                               |                                                      **Acción a Realizar**                                                       |                **Salto a Realizar**                 |
| :------------------: | :--------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------: |
| Selección Dificultad |           Se ha iniciado el juego o se ha presionado el botón de RESET.            |                          Se tiene que elegir alguno de los niveles de dificultad: fácil <br>o difícil.                           |                   LlamadaPalabra                    |
|    LlamadaPalabra    |                       Se seleccionó el nivel de dificultad.                        |                                    Se realiza una lectura de la palabra desde el módulo ROM.                                      |                    PalabraActiva                    |
|    PalabraActiva     |                    Se recibió correctamente la palabra a usar.                     |                            Se espera la selección de una letra del jugador o que el tiempo se acabe.                             |         ComprobarLetras/<br>GameOver(Lose)          |
|   ComprobarLetras    | El juego se ha iniciado o se ha realizado el procesamiento de la letra presionada. | Se tiene que comprobar que la cantidad de letras restantes sean iguales o diferentes a cero, lo mismo con la cantidad de fallos. | SeleccionLetra/<br>GameOver(LOSE)/<br>GameOver(Win) |
|    LetraCorrecta     |                  La letra presionada se encuentra en la palabra.                   |  Se procesa la letra, desde mostrar la letra en el LCD en los espacios que corresponden hasta bajar el número de LetrasRestantes. |                   ComprobarLetras                   |
|   LetraIncorrecta    |                 La letra presionada no se encuentra en la palabra.                 |      Se procesa la letra, desde mostrar la letra en el LCD en los espacios que corresponden hasta bajar el número de Fallos.      |                   ComprobarLetras                   |
|    GameOver(LOSE)    |     El jugador se ha quedado sin Fallos disponibles o se ha acabado el tiempo      |     Se tiene que permanecer en este estado por 3 segundos, seguido de las acciones correspondientes al estado GameOver(LOSE).    |                 SeleccionDificultad                 |
|    GameOver(WIN)     |           El jugador ha logrado adivinar todas las letras de la palabra            |     Se tiene que permanecer en este estado por 3 segundos, seguido de las acciones correspondientes al estado GameOver(WIN).     |                 SeleccionDificultad                 |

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

Entradas: 
clk y reset

Salidas: 
s_tick

Genera el pulso utilizado para la temporalización de los módulos de transmisión y recepción de la UART, utilizando específicamente 115200 baudios. 

---

#### UART_RX

Entradas: clk, reset, rx y s_tick

Salidas: dout[7:0] y rx_done_tick

Recibe la trama de la UART y convierte los datos seriales en un byte paralelo de 8 bits. De esta manera, detecta el bit de inicio, realiza el muestreo de los 8 bits de información y verifica cuándo se recibe el bit de parada.

---

#### UART_TX

Entradas: clk, reset, tx_start, s_tick y din[7:0]

Salidas: tx y tx_done_tick

Recibe el byte paralelo de 8 bits y se encarga de convertirlo en la trama serializada.

---

#### UART_WRAPPER

Entradas: clk, reset, rx, tx_start y din[7:0]

Salida: tx, dout[7:0], rx_done_tick y tx_done_tick

Es el encargado de integrar los tres módulos anteriores en un solo dispositivo, proporcionando lo necesario para que se pueda realizar correctamente el enlace serial.

---

#### UART_PERIPH

Entradas: clk, reset, rx, addr, write_data y write_enable

Salidas: tx y read_data

Proporciona una interfaz de registros para el control de la UART.

---

#### UART_RX_CONTROL

Entradas: clk, reset y uart_rdata

Salidas: LetraUART[7:0] y NuevaLetra

Consulta de manera constante el periférico de la UART para determinar si se recibió un nuevo byte. Cuando se recibe un dato nuevo, se almacena, limpia la flag y genera un pulso de aviso.

---

#### UART_TX_CONTROL

Entradas: clk, reset, data_byte y interfaz UART

Salidas: Interfaz UART y done

Convierte el identificador de mensaje en una secuencia de caracteres ASCII y los envía.

---

#### UART_MM_ARBITER

Entradas: Interfaz de UART_TX_CONTROL y UART_RX_CONTROL, Datos del Periferico

Salidas: Interfaz de UART_PERIPH

Controla el acceso compartido a UART_PERIPH, además de determinar si el bus debería ser utilizado por el RX o TX.

---

#### UART_EVENTOS

Entradas: clk, reset, GameOn, hardmode, Fallos[2:0], LetrasReveladas[11:0], GameWin, GameLose y mensaje_busy

Salidas: mensaje_start y mensaje_id[2:0]

Detecta los eventos que el mismo juego produce y determina qué mensaje tiene que ser enviado a la aplicación de la PC.

---

#### UART_CONTROL

Entradas: clk, reset, rx, mensaje_start y mensaje_id[2:0]

Salidas: tx, LetraUART[7:0], NuevaLetra, mensaje_busy y mensaje_done

Módulo principal de todo el sistema UART, el cual integra el resto de los módulos en un solo dispositivo, permitiendo así la comunicación entre la PC y la FPGA.

---

## Subsistema Periféricos
---
---

### Displays 7 Segmentos
---
El módulo `Display7seg` controla cuatro displays de siete segmentos mediante multiplexación. Utiliza un divisor de reloj parametrizable para activar cada dígito de forma secuencial, con una frecuencia de refresco predeterminada de 1000 Hz por dígito.

Los cuatro dígitos muestran dos valores en formato BCD: las unidades y decenas de victorias (`wins_ones` y `wins_tens`), y las unidades y decenas del tiempo restante (`time_ones` y `time_tens`). El módulo también incluye un decodificador BCD a siete segmentos para representar los valores del 0 al 9. Los ánodos y segmentos trabajan con lógica activa en bajo, mientras que el punto decimal permanece apagado.

Controlador de los cuatro dígitos de 7 segmentos propios de la Basys3 (activos en bajo, tanto segmentos como ánodos). Multiplexa los cuatro dígitos a una tasa de refresco fija derivada del reloj de 100 MHz, de forma imperceptible al ojo humano (sin parpadeo).

Asignación sugerida (documentar en el informe si se cambia):
- `an[3]` (más a la izquierda) -> `time_tens` (decenas de segundos restantes)
- `an[2]` -> `time_ones` (unidades de segundos restantes)
- `an[1]` -> `wins_tens` (decenas de partidas ganadas)
- `an[0]` (más a la derecha) -> `wins_ones` (unidades de partidas ganadas)

Cada entrada de dígito es un valor BCD de 0 a 9 (4 bits).
`seg[6:0] = {g,f,e,d,c,b,a}`, activo en bajo (patrón estándar de ánodo común). `dp` se deja siempre apagado (activo en bajo -> `1`).

<img width="1026" height="415" alt="Captura de pantalla 2026-09-16 180624" src="./Imagenes/DD001.png" />
Diagrama de tercer nivel.

---
A continuación se procede con el diagrama de cuarto nivel:

a) Nombre del módulo: seven_seg_mux

b) Diagrama modular:

<img width="1026" height="415" alt="Captura de pantalla 2026-09-16 180624" src="./Imagenes/DD001.png" />


C) Objetivo: Multiplexar cuatro dígitos BCD sobre el único bus de segmentos y las cuatro líneas de ánodo de los displays físicos de la Basys3, refrescando a una tasa suficientemente alta para que el ojo humano perciba los cuatro dígitos encendidos de forma simultánea.

D) Entradas: 

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| clk | 1 | Reloj de sistema |
| rst | 1 | Reset síncrono |
| time_tens, time_ones | 4 | Dígitos BCD del tiempo restante |
| wins_tens, wins_ones | 4 | Dígitos BCD de las partidas ganadas |

E) Salidas: 

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| seg[6:0] | 7 | 	Patrón de segmentos activo en bajo |
| dp | 1 | Punto decimal (siempre apagado) |
| an[3:0] | 4 | Selector de ánodo activo en bajo |

f) Relación con otros módulos: Recibe sus cuatro entradas BCD directamente de la FSM de control principal (temporizador de cuenta regresiva y contador de partidas ganadas). No depende de ningún otro periférico local; es un bloque de solo salida hacia el hardware físico de la tarjeta.

g) Explicación de funcionamiento: Un contador de refresco genera un pulso de habilitación (tick_en) cada CLK_FREQ_HZ / REFRESH_HZ ciclos. Ese pulso avanza un contador módulo 4 (digit_sel) que recorre cíclicamente los 4 dígitos. Según el valor de digit_sel, un multiplexor 4:1 selecciona cuál de los 4 valores BCD mostrar y, en paralelo, un decodificador binario a one-hot activa la línea de ánodo correspondiente. El valor BCD seleccionado pasa a un decodificador combinacional que lo traduce al patrón de 7 segmentos.

h) Diseño: Este es el único bloque puramente combinacional de diseño propio del módulo (el resto son contadores y un multiplexor estándar). Segmentos activos en bajo, orden `seg = {g,f,e,d,c,b,a}`:

| BCD | seg[6:0] (gfedcba) |
| :--- | :--- |
| 0000 | 1000000 |
| 0001 | 1111001 |
| 0010 | 0100100 |
| 0011 | 0110000 |
| 0100 | 0011001 |
| 0101 | 0010010 |
| 0110 | 0000010 |
| 0111 | 1111000 |
| 1000 | 0000000 |
| 1001 | 0010000 |
| otro (10-15) | 1111111 (apagado) |

No requiere simplificación booleana adicional: es una ROM combinacional de 10 entradas válidas, implementada como case en SystemVerilog; el sintetizador la mapea directamente a LUTs.

### Sonido y LEDs
---
El módulo `Buzzer` genera una onda cuadrada para producir sonidos asociados a los eventos principales del juego. Sus entradas `Acierto`, `Fallo` y `GameOver` activan, respectivamente, los siguientes tonos:

| Evento | Frecuencia | Duración |
| :---: | :---: | :---: |
| Acierto | 2000 Hz | 150 ms |
| Fallo | 500 Hz | 250 ms |
| Game Over | 300 Hz | 1000 ms |

El módulo permite que solo un tono esté activo a la vez y devuelve la salida `buzzer` a cero al finalizar la duración configurada.

El módulo `status_led` utiliza una entrada de dos bits (`game_state`) para indicar visualmente el estado general del juego mediante un banco de 16 LEDs. En el estado de selección de modo se enciende `led[0]`, durante la partida se enciende `led[1]` y al mostrar el resultado final se enciende `led[2]`. Los demás LEDs permanecen apagados.

<img width="1456" height="679" alt="Captura de pantalla 2026-12-08 172206" src="./Imagenes/DD002.png" />

Diagrama de cuarto nivel del buzzer.


---
```mermaid
flowchart LR
    in1[ ] -->|game_state| comp00["Comparador 00<br/><b>=</b>"]
    comp00 -->|"Led[0]"| out1[ ]

    style in1 fill:none,stroke:none
    style out1 fill:none,stroke:none
```

```mermaid
flowchart LR
    in2[ ] -->|game_state| comp01["Comparador 01<br/><b>=</b>"]
    comp01 -->|"Led[1]"| out2[ ]

    style in2 fill:none,stroke:none
    style out2 fill:none,stroke:none
```

```mermaid
flowchart LR
    in3[ ] -->|game_state| comp10["Comparador 10<br/><b>=</b>"]
    comp10 -->|"Led[2]"| out3[ ]

    style in3 fill:none,stroke:none
    style out3 fill:none,stroke:none
```

Diagrama de tercer nivel de los LED.

---

A continuación se procede con el diagrama de cuarto nivel del buzzer:

A) Nombre del módulo: buzzer_driver

B) Diagrama modular:

<img width="1456" height="679" alt="Captura de pantalla 2026-12-08 172206" src="./Imagenes/DD002.png" />


c) Objetivo: Generar una onda cuadrada de frecuencia y duración distintas según el evento del juego recibido (letra correcta, letra incorrecta, victoria, derrota), para alimentar un buzzer pasivo.

D) Entradas: 

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| clk | 1 | Reloj de sistema |
| rst | 1 | Reset síncrono |
| correct_pulse, incorrect_pulse | 1 | Pulso de 1 ciclo desde la FSM de control |
| win_pulse, lose_pulse | 1 | Pulso de 1 ciclo desde la FSM de control |


E) Salidas: 

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| buzzer_pwm  | 1 | 	Onda cuadrada hacia el buzzer pasivo  |


F) Relación con otros módulos: Los 4 pulsos de entrada provienen de la FSM de control principal, generados en el mismo ciclo en que se valida una letra o se determina el resultado de la partida. No depende de ningún otro periférico local.


G) Explicación de funcionamiento: El selector de evento decide, con prioridad fija (correct > incorrect > win > lose), cuál frecuencia (semiperíodo) y duración cargar; también reinicia el tono si llega un nuevo evento mientras uno anterior aún suena. El contador de duración cuenta hacia atrás desde el valor cargado y, al llegar a cero, desactiva el tono. En paralelo, el contador de ciclos cuenta hasta el semiperíodo cargado y, al alcanzarlo, dispara al biestable de salida para que alterne `buzzer_pwm`, generando así la onda cuadrada de la frecuencia deseada.

h) Diseño: Este bloque no tiene lógica combinacional de diseño propio que amerite una tabla de verdad: es un conjunto de contadores y comparadores numéricos parametrizados. El diseño se documenta en su lugar mediante las fórmulas usadas para calcular los parámetros de cada tono a partir de la frecuencia y duración deseadas:

`semiperíodo (ciclos) = CLK_FREQ_HZ / (2 × frecuencia_Hz)`


`duración (ciclos) = CLK_FREQ_HZ × (duración_ms / 1000)`

| Evento | Frecuencia | Duración | Semiperiodo @100MHz | Duración @100MHz |
| :--- | :--- | :--- | :--- | :--- |
| Correcto | 1000 Hz | 100 ms | 50 000 ciclos | 10 000 000 ciclos |
| Incorrecto | 300 Hz | 150 ms | 166 667 ciclos | 15 000 000 ciclos |
| Victoria | 800 Hz | 500 ms | 62 500 ciclos | 50 000 000 ciclos |
| Derrota | 200 Hz | 500 ms | 250 000 ciclos | 50 000 000 ciclos |

---

A continuación se procede con el diagrama de cuarto nivel del led:

a) Nombre del módulo: status_led

b) Diagrama modular:

```mermaid
flowchart LR
    in1[ ] -->|game_state| comp00["Comparador 00<br/><b>=</b>"]
    comp00 -->|"Led[0]"| out1[ ]

    style in1 fill:none,stroke:none
    style out1 fill:none,stroke:none
```

```mermaid
flowchart LR
    in2[ ] -->|game_state| comp01["Comparador 01<br/><b>=</b>"]
    comp01 -->|"Led[1]"| out2[ ]

    style in2 fill:none,stroke:none
    style out2 fill:none,stroke:none
```

```mermaid
flowchart LR
    in3[ ] -->|game_state| comp10["Comparador 10<br/><b>=</b>"]
    comp10 -->|"Led[2]"| out3[ ]

    style in3 fill:none,stroke:none
    style out3 fill:none,stroke:none
```

c) Objetivo: indicar, mediante un LED distinto y de forma mutuamente excluyente, en cuál de las tres fases se encuentra el sistema: selección de modo, partida activa o resultado final.

d) Entradas:

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| game_state | 2 | Código de fase actual del juego |


e) Salidas:

| Señal | Ancho | Descripción |
| :---: | :---: | :---: |
| led[15:0] | 16 | 		LEDs de la Basys3; solo led[2:0] se usan  |


f) Relación con otros módulos: `game_state` proviene directamente de la FSM de control principal del juego (Ahorcado); es un bloque puramente de despliegue, sin retroalimentación hacia el resto del sistema.

g) Explicación de funcionamiento: tres comparadores combinacionales evalúan en paralelo si `game_state` es igual a cada uno de los tres códigos válidos, y cada resultado se conecta directamente a un bit distinto de `led`. Al ser mutuamente excluyentes por construcción, nunca hay más de un LED encendido a la vez.


h) 

| game_state | led[2] | led[1] | led[0] | Significado |
| :--- | :--- | :--- | :--- | :--- |
| 00 | 0 | 0 | 1 | Selección de modo |
| 01 | 0 | 1 | 0 | Partida activa |
| 10 | 1 | 0 | 0 | Resultado final |
| 11 (no usado) | 0 | 0 | 1 | Cae en default (mismo que 00) |



### LCD
El subsistema LCD se encarga de mostrar mensajes en la pantalla. Durante la primera etapa de selección de dificultad, alterna entre los mensajes de “FACIL” y “DIFICIL”, permitiendo al usuario elegir entre ambas opciones. Al finalizar esta etapa, el subsistema se encarga de escribir "guiones bajos" que representan cada letra de la palabra escogida pseudoaleatoriamente. En la segunda etapa, el juego ya ha empezado y el sistema recibe una letra e información referente a la palabra y los fallos; de esta forma, se va formando la palabra conforme el usuario acierta. Finalmente, una vez que el juego ha terminado, se le indica al usuario si perdió o ganó.

#### Máquinas de estados
#### Máquina de estados HD44780
Para este diseño se plantea una máquina de estados que se divide en dos secciones importantes. La primera parte es la etapa de configuración del LCD tras el encendido; esta se realiza como prevención en caso de que el circuito interno que se encarga de la configuración inicial no funcione como se espera. La primera etapa inicia en POWER ON y termina en WAIT. Durante este recorrido, la LCD se configura de la siguiente forma:
- Operación de 8 bits
- Dos líneas
- Cursor apagado
- Incremento a la derecha del cursor
- Fuente de 5 × 8 puntos

Este proceso es parte del encendido por instrucciones que se indica en la página 5 de la hoja de datos del HD44780. La segunda parte inicia al llegar al estado WAIT; a partir de ahí, la máquina puede tomar tres caminos: limpiar la pantalla, escribir o enviar el cursor al inicio (home).

<div align="center">
<img src="./Imagenes/FSM LCD.png" width="500" height="700">
</div>

#### Máquina de estados de control
La siguiente máquina de estados se encarga de escribir en la interfaz la información que le envía el top, respetando los tiempos de la LCD.

<div align="center">
<img src="./Imagenes/FSM CONTROL.png" width="500" height="700">
</div>

#### Máquina de estados del top
La siguiente máquina de estados se encarga de la coordinación de todas las secciones del subsistema LCD. A continuación, se muestra una breve descripción de los estados:

| ESTADO | Función |
| :--- | :--- |
| WAIT_INIT | Esta sección espera la finalización de la inicialización por instrucciones e inicia. |
| DIFF_CLEAR_SEND | Verifica que el módulo de control se encuentre listo y limpia la pantalla. |
| DIFF_CLEAR_WAIT | Inicializa el índice de escritura en la primera posición. |
| DIFF_CHAR_SEND | Verifica que el módulo de control se encuentre listo y configura el envío al LCD del carácter correspondiente. |
| DIFF_CHAR_WAIT | Una vez completado el envío del carácter anterior, verifica que no se haya terminado de escribir la palabra y selecciona el siguiente carácter a enviar. En caso de haber terminado, se continúa con el flujo de la partida. |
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

#### Nivel 1
Objetivo: El subsistema de LCD debe recibir las entradas necesarias para cumplir con las funciones que permiten mostrar en la pantalla la dificultad, los intentos, los guiones, las letras acertadas y el resultado de la partida, en este nivel se consideran las entradas y salidas del subsistema como se muestra en la imagen.
Explicación general: para la primera etapa de elección de dificultad el sistema general deberá proveer al subsistema LCD con el estado actual de la dificultad, para que el periférico pueda mostrar las opciones a elegir. Una vez iniciado el juego, es necesaria información relacionada con la palabra, como el largo y las letras acertadas; también se recibe información de los fallos que cometa el usuario y una señal de inicio. Finalmente, se le comunica al subsistema si el usuario ganó o perdió. Esta información deberá procesarse y convertirse en un bus de datos o comandos para enviarse al LCD junto a un pulso de enable.

<div align="center">
<img src="./Imagenes/Primer nivel LCD.png" width="500" height="500">
</div>

#### Nivel 2
Para el nivel 2 se muestra un diagrama simplificado del nivel 3 puesto que sus objetivos y construcción es similar. 

<div align="center">
<img src="./Imagenes/Segundo nivel LCD.png" width="500" height="700">
</div>

#### Nivel 3
Objetivo: el subsistema debe procesar las entradas de forma que pueda mostrar opciones de juego, el flujo de este y el resultado final. Además, se solicita que tenga una interfaz de 32 bits que permita la lectura y escritura según el registro seleccionado. El subsistema también debe respetar los tiempos de ejecución de instrucciones de la pantalla.
Explicación general: este subsistema está conformado por varias máquinas de estados, las cuales se explican más a detalle en la sección anterior. En conjunto, se encargan del procesamiento y control de los datos para que puedan ser enviados a la salida, ordenando y coordinando la información que necesita la LCD para procesar datos e instrucciones.

<div align="center">
<img src="./Imagenes/Tercer nivel LCD.png" width="500" height="700">
</div>

#### Nivel 4
##### Módulo Top
Este módulo se encarga de recibir las entradas del sistema del juego y pasarlas a la pantalla carácter por carácter; también se encarga de enviar la información al controlador para que se realice posteriormente la espera entre instrucciones. Este módulo decide cuándo y qué se realizará, ya que sigue el flujo del juego desde la selección de dificultad hasta la muestra del resultado.
##### Módulo FSM
El siguiente módulo se encarga de la inicialización por instrucciones del dispositivo y de realizar la espera entre instrucciones; además, las recibe desde la interfaz y las envía al módulo top. Este puede recibir instrucciones de borrado de pantalla y escritura, y regresar el cursor al inicio. También inicializa los contadores para que generen una señal enable. Al ser una FSM, su diseño se basó principalmente en las instrucciones y la funcionalidad mostrada en la hoja de datos.
##### Módulo de control
Este módulo se encarga de empaquetar la información en registros de 32 bits para enviarlos a la interfaz, además de controlar sus entradas, como `addr` o `write_enable`. Recibe las instrucciones o los datos del módulo top y coordina su almacenamiento en los registros. También se comunica con la interfaz para cerciorarse de que se puede continuar con la escritura.
##### Módulo de interfaz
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
