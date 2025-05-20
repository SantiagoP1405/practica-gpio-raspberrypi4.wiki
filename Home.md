# Introducción:
En esta práctica se busca comprender la configuración y operación de los pines GPIO de una Raspberry Pi al utilizarlos como salidas digitales. Para ello, se diseñará un sistema que cuente de 0 a F (en hexadecimal) utilizando un display de 7 segmentos (ánodo común), el cual se actualizará cada segundo. Este sistema requiere definir al menos siete pines GPIO como salidas digitales, cada uno conectado a un segmento del display (a, b, c, d, e, f, g).

### Herramientas utilizadas
* Raspberry Pi 4 con sistema operativo Raspbian.
* Python 3 con la biblioteca RPi.GPIO.
* Display de 7 segmentos (ánodo común).
* Resistencias (220Ω – 330Ω) para limitar corriente.
* Protoboard y cables de conexión.

### Elementos que garantizan los resultados
* Configuración correcta de los pines GPIO como salidas.
* Control de los niveles lógicos para encender los segmentos adecuados.
* Temporizador de 1 segundo entre dígitos para visualizar claramente en el display las transiciones del contador.
