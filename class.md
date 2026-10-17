 object2  CREATE , DOES> @ ;
(object1 is CONSTANT)
12 object1 twelve
twelve .

I transform this to
( _ is a don't care value )
_ class mystruct1
  M: field1 @ M;  ,
endclass

12 mystruct twelve

twelve   \ Make twelve current
field1 .
12 OK

Now class can be generalized with more fields.
The does> action works on the offset currently in play.

_ _ class mystruct2    \ mystruct2 is the class name
  M: field1 @ M;  ,
  M: field2 @ M;  ,
endclass

12 11 mystruct2 eleven+   \ eleven+ is the object.

eleven+  \ Make eleven+ current
field1 .
11 OK
field2 .
12 OK

More action are possible with the same offset:
 _ class mystruct2    \ mystruct2 is the class name
  M: field1 @ M;
    ( par ) ,
  M: field! ! M;
  M: field@ @ M;
    0 ,
endclass

This is a one screen oo.
