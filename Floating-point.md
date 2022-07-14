 Floating point was present in snapshot releases after the 5.3.0 release such as the release of october 2017. 
Now it is official since release 5.4

Floating point is available after 

`   WANT -fp-`

Before first use or in order to empty the stack use **FINIT** .
The only way to print a stack item is **FS.** .

Floating point numbers use an **E** exponent if in decimal.
In any other mode the exponent sign is **_** (underscore) so that you can use
fp in hexadecimal, octal or binary mode. However the underscore gains popularity 
to group digit. 
You can change this character in the block (f.i. to **~** ) in the block that you can find by

  `  "-fp- WANTED" LOCATE XC`

Floating point numbers to be input can have an unlimited number of significant digits but only the precision accomodated by the Intel extended precision is retained.

This fp uses the x87 coprocessor directly. As a consequence there are at most 8 stack items. The stack items are Intel extended precision. F@ and F! fetch to and store from IEEE 64 bit fp numbers.
Goniometric and transcendent functions are mostly wrappers around x87 instructions.
 
