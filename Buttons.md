Programming buttons is very easy in Mibrobit, the board has two buttons and the v2 has a touch sensor on the front.  


![micro_bit](https://github.com/mancomar/microBit/assets/93005727/ca5bf666-e7b8-45dc-a22d-1a4e971b8c47)


A program example could be:

```# Imports go at the top
from microbit import *
# Code in a 'while True:' loop repeats forever
while True:
    display.show(Image.HEART)
    sleep(1000)
    display.scroll('Hello')
    if pin_logo.is_touched():
        display.show(Image.HAPPY)
        sleep(1000)
    elif button_a.was_pressed():
        display.scroll('A')
```
![MICRO_1 drawio](https://github.com/mancomar/microBit/assets/93005727/eeb12b4a-6948-4769-860f-7ed2475177c2)

When you want to program a button connected to the pin of the Micro:bit, the code could be:

```from microbit import *
#En este programa vamos a realizar una lectura digital 
while True:
    if ( pin4.read_digital() == 1 ) :
       display.show(Image.ARROW_N)
    else:
        display.show(Image.ARROW_S)
```


### QUESTIONS

1. Create a flowchart to represent the program's logic.
2. Modify the program to work with the buttons on the board. If you press button A, it should display a happy face; if you press button B, it should display a sad face.
3. Research the use of sound features in the Micro:bit.
