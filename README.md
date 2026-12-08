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

## Aplicación de PC

La aplicación `pc_app.py` muestra los puertos serie disponibles, permite conectar uno a la FPGA y recibe letras mayúsculas desde la consola. Antes de enviarlas, convierte la entrada a mayúscula y valida que sea un único carácter A-Z.

Requisitos:

- Python 3.
- Biblioteca `pyserial`.
- Conexión USB-UART de la Basys 3.

```bash
python -m pip install pyserial
python pc_app.py
```

Al ejecutar la aplicación se puede seleccionar el puerto COM/TTY correspondiente. Para cerrar la sesión, introduzca `salir` o use Ctrl+C.

## Ejecución Del Proyecto con Basys 3 Vía Vivado
Para ejecutar el diseño físico con Vivado, realizar lo siguiente:

1. Crear un proyecto para la Basys 3 con el modelo XC7A35T (O en su defecto configurar el apartado de board en Basys 3).
2. Agregar todos los archivos `.sv` de `modulos/src` al proyecto.
3. Seleccionar `TOP_GLOBAL.sv` como módulo top.
4. Agregar `modulos/constraints/Basys-3-Master.xdc` como archivo de restricciones.
5. Sintetizar, implementar y generar el archivo de configuración.
6. Conectar la Basys 3 al PC mediante el puerto USB-UART y ejecutar `pc_app.py`.

Los bancos de prueba pueden ejecutarse con un simulador compatible con SystemVerilog desde `modulos/tb/`.


## Demostraciones
Se adjunta por fines de defensa del proyecto una [Demostración y explicación del código utilizado](https://youtu.be/8PXXbEcNKPs).

Como ejemplo de funcionalidad, se adjunta una [Demostración funcional de la FPGA y periféricos en juego](https://youtu.be/hoVYSvu8pEc).