+ errors.md
  - add on-raised-error to documentation.

+ comptime
 - explain what comptime is used for:
```slosh                                                                                                                                                                                                                                             
(let (x 2)                                                                                                                                                                                                                                           
    (defmacro myinc () `(inc! x) 'x)                                                                                                                                                                                                                 
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc)))
;; => "2222"                                                                                                                                                                                                                               
```       
To use comp-time to build a macro that captures local state:
```slosh
(comp-time (let (x 1) (def  xx (macro () (inc! x) x))))
``` 

+ Quick Start Guide
  - Literals
  - Basic operations
  - Functions, classes, and modules
  - Macros
  - note when a macro closes over a variable in the outer scope

+ need basic data types page:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
  - char/char literal                                                                                                                                                                                                                                  
  - bytes                                                                                                                                                                                                                                              
  - vec                                                                                                                                                                                                                                                
  - numbers / number literals                                                                                                                                                                                                                          
  - boolean literals 