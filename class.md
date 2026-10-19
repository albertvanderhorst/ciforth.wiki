
## class, object orientation

This oo is contained in one screen 16x64. But it using the _.FORMAT_ facility.

Remember, the following ancient construction is in fact defining a class with a default method.

`: object1 CREATE , DOES> @ ;`

object1 is the well known word CONSTANT



`12 object1 twelve` 

I transform this to ( _ is a dont care value ) 


`_ class mystruct1`

`    M: field1 @ M; ,`

`endclass`


Now you get:

`12 mystruct twelve`

`twelve \ Make twelve current `

`field1 . 12 OK`

Fields got a name thus we can now extend 
class  with more fields. The _does_> action works on the offset currently in play.

`_ _ class mystruct2     \ mystruct2 is the class name`

`    M: field1 @ M; ,`

`    M: field2 @ M; ,`

`endclass`

`12 11 mystruct2 eleven+ `

Now _eleven+_ is the object.

`eleven+      \ Make eleven+ current`

`field1 . 11 OK field2 . 12 OK`


`_ class mystruct2             \ mystruct2 is the class name`

`        M: field1 @ M;`

`            ( par ) ,`

`       M: field! ! M;   \ More methods can be made to on the same field :`


`       M: field@ @ M;`

`            0 ,`

`endclass`

The field offsets are derived from the protype and must be constants so use **, 2, F,** or a fixed amount of **ALLOT**.

The last fields can be of variable length.