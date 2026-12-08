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

## Arquitectura del sistema

El top de integración es `modulos/src/TOPS/TOP_GLOBAL.sv`. Este módulo instancia los subsistemas principales:

- `Top_Juego`: integra la máquina de estados, la ROM, la selección aleatoria, la validación y el temporizador.
- `TOP_PERI`: integra botones, LCD, LEDs, display de siete segmentos y buzzer.
- `UART_CONTROL`: administra la recepción de letras y la transmisión de eventos.
- `UART_EVENTOS`: detecta cambios de modo, aciertos, fallos y resultados finales.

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


## Demostraciones

[Demostración y explicación del código utilizado](https://youtu.be/8PXXbEcNKPs)

[Demostración funcional de la FPGA y periféricos en juego](https://youtu.be/hoVYSvu8pEc)