# Basics

The following are for both kernel (C) and library (GAP) code:
* spaces (and not tabs) for indention
* 4 spaces per level (and not 2 or 3 or ...)
* maximal line length: 78 (with exceptions possible in justified cases)

TODO
  * create a [.editorconfig](http://editorconfig.org/) file for that
  * create a `.clang-format` file for GAP (Max already has one)
  * provide settings for emacs, vim and other popular editors which help
    people to use our style


## C code formatting

### General

* Use common sense above all :-)

* Use hugging braces (preserves vertical screen space)

```
// good
int f() {
  if (cond) {
     statement;
  } else {
     statement;
  }
}

// bad
int f()
{
  if (cond)
  {
     statement;
  }
  else
   {
     statement;
   }
}

```

* separate reserved keywords from opening parentheses by a single whitespace
  * good: `while (1) {`
  * bad: `while(1) {`

* separate parentheses and curly braces by a single whitespace
  * good: `if (cond) {`
  * bad `if (cond){`

* follow commas by a single whitespace
  *  good: `int x, y, z` or `f(a, b, c)`
  *  bad: `int x,y,z` or `f(a,   b,c)`

* follow semicolons by a single whitespace, if there is more after it on the line
  * `for (int a = 0; b < c; d++)`
  * `doSomething(e); doSomething(f);	// This is probably bad style anyway`

* no inner bracket padding
  * good: `f(a + b)`,  `if (cond)`
  * bad `f( a + b )`,  `if ( cond )`

* surround binary operators by spaces
  * good:  `x = 1 + (a * b);`
  * bad:  `x=1+(a*b);`

* no space between unary operators and their arguments
  * good: `*x = -z + &y + 1`
  * bad: `* x = - z + & y + 1`

* pointer declarations: `*` should hug the variable name and be separate from the type name
  * good: `foo(int *x)` or `int *x, y;`
  * bad: `foo(int* x)` or `int* x, y;`

* do not put whitespace after a cast
  * good: `const char *ptr = (const char *)foobar;`
  * bad: `const char *ptr = (const char *) foobar;`


### Comments

* Do not fill up comments with pointless spaces
  * good: `/* special case for the empty blist */`
  * bad: `/* special case for the empty blist                       */`

* Both single-line `// ...` and multi-line comments `/* ... */` are allowed.
  For comments that really are just on a single line, using `// ...` is slightly preferred.



### Specific constructs / keywords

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

* for loops

```
for (int i = 0; i < 10; ++i) {
    statement;
}
```

* for and while loops with empty loop body: use braces

```
  // good
  while (cond) { }
  
  // bad
  while (cond);
```


### C99

Usage of certain C99 extensions is allowed (please ask if in doubt).

* declare variables anywhere you like, even in for loop condition

```
int x;
statement;
int y;
for (int i = 0; i < 10; ++i) {
    statement;
}
```

* use of single line `//` comments is allowed

* Things defined in inttypes.h resp. stdint.h may be used



## GAP code formatting

This should essentially match the way GAP prints functions.

This means in general it is similar to the way our C code is formatted, with some notable exceptions:

* inner bracket padding is allowed, especially if it improves readability
* ...

TODO: make sure GAP prints functions the way we want ;-), see also <https://github.com/gap-system/gap/issues/473>


