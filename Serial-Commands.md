#### ArfWiki
# MicroPython LCD Wiki
<br>
<br>
<br>
<br>
## Command List
Here is a full list of commands:
<ul>
<li>shw</li>
<li>cls</li>
<li>cur</li>
<li>bkl</li>
<li>cnt</li>
</ul>

## Syntax

All commands with parameters have 2 colons after the command, like this:
`shw::Hello World`

## shw

This command displays text. It is formatted like this: `shw::Hello World`. This is the example code in the Syntax section.


## cls

This command clears the whole display with the 'all' parameter. It is formatted like this: `cls::all`. <br>
The CLS command only works with the 'all' parameter. No parameters will not clear anything. It can be formatted as `cls::allitems` or any other format as long as it starts with `cls::all`.

## cur

This sets the cursor position. It is formatted like this: `cur::00,0` <br> <br>
Warning! If 2 zeros are not included in the first parameter, you will have to reset the micro:bit controlling the LCD display!

The first parameter (x) can be a number from 00 to 15. The second parameter (y) can only be either 0 or 1.

## bkl

This sets the backlight brightness. The default is 255. The syntax for this command is like: `bkl::255`.
The backlight brightness can be a number from 0 to 255.
<br><br>
Warning! Setting the backlight to a number over 255 may result in a crash in the micro:bit controlling the LCD display!

## cnt

Like the `bkl` command, but instead controls the text contrast. Formatted like `cnt::255`. <br>
The contrast can be a number from 0 to 255. At 0, the text is invisible. At 255, all of the pixels are on. The default is 191.