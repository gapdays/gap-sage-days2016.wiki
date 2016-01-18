# Why do we need a code formatting guidelines?

TODO: write this?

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
  * update the GAP code printing code in GAP as needed to match this
    * e.g. get rid of the extra space after `local` and before `then` and `do`?
      See issue https://github.com/gap-system/gap/issues/473


## C code formatting

### General

* Use common sense above all :-)

* Use hugging braces (preserves vertical screen space)

```C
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

```C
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

```C
for (int i = 0; i < 10; ++i) {
    statement;
}
```

* for and while loops with empty loop body: use braces

```C
  // good
  while (cond) { }
  
  // bad
  while (cond);
```


### C99

Usage of certain C99 extensions is allowed (please ask if in doubt).

* declare variables anywhere you like, even in for loop condition

```C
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

### InstallMethod

Calls to `InstallMethod` should be formatted as follows: Both the name of the operation, and the info string, should be put on the first line, to help people who want to grep for method installations. Other parameters can be spilled on subsequent lines, and they are indentended by one level.
The exception is the final parameter with the function to be installed. If it is a full-blown `function(...) ... end` construct, it should start on indention level 0. If it is a lambda or a function name, treat it like as other parameters. 

```gap
# default: a full blown function, which starts at indention level 0
InstallMethod( SomeOperation, "for blue objects",
    [ IsObject ],
    1,
function( obj )
    if not IsGroup( obj ) then
        return 0;
    else
        return 42
    fi;
end );

# if the function is a lambda, or the name of an existing function,
# then put it at indention level 1:
InstallMethod( SomeOperation, "for blue objects",
    [ IsObject ],
    1,
    obj -> 2 * obj );

# You do not have to spill the extra parameters to new lines
InstallMethod( SomeOperation, "for blue objects",
    [ IsObject ], 1, SomeOtherFunction );
```

### GAP nameing conventions

The GAP manual describes the conventions for GAP names, which, if used consistently, make it very easy to guess the (order of) parameters of operations. Please try to follow them. Read up on them in [Chapter 5 of the GAP reference manual](http://www.gap-system.org/Manuals/doc/ref/chap5.html#X81F732457F7BC851).