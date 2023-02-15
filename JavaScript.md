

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

> ### Basics
For Each Javascript Statement there must be a semi-colon ```;``` at the end so the program knows to execute it.<br>

Variables
```javascript
var x;
let y;
const z; //variables declared with const cannot be changed later 

x = "John Doe"; //Strings are written within double or single quotes
```

Operators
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

Data Types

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

<details><summary><h2>Supported Paradigms<h2></summary>



</details>

<details><summary><h2>Data Structures and Libraries<h2></summary>



</details>

<details><summary><h2>Under-The-Hood<h2></summary>



</details>

> 