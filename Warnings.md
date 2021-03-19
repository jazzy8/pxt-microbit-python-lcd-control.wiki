#### ArfWiki
# MicroPython LCD Wiki
<br><br>
<br><br>
Here are some warnings you should heed when using this API:<br>
<br>
Warning! Setting the brightness or contrast to a number over 255 or below 0 may result in a crash of the micro:bit controlling the LCD display! <br>
Warning! Not including 2 zeros in the x when setting the cursor position may result in a crash of the micro:bit controlling the LCD display! <br>
Warning! Setting the brightness/contrast to anything except a number may result in a crash of the micro:bit controlling the LCD display!
<br>

Info: after sending a command, wait 300 milliseconds or more before setting the cursor position. <br>
Info: wait at least 100 milliseconds in between sending serial commands.