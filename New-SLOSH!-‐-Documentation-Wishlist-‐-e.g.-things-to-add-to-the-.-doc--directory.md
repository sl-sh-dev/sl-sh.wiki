## errors.md
  - add on-raised-error to documentation.

## add a section on
  - how function defintion calling works

## continuations!
  - some fun examples

## comptime and macros section
 - explain what comptime is used for:
This won't compile, the macro (def macro) uses comp-time and x will not exist yet.
```slosh                                                                                                                                                                                                                                             
(let (x 2)                                                                                                                                                                                                                                           
    (defmacro myinc () `(inc! x) 'x)                                                                                                                                                                                                                 
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc))                                                                                                                                                                                                                                    
    (prn (myinc)))
;; => "2222"                                                                                                                                                                                                                               
```       
Something like this can be used to achieve captures with macros.
To use comp-time to build a macro that captures local state:
```slosh
(comp-time (let (x 1) (def  xx (macro () (inc! x) x))))
``` 

- when in doubt copy hy! their docs are great. https://hylang.org/hy/doc/v1.0.0/tutorial

## Quick Start Guide
  - very simple lisp syntax guide (like hy)
  - Literals
  - Basic operations
  - Functions, classes, and modules
  - Macros
  - note when a macro closes over a variable in the outer scope

## need basic data types page:                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
  - char/char literal                                                                                                                                                                                                                                  
  - bytes                                                                                                                                                                                                                                              
  - vec                                                                                                                                                                                                                                                
  - numbers / number literals                                                                                                                                                                                                                          
  - boolean literals 

## iterators
  - how to write custom iterators

## why? / motivation
- need a motivation section.

## scopes and namespaces
- need an article on scopes: https://github.com/sl-sh-dev/sl-sh/wiki/Scopes

## reader
- need an article about the reader: https://github.com/sl-sh-dev/sl-sh/wiki/Reader

## how do redirects work?
- should be in a "shell" article.
- need to document syntactic sugar.

# new features to redirect

## NEW reader and redirect syntax
```
instead of (sh "wc" "-l")
we have $(wc -l)
(def v "foo")
$(echo ~foo)
$(echo ~v)
```