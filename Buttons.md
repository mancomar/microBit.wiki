Programming buttons is very easy in Mibrobit, the board has two buttons and the v2 has a touch sensor on the front.
A example of program could be:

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
``
