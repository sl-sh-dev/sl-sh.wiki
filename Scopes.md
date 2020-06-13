# sl-sh scoping rules

## Namespaces
A namespace is a named scope.  It will inherit the ```:root``` namespace and include any other symbols that are imported from another namespace (via the ns-import form).  It will be the basis for any scopes created via a lambda while it is current.  Namespaces will only have ```:root``` symbols, symbols imported via ns-import and symbols defined at the root of the namespace (via def or one of it's macros- defn/defq).  Changing a namespace (via ns-create or ns-enter) will also cause all symbols from the previous namespace to be hidden.

Symbols in a namespace can be accessed from another namespace via a "long name", for instance the ```sym``` symbol in the ```:example``` namespace can be accessed as ```:example:sym``` from any namespace even if not imported.

When writing macros intended to be expanded in other namespaces then using the long name is recommended to avoid potential symbol not found issues if the target namespace did not import an expected symbol (```:root``` will be in all namespaces but only ```:root```, not even ```:core``` is auto imported).

NOTE: The symbols in a namespace can only be written to (or added) from within the namespace.
NOTE: that shell environment variables are not effected by namespace changes, just lisp symbols.

## Lambdas
Creating a lambda also creates a new scope.  Lambda are created via the ```fn``` primitive which is the basis of several macros (```defn```, ```setfn```, ```let```, ```loop```, etc).  Anything that creates a new scope ultimately does so via ```fn``` (if not a namespace).  The lambda will capture any scopes that contain it at the point of creation (when the ```fn``` is evaluated).  In other words sl-sh uses lexical scoping for lambdas.  Note that the current implementation simply captures the entire containing scope(s), no attempts are made to only capture uses symbols.  This allows lambdas to assess data that may not be visible to code that can access it's symbol allowing simple classes or other forms of data hiding/sharing to be implemented.  The ```let``` macro is a wrapper around ```fn```, creating something similar to
```lisp
((fn (p1 p2 ... pn) (body)) v1 v2 ... vn)
```
If you are already in a lambda then using ```def``` to add a symbol to it's scope is probably better then a macro like ```let```.  In sl-sh the ```def``` form will add a symbol to the current scope not the global scope (in fact there is not a true global scope in the current implementation).

Example of lambdas and lexical scopes:
```lisp
; Define a symbol at the enclosing scope that will be assigned a lambda below.
; Even though it is created in an anonymous lambda it will keep that lambdas scope alive.
(def 'some-fn nil)
(fn (x y z) (progn
  (def 'a 1)
  (setfn some-fn (b c) (
    ; The body of some-fn will be able to access x y z and a b c.
    ; Since it is assigned to a symbol in the scope containing (fn (x y z...
    ; it will capture the outer lambdas parameters.
  )))
```

## Dynamic Scope
Sl-sh also supports dynamic scoping via the ```dyn``` builtin.  By creating a dynamic scope the dynamic binding(s) will take precedent over any other bindings while they are in scope.  This applies to anything called indirectly as well (i.e. the \*stdout\* variable could be overwritten for all code called while dynamic binding is in force.  Calls to ```dyn``` can be nested and binding will be replaced as inner ```dyn```s exit.  Dynamic scope is intended for special cases and is not ergonomic to use for multiple bindings at once (would require nested ```dyn``` forms).

Example:
```lisp
(defn test-dyn-fn () (print \"Print dyn out\"))
(dyn '*stdout* (open \"/tmp/sl-sh.dyn.test\" :create :truncate) (progn (test-dyn-fn)))
(test::assert-equal \"Print dyn out\" (read-line (open \"/tmp/sl-sh.dyn.test\" :read)))
```