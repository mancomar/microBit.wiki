In this article, we are going to program our Micro:bit to measure light using Python. First, we will work with the Micro:bit's light sensor. This sensor uses the matrix of LEDs, which can generate a voltage based on the light exposure. The Micro:bit features 25 LEDs to read this information. However, this sensor can only read direct light. If you want to take an analog reading using an analog pin, you can use pins 0, 1, and 2. Below, you can see the Micro:bit pinout.  


![A04_2](https://github.com/mancomar/microBit/assets/93005727/5498a7e4-e637-44e3-8413-dde7a5c60bf0)  


This is an example of Micro:bit and ldr wiring

![microbit-breakout (1)_bb](https://github.com/mancomar/microBit/assets/93005727/5909d0e7-3d4e-4df1-b927-9ea3aa9ca5e7)



<img src="https://github.com/mancomar/microBit/assets/93005727/5909d0e7-3d4e-4df1-b927-9ea3aa9ca5e7" alt="Micro:bit LDR" style="height:50px; width:100px;"/>  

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

