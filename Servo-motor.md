We are going to analize how we could make the servo motor works with  Micro:bit.
Servo works with a analog output signal, the pins on the board whith these features are PWM  0-2 and 12-16.
We use pin0.write_analog(1023*2.5/20) for zero degrees and for pin0.write_analog(1023*2.5/20)#180 degrees

```
# Imports go at the top
from microbit import *
# Code in a 'while True:' loop repeats forever
pin0.set_analog_period(20)
while True:
    display.show(Image.GHOST)
    pin0.write_analog(1023*0.5/20)#cero grados
    sleep(2000)
    pin0.write_analog(1023*2.5/20)#180 grados
    sleep(2000)
    display.clear()
    sleep(2000)
    display.scroll('ServoMotor!',wait=False,delay=200,monospace=False)
    sleep(10000)#Esperamos 10s

In the next code the servo working depends on light.  

```# Imports go at the top
from microbit import *
# Code in a 'while True:' loop repeats forever
pin0.set_analog_period(20)
display.show(Image.GHOST)
sleep(2000)
luz=0
display.clear()
while True:
    luz=pin2.read_analog()
    display.scroll(luz,delay=100,wait=False)
    if (luz>200):
        pin0.write_analog(1023*0.5/20)#cero grados
    else:
        pin0.write_analog(1023*2.5/20)#180 grados
    sleep(1700)
```
```