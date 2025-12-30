### Installing

A ciforth system consists of exactly two files: the program, and the library. Plus a gigantic amount of pluriform documentation, but we leave that for now.
After unpacking you can run ciforth, provided the executable is in the current directory, and the current directory is in your path.

System wide installing is done with commands like

     wina -i  c:\forths\ciforth\wina.exe   c:\forths\ciforth\forth.lab 

     lina -i  /usr/bin/lina /usr/lib/forth.lab 

Obviously you need administrator privileges to do that.

Depending on how executables are started, sometimes it my be necessary to specifiy the full path, e.g.
 
     /home/albert/PROJECT/ciforth/lina ..... 

The command is one line. the option **-i** instructs ciforth to install both files at an exact path. **wina** is the windows version of ciforth.
The crux is that the knowledge where the library file is, is burned into the executable, such that there is no need to store it in a registry or in an environment variable. 

Installation of the documentation is system dependant, as are the protection of the files from non administrators. 
If you install in your own directories, you can of course change the library file. In particular the fifth screen (-e) "elective" can be adapted to your own startup needs.
Desinstallation is easy; it amounts to removal of files.

There is a third parameter but it is optional. That is the command interpreter used in the **SYSTEM** command. The easiest and safest way is to leave that to the operating system; it amounts to using **%comspec%** in MS-Windows and **$SHELL** under Linux.

N.B. This command is understood by any ciforth that is properly installed and of course from an unpacking directory.
