Programming buttons is very easy in Mibrobit, the board has two buttons and the v2 has a touch sensor on the front.  
The board has digital pins. A digital signal is based on two values: 1 and 0. These are the only values allowed on digital pins, and in the Micro:bit they correspond to voltages of 0 volts and 3 volts.  
 A digital signal could be an input or output signal, a input signal can read the state of a sensor, and an output siganl can switch on a LED.  
A digital signal can be either an input or an output. An input signal reads the state of a sensor, while an output signal can switch on an LED.
 
If you want to use external buttoms, The Micro:bit has pins 1, 2, 5, 8, 9, and 11–16 that can be used as digital inputs.  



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
    if ( pin5.read_digital() == 1 ) :
       display.show(Image.ARROW_N)
    else:
        display.show(Image.ARROW_S)
```
You can control the board with a button and make it count, display an arrow, or play a melody. Here is some code to test this functionality.

```
# Escribe tu código aquí :-)
from microbit import *
# Code in a 'while True:' loop repeats forever
count=0
while True:
    if ( pin16.read_digital() == 0 ):
        count+=1
        sleep(200)
        display.show(Image.ARROW_N)
        sleep(400)
        display.show(count)
        sleep(400)
    else:
        display.show(Image.ARROW_S)
```

### QUESTIONS

1. Create a flowchart to represent the program's logic.  

2. Modify the program to work with the buttons on the board. If you press button A, it should display a happy face; if you press button B, it should display a sad face. After that, test the program with an external button.  

3. Research the sound features of the Micro:bit and create a program that plays a sound when a button is pressed. When the button is released, the program should increase a counter and display the updated value on the screen.  
  
4. Create a project where, using a button, you can select between five different sounds, songs, or images. After selecting one of these elements, the cycle starts again.  






