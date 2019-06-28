## ANSI escape sequence colours

## Basic colours

Colour | code
--- | ---
black | 30
red | 31
green | 32
brown | 33
blue | 34
magenta | 35
cyan | 36
lightgray | 37

Usage: ```\033[```colour code ```m```

> The ```m``` character is the stop character forcing parse of preceding ```\033[``` 

## Other text actions:

code | action
--- | ---
\033[0m | is the default color for the console
\033[0;#m | is the color of the text, where # is one of the codes mentioned above
\033[1m | makes text bold
\033[1;#m | makes colored text bold**
\033[2;#m | colors text according to # but a bit darker
\033[4;#m | colors text in # and underlines
\033[7;#m | colors the background according to #
\033[9;#m | colors text and strikes it
\033[A | moves cursor one line above (carfull: it does not erase the previously written line)
\033[B | moves cursor one line under
\033[C | moves cursor one spacing to the right
\033[D | moves cursor one spacing to the left
\033[2K | erases everything written on line before this.