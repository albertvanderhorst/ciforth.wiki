### Making a program 

Once you can store a modified system and restart it, you can make a regular program. Instead of the OK-loop, after starting up, some other required Forth word must run. This is trivial indeed. "somewhere" that word is filled in. In Forth circles the pompous word **TURN-KEY** is used. I just call it compiling a program.
It is made easier in ciforth with the **-c** option

       
       lina -c aap.frt

This compiles the file **aap.frt**,  makes the file **aap**, (on MS-operating systems an **AAP.EXE** ) and takes care that **aap** starts with the last word defined in **aap.frt**.
After that word is ready, **BYE** is executed automatically.  
Of course in **aap.frt** you can use the word **ARG[]**, such that we have everything that is needed to make real program's.


