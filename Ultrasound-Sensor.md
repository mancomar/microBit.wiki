
This sensor has four connections: 5V, GND, Trigger, and Echo.

The Trigger pin can be connected to any of the following digital pins: 0, 1, 2, 8, 9, 12, 13, 14.
Trigger is an output digital pin and echo is an inut input pin.
![ultrasound distance_bb](https://github.com/mancomar/microBit/assets/93005727/376f0113-a987-4b87-bb7a-3ac49c0ba9cc)
You can either use the board or connect the cables directly to the Micro:bit

Here is an example code:

```
# Imports go at the top
from microbit import *
import utime
from machine import time_pulse_us
#definimos los pines
trig=pin12
echo=pin5
# pin12.write_digital(0) se podrían usar directAMENTE, PERO NO ES EL CASO

   
# Code in a 'while True:' loop repeats forever
def distancia():
    #Funciona también sin las pausa de 2 y 10 microsegundos
    #disparamos el trigger y apagamos
    trig.write_digital(0)
    echo.read_digital() 
    utime.sleep_us(2)
    trig.write_digital(1)
    utime.sleep_us(10)
    trig.write_digital(0)
    #Medimos el tiempo de pulso en que echo está en alta
    micros=time_pulse_us(echo,1)
    #Hacemos los cálculos
    time_echo=micros/1000000
    dist_cm=(time_echo/2)*34300
    #display.scroll(str(int(dist_cm)))
    return dist_cm
`