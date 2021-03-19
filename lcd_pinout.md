#### ArfWiki
# MicroPython LCD Wiki
<br>
<br>
<br>
<br>
## LCD Pinout

Here is the LCD Pinout (and its uses)

### Serial: To have an external device control the LCD display.

Pin 14: Receiving serial, to receive commands from an external device. <br>
Pin 15: Transmitting serial, will be used in the future.

### 4 Bit Data: To control the LCD display.

Pin 8: To data pin 4. <br>
Pin 12: To data pin 5. <br>
Pin 2: To data pin 6. <br>
Pin 13: To data pin 7.

### Control Pins: To allow the display to be controlled.

Pin 0: To rs pin. <br>
Pin 1: To enable/e pin.


### Lighting: To control contrast and lighting.

Pin 4: Backlight, to control the backlight brightness.
Pin 3: Text Contrast. Optional, to digitally change the text contrast.