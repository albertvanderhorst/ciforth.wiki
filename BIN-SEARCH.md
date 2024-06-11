###  BINARY SEARCH        
The stack diagram is 

`( BIN-SEARCH    : n IMIN, n IMAX, xt COMP -- n IRES )   `       
Uses a comparison routine with execution token `COMP` .       
`COMP` must have the stack diagram `( IT -- flag)` , where flag  
typically means that `IT` compares lower or equal to some fixed  
value. It may be  _TRUE_ , _FALSE_ or undefined for `IMAX` , but   
it must be monotonic down in the range `[IMIN,IMAX)`, i.e.       
if `IMIN<=IX<=IY<IMAX` then if `IX COMP` gives false, `IY COMP`      
cannot give true.                                              
                                                               
_BIN-SEARCH_ finds the first index `IT` between `IMIN`           
and `IMAX` (exclusive) for which `COMP` returns false.         
or else `IMAX`.                                              
An empty range is possible, (`IMIN` and `IMAX` are equal.)     
See also  binary_search_test in the examples section.          
________