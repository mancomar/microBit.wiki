Before beginning with light measurements, it is important to understand how the analog pins on the micro:bit function. Each of the copper contacts on the micro:bit is a pin, each serving a different purpose. To read an analog measurement such as temperature or light, you must use the analog pins configured for input. In the micro:bit, pins 0, 1, and 2 serve this purpose. The micro:bit can read up to 1024 values.

Refer to the provided image for the pinout of micro:bit versions V1 and V2


![A04_2](https://github.com/mancomar/microBit/assets/93005727/5498a7e4-e637-44e3-8413-dde7a5c60bf0)  


This is an example of Micro:bit and ldr wiring



<img src="https://github.com/mancomar/microBit/assets/93005727/3beaf5e0-f4f0-41bd-80a7-41308f1e21b8" alt="Micro:bit LDR" style="height:50px; width:100px;"/>  

```
# Imports go at the top
from microbit import *


# Code in a 'while True:' loop repeats forever
while True:
    if button_a.is_pressed():
        display.scroll(display.read_light_level())
    else:
        display.clear()
    if button_b.is_pressed():
        display.scroll(pin2.read_analog())
    else:
        display.clear()


```
You can try the code
# Questions
1. Create a Program: Write a program that plays a song if the light sensor value exceeds 200. If the value is less than or equal to 200, light up all the LEDs on the micro:bit board. 

2. Flow Diagram: Design a flow diagram to represent the program's logic. This will help you visualize the sequence of actions your program will take based on the light sensor's input. 

3. Modify the Circuit: Recreate the circuit from the first task, but this time use an external LED on a breadboard instead of the micro:bit board's built-in LEDs.  
4. Create a project where, using a button, you can select between five different sounds, songs, or images. After selecting one of these elements, the cycle starts again.  



