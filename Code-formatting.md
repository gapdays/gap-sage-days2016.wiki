# Basics

The following are for both kernel (C) and library (GAP) code:
* spaces (and not tabs) for indention
* 4 spaces per level (and not 2 or 3 or ...)
* maximal line length: 78 (with exceptions possible in justified cases)

TODO: create a [.editorconfig](http://editorconfig.org/) file for that

## C code formatting

### Examples

First, let's give some examples of code we consider well-formatted, please use it as a guidelines.

TODO

### Rules

* Use common sense above all :-)

* Use hugging braces:

```
int f() {
  if (cond) {
     statement;
  } else {
     statement;
  }
}
```

* C++ reserved words separated from opening parentheses by a white space
  * good: `while (1) {`
  * bad: `while(1) {`

* separate parentheses and curly braces by a space
  * good: `if (cond) {`
  * bad `if (cond){`

* commas followed by a single white space
  *  good: `int x, y, z` or `f(a, b, c)`
  *  bad: `int x,y,z` or `f(a,   b,c)`

* semicolons followed by a single white space, if there is more after it on the line
  * `for (int a = 0; b < c; d++)`
  * `doSomething(e); doSomething(f);	// This is probably bad style anyway`

* no bracket padding
  * good: `f(a + b)`,  `if (cond)`
  * bad `f( a + b )`,  `if ( cond )`

* binary operators surrounded by spaces
  * good:  `1 + (a * b)`
  * bad:  `1+(a*b)`

* no space between unary operators and their arguments
  * good: `*x = -z + &y + 1`
  * bad: `* x = - z + & y + 1`

* pointer declarations: `*` should hug the variable name
  * good: `foo(int *x)` or `int *x, y;`
  * bad: `foo(int* x)` or `int* x, y;`

*  whitespace after a cast
  * good: `const char *ptr = (const char *)foobar;`


## Comments

* Do not fill up comments with pointless spaces
  * good: `/* special case for the empty blist */`
  * bad: `/* special case for the empty blist                       */`

* Both single-line `// ...` and multi-line comments `/* ... */` are allowed.
  For comments that really are just on a single line, using `// ...` is slightly preferred.



## Specific constructs / keywords

* switch / case: (TODO: finalize this: indent `case` or not???)
```
switch (cond) {
case 1:
    statement;
    break;
default:
    statement;
    break;
}

switch (cond) {
case 1: statement; break;
default: statement; break;
}
```

