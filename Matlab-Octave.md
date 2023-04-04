

***

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTsIR5dAMleZ7osEjN5AuVSAXMlY1Oc4yFaWDT1GbpEUeH7uYc0P12F0V8XX-V9RbDAyuo&usqp=CAU" />
</p>

<p align="center">
<b><i>Racket</i></b> is a programming language with multiple paradigms, designed for general-purpose use. It comes as a multi-platform distribution that includes not only the Racket language and compiler, but also a vast standard library, an IDE, development tools, and a range of supplementary languages.
</p>

***



<details><summary><h2>Syntax & Semantics<h2></summary>

<details><summary><h7>Program<h7></summary>

<br>
A program in Racket consists of at least one of these

```
definition =  (define (name variable variable ...) expr)
           |  (define name expr)
           |  (define name (lambda (variable variable ...) expr))
           |  (define-struct name (name ...))

;This is a comment
```

A name or a variable is a sequence of characters not including a space or one of the following: ```" , ' ` ( ) [ ] { } | ; #```
<br>As noted in previous code block that comments start with ```;```


```
expr = (name expr expr ...)
     | (cond [expr expr] ... [expr expr])
     | (cond [expr expr] ... [else expr])
     | (if expr expr expr)
     | (and expr expr expr ...)
     | (or expr expr expr ...)
     | name
     | ’name
     | ’()
     | number
     | boolean
     | string
     | character

```

A `number` is a number such as ```123```, ```3/2```, or ```5.5```.
<br>A `boolean` is one of: ```#true``` or ```#false```. Alternative spellings for the ```#true``` constant are ```#t```, ```true```, and ```#T```. Similarly, ```#f```, ```false```, or ```#F``` are also recognized as ```#false```.
<br>A `symbol` is a quote character followed by a name. A symbol is a value, just like ```42```, ```'()```, or ```#false```.
<br>A ```string``` is a sequence of characters enclosed by a pair of ". Unlike symbols, strings may be split into characters and manipulated by a variety of functions. For example, ```"abcdef"```, ```"This is a string"```, and ```"This is a string with \" inside"``` are all strings.
<br>A ```character``` begins with ```#\``` and has the name of the character. For example, ```#\a```, ```#\b```, and ```#\space``` are characters.

```
test-case  = (check-expect expr expr)
             | (check-random expr expr)
             | (check-within expr expr expr)
             | (check-member-of expr expr ...)
             | (check-range expr expr expr)
             | (check-satisfied expr name)
             | (check-error expr expr)
             | (check-error expr)
```

```
library-require = (require string)
                | (require (lib string string ...))
                | (require (planet string package))

package = (string string number number)
```

</details>

<details><summary><h7>Functions<h7></summary>

<br>
In function calls, the function appearing immediately after the open parenthesis can be any function defined with define or define-struct or any one of the pre-defined functions.

<br>**define**
```
(define (name arg arg ...) expression)
;or
(define name expression)
;or
(define name (lambda (variable variable ...) expression))
```

**define-struct**
<br>Used to making datatypes
```
(define-struct structure-name (field-name ...))
;To call the structure
(make-'structure-name' expression expression ...)
```

</details>

<details><summary><h7>Data Types<h7></summary>
<br>

Racket has 12 Datatypes
1. Boolean 
```
> (boolean? #t)
#t
```
2. Number
```
> 0.5
0.5
```
3. Character 
```
> (integer->char 65)
#\A
```
4. String
``` 
> "Apple"
"Apple"
```
5. Bytes/Byte Strings
```
;A byte is an exact integer between 0 and 255, inclusive.
> (byte? 0)
#t

;Byte String is a sequence of bytes instead of characters
> #"Apple"
#"Apple"
> (bytes-ref #"Apple" 0)
65
``` 
6. Symbol
```
> (symbol? 'a)
#t
``` 
7. Keyword 
```
> (string->keyword "apple")
'#:apple
``` 
8. Pairs/Lists
```
> (cons 1 2)
'(1 . 2)

;A list is a combination of pairs that creates a linked list.
> (cons 0 (cons 1 (cons 2 null)))
'(0 1 2)
> (list 0 1 2)
'(0 1 2)

;null is also an empty list
> null
'()
``` 
9. Vectors 
```
> #("a" "b" "c")
'#("a" "b" "c")
```
10. Hash Tables
```
> (define ht (make-hash))
> (hash-set! ht "apple" '(red round))
> (hash-set! ht "banana" '(yellow long))
> (hash-ref ht "apple")
'(red round)
```
11. Boxes
```
> (define b (box "apple"))
> b
'#&"apple"
```
12.Void/Undefined
```
> (void)
> (void 1 2 3)
> (list (void))
'(#<void>)
```
</details>

<details><summary><h7>Binding<h7></summary>

<br>

Using the `let` expression lets you create local bindings

```
> (let ([x 5]) x)
5
> (let ([x 5])
    (let ([x 2]
          [y x])
      (list y x)))
'(5 2)
```

Also using the `define` expression lets you create global bindings. _Defined under functions_
<br>To redefine or set them to a new value you need to use the `set!` functionality
```
> (define x 12)
> (set! x (add1 x))
> x
13
```
</details>

<details><summary><h7>Operators<h7></summary>

<br>

Basic Arithmetics
```
;Multiplication
> (* 5 3)
15

;Addition
> (+ 3 2 5 8)
18

;Substraction
> (- 5 3)
2

;Division
> (/ 12 2)
6

;Modulo
> (modulo 9 2)
1

;Expoent
> (expt 16 1/2)
4

;Increment
> (add1 2)
3

;Decrement
> (sub1 2)
1
```

Basic Comparison
```
;Less Than
> (< 42 2/5)
#false

;Less Than or Equal to
> (<= 42 2/5)
#false

;Greater Than
> (> 42 2/5)
#true

;Greater Than or Equal to
> (>= 42 42)
#true

;Equal
> (= 42 2/5)
#false
```

Basic Logical
```
;and
> (and #t 5)
5

;or
> (or #f 5)
5

;not
> (not #false)
#true

;exclusive or
> (xor #f 22)
22
```

</details>

<details><summary><h7>Conditional Statements<h7></summary>

<br>

**If**
```
> (if 'we-have-no-bananas "yes" "no")
"yes"
```

**Cond**
_Much like the if functionality, but provides more functionality by having more statements within._
```
> (cond
   [(positive? -5) (error "doesn't get here")]
   [(zero? -5) (error "doesn't get here, either")]
   [(positive? 5) 'here]
   [else 5])
'here
```

</details>

<details><summary><h7>Iterational Statements<h7></summary>

<br>

**Recursion**
```
(define (createList shape1 shape2 shapesList)
  (set! shapesList (append shapesList (list shape1 shape2)))
  (if (= (length shapesList) 6)
      shapesList
      (createList shape1 shape2 shapesList)
  )
)
```

**For**
```
(for ([i divisors])
    (set! candidates (drop-divisible i candidates))
  )

(for ([i lst]
        #:unless (xor (is-divisible i num) (= i num))
        )
    (set! lstReturned (append lstReturned (list i)))
    )
```

</details>

<details><summary><h7>Closer Look<h7></summary>

<br>

One of the unique aspects of Racket is its macro system, which allows users to define their own syntactic forms that are integrated into the language's syntax. This can be extremely powerful for creating domain-specific languages or for extending the language in novel ways. Another handy aspect of Racket is its support for functional programming. Racket provides first-class functions, higher-order functions, and closures, which can make it easier to write concise and modular code. Racket also supports tail-call optimization, which allows for efficient recursion.

However, some aspects of Racket can be easily abused, particularly its mutable variables and dynamic scoping. Racket provides mutable variables, but their use should be limited as much as possible, as mutable state can make code harder to reason about and more error-prone. Dynamic scoping can also make code harder to reason about, as the value of a variable can change depending on where the code is evaluated.

</details>

<details><summary><h7>References<h7></summary>

<br>

References for more information regarding this section's points

> Program
>> [Racket-Lang Beginner](https://docs.racket-lang.org/htdp-langs/beginner.html)

> Functions
>> [Syntax/Semantics](https://cs.uwaterloo.ca/~plragde/flane/FICS/Syntax_and_semantics.html)

> Datatypes
>> [Datatypes](https://docs.racket-lang.org/guide/datatypes.html)

> Binding
>> [Let](https://docs.racket-lang.org/reference/let.html) <br>
>> [Set](https://docs.racket-lang.org/reference/set_.html)

> Operators
>> [Numbers](https://docs.racket-lang.org/htdp-langs/beginner.html#%28part._htdp-beginner._.Numbers__.Integers__.Rationals__.Reals__.Complex__.Exacts__.Inexacts%29)

> Conditional Statements
>> [If](https://docs.racket-lang.org/reference/if.html)

> Iterational Statements
>> [For](https://docs.racket-lang.org/reference/for.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._for%29%29) <br>
>> [Recursion](https://beautifulracket.com/explainer/recursion.html)

> Closer Look
>> [Macros](https://docs.racket-lang.org/guide/macros.html)

***

</details>

<p align="center">
  <img src="https://www.bookmyessay.com/wp-content/uploads/2018/04/Racket-Programming-.png" />
</p>

</details>

<details><summary><h2>Supported Paradigms<h2></summary>

Programming techniques supported by the multi-paradigm language Racket include object-oriented, functional, logical, and procedural programming. It is a dynamically typed language that allows many types of polymorphism, including static and dynamic typing, but does not enable multiple inheritance.

The fundamental building blocks of a programme in Racket are abstracted into expressions, which the interpreter evaluates to produce a value. Using control structures like conditionals, loops, and functions, these expressions can be coupled to create more sophisticated expressions and programmes. Hash tables, lists, vectors, sets, and other built-in data structures are all available in Racket.

Both declarative and imperative programming idioms are supported by Racket. Declarative programming puts more emphasis on what the desired outcome is while imperative programming focuses on how to carry out a task. Both approaches are supported by Racket's support for functional programming and mutable variables.

Racket uses the value method to pass parameters, but for non-primitive types, this results in a reference to the object. Because Racket offers both static and dynamic typing, programmers can select the one that best suits their needs. The language is mainly dynamically typed, though, so type verification happens during runtime rather than during compilation.

Racket provides support for several types of polymorphism, including parametric polymorphism (also known as generics), ad-hoc polymorphism (also known as overloading), and subtype polymorphism (also known as inheritance). However, Racket does not support multiple inheritance, meaning that a class can only inherit from one superclass at a time.

Overall, Racket is a flexible and powerful language that supports a range of programming styles and paradigms, making it well-suited for a wide variety of programming tasks.

<details><summary><h7>References<h7></summary>

>[Concepts](https://docs.racket-lang.org/racket-glossary/index.html)

***

</details>

</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>

<br>

Strings, lists, vectors, hash tables, and numbers (such as integers, rationals, and floating) are some of the built-in data types and structures in Racket. To develop complicated data structures and algorithms, these data kinds and structures can be combined and handled in a wide variety of ways.

Racket contains a huge number of standard and customized libraries that offer additional functionality for things like file input/output, network programming, regular expressions, and more, in addition to the built-in data types and structures. These libraries offer pre-built modules and functions that you may use in your code, which can save you time and effort.

Here are some of Rackets Libraries:

The `racket/draw` library provides basic drawing tools, including drawing contexts such as bitmaps and PostScript files.

The `racket/gui` library provides GUI widgets such as windows, buttons, checkboxes, and text fields. The library also includes a sophisticated and extensible text editor.

The `pict` library provides a more functional abstraction layer over `racket/draw`. This layer is especially useful for creating slide presentations with `Slideshow`, but it is also useful for creating images for `Scribble` documents or other drawing tasks. Pictures created with the `pict` library can be rendered to any drawing context.

The `2htdp/image` library is similar to `pict`. It is more streamlined for pedagogical use, but also slightly more specific to screen and bitmap drawing.

The `sgl` library provides OpenGL for 3-D graphics. The context for rendering OpenGL can be a window or bitmap created with `racket/gui`.

<details><summary><h7>References<h7></summary>

> [Racket Libraries](https://docs.racket-lang.org/guide/More_Libraries.html)
***

</details>

</details>

</details>

<details><summary><h2>Under-The-Hood<h2></summary>

Racket is a programming language that can be used to create more complex software projects or for scripting.

According to the requirements of the developer, racket code can either be interpreted or compiled. DrRacket, the Racket interpreter, enables programmers to quickly test and experiment with their code, and the Racket compiler can produce machine code that is optimised for swift execution.

The `raco exe` command, which creates standalone executables that may be launched on any system that supports the same operating system and CPU architecture, is one way that Racket enables creating executables.

Garbage collection is used by Racket to automatically control memory use. The language does not give programmers direct access to memory.

Racket has both advantages and disadvantages. On the positive side, Racket has an expressive syntax that makes it easy to write code in a concise and readable way. Its excellent documentation and active community provide new users with the resources they need to get started quickly. Racket also comes with a variety of useful tools, such as DrRacket, an integrated development environment (IDE) that provides syntax highlighting, code completion, and debugging support. Additionally, Racket's powerful macro system enables developers to write code that generates other code, which can be beneficial for reducing duplication and increasing code reuse. Lastly, Racket is well-suited for tasks such as artificial intelligence and language processing, thanks to its Lisp-like features that allow for sophisticated data manipulation.

On the negative side, Racket's community is relatively small compared to other languages, which can make it more difficult to find resources or support when working on projects. Racket also has a limited set of libraries compared to other languages, which can make it more challenging to find pre-existing code to use in projects. Additionally, Racket is an interpreted language, which means that it can be slower than compiled languages like C or Rust, particularly for computationally intensive tasks. Lastly, Racket has a steep learning curve, particularly for developers who are new to Lisp-like languages or functional programming. This can make it more difficult for new developers to get started with the language, which can be a significant disadvantage for those looking to develop projects quickly.

<details><summary><h7>References<h7></summary>

> [Garbage Collection](https://docs.racket-lang.org/reference/garbagecollection.html) <br>
> [Raco](https://docs.racket-lang.org/raco/exe.html)
> [Why Learn Racket?](https://www.micahcantor.com/blog/why-learn-racket/)
***

</details>

<p align="center">
  <img src="https://fossbytes.com/wp-content/uploads/2015/06/racket-language-1-7281-1200x720.jpg" />
</p>

***

</details>
