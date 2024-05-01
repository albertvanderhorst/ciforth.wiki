# How to build a wina64 release including documentation.
The build system is Linux, e.g.  I used Ubuntu 22.04. 
Consult the general buildinfo for problems.

I assume the git archive for generic system has been cloned.
Make sure fasm is installed.
Expect to install more utilities e.g. **info**, **wine** .

do

`   releasewina.bat wina64 5d205`

The second parameter must not be of the form 5.5.5,
that is reserved for the supplier, but your free to
invent your own identification.
A cvs-version number of the ci86.gnr, your initials or a date is okay.
The phrase "beta" appears in the signon message.

If it fails during testing you can do, in itself:

`    make testwina64`

Note that wina can be tested under wine.

- if there are symbolic links problems, delete the link
- if a file is missing, try to make it via an explicit command
- see also problems-microsoft.

The above recipee works for 32 bits, mutatis mutandis.
