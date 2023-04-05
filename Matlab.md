

***

<p align="center">
  <img src="https://www.mathworks.com/help/examples/matlab/win64/MatlabLogoExample_08.png" />
</p>

<p align="center">
With its rich library of functions and tools, <b><i>MATLAB</i></b>  enables users to solve complex problems and perform a wide range of tasks, from data analysis and simulation to machine learning and deep learning.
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

MATLAB is a programming language that supports various programming paradigms such as procedural, functional, and object-oriented programming. It is primarily used for numerical computing and data analysis, and its basic building blocks have been abstracted in a way that makes it easy to use for these purposes. The language supports both imperative and declarative programming styles, which allows for flexibility in programming approaches.

MATLAB uses a pass-by-value mechanism for function arguments, which means that the function receives a copy of the input argument rather than a reference to the original object. However, MATLAB does allow for handle objects, which are essentially pointers to objects that can be modified in place.

In terms of typing, MATLAB uses dynamic typing, which means that variables can change types as needed during runtime. This makes it easy to work with data of different types without having to explicitly convert them. However, MATLAB does have built-in types such as double, char, and logical, which can be used to specify the type of a variable if necessary.

MATLAB supports object-oriented programming (OOP) through the use of classes and objects. It includes features such as inheritance, polymorphism, and encapsulation, which allow for code reuse and increased modularity. However, unlike some other OOP languages, MATLAB does not support multiple inheritance.

<details><summary><h7>References<h7></summary>

***

</details>

</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>

<br>

MATLAB offers a wide variety of data types, including numeric types (such as double, single, and int), logical types, and string types. It also has built-in support for complex numbers, which can be useful in many scientific and engineering applications.

In addition to its built-in data types, MATLAB provides a variety of data structures that can be used to organize and manipulate data. For example, MATLAB offers arrays, matrices, cell arrays, and structures, which can be used for tasks such as storing and manipulating data, representing graphs and networks, and organizing code.

MATLAB offers a wide range of libraries and toolboxes that provide specialized functionality for various scientific and engineering applications. Here are some examples of MATLAB libraries:

<details><summary><h7>Signal Processing Toolbox: This toolbox provides functions for filtering, spectral analysis, and signal processing.<h7></summary>

<br>

```matlab
% Load a speech signal
[speech, fs] = audioread('sp10.wav');

% Create a bandpass filter
bpFilt = designfilt('bandpassfir','FilterOrder',30, ...
    'CutoffFrequency1',300,'CutoffFrequency2',3000, ...
    'SampleRate',fs);

% Apply the filter to the speech signal
filteredSpeech = filtfilt(bpFilt, speech);

% Plot the original and filtered signals
t = (0:length(speech)-1)/fs;
figure;
plot(t, speech, 'b');
hold on;
plot(t, filteredSpeech, 'r');
legend('Original Speech', 'Filtered Speech');
xlabel('Time (s)');
ylabel('Amplitude');

```

>This code loads a speech signal from an audio file, creates a bandpass filter using the `designfilt` function from the Signal Processing Toolbox, applies the filter to the speech signal using the `filtfilt` function, and plots the original and filtered signals using the `plot` function.

</details>

<details><summary><h7>Image Processing Toolbox: This toolbox provides functions for image processing, including image enhancement, restoration, and segmentation.<h7></summary>

<br>

```matlab
% Load an image
I = imread('cameraman.tif');

% Detect edges using the Canny method
BW = edge(I, 'canny');

% Display the original and edge-detected images
figure;
subplot(1, 2, 1);
imshow(I);
title('Original Image');
subplot(1, 2, 2);
imshow(BW);
title('Edge-Detected Image');
```

>This code loads an image, detects edges in the image using the Canny method with the `edge` function from the Computer Vision Toolbox, and displays the original and edge-detected images using the `imshow` and `subplot` functions.

</details>

<details><summary><h7>Optimization Toolbox: This toolbox provides functions for solving optimization problems, including linear programming, nonlinear optimization, and mixed-integer optimization.<h7></summary>

<br>

```matlab
% Define the objective function
f = @(x) 100*(x(2) - x(1)^2)^2 + (1 - x(1))^2;

% Define the initial point for the optimization
x0 = [-1.2, 1];

% Set the options for the optimization algorithm
options = optimoptions('fminunc', 'Algorithm', 'quasi-newton', 'Display', 'iter');

% Run the optimization
[x, fval] = fminunc(f, x0, options);

% Display the optimized values
fprintf('Optimized x = [%f, %f]\n', x(1), x(2));
fprintf('Optimized f = %f\n', fval);
```

>This code defines an objective function, sets an initial point for the optimization, sets options for the optimization algorithm using the `optimoptions` function from the Optimization Toolbox, runs the optimization using the `fminunc` function, and displays the optimized values using the `fprintf` function.

</details>

<details><summary><h7>References<h7></summary>

***

</details>

</details>

</details>

<details><summary><h2>Under-The-Hood<h2></summary>

MATLAB is a language that can be used both for scripting and programming. It is an interpreted language, meaning that the code is executed line by line rather than being compiled into an executable. However, MATLAB has a Just-In-Time (JIT) compilation feature, which can improve performance by compiling frequently used code on the fly.

In terms of memory management, MATLAB has an automatic memory management system, meaning that the programmer does not need to worry about memory allocation and deallocation. The language handles memory management for you, which can make programming in MATLAB simpler and less error-prone.

While you don't have direct access to memory in MATLAB, you can use functions like "whos" and "memory" to check the current memory usage and available memory.

MATLAB is well-known for its excellent interface capabilities with other languages and hardware. It has built-in support for interfacing with C, C++, Java, Python, and many other languages. Additionally, MATLAB has toolboxes that allow you to interface with hardware such as cameras, sensors, and other devices. Overall, MATLAB is a powerful language with strong capabilities for interfacing with other languages and hardware.

MATLAB is a widely used programming language and numerical computing software that offers many advantages to its users. Its rich library of functions and tools makes it an ideal choice for data analysis, algorithm development, and visualization. It is a powerful language that can handle complex mathematical computations with ease, and its user-friendly interface and straightforward syntax make it easy to learn and use. Additionally, MATLAB has a large community of users and a wealth of online resources available, which can be very helpful for troubleshooting and learning new skills.

However, MATLAB does have some potential downsides to consider. One of the main criticisms of MATLAB is that it can be quite expensive to purchase and maintain, which may be a barrier to entry for some users. Additionally, because MATLAB is an interpreted language, it can be slower than compiled languages like C or C++. While MATLAB does have a JIT compilation feature to improve performance, it may not be as fast as some other languages for certain types of computations. Finally, some users may find that MATLAB's automatic memory management system can be limiting in certain situations, as it does not provide direct access to memory. Despite these potential downsides, MATLAB remains a powerful and widely used language for scientific and engineering applications.

<details><summary><h7>References<h7></summary>

***

</details>

<p align="center">
  <img src="https://fossbytes.com/wp-content/uploads/2015/06/racket-language-1-7281-1200x720.jpg" />
</p>

***

</details>
