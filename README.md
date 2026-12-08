# EL3313 Proyecto 2: Ahorcado sobre FPGA con periféricos y UART

Repositorio del proyecto final de Ahorcado desarrollado sobre una Digilent Basys 3 (XC7A35T). El juego utiliza módulos RTL en SystemVerilog para controlar la partida, leer palabras desde una ROM, validar letras, administrar el tiempo y comunicar eventos a una aplicación de PC por UART.

## Características del proyecto
En base a los criterios del enunciado del proyecto, se cumplieron los siguientes objetivos. 
- La palabra secreta se selecciona aleatoriamente desde una ROM de 50 palabras.
- El usuario elige el modo fácil o difícil y confirma mediante los pulsadores locales.
- Cada letra recibida por la FPGA se valida contra la palabra activa.
- El sistema controla aciertos, fallos, tiempo restante, victoria y derrota.
- La aplicación de Python permite enviar letras desde la PC y visualizar los eventos recibidos desde la FPGA.
- Los periféricos locales presentan el estado del juego mediante LCD, LEDs, display de siete segmentos y buzzer.

## Estructura del repositorio (Distribución de Folders)

- `modulos/src/Juego/`: FSM del juego, validador de letras, ROM, LFSR, índice aleatorio y temporizador.
- `modulos/src/Perifericos/`: LCD, botones, display de siete segmentos, LEDs, buzzer y contadores auxiliares.
- `modulos/src/UART/`: transmisión, recepción, arbitraje, periférico y control de mensajes seriales.
- `modulos/src/TOPS/`: módulos de integración de juego, periféricos, UART y top global.
- `modulos/tb/`: bancos de prueba SystemVerilog para módulos individuales y niveles de integración.
- `modulos/constraints/`: restricciones de pines y reloj para la Basys 3.
- `pc_app.py`: aplicación de consola en Python para la comunicación UART.
- `docs/diseno/`: diagramas y especificación de arquitectura del sistema.
- `docs/informe/`: documento técnico final del proyecto.

## Arquitectura del sistema
### Módulos y Programas Principales
Al contener una variedad de módulos y submódulos, para este trabajo se requiriró una estructura dividida. Quedando la siguiente distribución  
- `TOP_GLOBAL.sv (Ubicado en modulos/src/TOPS/)`: integración del sistema completo.
- `Top_Juego.sv (Ubicado en modulos/src/TOPS/)`: núcleo funcional del juego.
- `FSM_Juego.sv (Ubicado en modulos/src/Juego/)`: máquina de estados principal.
- `ROM.sv (Ubicado en modulos/src/Juego/)`: banco de palabras disponibles.
- `Timer.sv (Ubicado en modulos/src/Juego/)`: temporizador por dificultad.
- `UART_CONTROL.sv (Ubicado en modulos/src/TOPS/)`: enlace UART con la aplicación de PC.
- `UART_EVENTOS.sv (Ubicado en modulos/src/TOPS/)`: detección y transmisión de eventos.
- `TOP_LCD.sv (Ubicado en modulos/src/Perifericos/)`: control de presentación en LCD.
- `pc_app.py`: terminal serial del jugador.

### Integración TOP
El top de integración es `modulos/src/TOPS/TOP_GLOBAL.sv`. Este módulo instancia los subsistemas principales:

- `Top_Juego`: integra la máquina de estados, la ROM, la selección aleatoria, la validación y el temporizador.
- `TOP_PERI`: integra botones, LCD, LEDs, display de siete segmentos y buzzer.
- `UART_CONTROL`: administra la recepción de letras y la transmisión de eventos.
- `UART_EVENTOS`: detecta cambios de modo, aciertos, fallos y resultados finales.

### Funciones del sistema
La arquitectura separa claramente las funciones del sistema:

- La FSM de `FSM_Juego.sv` gobierna la selección de dificultad, carga de palabra, validación de letras y condición de victoria o derrota.
- `Random_index.sv` selecciona un índice usando un LFSR; el modo difícil se limita a palabras con más de cinco caracteres.
- `ROM.sv` contiene las 50 palabras disponibles y entrega el texto y su longitud.
- `LetraVali.sv` compara la letra recibida con cada posición de la palabra y revela todas las coincidencias.
- `Timer.sv` asigna 60 segundos al modo fácil y 45 segundos al modo difícil.
- La interfaz UART utiliza una velocidad de 115200 baudios, 8 bits de datos, sin paridad y un bit de parada.

Toda la lógica de reglas y validaciones reside en la FPGA. La aplicación de PC actúa como terminal de entrada y salida, no como controlador del juego.

## Modos de juego y periféricos

Los modos se seleccionan con los pulsadores de la Basys 3:

- **Modo fácil:** palabras de la ROM completa y 60 segundos por partida.
- **Modo difícil:** palabras con más de cinco caracteres y 45 segundos por partida.

Durante la partida se utilizan los siguientes periféricos:

- **LCD 16x2:** muestra dificultad, palabra con letras ocultas y resultado.
- **LEDs:** representan estados como selección de modo y partida activa.
- **Display de siete segmentos:** muestra información numérica del juego.
- **Buzzer:** genera retroalimentación para aciertos, fallos y resultados finales.
- **UART:** intercambia letras y eventos entre la FPGA y la PC.

## Instalación y dependencias

Para utilizar el proyecto se requieren las siguientes herramientas y componentes:

Hardware: tarjeta FPGA Digilent Basys 3 con dispositivo XC7A35T.

AMD Vivado Design Suite: herramienta utilizada para sintetizar, implementar y generar el archivo de configuración de la FPGA.

Python 3: necesario para ejecutar la aplicación de comunicación desde la PC.

PySerial: biblioteca de Python utilizada para establecer la comunicación UART.

Conexión USB: cable USB de la Basys 3 para programar la FPGA y establecer la comunicación con la computadora.

## Aplicación de PC

## Aplicación de PC

La aplicación `pc_app.py` funciona como interfaz de comunicación serial entre el jugador y la FPGA. Permite identificar los puertos serie disponibles, establecer la conexión con la Basys 3, enviar letras y visualizar los eventos transmitidos desde la FPGA durante la partida.

**Requisitos:**

- Python 3.
- Biblioteca `pyserial`.
- Conexión USB-UART de la Basys 3.

**Instalación:**

1. Descargar o clonar el repositorio del proyecto.
2. Verificar que Python 3 esté instalado.
3. Abrir una terminal en la carpeta raíz del repositorio.
4. Instalar la dependencia necesaria:

```bash
python -m pip install pyserial
```

**Ejecución de la aplicación:**

Una vez instaladas las dependencias y programada la FPGA, ejecutar:

```bash
python pc_app.py
```

Al iniciar, la aplicación muestra los puertos serie disponibles y permite seleccionar el correspondiente a la Basys 3. La comunicación utiliza una velocidad de 115200 baudios, con 8 bits de datos, sin paridad y un bit de parada (8N1).

La aplicación convierte las letras ingresadas a mayúsculas y valida que sean un único carácter entre A y Z antes de transmitirlas.

Para cerrar la sesión, introducir `salir` o utilizar Ctrl+C.


## Ejecución Del Proyecto con Basys 3 Vía Vivado
## Ejecución Del Proyecto con Basys 3 Vía Vivado

Para compilar y ejecutar el diseño sobre la tarjeta Basys 3, se requiere AMD Vivado Design Suite y la tarjeta FPGA Digilent Basys 3 (XC7A35T).

**Compilación del hardware:**

1. Crear un proyecto en Vivado para la Basys 3 con el dispositivo XC7A35T (o seleccionar directamente la tarjeta en la configuración del proyecto).
2. Agregar todos los archivos fuente `.sv` ubicados en `modulos/src`.
3. Seleccionar `TOP_GLOBAL.sv`, ubicado en `modulos/src/TOPS/`, como módulo principal (*Top Module*).
4. Agregar `modulos/constraints/Basys-3-Master.xdc` como archivo de restricciones.
5. Ejecutar la síntesis mediante **Run Synthesis**.
6. Ejecutar la implementación mediante **Run Implementation**.
7. Generar el archivo de configuración de la FPGA mediante **Generate Bitstream**.

Los archivos ubicados en `modulos/tb/` corresponden a los bancos de prueba SystemVerilog y se utilizan para realizar simulaciones. No deben incorporarse como parte del diseño sintetizable principal.

**Programación de la FPGA:**

1. Conectar la Basys 3 a la computadora mediante el cable USB.
2. Abrir **Hardware Manager** en Vivado.
3. Establecer la conexión con la tarjeta mediante **Open Target** y seleccionar **Auto Connect**.
4. Seleccionar el dispositivo FPGA detectado.
5. Utilizar la opción **Program Device** y cargar el archivo `.bit` generado durante la compilación.

**Ejecución del juego:**

Una vez programada la FPGA:

1. Abrir una terminal en la carpeta raíz del repositorio.
2. Ejecutar la aplicación de PC:

```bash
python pc_app.py
```

3. Seleccionar el puerto COM/TTY correspondiente a la conexión USB-UART de la Basys 3.
4. Una vez establecida la comunicación, utilizar la consola para enviar letras mayúsculas de la A a la Z y participar en la partida.

La aplicación permite visualizar los eventos transmitidos desde la FPGA durante el desarrollo del juego. Para finalizar la sesión, introducir `salir` o utilizar Ctrl+C.


## Demostraciones
Se adjunta por fines de defensa del proyecto una [Demostración y explicación del código utilizado](https://youtu.be/8PXXbEcNKPs).

Como ejemplo de funcionalidad, se adjunta una [Demostración funcional de la FPGA y periféricos en juego](https://youtu.be/hoVYSvu8pEc).
