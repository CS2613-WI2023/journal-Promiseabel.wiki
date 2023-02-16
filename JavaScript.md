

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/64215912/219142714-447277df-ef53-4b49-bbd2-c1ac23166116.png" />
</p>

***

<p align="center">
Along with HTML and CSS, <b><i>JavaScript</i></b> is one of the 3 languages all Web Developers must learn.
All 3 languages have control over parts of a web page.
With JavaScipt having the ability to change HTML/CSS functionalities within its statements.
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

<details><summary><h7>Inheritance<h7></summary>

<br>

Inheritance in JavaScript is also done simply with the extend call. Check the following example that's in object/classes code block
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

</details>

<details><summary><h2>Supported Paradigms<h2></summary>

<details><summary><h7>Abstraction of the Fundamental Elements<h7></summary>

<br>

Object-oriented programming in JavaScript has been abstracted through the use of classes, which provide a more structured and familiar syntax for creating and working with objects. These objects, along with arrays are easily manipulated by functions. Functions also have been abstracted by mechanisms to provide a concise syntax for defining themselves. Variable declaration keywords like 'let' and 'const' also provides new ways to manipulate arrays and objects within a function's scope.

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

> Pass By Value - is used when dealing with primitive data types

> Pass By Reference - is used when dealing with objects and arrays

***

</details>

</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>



</details>

<details><summary><h2>Under-The-Hood<h2></summary>



</details>

> 