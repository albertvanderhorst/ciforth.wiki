### What is ciforth?

ciforth is a "common Intel" Forth, so a Forth that runs on all Intel systems.

Why Intel? This results from the way this Forth is programmed. Forth systems
are programmed in assembler, in C, or in Forth itself.
The systems you know from the Forth gg are all written in Forth,
which is indicated by the theatrical name MetaForth.
The old Forth (the one in which the program is written) and especially the metacompilation
program sometimes lack in documentation, however good the new Forth may be.
Forth's written in in C or assembler at least are based on external tools
that are present in good quality.
A Forth in C has also an advantage to be portable over all systems that have the same
c-library . An example is **gforth** that runs on all Linux and many
Windows systems.

An assembler Forth also has good portability, but an assembler program is by nature
tied to a specific processor.
ciforth is programmed in assembler, in this case the Intel.
It can only be build for
Intel based systems: Intel Linux, Windows and MSDOS.
Their names are  **lina** , **wina** and **mina**.

We know subroutine threaded, direct threaded and indirect threaded Forth's,
in order of speed and reverse order of flexibility.
ciforth is indirect threaded. This is related to an other meaning of ciforth:
computer intelligence Forth. It must be a Forth that can understand itself and modify itself.

P.S. A later development are common ARM, and common riscV sources. They are added in the RELEASES,
with executable, source and documentation, allbeith it is not present this github archive.