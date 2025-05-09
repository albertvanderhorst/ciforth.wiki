### testing

ciforth is one of the few Forth I know, that fulfills professional demands with respect to testing.
The testing is simple,  in principle.
The work consists of exhaustive tests for each Forth word.
We use so called redirection, which means that we take care that
the program gets it input from a file instead of the keyboard.
This uses the symbols '<' en '>' .
It amounts to saying that **input.frt** consists of all tests that we could have
typed manually in principle.
After

     ciforth <  input.frt > output

the file **output** contains everything that would otherwise have appeared on the screen.
The file **output** is now compared to the expected output that is also generated automatically.
If there are no difference, everything is all right. This is called a regression test,
if it is run diligently after every change.
Redirection works for MSDOS, Linux and Windows.

Forth is an interpreter. That means that after an error, Forth doesn't end, but displays 
an error message and receives more input. That means that all exceptions and errors can be 
be tested. Of course it will. Regression tests that test errors are rare as far as I can tell.
