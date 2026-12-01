<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Este proyecto es un comparador lógico de magnitud de 2 bits sin signo. Su función es comparar dos números binarios de 2 bits llamados A (A1, A0) y B (B1, B0), los cuales representan valores del 0 al 3.

## How to test

Utiliza los primeros cuatro interruptores de entrada (ui_in[3:0]) para ingresar los valores binarios de A (A1, A0) y B (B1, B0).
Observa los primeros tres pines o LEDs de salida (uo_out[2:0]) para comprobar que se enciende únicamente el resultado correcto:
Prueba MENOR (A < B): Coloca A = 01 y B = 10. Debe encenderse solo uo_out[0].
Prueba IGUAL (A == B): Coloca A = 10 y B = 10. Debe encenderse solo uo_out[1].
Prueba MAYOR (A > B): Coloca A = 11 y B = 01. Debe encenderse solo uo_out[2].
Prueba las 16 combinaciones posibles de la tabla de verdad (desde 0000 hasta 1111) para verificar que nunca se enciendan dos salidas al mismo tiempo ni queden todas apagadas.

## External hardware

No se requiere hardware externo. Todo el circuito funciona y se prueba utilizando únicamente los interruptores de entrada (ui_in) y las salidas (uo_out) integradas en la simulación de Wokwi y la placa de Tiny Tapeout.

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
