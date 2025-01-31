## calling shell commands in lisp code
### 3 ways
 - $() - reader-macro - convenient because it interprets everything as a string - can be used with macro like ~
 - (sh "") - regular function, but you have to pass it a string
** $() & (sh) are very similar.

 - ($sh ) - like backticks, call to shell, and get back a slosh string, e.g. run this command and give me the output
   but we do not have a reader macro yet.
     - this is not implemented w/ a reader macro but could be something like $(( )) except that might be ugly
- ($sh "git rev-parse --abbrev-ref HEAD 2>/dev/null")
     - this returns a string, does more work for you
- (sh "git rev-parse --abbrev-ref HEAD 2>/dev/null")
     - this returns a pid (we think)

NOTE:
on the CLI typing $() directly on the REPL, but if you wrapped it in say a (do $()) it would work, REPL isn't smart enough yet to
pass the $() to the LISP repl 

### bash precedent
 - diff <(echo "1\n2\n3") <(echo "echo 1\n\1\n3")
    - https://www.gnu.org/software/bash/manual/html_node/Process-Substitution.html#Process-Substitution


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