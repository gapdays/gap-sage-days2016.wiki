# Basics

The following are for both kernel (C) and library (GAP) code:
* spaces (and not tabs) for indention
* 4 spaces per level (and not 2 or 3 or ...)
* maximal line length: 78 (with exceptions possible in justified cases)

TODO: create a [.editorconfig](http://editorconfig.org/) file for that

## C code formatting

TODO: add examples

* Use common sense

* Use hugging braces

* no bracket padding
  * Good: `f(a + b)`,  `if (cond)`
  * Bad `f( a + b )`,  `if ( cond )`

* Binary operators surrounded by spaces
  * Good:  `1 + (a * b)`
  * Bad:  `1+(a*b)`

* No space between unary operators and their arguments
  * Good: `*x = -z + &y + 1`
  * Bad: `* x = - z + & y + 1`

* Pointer declarations: `*` should hug the variable name
  * Good: `foo(int *x)` or `int *x, y;`
  * Bad: `foo(int* x)` or `int* x, y;`

## Comments

* Do not fill up comments with pointless spaces
  * Good: `/* special case for the empty blist */`
  * Bad: `/* special case for the empty blist                       */`
