### QSORT itself 

QSORT can only be used to sort items of the same size, afterwards they occupy the same space, and no extra space is required.  
Contrary to the usual implementation, the items can be of arbitrary size, e.g. 80 bits floating point numbers.
Note that the records are identified by an index. There is no implied meaning of the index, as long as they are compatible.
This means that addresses may be used.

     
Sort the range FIRST to LAST (inclusive) of item compared    
  by the xt COMPARING and exchanged by the xt EXHANGING.       

`QSORT ( first last xt-c xt-e -- )`

[The xt's are filled in into `*<` and `*<-->` and must observe the
interface. All indices be compatible with these xt's.  ]
      
After the call we have that :     
                           
"For FIRST<=I<J<=LAST      I J *< EXECUTE leaves TRUE."  

 
### Auxiliary functions                          
Compare item N1 and N2. 

Return item ``N1'' IS lower and not equal than item ``N2``

`DEFER *<   (n1 n2 -- flag)`
                                                    
 Exchange item N1 and N2.    
                                
` DEFER *<-->      (n1 n2 -- )   `                

                                                    
Comparison if addresses used as indices and items are one cell wide.
                    
`_x<_   (n1 n2 -- flag)       `     
         
Exchanges if addresses used as indices  and items are one cell wide.                
`_x<-->   (n1 n2 -- )  ` 
                                