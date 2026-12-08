## Informe técnico — Proyecto 2: Ahorcado: juego electrónico FPGA / PC por enlace serial
Curso: EL3313 Taller de Diseño Digital
Semestre: II Semestre 2026
Proyecto: Ahorcado: juego electronico FPGA / PC por enlace serial
Plataforma FPGA: Digilent Basys 3


## Demostraciones
[Demostración y explicación del código utilizado](https://youtu.be/8PXXbEcNKPs)

[Demostración funcional de la FPGA y periféricos en juego](https://youtu.be/hoVYSvu8pEc)


## Resumen

Este proyecto consistió en el diseño e implementación del juego Ahorcado sobre una tarjeta FPGA Basys 3, la cual actuó como núcleo de procesamiento y control de todo el sistema. La solución integra distintos módulos digitales encargados de elegir la palabra secreta, recibir y validar las letras ingresadas, administrar el tiempo de juego, llevar el conteo de aciertos y fallos, y definir si la partida termina en victoria o derrota. La FPGA se comunicó con el computador mediante UART, de modo que el usuario pudiera jugar desde el PC mientras toda la lógica de control se ejecutaba del lado de la FPGA.

También se incorporaron controles e indicadores locales aprovechando los periféricos propios de la tarjeta: pulsadores, LED y display de siete segmentos. Este último se usó para desplegar información numérica del estado de la partida, mientras que el buzzer entregó retroalimentación auditiva ante distintos eventos del juego (aciertos, errores y fin de partida). Todo el diseño se construyó a partir de módulos en SystemVerilog, sincronizados con un único reloj de 100 MHz y organizados bajo un enfoque modular que facilitó integrar los distintos componentes del sistema.

Las pruebas realizadas confirmaron el correcto funcionamiento conjunto del sistema, validando que cada una de las funciones del juego operara según lo planteado en los objetivos. El resultado final fue una implementación completa y funcional del juego, con un desempeño del 100 % durante las pruebas efectuadas.

## Objetivos

### Objetivo general

Diseñar e implementar un sistema digital del juego Ahorcado sobre una FPGA Digilent Basys 3, utilizando SystemVerilog para desarrollar la lógica de control y los periféricos necesarios, e integrando una comunicación serial UART con una aplicación externa en Python que permita al usuario interactuar con el juego. El sistema debe gestionar de manera autónoma la selección de palabras, la validación de letras, el control del tiempo y los intentos disponibles, así como la presentación visual y auditiva del estado de la partida.

### Objetivos específicos

- Diseñar una arquitectura modular en SystemVerilog que permita dividir el sistema en bloques funcionales independientes, facilitando su implementación, simulación, depuración e integración.

- Implementar la lógica de control del juego mediante una máquina de estados finitos, capaz de administrar la selección de dificultad, el inicio de la partida, la validación de letras y las condiciones de victoria o derrota.

- Desarrollar un banco de palabras mediante una memoria de solo lectura (ROM) sintetizable y utilizar un generador pseudoaleatorio basado en registros de desplazamiento con retroalimentación lineal (LFSR) para seleccionar la palabra de cada partida.

- Implementar una comunicación serial bidireccional mediante UART entre la FPGA y una aplicación en Python, permitiendo recibir las letras ingresadas por el usuario y transmitir las actualizaciones del estado del juego.

- Diseñar e integrar los periféricos de visualización y retroalimentación, incluyendo el LCD compatible con HD44780, los displays de siete segmentos, los LED indicadores y el buzzer.

- Implementar los mecanismos de temporización y conteo necesarios para controlar la duración de las partidas y limitar a seis la cantidad de letras incorrectas permitidas.

- Verificar el funcionamiento individual y conjunto de los módulos mediante simulaciones autoverificables, comprobando las condiciones normales de operación y los casos relevantes del juego.

---

## Introducción

El objetivo de este proyecto es construir un sistema digital sobre FPGA capaz de reproducir el juego Ahorcado, aplicando en conjunto varios conceptos abordados durante el curso de diseño digital. El desarrollo permitió poner en práctica temas como máquinas de estados finitos, diseño RTL con SystemVerilog, temporizadores, memorias de solo lectura, comunicación serial UART, generación de señales y manejo de periféricos.

La tarjeta Basys 3 funciona como el componente central del sistema, ya que en ella reside la lógica que gobierna el desarrollo completo de la partida: seleccionar una palabra, recibir las letras que el jugador propone, verificar si pertenecen a la palabra elegida y mantener actualizado el estado del juego en todo momento. De igual forma, el sistema controla el tiempo restante y evalúa las condiciones bajo las cuales una partida concluye, ya sea por victoria o por derrota.

El jugador interactúa con el sistema a través de un computador conectado a la FPGA mediante UART. Bajo este esquema, el computador cumple el papel de terminal remota para ingresar letras y visualizar el estado de la partida, mientras que toda la inteligencia del juego permanece del lado de la FPGA. Adicionalmente, se implementaron indicadores locales aprovechando los recursos propios de la Basys 3: los displays de siete segmentos muestran información numérica del juego, los LED reflejan distintos estados del sistema, y el buzzer genera señales sonoras asociadas a los eventos que ocurren durante la partida.

El proyecto se desarrolló siguiendo una metodología modular, dividiendo el sistema en funciones independientes para simplificar su diseño, simulación, depuración e integración posterior. Este enfoque hizo posible verificar cada módulo de forma individual antes de unirlos en un solo sistema funcional. Como resultado se obtuvo una implementación completa del juego Ahorcado que satisfizo los objetivos planteados y operó correctamente durante las pruebas realizadas.


## Fundamentación teórica 
### 1. Máquinas de estados finitos

Una máquina de estados finitos (FSM, *Finite State Machine*) es un modelo utilizado para describir sistemas digitales secuenciales cuyo comportamiento depende de un conjunto limitado de estados. La transición entre estados ocurre como consecuencia de determinadas entradas o condiciones internas, mientras que las salidas pueden depender del estado actual o de las entradas presentes.

Una FSM está compuesta principalmente por tres elementos:

- **Estados:** representan las diferentes condiciones o etapas en las que puede encontrarse el sistema.
- **Transiciones:** establecen las condiciones que provocan el cambio de un estado a otro.
- **Salidas:** señales o acciones generadas por el sistema de acuerdo con su estado y, dependiendo del tipo de máquina, sus entradas.

En diseño digital se utilizan comúnmente dos modelos:

- **Máquina de Moore:** las salidas dependen únicamente del estado actual.
- **Máquina de Mealy:** las salidas dependen del estado actual y de las entradas.

La implementación de una FSM en una FPGA requiere registros para almacenar el estado actual y lógica combinacional para determinar el siguiente estado. En SystemVerilog, esta estructura suele describirse mediante bloques secuenciales y combinacionales separados, utilizando asignaciones adecuadas para evitar la inferencia de latches no intencionados.

Las máquinas de estados son especialmente útiles en sistemas que presentan diferentes etapas de operación y requieren un comportamiento ordenado. En una aplicación como el juego Ahorcado, permiten representar etapas como la selección de dificultad, el inicio de la partida, la espera de una letra, su validación y la finalización por victoria o derrota.

### 2. Comunicación serial UART

UART (*Universal Asynchronous Receiver/Transmitter*) es un protocolo de comunicación serial asíncrona utilizado para intercambiar información entre dos dispositivos digitales. A diferencia de una comunicación síncrona, no requiere una señal de reloj compartida entre el transmisor y el receptor. Ambos dispositivos deben configurar previamente parámetros compatibles, principalmente la velocidad de transmisión.

La comunicación UART utiliza dos líneas principales:

- **TX:** línea por la cual se transmiten los datos.
- **RX:** línea por la cual se reciben los datos.

La transmisión se realiza mediante tramas seriales. Una trama UART convencional está compuesta por los siguientes elementos:

1. **Bit de inicio (Start bit):** indica el comienzo de una transmisión y corresponde a un nivel lógico bajo.
2. **Bits de datos:** contienen la información transmitida, comúnmente organizada en grupos de ocho bits.
3. **Bit de paridad (opcional):** permite realizar una comprobación básica de errores en los datos.
4. **Bit o bits de parada (Stop bits):** indican el final de la trama y corresponden a un nivel lógico alto.

La línea permanece normalmente en estado alto cuando no se están transmitiendo datos. Cuando comienza una transmisión, el transmisor coloca el bit de inicio y posteriormente envía los bits de datos en orden, generalmente comenzando por el bit menos significativo (LSB).

#### Velocidad de transmisión y reloj del sistema

La velocidad de comunicación UART se expresa en baudios. Para una transmisión binaria convencional, un baud equivale a un símbolo por segundo y cada símbolo representa un bit.

La duración de cada bit se determina mediante la velocidad de transmisión:

$$
T_{bit}=\frac{1}{B}
$$


donde:

- $\(T_{bit}\)$ es el tiempo de duración de un bit.
- $\(B\)$ es la velocidad de transmisión en baudios.

Cuando el sistema digital trabaja con un reloj de frecuencia \(f_{clk}\), el número aproximado de ciclos de reloj por bit se calcula mediante:

$$
N=\frac{f_{clk}}{B}
$$

Para una FPGA que opera con un reloj de 100 MHz y una comunicación de 115200 baudios:

$$
N=\frac{100\,000\,000}{115\,200}
$$

$$
N\approx 868.06\text{ ciclos}
$$

Por tanto, el circuito de transmisión y recepción debe generar una temporización que permita enviar y muestrear los bits respetando la duración correspondiente. Debido a que el número de ciclos debe ser entero en una implementación digital, se utiliza una aproximación mediante contadores o divisores de frecuencia.

#### Recepción y validación de datos

El receptor UART debe detectar el bit de inicio y utilizar la temporización configurada para muestrear los bits de datos en instantes adecuados. Una vez reconstruido el byte, puede entregarlo a la lógica digital que lo utilizará.

La confiabilidad de la comunicación depende de varios factores, entre ellos:

- La coincidencia de la velocidad de transmisión entre ambos dispositivos.
- La detección correcta del inicio y final de cada trama.
- La estabilidad de la señal durante los instantes de muestreo.
- La correcta identificación de los datos recibidos.
- El manejo de errores y de entradas que no correspondan al formato esperado.

En un sistema FPGA, la recepción serial también requiere considerar la sincronización de señales externas con el reloj interno, debido a que la señal RX no necesariamente cambia en los mismos instantes que el reloj del sistema.

En el contexto del juego Ahorcado, UART permite establecer un enlace entre la FPGA y una computadora. La computadora funciona como una terminal de entrada y salida, mientras que la lógica encargada de controlar las reglas de la partida permanece en la FPGA.

### 3. Periféricos mapeados a memoria

Los periféricos mapeados a memoria permiten que un procesador o bloque de control interactúe con dispositivos externos mediante registros internos asociados a direcciones específicas. En lugar de utilizar una interfaz completamente independiente para cada dispositivo, se establece una estructura común de lectura y escritura.

En una interfaz de 32 bits, los datos de escritura y lectura se representan mediante buses de 32 líneas. Las señales principales de una interfaz de este tipo incluyen:

- **clk:** reloj del sistema.
- **rst:** señal de reinicio.
- **write_enable:** indica si se realizará una operación de escritura.
- **addr:** selecciona el registro interno del periférico.
- **wdata:** contiene el dato que se desea escribir.
- **rdata:** entrega el contenido del registro seleccionado durante una lectura.

Cuando `write_enable` está activo, el periférico almacena el dato presente en `wdata` en el registro seleccionado por `addr`. Cuando está desactivado, el periférico presenta mediante `rdata` el contenido del registro correspondiente.

Esta organización permite separar la lógica interna del dispositivo de la lógica que lo controla. También facilita la reutilización de módulos, ya que diferentes periféricos pueden compartir una misma estructura de interfaz.

En el caso de los periféricos UART y LCD, los registros pueden utilizarse para almacenar datos, activar operaciones y consultar indicadores de estado. Por ejemplo, un registro de control puede contener bits que inicien una transferencia o indiquen que una operación ha finalizado, mientras que un registro de datos almacena la información que se desea transmitir o visualizar.

### 4. Memorias ROM y almacenamiento de palabras

Una memoria de solo lectura (ROM, *Read Only Memory*) es un elemento de almacenamiento que permite conservar información constante durante la operación del sistema. En una FPGA puede describirse mediante estructuras sintetizables de SystemVerilog, permitiendo almacenar tablas, constantes, secuencias de datos o cadenas de caracteres.

Una ROM puede representarse conceptualmente como un conjunto de posiciones de memoria. Cada posición se identifica mediante una dirección y contiene un dato de ancho determinado.

Si una memoria posee $\(2^n\)$ posiciones, entonces requiere \(n\) bits para representar todas sus direcciones. Por ejemplo, una memoria de 64 posiciones requiere seis bits para seleccionar una ubicación:

$$
2^6=64
$$

Cuando se almacenan palabras de longitud variable, es necesario definir una representación que permita identificar tanto los caracteres como la longitud de cada palabra. Una estrategia consiste en utilizar una cantidad fija de bits para representar cada carácter y reservar un campo adicional para indicar la longitud válida de la palabra.

En el juego Ahorcado, la ROM permite almacenar el banco de palabras utilizado durante las partidas. La lógica de control consulta la memoria para obtener la palabra seleccionada y posteriormente utiliza esa información para validar las letras recibidas.

### 5. Generadores pseudoaleatorios mediante LFSR

Un registro de desplazamiento con retroalimentación lineal (LFSR, *Linear Feedback Shift Register*) es un circuito secuencial utilizado para generar secuencias pseudoaleatorias de bits. Está compuesto por un conjunto de registros conectados en forma de desplazamiento y una función de retroalimentación que combina determinados bits mediante operaciones XOR.

En cada ciclo de reloj, el contenido del registro se desplaza y se introduce un nuevo bit calculado a partir de las posiciones seleccionadas para la retroalimentación.

La secuencia generada depende de:

- La cantidad de bits del registro.
- Las posiciones utilizadas para la retroalimentación.
- El valor inicial o semilla.
- La conexión definida entre los registros.

Un LFSR no genera números verdaderamente aleatorios, ya que su secuencia es determinista. Sin embargo, puede producir secuencias que presentan características pseudoaleatorias y que resultan útiles en aplicaciones digitales.

La longitud de la secuencia depende de la configuración del registro y de los términos de retroalimentación. Para determinadas configuraciones, un LFSR de \(n\) bits puede recorrer hasta:

$$
2^n-1
$$

estados distintos, excluyendo el estado de todos ceros cuando este no permite abandonar dicho estado.

En una aplicación que utiliza un banco de palabras, el valor generado por el LFSR puede emplearse para seleccionar un índice de memoria. Es necesario adaptar el valor generado al rango de direcciones disponibles y considerar que la selección debe respetar las restricciones establecidas para cada modo de operación.

### 6. Temporizadores regresivos y contadores

Un temporizador regresivo (*countdown timer*) es un circuito secuencial que disminuye periódicamente un valor almacenado hasta alcanzar cero. Se utiliza para controlar intervalos de tiempo y establecer límites temporales dentro de un sistema digital.

Para implementar un temporizador utilizando un reloj de frecuencia \(f_{clk}\), se requiere determinar cuántos ciclos de reloj corresponden a un segundo:

$$
N_{1s}=f_{clk}\cdot 1s
$$

Si el reloj de entrada es de 100 MHz:

$$
N_{1s}=100\,000\,000
$$

Por tanto, un contador puede utilizarse para acumular ciclos de reloj hasta alcanzar ese valor. Cuando se cumple la condición, se genera un pulso que representa el transcurso de un segundo y se decrementa el tiempo restante.

El proceso se repite hasta que el contador regresivo alcanza cero. En ese momento, el sistema puede activar una señal que indique que el tiempo disponible ha finalizado.

Para representar el tiempo en un display decimal, el valor debe separarse en dígitos. Si el número almacenado es \(V\), las unidades y decenas se obtienen mediante:

$$
\text{Unidades}=V\bmod 10
$$

$$
\text{Decenas}=\left\lfloor\frac{V}{10}\right\rfloor
$$

Esta conversión permite transformar el valor binario del contador en dígitos que posteriormente pueden ser representados mediante un display de siete segmentos.

### 7. Displays de siete segmentos y multiplexación

Un display de siete segmentos es un dispositivo de salida que permite representar caracteres numéricos mediante siete elementos luminosos identificados como \(a,b,c,d,e,f,g\). Cada combinación de segmentos encendidos permite representar un dígito decimal.

En los displays de varios dígitos, una técnica común es la multiplexación. Esta consiste en compartir las líneas de segmentos y activar los dígitos de manera secuencial. El circuito selecciona un dígito a la vez y presenta el patrón correspondiente durante un intervalo breve.

Al repetir este proceso a una frecuencia suficientemente alta, la persistencia de la visión humana hace que los dígitos parezcan estar encendidos simultáneamente.

La multiplexación permite reducir la cantidad de señales necesarias para controlar varios dígitos. Sin embargo, requiere una temporización adecuada para evitar parpadeos perceptibles y mantener una visualización estable.

En un sistema de juego, los displays pueden utilizarse para mostrar valores numéricos como el tiempo restante y el contador de partidas ganadas. Para ello, la lógica de visualización debe convertir los valores internos a dígitos decimales y generar los patrones correspondientes.

### 8. Pulsadores y eliminación de rebotes (*debouncing*)

Los pulsadores mecánicos son dispositivos de entrada que permiten al usuario introducir señales digitales mediante una acción física. Sin embargo, al presionar o liberar un pulsador, los contactos mecánicos pueden producir múltiples transiciones rápidas antes de estabilizarse.

Este fenómeno se conoce como rebote (*bouncing*) y puede provocar que una única pulsación sea interpretada como varios eventos digitales.

Para evitarlo se utilizan técnicas de eliminación de rebotes o *debouncing*. Una de las estrategias consiste en muestrear la señal del pulsador y exigir que permanezca estable durante un intervalo determinado antes de aceptar el cambio de estado.

Otra posibilidad es utilizar un contador que mida el tiempo durante el cual la señal se mantiene en un nivel lógico. Una vez que supera un umbral definido, se considera que la pulsación es válida.

En sistemas FPGA también es importante sincronizar las entradas provenientes de los pulsadores con el reloj interno, debido a que son señales externas y asíncronas respecto al reloj del sistema.

El uso de estas técnicas permite obtener señales de entrada más estables y evitar que una sola pulsación genere múltiples acciones, especialmente en funciones como seleccionar la dificultad o iniciar una partida.

### 9. Controlador LCD compatible con HD44780

Los módulos LCD compatibles con el controlador HD44780 permiten mostrar caracteres alfanuméricos mediante una interfaz digital. Una configuración común es la pantalla de 16 columnas por 2 filas, utilizada para presentar información de manera organizada.

El controlador dispone de registros internos para recibir instrucciones y datos. La señal RS (*Register Select*) permite seleccionar el tipo de información que se está enviando:

- RS = 0: el dato corresponde a una instrucción.
- RS = 1: el dato corresponde a un carácter que se desea visualizar.

La señal R/W (*Read/Write*) determina si se realizará una lectura o escritura:

- R/W = 0: operación de escritura.
- R/W = 1: operación de lectura.

Los pines de datos permiten transmitir los comandos o caracteres hacia el controlador. Dependiendo de la configuración del dispositivo, la comunicación puede realizarse mediante una interfaz de ocho o cuatro bits.

Entre las instrucciones disponibles se encuentran limpiar la pantalla, retornar el cursor a la posición inicial, seleccionar el modo de visualización y establecer la dirección de escritura.

#### Secuencia de inicialización y temporización

Antes de enviar caracteres, el controlador LCD debe completar una secuencia de inicialización. Esta secuencia establece el modo de operación y configura parámetros como la cantidad de líneas y el formato de los caracteres.

Posteriormente, las instrucciones y los datos deben enviarse respetando los tiempos indicados en la documentación del controlador. No es correcto asumir que una escritura se completa instantáneamente, ya que el dispositivo necesita un intervalo para procesar cada operación.

Por esta razón, el circuito de control debe administrar los tiempos de espera y evitar iniciar una nueva operación mientras el dispositivo todavía se encuentra ocupado. Cuando el controlador y la interfaz lo permiten, se puede utilizar una señal de estado para identificar si está ocupado o si una operación ha finalizado.

En una aplicación como el juego Ahorcado, el LCD permite presentar el modo seleccionado, la palabra oculta, las letras que han sido acertadas, los intentos disponibles y el resultado final de la partida.

### 10. Generación de señales sonoras mediante un buzzer pasivo

Un buzzer pasivo es un dispositivo que produce sonido cuando recibe una señal eléctrica periódica. La frecuencia de la señal aplicada determina principalmente el tono generado.

En un sistema digital, una forma sencilla de generar esta señal es utilizar una onda cuadrada. Para obtener una frecuencia determinada a partir de un reloj de entrada, se debe calcular la cantidad de ciclos correspondientes a medio período:

$$
N=\frac{f_{clk}}{2f}
$$

donde:

- N es el número de ciclos de reloj por semiperíodo.
- (f_{clk} es la frecuencia del reloj del sistema.
- f es la frecuencia deseada para el buzzer.

Un contador incrementa su valor hasta alcanzar el límite establecido. Cuando llega a ese valor, la salida cambia de estado, alternando entre nivel alto y bajo. La repetición de este proceso produce una señal cuadrada.

Además de la frecuencia, puede controlarse la duración del sonido mediante un contador independiente. Esto permite activar el buzzer durante un intervalo definido y desactivarlo una vez que se cumple dicho tiempo.

En sistemas interactivos, pueden utilizarse diferentes frecuencias o duraciones para distinguir eventos, proporcionando retroalimentación auditiva al usuario.

---

## Presentacion de resultados

### Simulación autoverificable

#### TOP_GLOBAL

```text
========================================
PRUEBA FINAL TOP_GLOBAL ACTUALIZADO
========================================

PRUEBA INICIALIZACION

PASS - LCD muestra FACIL
PASS - LED seleccion de modo

========================================
PARTIDA FACIL - CASA
========================================
PASS - Mensaje UART ID 0 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:6
PASS - Modo facil activo
PASS - Palabra CASA cargada
PASS - Timer facil = 60
PASS - LED partida activa

========================================
PRUEBA LETRA A
========================================
PASS - LCD palabra -A-A
PASS - Mensaje UART ID 2 correcto
PASS - LCD muestra INTENTOS:6
PASS - A revela ambas posiciones

========================================
PRUEBA LETRA Z
========================================
PASS - LCD palabra -A-A
PASS - LCD muestra INTENTOS:5
PASS - Mensaje UART ID 3 correcto
PASS - Fallos = 1

========================================
PRUEBA LETRA C
========================================
PASS - LCD palabra CA-A
PASS - Mensaje UART ID 2 correcto
PASS - LCD muestra INTENTOS:5
PASS - Queda una letra

========================================
PRUEBA VICTORIA
========================================
PASS - LCD palabra CASA
PASS - Mensaje UART ID 2 correcto
PASS - LCD muestra INTENTOS:5
PASS - Mensaje UART ID 4 correcto
PASS - LCD muestra GANASTE
PASS - GameWin activo
PASS - LED resultado victoria
PASS - Contador de victorias = 01

========================================
PRUEBA MODO DIFICIL
========================================
PASS - Hardmode seleccionado
PASS - LCD muestra DIFICIL
PASS - Mensaje UART ID 1 correcto
PASS - Palabra dificil de 6 letras
PASS - Timer dificil = 45

========================================
PRUEBA DERROTA POR 6 FALLOS
========================================
PASS - LCD muestra FACIL
PASS - Mensaje UART ID 0 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:6
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:5
PASS - Mensaje UART ID 3 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:4
PASS - Mensaje UART ID 3 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:3
PASS - Mensaje UART ID 3 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:2
PASS - Mensaje UART ID 3 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:1
PASS - Mensaje UART ID 3 correcto
PASS - LCD palabra ----
PASS - LCD muestra INTENTOS:0
PASS - Mensaje UART ID 3 correcto
PASS - Mensaje UART ID 5 correcto
PASS - LCD muestra PERDISTE
PASS - Fallos = 6
PASS - GameLose activo
PASS - LED resultado derrota

========================================
TODAS LAS PRUEBAS DE TOP_GLOBAL PASARON
========================================
```

#### TOP_LCD

```text
========================================
PRUEBA NUEVO TOP_LCD
========================================
PRUEBA SELECCION FACIL

PASS - LCD muestra FACIL

PRUEBA CAMBIO A DIFICIL
PASS - LCD muestra DIFICIL

PRUEBA REGRESO A FACIL
PASS - LCD muestra FACIL

========================================
PRUEBA INICIO DE JUEGO
========================================
PASS - Palabra LCD: ----
PASS - LCD muestra INTENTOS:6

========================================
PRUEBA LETRA A
========================================
PASS - Palabra LCD: -A-A
PASS - LCD muestra INTENTOS:6

========================================
PRUEBA FALLO
========================================
PASS - Palabra LCD: -A-A
PASS - LCD muestra INTENTOS:5

========================================
PRUEBA LETRA C
========================================
PASS - Palabra LCD: CA-A
PASS - LCD muestra INTENTOS:5

========================================
PRUEBA LETRA S
========================================
PASS - Palabra LCD: CASA
PASS - LCD muestra INTENTOS:5

========================================
PRUEBA GANASTE
========================================
PASS - LCD muestra GANASTE

========================================
PRUEBA BUS DE 32 BITS
========================================
PASS - Escrituras al registro DATOS: 104
PASS - Escrituras al registro CONTROL: 109
PASS - Bit CLEAR utilizado por bus
PASS - Bus genero escritura RS=1
PASS - Bus genero escritura RS=0

========================================
PRUEBA PERDISTE
========================================
PASS - LCD muestra FACIL
PASS - Palabra LCD: ----
PASS - LCD muestra INTENTOS:6
PASS - LCD muestra PERDISTE

========================================
TODAS LAS PRUEBAS DEL NUEVO TOP_LCD PASARON
========================================
```

#### TOP_PERI

```text
========================================
PRUEBA TOP_PERI
========================================
PASS - TOP_LCD integrado correctamente
PRUEBA LED ESTADO INICIAL
PASS - LED seleccion de modo
PRUEBA DISPLAY TIMER = 45
PASS - Conversion TimerS 45 -> 4,5
PASS - Punto decimal apagado
PRUEBA BTN_SEL
PASS - BTN_SEL genero un pulso
PRUEBA BTN_OK
PASS - BTN_OK genero un pulso
PRUEBA ESTADO PARTIDA
PASS - LED partida activa
PRUEBA SONIDO LETRA CORRECTA
PASS - Pulso de letra correcta
PASS - Buzzer correcto activo
PRUEBA SONIDO LETRA INCORRECTA
PASS - Pulso de letra incorrecta
PASS - Buzzer incorrecto activo
PRUEBA VICTORIA Y PRIORIDAD BUZZER
PASS - Pulso de victoria
PASS - Victoria tiene prioridad sobre sonido correcto
PASS - LED resultado activo
PASS - Contador de victorias = 01
PASS - GameWin sostenido no cuenta doble
PASS - Buzzer victoria activo
PRUEBA DERROTA Y PRIORIDAD BUZZER
PASS - Pulso de derrota
PASS - Derrota tiene prioridad sobre sonido incorrecto
PASS - LED resultado en derrota
PASS - Buzzer derrota activo
PASS - Regreso a seleccion de modo
========================================
TODAS LAS PRUEBAS DE TOP_PERI PASARON
========================================
```

#### Top_Juego

```text
----------------------------------
PRUEBA RESET
----------------------------------
PASS - Estado inicial
PASS - Fallos = 0
PASS - GameOver desactivado

----------------------------------
PRUEBA ROM
----------------------------------
PASS - Largo CASA = 4
PASS - Palabra = CASA

----------------------------------
PRUEBA DIFICULTAD
----------------------------------
PASS - Hardmode = 1
PASS - Hardmode = 0

----------------------------------
PRUEBA INICIO
----------------------------------
PASS - Estado LlamadaPalabra
PASS - Estado PalabraActiva
PASS - LetrasRestantes = 4
PASS - Timer = 60

----------------------------------
PRUEBA LETRA A
----------------------------------
PASS - A es correcta
PASS - Quedan 2 letras
PASS - Dos A reveladas
PASS - Regresa a PalabraActiva

----------------------------------
PRUEBA LETRA REPETIDA
----------------------------------
PASS - A repetida ignorada
PASS - No cambia LetrasRestantes
PASS - No aumenta Fallos

----------------------------------
PRUEBA LETRA Z
----------------------------------
PASS - Z es incorrecta
PASS - Fallos = 1
PASS - Regresa a PalabraActiva

----------------------------------
PRUEBA VICTORIA
----------------------------------
PASS - C deja 1 letra
PASS - S completa CASA
PASS - Estado GameOverWIN
PASS - GameWin = 1

==================================
TODAS LAS PRUEBAS PASARON
==================================
```

## Analisis de resultados 

### 1. Validación de la lógica principal del juego

Los resultados obtenidos en la simulación del módulo `Top_Juego` permiten analizar el comportamiento de la lógica encargada de administrar las reglas principales del Ahorcado. Las pruebas realizadas verificaron el reinicio del sistema, la lectura de la palabra almacenada en la ROM, la selección de dificultad, el inicio de una partida y la validación de letras.

Uno de los casos relevantes corresponde a la palabra `CASA`. Al ingresar la letra A, el sistema identificó correctamente las dos posiciones en las que aparece dicho carácter y actualizó la cantidad de letras restantes. Este resultado permite comprobar que la lógica no se limita a detectar la presencia de una letra, sino que también identifica todas sus ocurrencias dentro de la palabra.

También se verificó el comportamiento ante una letra repetida. La segunda recepción de la letra A fue ignorada y no modificó el número de letras restantes ni incrementó el contador de fallos. Esto es importante porque evita penalizar al jugador por ingresar nuevamente una letra que ya había sido utilizada, de acuerdo con las reglas establecidas para el juego.

Por otra parte, al ingresar la letra Z, el sistema identificó que no pertenecía a la palabra seleccionada e incrementó el contador de fallos. Finalmente, al revelar las letras C y S, la palabra quedó completamente descubierta y la máquina de estados alcanzó la condición de victoria.

En conjunto, estas pruebas permiten afirmar que la lógica principal respondió correctamente ante los casos de acierto, error y repetición de letras que fueron evaluados. Además, muestran que las transiciones de estado y la actualización de las variables internas mantienen una relación coherente con las reglas del juego.

### 2. Funcionamiento del LCD y su interfaz de control

Las pruebas realizadas sobre `TOP_LCD` permiten verificar la capacidad del sistema para actualizar la información presentada en la pantalla según los diferentes eventos de una partida.

Durante la simulación se comprobó la visualización de los modos FACIL y DIFICIL, la presentación inicial de la palabra oculta, la actualización de las letras acertadas y el cambio hacia los mensajes de victoria y derrota.

El caso de la palabra `CASA` resulta especialmente útil para analizar la actualización de la pantalla. Inicialmente se muestra la palabra oculta como `----`. Después de ingresar la letra A, el contenido cambia a `-A-A`; posteriormente, con las letras C y S, se obtiene `CA-A` y finalmente `CASA`. Esta secuencia evidencia que la información mostrada por el LCD se actualiza de acuerdo con el progreso de la partida.

También se verificó la comunicación entre el bloque de control y la interfaz del periférico mediante el bus de 32 bits. Las pruebas registraron escrituras tanto en el registro de datos como en el registro de control, además de operaciones asociadas a los bits de limpieza y selección entre comandos y caracteres.

Estos resultados son importantes porque el controlador LCD requiere una secuencia ordenada de instrucciones y datos. Por lo tanto, no basta con generar el carácter que se desea mostrar: también es necesario controlar la selección del registro y respetar la temporización del dispositivo.

Las pruebas indican que la lógica de control generó las operaciones esperadas para los escenarios evaluados. Sin embargo, las simulaciones funcionales no sustituyen la comprobación física de los tiempos de inicialización, escritura y actualización de la pantalla. Por esta razón, las formas de onda de las señales de control y datos del LCD permiten complementar la evidencia y analizar con mayor detalle la secuencia temporal de las operaciones.

### 3. Integración de periféricos e indicadores locales

La simulación de `TOP_PERI` permitió comprobar la interacción entre el control del juego y los periféricos encargados de proporcionar retroalimentación local.

En primer lugar, se verificó que los LED reflejaran las condiciones generales del sistema, diferenciando la selección de modo, una partida activa y el estado final. Esto permite que el usuario identifique visualmente la etapa en la que se encuentra el juego.

También se comprobó la conversión del valor 45 para su representación en el display de siete segmentos. El resultado de la conversión corresponde a cuatro decenas y cinco unidades, lo que demuestra que el circuito puede separar el valor numérico en los dígitos requeridos para la visualización.

En cuanto al buzzer, las pruebas verificaron la generación de señales asociadas a letras correctas, letras incorrectas, victoria y derrota. Un aspecto importante fue la comprobación de las prioridades de los eventos: las señales de victoria y derrota tienen prioridad sobre los sonidos asociados a aciertos o errores. Esto evita que un evento de menor importancia interfiera con la retroalimentación correspondiente a la finalización de la partida.

Además, se verificó que el contador de victorias no incrementara repetidamente mientras la señal `GameWin` permaneciera activa. Este comportamiento es relevante porque evita contabilizar varias victorias a partir de un único evento.

En general, los resultados muestran que los periféricos locales responden a las señales de control esperadas y que su integración permite complementar la información enviada a través de UART con indicadores visuales y auditivos.

### 4. Integración del sistema completo

La simulación de `TOP_GLOBAL` permite analizar el comportamiento del sistema una vez integrados los principales bloques funcionales. A diferencia de las pruebas individuales, esta verificación permite observar cómo se relacionan la lógica del juego, el LCD, los indicadores locales y la comunicación UART.

Durante la prueba de una partida en modo fácil con la palabra `CASA`, el sistema inició correctamente, presentó la palabra oculta y mostró los seis intentos disponibles. También se verificó que el temporizador se inicializara en 60 segundos y que el LED indicara que la partida se encontraba activa.

Posteriormente, al ingresar la letra A, la pantalla mostró `-A-A` y se generó el mensaje UART correspondiente a un acierto. Al ingresar Z, el patrón de la palabra permaneció sin cambios y los intentos disponibles disminuyeron de seis a cinco. Esta respuesta es coherente con la diferencia entre una letra correcta y una incorrecta.

La partida continuó hasta revelar la palabra completa. En ese momento, el sistema generó el mensaje de victoria, mostró el texto `GANASTE`, activó la señal correspondiente y actualizó el contador de victorias.

También se evaluó el modo difícil, verificando la selección de una palabra de seis caracteres y la configuración del temporizador en 45 segundos. Esto permite comprobar que la dificultad modifica tanto las condiciones de selección de palabras como el tiempo disponible para completar la partida.

Finalmente, se realizó una prueba de derrota por acumulación de seis errores. En ella, el sistema decrementó progresivamente los intentos disponibles hasta llegar a cero, generó el mensaje UART correspondiente a la finalización y mostró `PERDISTE` en el LCD. La señal de derrota y el indicador LED también se activaron correctamente.

La integración de estos comportamientos demuestra que los módulos principales pueden trabajar de manera coordinada para ejecutar una partida completa bajo los escenarios simulados. Asimismo, la correspondencia entre las actualizaciones del LCD, los mensajes UART y las señales internas de control permite comprobar que los diferentes bloques mantienen una interpretación consistente del estado del juego.

### 5. Análisis de la estrategia de validación

La utilización de bancos de prueba autoverificables permitió comprobar automáticamente diferentes condiciones de funcionamiento, reduciendo la necesidad de inspeccionar manualmente cada resultado. Los mensajes `PASS` indican que las condiciones establecidas en cada prueba se cumplieron durante la simulación.

La estrategia de validación cubrió diferentes niveles del diseño:

- `Top_Juego`: permitió verificar la lógica principal, incluyendo la ROM, la dificultad, la validación de letras, la repetición de caracteres y la victoria.
- `TOP_LCD`: permitió comprobar la actualización de la pantalla y las operaciones realizadas mediante la interfaz de 32 bits.
- `TOP_PERI`: permitió evaluar los LED, el display, el buzzer y la interacción entre estos periféricos.
- `TOP_GLOBAL`: permitió verificar la integración de los principales bloques mediante escenarios completos de partida.

Esta división resulta adecuada porque permite identificar con mayor facilidad el origen de un problema. Si una prueba individual falla, es posible concentrar la depuración en el módulo correspondiente. Si los bloques individuales funcionan, pero una prueba de integración falla, se debe analizar principalmente la comunicación entre módulos, las señales de control y las condiciones temporales compartidas.

A pesar de los resultados satisfactorios, es importante considerar que una simulación autoverificable únicamente demuestra el comportamiento de las señales y condiciones incluidas en el banco de pruebas. Por lo tanto, no debe interpretarse como una comprobación exhaustiva de todas las condiciones posibles de operación.

Entre los aspectos que conviene complementar se encuentran la recepción de datos inválidos por UART, el comportamiento ante entradas recibidas fuera de una partida activa, la finalización por agotamiento del tiempo y la verificación temporal de la comunicación serial. Estos casos permiten ampliar la cobertura de las pruebas y acercar la validación a las condiciones de operación especificadas para el sistema.

Las formas de onda de los módulos seleccionados complementan los resultados autoverificables, ya que permiten observar directamente la evolución de las señales, la duración de las operaciones y la relación temporal entre las entradas y las salidas. En particular, resulta útil analizar las señales relacionadas con la recepción UART, las transiciones de la máquina de estados y las operaciones de escritura del LCD.

### 6. Limitaciones y posibles mejoras

Aunque las pruebas presentadas muestran un comportamiento satisfactorio para los escenarios evaluados, existen aspectos que pueden ampliarse para obtener una validación más completa.

Una primera mejora consiste en aumentar la cobertura de los bancos de prueba. Además de los casos normales de acierto, error y victoria, sería conveniente evaluar condiciones de borde, como el agotamiento del tiempo, la recepción de caracteres no válidos, las entradas repetidas en diferentes etapas y la recepción de datos cuando el sistema no se encuentra en una partida activa.

También resulta conveniente complementar los mensajes de autoverificación con formas de onda de señales representativas. Esto permitiría estudiar con mayor detalle el funcionamiento temporal de los módulos y explicar cómo se producen las transiciones y actualizaciones internas.

En el caso de la comunicación UART, sería útil incluir una validación más amplia de las tramas recibidas y transmitidas, verificando que la información enviada por la FPGA corresponda al evento ocurrido y que los datos recibidos desde la computadora sean interpretados correctamente.

Finalmente, el análisis podría enriquecerse mediante la incorporación de los resultados de síntesis, utilización de recursos y análisis de temporización de la FPGA. Estos datos permitirían complementar la validación funcional con una evaluación de los recursos de hardware utilizados y del cumplimiento de las restricciones temporales del diseño.

En consecuencia, los resultados obtenidos permiten considerar que la solución cumple los escenarios funcionales evaluados, aunque una validación más extensa y la incorporación de mediciones físicas y temporales proporcionarían una caracterización más completa del sistema.

---

## Conclusiónes


## Conclusiones

1. Se diseñó e implementó el juego Ahorcado sobre la FPGA Digilent Basys 3 mediante una arquitectura modular descrita en SystemVerilog. La división del sistema en bloques funcionales permitió desarrollar y verificar de manera independiente la lógica del juego, los periféricos y las interfaces de comunicación. A partir de esta experiencia se comprendió que una arquitectura modular no solo facilita la organización del código, sino que también simplifica la identificación de errores y permite realizar modificaciones sin afectar necesariamente el funcionamiento del sistema completo.

2. La implementación de la lógica principal mediante una máquina de estados finitos permitió administrar las diferentes etapas de una partida y establecer condiciones claras para las transiciones entre ellas. Las pruebas realizadas con la palabra `CASA` verificaron la identificación de letras correctas, la revelación de todas sus ocurrencias, el manejo de letras incorrectas y la finalización por victoria o derrota. Una de las principales lecciones aprendidas fue la importancia de contemplar casos particulares durante el diseño, como el ingreso de letras repetidas, ya que estos comportamientos requieren condiciones adicionales para evitar modificaciones incorrectas en los contadores y variables internas.

3. La comunicación UART permitió establecer un enlace bidireccional entre la FPGA y la aplicación desarrollada en Python, haciendo posible que el usuario interactuara con el juego desde una computadora mientras la lógica de control permanecía en el hardware. Esta integración permitió comprender la importancia de definir correctamente los formatos de comunicación y coordinar las operaciones de transmisión y recepción con los eventos internos del sistema. También permitió reconocer que una comunicación serial confiable depende tanto del funcionamiento del protocolo como de la correcta interpretación de los datos recibidos por la lógica de control.

4. La integración del LCD, los displays de siete segmentos, los LED y el buzzer permitió proporcionar retroalimentación visual y auditiva durante las partidas. Las simulaciones comprobaron la actualización de la palabra, la presentación de los mensajes de victoria y derrota, la representación de valores numéricos y la generación de sonidos asociados a diferentes eventos. A partir de este proceso se aprendió que cada periférico posee requisitos particulares de operación y temporización, por lo que su integración requiere considerar las características individuales de cada dispositivo y no únicamente las señales necesarias para controlarlo.

5. La estrategia de validación basada en bancos de prueba autoverificables permitió comprobar el funcionamiento de los módulos individuales y del sistema integrado. Los escenarios evaluados demostraron que las operaciones principales se ejecutaron de acuerdo con las condiciones esperadas. Una lección importante fue reconocer que el funcionamiento correcto de un módulo por separado no garantiza necesariamente que el sistema completo opere adecuadamente. Durante la integración también deben verificarse las conexiones, los tiempos de respuesta y la compatibilidad entre las señales de los distintos bloques. Por esta razón, resulta conveniente realizar pruebas progresivas antes de integrar el diseño completo.

6. El desarrollo permitió comprender la importancia de utilizar una única referencia de reloj de 100 MHz para coordinar las operaciones secuenciales del sistema. Los temporizadores, contadores, circuitos de multiplexación y generadores de señales dependen de una temporización adecuada para cumplir sus funciones. Además, se reforzó la importancia de calcular correctamente los intervalos de tiempo y considerar que los dispositivos externos, como el LCD y la interfaz UART, requieren respetar condiciones temporales específicas.

7. Finalmente, el proyecto permitió aplicar de manera conjunta conocimientos de diseño RTL, máquinas de estados finitos, memorias ROM, generación pseudoaleatoria, comunicación serial y control de periféricos. La principal lección aprendida fue que el desarrollo de un sistema digital completo requiere mucho más que implementar individualmente cada función: es necesario establecer una arquitectura coherente, definir interfaces claras, validar progresivamente los módulos y analizar su comportamiento durante la integración. Los resultados obtenidos respaldan el funcionamiento de los escenarios simulados y permiten identificar oportunidades de mejora, principalmente en la ampliación de la cobertura de pruebas, el análisis de formas de onda y la verificación temporal del sistema.


### Fuentes
[1]   David Harris y Sarah Harris. Digital Design and Computer Architecture. RISC-V
      Edition. Morgan Kaufmann, 2022, pagina 564. ´ ISBN: 978-0-12-820064-3.

[2] 	TI Precision Labs – Microcontrollers “UART Protocol Overview”, sf. [online]: 
      https://www.ti.com/content/dam/videos/external-videos/zh-tw/9/3816841626001/6313217959112.mp4/subassets/uart_protocol_overview_and_error_sources_0.pdf

[3] 	R. Xie, "Design and Simulation of UART Protocol Based on FPGA," 2024 6th International Conference on Applied Machine Learning (ICAML), Dalian, China, 2024,        pp. 551-557, 
      doi:   10.1109/ICAML64299.2024.00103.

[4] 	W. Huang and G. Sheng, "Analysis and Research on UART Communication Protocol," 2024 4th Asia-Pacific Conference on Communications Technology and Computer          Science (ACCTCS), Shenyang, China, 2024,         pp. 768-771, doi: 10.1109/ACCTCS61748.2024.00140. 
