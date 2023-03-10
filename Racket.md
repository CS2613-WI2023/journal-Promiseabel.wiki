

***

<p align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTsIR5dAMleZ7osEjN5AuVSAXMlY1Oc4yFaWDT1GbpEUeH7uYc0P12F0V8XX-V9RbDAyuo&usqp=CAU" />
</p>

***

<p align="center">
<b><i>Racket</i></b> is a programming language with multiple paradigms, designed for general-purpose use. It comes as a multi-platform distribution that includes not only the Racket language and compiler, but also a vast standard library, an IDE, development tools, and a range of supplementary languages.
</p>


<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219144760-49d0a9bf-b2d0-4d55-b66d-a26a47d4a7c1.png" />
</p>

<details><summary><h2>Syntax & Semantics<h2></summary>

<details><summary><h7>Variables<h7></summary>
<br>
For Each Javascript Statement there must be a semi-colon ```;``` at the end so the program knows to execute it.

```javascript
var x;
let y;
const z; //variables declared with const cannot be changed later 

x = "John Doe"; //Strings are written within double or single quotes
```
***
</details>

<details><summary><h7>Operators<h7></summary> 

<br>

```javascript
x = 6; //The assignment operator used to assign values to variables 
y = 4;

// Arithmetic Operators
+	Addition
-	Subtraction
*	Multiplication
**	Exponentiation
/	Division
%	Modulus (Division Remainder)
++	Increment
--	Decrement

// Comparison Operators
==	Equal To
===	Equal Value And Equal Type
!=	Not Equal
!==	Not Equal Value Or Not Equal Type
>	Greater Than
<	Less Than
>=	Greater Than Or Equal To
<=	Less Than Or Equal To
?	Ternary Operator

//Logical Operators
&&	Logical And
||	Logical Or
!	Logical Not
```
***
</details>

<details><summary><h7>Data Types<h7></summary>

<br>

JavaScript has 8 Datatypes
1. String 
```js 
let x = "This is a String";
```
2. Number
```js 
let x = 9;
```
3. Bigint 
```js 
let x = BigInt("1234567");
```
4. Boolean
```js 
let x = true;
```
5. Undefined
```js 
let x;
//or
lex x = undefined;
``` 
6. Null 
```js 
let x = null;
``` 
7. Symbol 
```js 
let x = Symbol();
``` 
8. Object 
```js 
//The object data type can contain:
//1. An object
let book = {title:"Wizard Of Oz", Author:"L. Frank Baum"};

//2. An array
let brands = ["Nike", "Adidas", "Champion"];

//3. A date
let date = new Date("2023-02-15");
``` 
***
</details>


<details><summary><h7>Objects/Classes<h7></summary>

<br>

Objects in Javascript are also classes that can be defined. Check the following example:
```js
class Horse{

    constructor(name, age, costToRent, saddle){
        this.name = name;
        this.age = age;
        this.costToRent = costToRent;
        this.saddle = saddle;
    }

    //The getter accessor methods
    get thisName(){return this.name;}

    get thisAge(){return this.age;}

    get thisCostToRent(){return this.costToRent;}

    get thisSaddle(){return this.saddle;}

    //The setter mutator methods
    set newName(name){this.name = name;}

    set newAge(age){this.age = age;}

    set newCostToRent(costToRent){this.costToRent = costToRent;}

    set newSaddle(saddle){this.saddle = saddle;}

    //Methods that can be defined within the class
    getHorseInfo(){
        //One way of string formatting is by concatenating them and calling the variable strings
        return "Lesson with: "+this.name+" (age: "+this.age+")\n\t"
        +"Saddle: "+this.saddle.materialName+" (width: "+this.saddle.width+"cm)";
    }

    getLessonCost(){
        return "Cost of a lesson: "+(this.costToRent+this.saddle.cost);
    }

}
```
***
</details>

<details><summary><h7>Inheritance/Polymorphism<h7></summary>

<br>

Inheritance in JavaScript is also done simply with the ```extend``` call. Check the following example that's in object/classes code block

Meanwhile, Polymorphism is done by overriding a parent method with your own(with the same method name) in the child class. Done by the 2 non constructor methods below

```js
class RaceHorse extends Horse{
    constructor(name, age, costToRent, saddle, racesWon){
        super(name, age, costToRent, saddle);
        this.racesWon = racesWon;
    }

    getHorseInfo(displayRaces){
        if(displayRaces){
            return "Lesson with: "+this.name+" (age: "+this.age+")\n\t"
                +"Saddle: "+this.saddle.materialName+" (width: "+this.saddle.width+"cm)\n\t"
                +"Races Won: "+this.racesWon;
        }else{
            super.getHorseInfo();
        }
    }

    getLessonCost(){
        if(this.racesWon>=2){
            if(this.racesWon >= 3 || this.age < 3){
                return "\t Cost of a lesson: "+((this.costToRent+this.saddle.cost)*1.33*this.racesWon);
            }
        }

        return super.getLessonCost();
    }
}
```
***
</details>

<details><summary><h7>Conditional Statements<h7></summary>

<br>

The traditional if/else/else-if is written like this in javascript
```js
if (condition1) {
  //  block of code to be executed if condition1 is true
} else if (condition2) {
  //  block of code to be executed if the condition1 is false and condition2 is true
} else {
  //  block of code to be executed if the condition1 is false and condition2 is false
}
```

Javascript, like java also has switch statements, which can be more efficient than if statements in some cases
```js
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```
***
</details>

<details><summary><h7>Loops<h7></summary>

<br>

Aside the typical while/do-while loops we also have 3 different kinds of for loops

For
```js
for (let i = 2005; i < 2010; i++) {
  text += "Year: " + i + "<br>";
}
```

For in
```js
const person = {fname:"John", lname:"Doe", age:25};

let text = "";
for (let x in person) {
  text += person[x];
}
```

For of
```js
const cars = ["BMW", "Volvo", "Mini"];

let text = "";
for (let x of cars) {
  text += x;
}
```
***
</details>

<details><summary><h7>Asynchronous<h7></summary>

<br>

A unique aspect to Javascript is Asynchronous Programming.

3 key terms are:

> Promise: Represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

> Async: A function that always returns a promise.

> Await: JavaScript will wait until that promise settles and returns its result.

```js
async function f() {
  let promise = Promise.resolve(1);
  let result = await promise; 
  return result;
}
```
***
</details>

<details><summary><h7>References<h7></summary>

[W3Schools](https://www.w3schools.com/js/default.asp)
> Used throughout this section

[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) and
[Async/Await](https://javascript.info/async-await)
>References for the Asynchronous subsection

***

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256278-fd946786-35b3-4abd-840e-6ae02ec289f8.png" />
</p>

</details>

<details><summary><h2>Supported Paradigms<h2></summary>

<details><summary><h7>Concepts<h7></summary>

<br>

**Encapsulation** is the process of hiding and securing the properties of objects. Javascript supports this as direct access to properties within functions is not possible, we need to provide methods to access/mutate the data.

```js
function Librarian(val){
    var name = val;
    var publicApi = {
        setName: function (val){
            name = val;
        },
        getName: function (){
            return name;
        }
    }
    
    return publicApi;
}
var librarian = new Librarian("Judy");
librarian.setName("Macy");
console.log(librarian.getName());   output: Macy
console.log(librarian.name);        output: undefined
```

**Abstraction**: Object-oriented programming in JavaScript has been abstracted through the use of classes, which provide a more structured and familiar syntax for creating and working with objects. These objects, along with arrays are easily manipulated by functions. Functions also have been abstracted by mechanisms to provide a concise syntax for defining themselves. Variable declaration keywords like 'let' and 'const' also provides new ways to manipulate arrays and objects within a function's scope.

**Inheritance**: A process by which child objects inherit the properties of the parent object. It is automatically built into each object but can be directed from a child to a parent of your choosing using the keyword ```extend```. Check the Inheritance example under Syntax & Semantics for an example.

**Polymorphism**: Objects are created to share and override aspects from their parent objects. This can be done by manually recreating a parent method within the child class and modifying it in whichever way. Check the Polymorphism example under Syntax & Semantics for an example.

***

</details>

<details><summary><h7>Programming Paradigm<h7></summary>

<br>

Javascript supports object-oriented, functional, logical, and procedural programming. It can also be used declaratively and/or imperatively.

> Object-Oriented Programming is Supported due to its class/object syntax

> Functional/Declarative Programming as you can write/use functions and it also provides built-in functions

> Logical Programming due to its use of logical expressions making it possible

> Procedural/Imperative Programming as you can manually control the flow of the program using loop and conditional statements

***

</details>

<details><summary><h7>Pass by Value/Reference<h7></summary>

<br>

Javascript uses a mix of both pass by Value and pass by Reference.

> Pass By Value - is used when dealing with primitive data types

> Pass By Reference - is used when dealing with objects and arrays

***

</details>

<details><summary><h7>Types<h7></summary>

<br>

JavaScript is a dynamically typed language, which means that the types of variables are determined at runtime rather than at compile-time.

It also has 8 data types which can be found in Data Types under Syntax & Semantics

***

</details>

<details><summary><h7>References<h7></summary>

<br>

[Concepts](https://medium.com/codex/oop-in-javascript-encapsulation-inheritance-polymorphism-abstraction-and-association-2cbcd93bbb4f)

[Building Blocks](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks)

[Programming Paradigm](https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb)

[Pass by Value/Reference](https://medium.com/nodesimplified/javascript-pass-by-value-and-pass-by-reference-in-javascript-fcf10305aa9c#:~:text=Javascript%20always%20pass%20by%20value,primitive%20(String%20or%20number).&text=However%2C%20when%20a%20variable%20refers,the%20reference%20to%20the%20object.)

[Types](https://www.w3schools.com/js/js_datatypes.asp)

***

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256568-ea823b6f-e007-4b9e-a714-941bfb23a2d8.png" />
</p>

</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>

<details><summary><h7>Structures<h7></summary>

<br>

There are many data structures that can be implemented in Javascript. Like: Arrays, Objects (hash tables), Stacks, Queues, Linked lists, Trees and Graphs.

But i'll only go in-depth about arrays and objects.

Arrays:

An array is a collection of items stored at contiguous memory locations. The length property of an array is defined as the number of elements it contains. We can store values of any type in the same array and the length of it can be dynamic.

```js
//Example of an array
const arr = ['store', 1, 'whatever', 2, 'you want', 3]; //Length is 6
```

Objects: 

In JavaScript, an object is a collection of key-value pairs. Also known as a dictionary,map or hash table in other languages. Objects can store both properties(values) and methods(functions). 

```js
//An example of an Object
let obj = {
    prop1: "I'm",
    prop2: "an",
    prop3: "object"
}

obj = {
    prop1: "Hello!",
    prop3: function() {console.log("I'm a property dude!")
}

//To access Properties

console.log(obj.prop1) // "Hello!"
console.log(obj["prop1"]) // "Hello!"

//To access Methods
obj.prop3() // "I'm a property dude!"
```

***

</details>

<details><summary><h7>Libraries<h7></summary>

<br>

Some Libraries I used in class were ```prompt-sync```, ```fs``` and ```axios```.

```js
//To import them into your file

const prompt = require("prompt-sync")();
const fs = require("fs");
const axios = require("axios");
```

The ```prompt-sync``` module is used mainly for receiving inputs from the console from a user.

```js
//Can be used like so
var passage = prompt("Input a passage: ");
```

The ```fs``` module is used mainly for file reading.

```js
//Can be used like so
const data = fs.readFileSync('LanguageOptions.txt', 'utf8');
//A synchronous way of fully reading a file 
```

The ```axios``` module (An HTTP Client) is used mainly for API calls

```js
//Can be used like so
    const encodedParams = new URLSearchParams();
    encodedParams.append("target-parameter", passage);
    
    const options = {
        method: 'POST',
        url: 'url-needed-for-connection',
        headers: {
          'content-type': 'application-content-type',
          'Accept-Encoding': 'application-encoding',
          'X-RapidAPI-Key': 'your-api-key',
          'X-RapidAPI-Host': 'host'
        },
        data: encodedParams
      };
    
    return axios.request(options).then(function (response) {
      console.log(response.data.);
    }).catch(function (error) {
        console.error(error);
    });
```

***

</details>

<details><summary><h7>References<h7></summary>

<br>

[Structures](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/)

***

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256716-7086b3f9-a842-415a-979e-5f02d5f264d6.png" />
</p>

</details>

<details><summary><h2>Under-The-Hood<h2></summary>

<br>

JavaScript is a scripting language as well as an interpreted language, there's an interpreter in the browser that reads over the JavaScript code, interprets each line, and runs it. Outside of a browser we have Node.js, which is an interpreter or execution environment for JavaScript .
The garbage collection technique is a type of automatic memory management used by JavaScript to manage memory. A garbage collector's job is to keep track of memory usage, decide when a block of allocated memory is no longer required, and reclaim it. But us as users do not have direct access to memory. Naturally, any thing set is kept in memory and accessible, but that is all.

Javascript can be included into any webpage or script written in another computer language, this is made possible because of its interoperability and how it can seamlessly integrate with other programming languages.

All-in-All Javascript is a great and highly important language especially with web development. Because of its speed, simplicity, versatility and popularity many developers dive into this scripting language. However, on the other hand, it is not that secure as it can be viewed by the user and can cause threats/vulnerabilities. Also oddly enough, even though it is very popular, not all browsers handle JavaScript the same and can leave for inconsistencies in a webpage on different browsers.

<details><summary><h7>References<h7></summary>

<br>

[Interpreted Language](https://web.stanford.edu/class/cs98si/slides/overview.html#:~:text=In%20contrast%2C%20JavaScript%20has%20no,it%20is%20about%20to%20run.)

[Scripting Language](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript)

[Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

[Interoperability](https://codeinstitute.net/global/blog/advantages-of-javascript/)

[Pros&Cons](https://data-flair.training/blogs/advantages-disadvantages-javascript/)

</details>

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219256882-6cce49ef-61a9-44cd-9235-79384ed31a58.png" />
</p>

***

</details>
