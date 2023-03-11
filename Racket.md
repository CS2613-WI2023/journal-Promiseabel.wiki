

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
In [function calls](https://docs.racket-lang.org/htdp-langs/beginner.html#%28part._beginner-syntax%29), the function appearing immediately after the open parenthesis can be any functions [define](https://docs.racket-lang.org/htdp-langs/beginner.html#%28form._%28%28lib._lang%2Fhtdp-beginner..rkt%29._define%29%29)d with define or [define-struct](https://docs.racket-lang.org/htdp-langs/beginner.html#%28form._%28%28lib._lang%2Fhtdp-beginner..rkt%29._define-struct%29%29), or any one of the [pre-defined functions](https://docs.racket-lang.org/htdp-langs/beginner.html#%28part._beginner-pre-defined%29).

</details>


<details><summary><h7>References<h7></summary>



***

</details>

<p align="center">
  <img src="https://www.bookmyessay.com/wp-content/uploads/2018/04/Racket-Programming-.png" />
</p>

</details>

<details><summary><h2>Supported Paradigms<h2></summary>


<details><summary><h7>References<h7></summary>

***

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256568-ea823b6f-e007-4b9e-a714-941bfb23a2d8.png" />
</p>

</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>

<details><summary><h7>References<h7></summary>

***

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256716-7086b3f9-a842-415a-979e-5f02d5f264d6.png" />
</p>

</details>

<details><summary><h2>Under-The-Hood<h2></summary>

<details><summary><h7>References<h7></summary>

***

</details>

<p align="center">
  <img src="https://fossbytes.com/wp-content/uploads/2015/06/racket-language-1-7281-1200x720.jpg" />
</p>

***

</details>
