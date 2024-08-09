### How to handle io on ARM processors.

The ARM processors, notably the "pi" single board computers, are often used for hardware control.
The libraries contain section for particular hardware.
You must refer to the elaborate documentation for the SOC.

*     0 CONFIG ?AR1     \ Raspberry pi 1
*     0 CONFIG ?ARa     \ Orangepi one plus  H6
*     0 CONFIG ?ARb     \ Orangepi 800       RK3399 
Each configuration item is disabled.
If you have one of these SBC's you must enable them 
in front of your code for e.g. by
   `1 CONFIG ?ARa `
 the Orange pi one plus.

* `_input N set-function : put the io on input`
* `_output N set-function : put the io on output`
* `N gpio-on : put the io pin on`
* `N gpio-off : put the io pin off`
* `gpio-in : read the io pin `

There are SOC dependant functions to be used in setfunction.
These are specific to the SOC and documented there.
The io pins are numbered depending on the hardware.
This is documented in the screens. 