<h2>Frontend</h2>
<h3>HTML</h3>
Attributes have a key value pair:

`<tag name="value">  </tag>`

The box model properties:
- content
- padding: from box inside to text
- border
- margin: from box outside

<h3>CSS</h3>
The CSS document is often ordered by specificity of items (from more general, to more specific).

* Color Background gradients
https://uigradients.com

* Google Fonts:
https://fonts.google.com/

* Icons:
https://fontawesome.com/

<h3>Bootstrap</h3>

<h3>Bootstrap 4</h3>

<h3>Javascript</h3>
#### Javascript
Js is a **Dynamic Typing** language: a same variable can change from one type to another. 
i.e.: first string, then number

`var a="hello";`
`a=3`

#### Primitive Datatypes

We have 5 Primitive Datatypes:

- **NUMBER**: it doesn't distinguish if it's fractional or negative

`4`
`9.3`
`-10`

- **STRING**: are always inside quotes (they can be single or double quotes)

`"hello world"`
`"42"`

*if we want to write double quotes inside the string we can use the ESCAPE CHARACTER \:

`"she said \"goodbye"\to me"`

Properties:

`"hello".length  -->counts the characters, including spaces`
`"hello"[0]    	--> returns "h"`
`"hello"[4]		-->returns "o"`

- **BOOLEAN**: no quotes

`true`
`false`

- **NULL**: it's explicitly empty/nothing

`null`

- **UNDEFINED**: if a variable is not initiated with a value it returns

`undefined`

#### Variables
A variable is a container that has a name on it, and inside stores data.
They can store all 5 types of primitives.
JS Variables should be chamelcase.

`var variableName=yourValue;`

#### Comments in Js

`//this won't run`

#### Built-in Methods
*** alert()**
`alert("hello there");  `

it pops up a message

*** prompt()**
`prompt("what is your name");`

for getting input from the user

we can save the input in a variable:

`var userName=prompt("what's your name?");`

*** console.log()**

`console.log("sss");`

*** clear()**

`clear()  `
it's a method for cleaning the console

CONTROL FLOW
if statements
conditionals
loops

BOOLEAN LOGIC
writing statments that evaluate True or False


#### Comparison Operators
>
>=
<
<=
==      uses type coercion --> it transform types trying to be the same format, and then performs the comparison
!=
===    	(equal value and type) it's much safer and much more specific
!==	(not equal value or type)


Example:

var y= null;
y == undefined //true
y === undefined ///false


A few interesting Cases
true == "1"  		//true
0 == false		//false
null == undefined 	//false
NaN == NaN		//false    (Not a Number)


#### Logical Operators

assuming x=5 and y=9

&& 	AND	(x<10 && x!==5)		FALSE

||	OR	(y>9 || x === 5)	TRUE

!	NOT	!(x === y)		TRUE


TRUTHY AND FALSY VALUES
Values that aren't actually true or false, are still inherently "Truthy" or "falsey" when evaluated in a boolean context.

i.e.
!"Hello"	FALSE --> so it's truthy

or !!"Hello"	TRUE --> it's truthy

FALSY VALUES
- false
- 0
- ""
- null
- undefined
- NaN

the rest are all TRUTHY 

CONDITIONALS KEY WORDS

if

else if

else



typeof xxx -> ens indica el tipus de variable

Number(variable) --> transforma la variable en un numero


DRY CODE-> Dont Repeat Yourself


WHILE LOOPS


count++;

count+=2;  --> compta de 2 en 2

as


INDEXOF("targetWord") --> aquesta funcio ens diu si un string conte un aparaula. si la conté ens diu el numero de posiciod'inici, si no ens retorna -1
answer.indexOf("yes")


FOR LOOPS
for(init; condition; step){
xxxx
}


for(var count=0; countz6; count++{
console.log(count)
}


* the variable count, only exisits inside the loop
in comparision to while loops, where we have to initilized before and outside the loop



#### Functions 
Let us wrap bits of code up into REUSABLE packages. They are one of the building blocks of JS
1. Declare a function:

`function doSomething() {`
	`console.log("hello");`
`}`

2. Call it:

`doSomething();`

*if you call it without the parenteses (doSomething) it will give you back the function, but IT WON'T RUN THE CODE

#### Function Declaration
 
ARGUMENTS: functions that take inputs

`function square(num){`
`console.log(num*num);`
`}`

`function area (length, width){`
`console.log(length*width);`
`}`

`area(9,2);`

#### The Return Keyword

input>> function>> output

- we can only write 1 RETURN
- it stops the execution of a function: as soon as it returns something, the function stops

function square(x){
return x*x;
}

var result=square(104);


FUNCTION DECLARATION
function capitalize(str) {
	return xxx;
}


FUNCTION EXPRESSIONS
var capitalize = function(str){
	return xxx;
}

https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/

SCOPE
scope is the context in that the code is executed

i.e. function doMath(){
	var x=40;
}

x is inside the function, so its scope is inside. Outside it doesnt exist. It's undefined

- when we define something outside of the function (in the global scope), we still have access from the inside of the function

- you can change variables from the global scope inside a function and it will affect the global scope

- if we DECLARE the same variable name inside the function, it will only exisit inside, as a new one


#### Higher Order Functions
When we pass functions to other functions

`function sing(){`
	`console.log("twinkle twinkle...");`
	`console.log("how i wonder..");`
`}`

`setInterval(sing, interval);   --> this is one example of a HIGHER ORDER FUNCTION`

`setInterval(function(){..}, interval)  --> ho podem fer amb funcions anonimes, sense declarar nom`

#### Arrays

var friends = ["xx", "xx", "xx];

- Arrays are indexed starting at 0. Every slot has a corresponding number
friends[1] + " <3 "  friends[2]

- We can update array values
friends[0] = "yyy";

- We can also add new data
friends[4]= "new";

*you can add friends[10] and js will make empty spaces from 4-10 and it will be undifined.

- We can initialize an empty array:
var friends=[];
var friends= new Array(); //not common

- Arrays can hold any type of data:
var random=[59, true, "hi", null];

- Arrays have a length property
var nums=[1,432,5]
nums.length // 3


ARRAY BUILT-IN METHODS
- PUSH/POP
PUSH: to add to the end of an array

var colors=["red", "orange", "yellow"];
colors.push("green");


POP: to remove the last item in an array
colors.pop();



- SHIFT/UNSHIFT
UNSHIFT: to add to the front an array
colors.unshift("indigo");

SHIFT. to remove the first item in an array
colors.shift();


- INDEXOF
To find the index of an item in an array

colors.indexOf("orange"); // 1

It returns -1 if it's not present


- SLICE
To copy parts of an array

var newcolors = colors.slice(1,3); // first arguments is when the slice begin, second is where it ends (not included)


- SPLICE
to delete some specific elements of an array

arrayName.splice(index, 1);    //firs argument is the index where we start deleting, second argument is the number of items deleted



ARRAY ITERATION
FOR LOOP
var colors=["red", "blue", "orange"]

for(var i=0; i<color.length; i++){
	console.log(colors[i]);
}


FOR EACH
Provides an easy built-in way of iterating over an array: forEach
arr.forEach(someFunction)

var colors=["red", "blue", "yellow", "green"];

colors.forEach(function(color){ 	
	console.log(color);
});


/we pass an anonymous function + an argument (color).
The "color" saves the value of the item of every array and passes it to the function
it doesnt matter the name "color" we can call it whatever


This is how .forEach was designed.

The arguments are in a specific order:
- The first one represents each element in the array (per loop iteration) that .forEach was called on.
- The second represents the index of said element.
- The third represents the array that .forEach was called on (it will be the same for every iteration of the loop).



You can pass in an anonymous function:
    [1,2,3].forEach(function(el, i, arr) {
      console.log(el, i, arr);
    });


Or you can pass in a pre-written, named function.
`    function logNums(el, i, arr) {`
      `console.log(el, i, arr);`
    `}`
     
    `[1,2,3].forEach(logNums);`

METHODS - THE ARRAY PROTOTYPE
array.forEach()

this: the particular array that we are calling

we add myforEach method to the prototype:
array.prototype.myforEach = function(func){
	for (var i =0; i <this.length; i++) {
		func(this[i]);
}
}

#### Objects: Definition 
An object is a data structure, they can hold any kind of data.
In some languages, Objects are called Dictionaries.

I.e. : I want to model a single person: name, age and city

I could use an array
var person = ["cindy", 32, "missoula"];

To receive a person's hometown:
person[2];		//this is not very meaningful

What if I accidentally reverse the order?

var person2= ["travis", "los angeles", 21]


THis is a perfect usecase for an OBJECT

var person = {
	name: "Cindy",
	age: 32,
	city: "Missoula"
};

- every item in the object is a key-value pair
- unlike arrays, objects have no order


#### Objects: Retrieving Data
*** Bracket notation:** 
console.log(person["name]);

var str= name;
someObject[str];
someObject.str; --> doesn't work

* **Dot notation: **
console.log(person.name);
you cannot use it if the property starts with a number, or if has spaces inbetween

#### Objects: Updating Data

`person["age"] +=1;`
`person.city="london";`


#### Objects: Creating Objects
1. make an empty object and then add to it

`var person = {};`

`person.name="travis";`
`person.age=21;`
`person.city="la";`


2. all at once

` var person = {`
` 	name: "travis",`
` 	age: 21,`
` 	city: "la"`
` };`

3. another way of initializing an object

`var person = new Object();`

`person.name="travis";`
`person.age=21;`
`person.city="la";`

#### Nested Objects or Arrays
var posts = [
	{
	  title: "cats are mediocre",
	  author: "colt",
	  comments: ["awesome post", "terrible post"]
	},

	{
	  title: "cats are awesome",
	  author: "cat lover",
	  comments: [">3", "shut up"]
	}

]

posts[0].title // cats are mediocre
posts[1].comments[1] // shut up

#### JS Methods
A method is just a function that is a property inside an object:

`var obj = {`
	`name: "mar",`
	`age: 40,`
	`isCool: true,`
	`add: function (x,y){`
		`return x+y;`
		`}`
`}`

`obj.add(5,3);		// 8`

console is an object and log is a method inside that object

`console.log()`

Another JS built in method:

`var rounded= Math.round(4.3)`


#### Adding Methods to Objects

`function speak(){`
	`return "WOOF";`
	`}`

`function speak(){`
	`return "MEOW";`
	`}`

#### Namespacing
To avoid namespace collision (functions with the same names)

So the solution is:

`var dogSpace = {};`
`dogSpace.speak = function() {`
	`return "WOOF";`
	`};`

`var catSpace = {};`
`catSpace.speak = function() {`
	`return "MEOW";`
	`};`

`dogSpace.speak();  // WOOF`
`catSpace.speak();  // MEOW`


#### Underscore JS Library
Underscore JS is a library that provides useful functional programming helpers without extending any built-in objects.
Functional helpers: map, filter, invoke, creating indexes, js templating, function binding...

Test Suit is included.

you call it with   _.   :

var flat = _.find([1,2])


#### The Keyword <this>
this: inside a method it refers to the OBJECT that the method is defining

var comments = {};
comments.data = ["dd", "jksjdf", "jfks"];

OPTION 1:

`function print(arr){`
	`arr.forEach(function(el){`
		`console.log(el);`
	`});`
`}`

OPTION 2:

`comments.print = function() {`
	`this.data.forEach(function(el){   //this refers to comments`
	`console.log(el);`
	`});`
`}`

<h3>DOM</h3>

<h3>jQuery</h3>
It's a DOM manipulation library.
	- select elements
	- manipulate elements
	- create elements
	- add event listeners
	- animate elements
	- add effects
	- make http requests (AJAX)


WHY USE JQUERY
- fixes "broken" DOM API
- brevity and clarity
- ease of use
- cross-browser support
- ajax


WHY NOT USE JQUERY
youmightnotneedjquery.com
- the DOM API is no longer broken
- it doesn't do anything you can do on your own
- it's an unnecessary dependency
- performance

VANILLA JS: It's just writting Javascript WITHOUT jQuery

#### Adding jQuery
download jQuery and link it locally
compressed version (minimized version) or uncompressed

link to a CDN (a hosted copy)
Content Distributed  Network



#### jQuery Selectors
$("selectorGoesHere") it's the same as querySelectorAll, in that we provide a CSS style selector and jQuery will return all matching elements

$  is a function

function(selector, context){}
it returns a list

//select all img tags
$("img")

//select all elements with class sale
$(".sale")

//select element with id bonus
$("#bonus")

//select all a tags inside li's
$("li a")


METHOD .CSS
$(selector).css(property, value)

$("#special").css("color", "yellow")
the same as:
document.querySelector("h1").style.color = "orange";

we can also define our styles in an object

var styles = {
	backgroundColor: "pink",
	fontWeight: "bold"
};

$("#special").css(styles);

We can also style multiple elements at once
//select all li's
$("li").css("color", "yellow");

the same as:
var lis = document.querySelectorAll("li");
for (var i=0; i < lis.length; i++){
	lis[i].style.color = "yellow";
}

or passs directly an object with sytles

$("li").css({
fontSize: "10px",
border: "3px solid red",
background: "purple"

})

#### Common jQuery Methods
**Getter:** we receive the value of the attribute/textContent/html etc.

**Setter:** we change the value of all attributes

* **val()**: get the current value of the first element in the set of matched elements or set the value of every matched element. It works for inputs, checkboxes, dropdown menus (<select> <option>) 

`$("input").val("mariona")`

* **text()**: it returns the content of sth

`$("h1").text("change h1text!")`

* **attr()**: get the value of an attribute for the first element in the set of matched elements or set one or more attributes for every matched element

`<img id="photo" src="brusch.jpg" alt="brush seller">`

`$("img").attr("src")`
`$("img").attr("src", "xxx,jpg")`
`$("#photo).attr({`
	`alt: "beijing seller",`
	`title: "photo of beijing"`
`});`

from a list of several images, if i want to change the first:

`$("img:first-of-type").css("", "")`

last one:

`$("img").last().css("", "")`

all

`$("img").css("", "")`

* **html()**: it gives/change the inner htmnl, not only the text

`$("ul").html("<li>jj</li><li>hjkj</li>")`


* **addClass()**: add a specific class(es) to each element in the set of matched elements

`$("p").addClass(oneClass twoClass);`

* **removeClass()**: removes a specific class(es) to each element in the set of matched elements

`$("p").removeClass(oneClass);`

* **toggleClass()**: if it has the class, it removes it. If it doesn't have it, it adds it

`$("p").toggleClass(oneClass);`

* **.stopPropagation()**: if we click a ul, we are also clicking a li, body, html (bc of the box model), if we want to only select when click ul, and not call other events tight to li click, or others, just use event.stopPropagation.

`$("span").on("click", function(event){
 	event.stopPropagation();
	$(this).remove();
})`

* **.parent()**: for referring to the parent element

`$("span").on("click", function(event){
	event.stopPropagation();
	$(this).parent().remove();
})`



* **.append()**: to add content at the end of an element

`$("ul").append("<li><span>X</span> "+inputBox+"</li>");
$(this).val("");`

#### jQuery Events
* **click()**: add a click listener to element(s). Ex. when we click to submit button, we pass a callback function

`$("#submit").click(function(){`
`console.log("another click");`
`});`

Example with jQuery version of "this". We change only the clicked button, so we need "this".

`$("button").click(function(){
$(this).css("background", "pink")
});`

* **keypress()**: a method to add a keypress listener to element(s):

`$("input[type="text"]).keypress(function(){`
`alert("text input keypress");`
`});`

Note: keydown and keyup provide a code indicating which key is pressed, while keypress indicates which character was entered

keycodes:
i.e. enter key: 13
https://keycode.info/

`$("input").keypress(function(event){
if(event.which===13){
console.log("you hit enter")}
});`

* **on()**: the most used event method. works similarly to addEventListener. It lets you specify the type of event to listen for (click, dblclick, dragstart, keypress, scroll, mouseenter, mouseleave, etc.)

`$("#submit").on("click", function(){`
`console.log("another click")`
`});`

#### jQuery Effects
*  **.fadeOut()** : it will transform an element from full opacity to full transparency.

`$("div").fadeOut(1000) //it fades out in 1 s`

The elements are still on the page, fadeOut doesn't remove them, only hides them.

`$("button").on("click",function(){
	$("div").fadeOut(1000);
	console.log("fade out completed");
});`

js doesn't wait until fadeout has finished to go to next line (console log). 

`$("button").on("click",function(){
	$("div").fadeOut(1000, function(){
		console.log("fade out completed");
	});
});`

`.fadeOut(miliseconds, function(){what to do once finished fadeout})`

*  **.remove()**:  it removes the html object

`$("div").remove();`

*  **.fadeIn()** : it will transform an element from transparency to opacity.
`$("div").fadeIn(1000);`

*  **.fadeToggle()** : it knows if it will need to fade something in or out

`$("div").fadeToggle(1000);`


*  **.slideDown()** : display the matched element with sliding down motion 

`$("div").slideDown(1000, function(){
		console.log("slide done");
	});`

*  **.slideUp()** : display the matched element with sliding up motion 

*  **.slideToggle()** : display the matched element with sliding down, and hides the element with sliding up



<h2>Backend</h2>

### Intro

When we go to a website, several things happen:

* Your query is submitted to your ISP
* Within the ISP, the DNS takes the Domain name and turns it into an IP address
* An HTTP Request is sent to the desire IP address
* Your request finds the fastest path possible to the server with the specified IP
* The requested server figures out exactly what we are asking for
* The server builds us the right content, often pulling the info from a database
* The server responds with any combination of HTML, CSS and JS
* Your browser renders the page

### Static vs Dynamic Locations

* **Static web pages** use the same HTMl, CSS and JS every single time.

* **Dynamic web pages** are compiled on the server side. We can have different JS, CSS or HTML sent every time. Ex. On reddit, everytime you go there is different content. Or, if you are logged in, is different as if not. The server is deciding what to sent back.

To check what technology stack a web page is using, we can check it [here](https://stackshare.io).

### HTTP

It's a protocol. We can use Postman to see how HTTP requests and responses work. Every request has a verb.
HTTP verbs:

* GET: to get the content of a page. We still can send some data though (i.e., if we do a search, we use a query string reddit.com/search?q=corgis&name=colt&city=sf).
With a ? we separate the key value pairs (search, query).
In Postman, we see the section Params, where we can add parameters key and value.
* POST
* PUT
* PATCH
* DELETE
When we make a request, the page refreshes automatically.

Response Parts:

* Body: HTML, CSS, JS -> what we will see on the browser
* Headers: the metadata about the response (i.e. Content Type, Date Time..)
* Status Code: 200 OK, 404 ...

### Backend Workflow

**The application server file** (app.js). It listens to different requests, and it responses with different pieces. Structure:

* **Setup**: we include the right libraries, dependencies, etc.

* **Database**: setting up our database

* **Routes**: 

To start the server, we write in which port we are going to serve:

`app.listen(3000, function(){
console.log("serving on port 3000")});`

This code is listening to a get "/" . 
When this happens, we render the page hom. 

`app.get("/", function (req, res){
   res.render("home")});
`

Here we listen to a get request "/dogs", and then, we get all the dogs from the database. Finally we render the dogs file

`app.get("/dogs", function (req, res){

   dog.find{}, function(err, dogs){

   res.render("dogs", {dogs: dogs});

});
});`

We need 3 things:
1. Text Editor: where we write the code
2. Terminal: where we run the server and have it listening
3. Browser: to render and make requests

Ex. Forms in HTML
Whenever this form is submitted it, we use the method post, and the action is where are we making this post request:

`<form action="/createDog" method="POST">`
  `<input type="text" name="name" placeholder="name">name</input>`
  `<input type="text" name="breed" placeholder="breed">breed</input>`
  `<input type="submit">`
`</form>;`

By adding the "name" attribute, we tell the browser, when the user submits the form, breed and name should be equal to the inputs the user writes. 

`app.post("/createDog", function(req, res){
   Dog.create({
       name: req.body.name,
      breed: req.body.breed
}, function(err, dog){
    res.redirect("/dogs");
});});
`

### The Command Line
All commands have three parts: 

* the utility 
* the flags
* the arguments 

`ls -l ~/Desktop`

The utility always comes first. The other two parts have different rules, depending on which command you are using: you may not have to use any flags or arguments at all

Most important Commands

* **ls**: (list) show all files and folders of the current location. You can do ls to a folder that you are not inside. I.e. `"ls folderName"`
* **cd**: (change directories)  `"cd nameOfFolder"` , `"cd .."` (goes back 1 level)
* **touch**: (create a document) "touch documentName.txt" or `"touch /folder/documentName.txt"`
* **mkdir**: (create a new folder) `"mkdir folderName"`
* **rm**: (delete a file) `"rm documentName.txt"`
* **rm -rf**: (delete entire directories, means recursive force) `"rm -rf documentName.txt"`

### Node js
Node is a **js runtime** built on Chrome's V8 js engine. Node uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.
Node's package ecosystem, **npm**, is the largest ecosystem for open source libraries in the world.

For opening the JS console:

`node
> 3+2//write js here
>REPL //Read Evaluate Print Loop
`
For quitting: CTRL+c twice

For openning Ruby console: **irb** (interactive Ruby console)

In node, doesn't exist "document", "alert".. none of selectors, events exist here, because they exist on the browser side.

#### Run a js file with Node

`node <filename>`


### Node Package Manager (NPM)
NPM is the largest ecosystem of open source libraries in the world.
NPm is the package manager for Javascript.
* On the frontend, we can add an HTML tag for adding a library (i.e. jQuery, Bootstrep, etc.).
* On the backend, there is no HTML, so rather to call libraries we add packages. NPM has a command line tool, so we can install packages really easy.
 
`npm install nameOfPackage`

We don't need to find a CDN etc.

#### Including NPM Packages
0. Create a json file in the current directory. If we don't have a json file, we cannot install packages locally in the folder

`npm init`

1. Installing a package: it saves the package into a folder called node-modules

`npm install packageName`

2. Including a package in a JS file. 

`npm require("packageName")`

I.e. cat-me package

`var cat= require("cat-me");`
`catMe(); //function from the package`


#### Frameworks 
Difference between a library and a framework. Both are external code that you are including in your application.

* **Library**: When you call a library you are in control. A library is a collection of functionalities that you can call.

* **Framework**: the framework calls you (inversion of control). Some decisions have been made for us. The point is take all the common stuff that we do in every application, so we focus on the specific content of the app.

Heavy weight vs. Light weight 

#### Express.js
Express is a web development framework. It's the most popular framework for node.
Rails is heavy weight (it does loads of things).
Express is light weight, so we know exactly what we are doing. It's unopinionated (flexible).

`npm init`

to create a package.json for us.

`npm install express`

`var express = require("express");
var app = express();`

Tell express to listen for requests (Start Server):

`app.listen(3000, function(){
console.log("server has started");
}) `

**Routes**
Routes are piece of code that will run some other code, depending on the request received on the server.
Sintax: we use app. get/post/ etc. and 2 parameters as: **app.method("route", callbackfunction(){});**

`app.get("/", function(){
   res.send("hi there")
});`

We can only do **res.send()** once per every app.get.!!

#### Package.json
Every npm package contain a package.json file. It contains all the metadata about this particular app/package (description, name author, license, mail, dependencies..).
Node_modules folder are usually no included in the projects (i.e. github). When we are sharing code, and they depend on 10-20 packages, we can just put it in the package.json and express will install all the dependencies inside package.json.

`npm install xx --save`

We use **--save** to add in the package.json file, in the dependencies section.

For automating server restar we use nodem. We install it globally in the computer

`npm i -g nodemon`

and then use it like:

`nodemon`

it will start the server and open in the "main: app.js" defined in the package.json file.

#### Routes: *

If we want one route that catches them all (except the ones that we have defined) we use *.
The order of routes matters. We always should put the route * at the end, after all the other routes have been defined. Otherwise, it will always show what * sends.
The first route that matches is the only route that will be run.

`app.get("*", function(req,res){`
`res.send("the page doesn't exist");`
`)}`

Initial Page "/":

`app.get("/", function(req,res){`
`res.send("the page doesn't exist");`
`)}`

#### Route Parameters

For not repeting ourselves on defining routes (we do not have to define 1 per each suburl), we can use patterns. We use ":" 

`app.get("/r/:SubRedditName", function(req, res){
res.send("welcome");)};`

It will work, always in the urls localhost:3000/r/xxxx
But it won't work if we add a "/", because it doesn't follow the pattern anymore: localhost:3000/r/cgdfg/sdlfk

`app.get("/r/:SubRedditName/comments/:id/:dfs", function(req, res){
res.send("welcome");)};`

#### Accessing to Route Parameters

To get the parameters of the url that a person is asking info to, we use the request info, specifically the params inside the req. In this case:

`app.get("/r/:SubRedditName", function(req, res){
res.send("welcome");)};`

We will see:

`console.log(req.params)`

{SubRedditName: "url typed"}

#### Rendering HTML files as response with res.render()
We can send HTML elements like:

`app.get("/", function(req,res){
res.send("<h1>Welcome</h1>")
});`

We can use the method **res.render("dogs.html")** 
 
#### EJS: Embedded Javascript

We create a directory inside our project, called **Views**, and we add our .ejs files there, so whenever we call a render file, it will look at that directory.

We install EJS:

`npm install ejs`

**res.render("dogs.ejs")** 

`app.get("/", function(req,res){
res.render("dogs.ejs);
});´

It enables us to add variables, loops, etc. (JS) to an HTML file. We add **<%= %>** inside an HTML tag and it will be treated as javascript.

`<h1>This next thing is javascript <%= 5+5 %> </h1>`

**Passing variables from app.js to dog.ejs file**

`res.render("fileName.ejs", {variableEJS: variableAppjs})`

We use key value pairs.

#### EJS Tags

*** <%= %>** the value inside, will be evaluated and rendered in HTML itself

*** <% %>** when we are doing logic, we don't want to display in HTML, it only evaluates, so we don't use the equal sign.

*** <%- %>**

Example:

`<% posts.forEach(function(post){ %>`
`<li><%=post.title %> - <%=post.author %> </li>`
`<%})%>`



### Working with Assets

**Asset/Public folder** is somewhere we put our styling (static) resources.
We put all the stylesheets and js that we need.

In the app.js document we need to tell the path, so on top we write:

`app.use(express.static("public"));`

And on the ejs document, we call the style sheet directly, we do not need to tell the path, since it's already done in app.js. We write / because we call the file not on the path we are now, but in the root directory:

`<link rel="stylesheet" href="/app.css">`

We can also, avoid repeating calling ejs extensions like:

`res.render("love.ejs");
res.render("home.ejs");`

So we can writte on top of app.js:

`app.set("view engine", "ejs");`

### Partials/Layouts

Partials are files, templates that we can write and include in other templates. i.e. the HTML boiler plate.
We don't want to repeat it all the time.
Inside **Views** folder, we create a new one called **Partials** also called Layouts. We can create inside:

* header.js : inside here we put the initial HTML boiler plate (<html> <header>...<body>..) 
* footer.js : inside here we put the final HTML boiler plate (</body></html>)

Then we need to include the partials in the ejs files that we want, so we write:

`<%- include ("partials/header") %>`

At the bottom:

`<%- include ("partials/footer") %>`


### POST Requests
In the general app.js we add the following:

`app.post("/addfriend", function(req, res){});`

In another route (friends.ejs) we add a form for triggering the Post request. When we add a form we have to add the name of the action, which is the post URL (/addfriend), and the method (POST):

`<form action="/addfriend" method="POST">`
`<input type="text" name="newfriend" placeholder="name">`
`<button> I made a new friend </button>`
`</form>`

The name of the input is the key that we will look inside of the route. So the value of name, will be send in the body of the request if we put, inside app.post:

`console.log(req.body)`

This is an object that contains all the data from the request body.
Express doesn't create req.body for us, we need to create a js object, so we can use it. So we need to install a package: 

**npm install body-parser**

And then we add it into the project app.js like this, and tell Express to use it:

`var bodyParser = require("body-parser");
app.use(bodyParser.urlencoded({extended:true}));`

For updating the page where we are, we can use the method: redirect() in the response of app.post:

`res.redirect("/friends");`

#### Body-Parser

Parse incoming request bodies in a middleware before your handlers, available under the req.body property.
Note As req.body's shape is based on user-controlled input, all properties and values in this object are untrusted and should be validated before trusting. For example, 

`console.log(req.body.newfriend);`

Now, in the console.log we will see the input "newfriend" added by the user.

### Intro to APIs

Application Programming Interface: they are interfaces for code/computers to talk to one another.
**Web API's** generally communicate with HTTP.

* https://ifttt.com : a way to have a visual interface to connect APIs.
* https://www.programmableweb.com/ : api directory, you can browse by categories.

#### JSON and XML

We make HTTP requests to APIs and we get responses. When we use the internet, we make HTTP requests and get HTML back. API's don't response with HTML. HTML contains information about the structure of the page.
APIs respond with data, not structure.
They use simpler data formats, as key-value pairs. There are 2 types in which API response:

* JSON: looks like javascript objects, but everything is a string. The difference is that we need "" around the keys, like {"person": "seaona"}. There is a chrome extension called "JSON View", for visualizing responses in a nicer way.
* XML: extended markup language. It's syntactly similar to HTML, but it does not describe presentation as HTML does.

**How to make HTTP Requests:**

* Through Browser
* Through Code: **curl** is a way to make requests from the command line to a webpage or an api. I.e.

`curl https://google.com`

* Make a request through Node: we can make a request from a js file. We can use the **package [request](https://github.com/request/request)**.
We will include the request package and then use it to make a request to a website. We will analize the response, if it's okay, we show all html body, if not, we console.log the error.

`var request = require("request");`
`request("http://google.com", function (error, response, body){`
`if (error){`
`console.log("something went wrong");`
`console.log(error);`
`}`
`else {`
`if (response ==200){`
`console.log(body);`
`}`
`}`
`});`

In the request, we add a callback function:

`function (error, response, body)`

Inside this callback function we can add:

`if(!=error&response.statusCode==200){`
var parsedData= JSON.parse(body)
console.log(parsedData["query"]["results"][""])
}

If we want to make a request to an API and access to a specific variable, we need to know that the body response, is a string:

`console.log(typeof body) // string`

So for accessing a variable of the string, we need to turn the string into an object. So we will parse with a js built in method **JSON.parse**:

`var parsedData = JSON.parse(body)`
`console.log(parsedData)`

Now we get an object, so we can access to varibales.

`console.log(parsedData["weather"]["id"])`

For getting dummy data, we can use [JSON Placeholder](https://jsonplaceholder.typicode.com/), a Fake Online REST API for Testing and Prototyping.

#### Locus
Locus is a debugging module which allows you to execute commands at runtime via a REPL.
We can install it:** npm install -D locus** (-D: development dependencies)

`eval(require("locus"));`

#### Pass a value from a form to a Request

On one side, we create inside views, a page: "search.ejs", and add a form inside the page, adding the route of the results inside the action. We also write a "name" so the data the user puts in the input it's going to be saved inside the "search":

`<form action="/results" method="GET">`
`<input type="text" placeholder="add search item" name="search">`
`<input type="submit">`
`</form>`


#### Restful Apps

There is a convention in rest, that we name the same in the get request and in the post request, like:

`app.get("/campgrounds", function(req,res))`

`app.post("/campgrounds", function(req, res))`

## Databases

A db is a collection of information-data, and it has an interfaces (some sort of language and technology/tools).
 
### SQL (relational) vs NoSQL (non-relational)

SQL are tabular dbs and they are flat. We use joint-tables, where we express relations.
In NoSQL we don't have to define patterns at a time (how a user table is). There are no tables and things can be nested (it looks like js). They are basically js objects and they have a bunch of key-value pairs. We don't have to deal with IDs, we can push data like an array.

### Starting MongoDB
After installing mongo, we need to define the path where the data is going to be stored. So in our project we create 2 folders: **data/db**
We then specify this path to mongo, so we open a terminal and run **mongod --dbpath /home/testing.../data/db**
Then we start daemon: 
* **mongod**: starts the mongo demon on the background
We open a new terminal and run the following code:
* **mongo start**: the mongo shell will open.

### Mongo DB Console

* **show dbs**: will show all the existing dbs
* **use name**: will start using the db "name", if it doesn't exist it will create it
* **db.dogs.insert({name: "Rusty", breed: "Mutt"})**: will create a **collection** called "dogs" and insert this data. 
* **db.dogs.find()**: if we don't pass any argument, it will return all the dogs
* **db.dogs.find({name: "Rusty"})**: if we an argument, it will return the specific object

### CRUD

* Create: 
* **db.dogs.insert({name: "Rusty", breed: "Mutt"})**
* Read:
**db.dogs.find({name: "Rusty"})**
* Update:
**db.dogs.update({name: "Rusty"}, {breed: "newData"})**: first argument, we select it, second argument is what we update
* **db.dogs.update({name: "Rusty"}, {$set: {name: "newData", isCute: true}})**: we write **set** if we want to preserve the other data of the object Rusty (like breed)
* Delete: remove
* **db.dogs.remove({breed: "Labradoodle"})**
* **db.dogs.remove({breed: "Labradoodle"}).limit(2)** : if we only want to remove 2


### Mongoose

It's a mongodb object for Nodejs. An NPM package that helps us interact with Mongo DB inside our javascript files.

`var mongoose = require ("mongoose");`
`mongoose.connect("mongodb://localhost:27017/cat_app", {useNewUrlParser:true, useUnifiedTopology:true});`

We need to connect to our database. We run mongod in the console and we want to connect to cat_app.
If it doesn't find cat_app it will make the db for you.

In our js we add:

`var catSchema = new mongoose.Schema({name: String, age: Number, temperament: String})`

It is not defining a table but a pattern for our data. We do not forbid to add things.
We need the structre, for calling the data and aticipate if data is missing.

`var Cat = mongoose.model("Cat", catSchema);`

Here we took the schema catSchema (the pattern that says every cat has a name, age...) and we compile it into a model, and we save it to a variable Cat. Now we can use this Cat variable to make new cats, update, find etc.
"Cat" is always the singular version of the collecion name.
So this is creating a collection called "Cats".

`Cat.create`
`Cat.find`

It's not just a pattern but it has all the methods that we want. Now we will add a new cat:

`var george= new Cat ({name: "george", age: 13});`

For adding it to a db we need to save it:

`george.save();`

It can be that it doesn't save it. So we can write a callback function rather than save it blindly.

`george.save(function(err, cat){if(err){console.log("sth went wrong")} else {console.log("we saved the cat to the db"}}});`


We can check the db, by opening the mongo db console: "mongo", checking collections "show collections", and "db.cats.find()"

* The same creation can be done directly with the method Cat.create: 
`Cat.create({name: "snow", age: 13}, function(err, cat){if (err){console.log(err)}else {console.log(cat)}}})`

* On the Show page, let's show an element from the database. We will use the following method :
**Blog.findById(req.params.id, function(err, foundBlog))** which takes 2 arguments, the element id and the callback function

* When adding a blog post from the user, if we want to run the HTMl from the user we change the `<%= %>` to` <%- %>` for evaluating the HTML entered by the user. However this is not safe, since user can add an html script tag.

*** Side note:** for updating a node package on the project:
`npm uninstall mongoose `
`npm install mongoose@5.3.15`

* **Blog.findByIdAndUpdate (id, newData, function(err, updatedBlog) **: for updating an element from the db
* **Blog.findByIdAndRemove (id, function(err)) **: for deleting an element from the db

### RESTful Routes

REST is a mapping between HTTP routes and CRUD. A pattern for defining our routes.

*** name        url            verb     description   mongooseMethod**
* **INDEX**     /dogs          GET      Display a list of all dogs  `dog.find()`
* **NEW**       /dogs/new      GET      The route that shows the form to make a new dog N/A
* **CREATE**    /dogs         POST      Add new dog to DB  `dog.create()`
* **SHOW**      /dogs/:id      GET      Shows info about one dog `dog.findById()`
* **EDIT**     /dogs/:id/edit   GET       Show edit page  `dog.findById()`
* **UPDATE**      /dogs/:id  PUT           Update a particular dog, then redirect somewhere `dog.findByIdAndUpdate()`
* **DESTROY**       /dog/:id  DELETE         Delete a particular dog `dog.findByIdAndRemove()`

https://codepen.io/urketadic/details/oZRdRN

### More DB commands

**db.collection.drop()**: for deleting all the data from a collection

#### Express Packages and Methods

* We use **express-sanitizer** for getting rid of <script > tags from the user's inputs. 
https://alejandrojs.wordpress.com/2017/06/30/limpiando-una-variable-usando-el-paquete-express-sanitizer/
We require the app to use it **app.use(expressSanitizer)** , the only requirement is that is written after body Parser. We will use it for CREATE and UPDATE, where user adds input data.
`req.body.blog.body = req.sanitize (req.body.blog.body)`
* For formating data in a more flexible way, we can use **moment js**
https://momentjs.com/
* We use the **substring** method to limit the length of the string we are showing on a blog post.
`blog.body.substring(0, 100)` we show from 0 to 100 chars.
* For transforming a data format for a more readable one, we can use **`blog.created.toDateString()`**
* HTML forms **don't support PUT requests**. They only support GET and POST. So we need to use a package called **Method-Override**. We install it with npm, require to use **app.use(methodOverride("_method"))**  it and go to our Form and add **?_method=PUT** in the action and use a **POST** in the method:
`<form class="ui form" action="/blogs/<%=blogs._id%>?_method=PUT" method="POST"`

### Data Associations

* **one-one**: one entity is related to another entity. I.e. campgrounds and comments
* **one-many**: one user can have multiple photos
* **many-many**: the association goes both ways. I.e. Students and courses.

### Embedding Data

I.e. One user with many blog posts publisheds. We can embed a list of the posts published inside the user schema like this:
* `var userSchema= new mongoose.Schema({name: String, posts: [postSchema]})`
We have to add the **postSchema** and not the post model. Also, it is important the order. If we embed data, the post schema needs to be defined before the userSchema.

* `user.findOne({name: "Colt"}, function(err, usr){if (err) {console.log(err)} else {user.posts.push ({title: "newpost"} user.save(function(err, usr){..}))} })`

### Referencing Data

* We use the ids of the posts for referrencing data, rather than embedding the entire post.
* var userSchema = new mongoose.Schema({email: String, .., **posts: [{type: mongoose.Schema.Types.ObjectId, ref: "Post" **}]})

### Modul.Exports

* It allows us to break things into files, for cleaning up our code and make things modular.
* On the main file, we require the other files:
* `var User = require("./models/user")` when we add "./" we are on the current directory
* On the model file, 
1. we first need to require mongoose **var mongoose = require("mongoose");** 
2. add the model definition: **var userSchema = new mongoose.Schema({email: String, name: String ..})** and 
3. Export the model like: **module.exports = mongoose.model("User", userSchema);** so when we require it on the main file app.js, we get the model.

### Seed.js File
*** Error driven development**: we write some code that we want to work and we get an error. Then we iterate the code until the error goes away.
* The **seed file** is going to clean the database and fulfill it with some dummy data. 
* We create the file and **require mongoose and campground** model. 
* We **clean the db**: `Campground.remove({}, function(err){if(err){..} else{console.log("campgrounds removed")}})`
* We **module.exports = seedDB;** which is the function to clean the db
* In the main app, we require seed.js and we call the function that we are exporting **seedDB()**;

**Refactoring the code with Async + Await:** https://www.youtube.com/watch?v=D_q-sQCdZXw&t=383s

### Nested Routes

Example: a comment is dependent on a campground, so we need to include the campground's route firs:
* NEW: cammpgrounds/:id/comments/new    --> GET
* CREATE: campgrounds/:id/comments         --> POST

### Adding Custom CSS file

* We create a new file in the folder: **public/stylesheets/main.css**
* We add the file on the app.js script: **app.use(express.static(__dirname + "/public"));** . "_ _ dirname" is the directory where app.js lives in
* Go on /partials/header.ejs file and on top, inside the head, add **<link rel="stylesheets" href="/stylesheets/main.css">**

## Authentication

### Stack 

* **Passport.js**
* **passport-local.js**: for username and password
* **passport-local-mongoose.js**
* **express-session**: to implement sessions

### Sessions

HTTP is supposed to be a stateless protocol. This means that when you send requests, they are supposed to be on time things. They don't contain info from previous requests. They are one time transactions.
Sessions are a way to provide a state to HTTP. 
When someone is logged in, there is a little bit of info saved (secret) in the request and sent to the server.
As soon you are logged out, that piece of info is gone. 

### Using passport packages

* On app.js we require all the packages above.
* And we use them: **app.use(require("express-session")({secret:"random words and sentence", resave: false, saveUninitialized: false})) **  the random sentence will be used for encode/decode the session
* Then we create a model called user.js, and also require mongoose and passport-local-mongoose
* Then we create the userSchema: **var userSchema = new mongoose.Schema({user: String, password: String});**
* Then we take the passport-local-mongoose package and add it into the userSchema --> this will add a bunch of methods in the userSchema: userSchema.plugin("passportLocalMongoose");
* Then we compile the schema into a model: **var User = mongoose.model("User", userSchema)**
* On app.js we add these 2 lines, responisble for reading the session, taking the data from the session that's encoded, and unencoding it (deserialize) and then encoding it (serialize) and put it back on the session:
**1. passport.serializeUser(User.serializeUser());**
**2. passport.deserializeUser(User.deserializeUser());**

### Hash and Salt

* We do not save the password on the DB, instead we save a hash. So we pass the password as a 2nd argument to User.register so it is hashed first
* `User.register( new User({username: req.body.username}, req.body.password, function(err, user){...})`
* In the db table we see **salt** (for un-hashing the password), **hash** and **username**

### Adding a Middleware

* We create a function which will run before the callback:
* `function isLoggedin (req, res, next) {if(req.isAuthenticated){return next()} res.render("login")}`
* We add the function as a **middleware**. If it's ok, will run next, which is the callback:
* `app.get("/secret", isLoggedin, function(req,res){...})`

### Edit and Update Routes

* `npm install method-override`
* `app.use(methodOverride(_method))` it's a convention, to use a query string value to override the method, specifying the query string key as a string argument to the methodOverride function.
* On a form, we write **edit?_method=PUT** in a **POST method**:
* `<form action="/campgrounds/<%= campground._id%>/edit?_method=PUT" method="POST">`

### Hack

* We can nest 3 input values in a single object (i.e. "campground") by doing this on the form:
* <input name="campground[name]">
* <input name="campground[image]">
* <input name="campground[description]">
* Then we can access to the whole object in the route by calling **req.body.campground**:
* `CampgroundFindByIdAndUpdate(req.params.id, req.body.campground, function(err, updatedCampground){..}`

* If we **require a file called index.js** inside a folder, there is no need to name it, since it will automatically look for index.js file:
* `var middleware = require("../middleware")`  this will go to middleware folder and require the index.js file inside of it.
* **nodemon** looks for app.js file

## Deploying with Heroku
### Basic DeploymentSetup

Before all, make sure we have the script `npm run` on your app. It tells Heroku what code to run to start the server. You need to add it to **package.json** , inside scripts `"start": "node app.js"`.
What Heroku does everytime we push code is:
1. run npm install
2. run start script

Then you can start with this steps:
* `heroku login`
* `git init` git must be initialized on the top level repository
* `heroku create` it will make a new app on Heroku, generate a URL and associate it to the repository
* `git remote` -v to see the remotes you have. Heroku added a remote to the repository, where we can push code to
* `git add / git commit` what we want to send to Heroku remote
* `git push heroku master` whatever code I have on the master branch is pushed to heroku
* `heroku logs` to debug errors

To run commands on heroku space, we use **heroku run + command**:

* `heroku run ls` see what files are on the Heroku space we created
* `heroku info` to see the url of the project, etc.

### Database Deployment Setup with MongoDBAtlas

* Sign in on: **mongodb.com/cloud/atlas**
* Build my first cluster
* Connect to Cluster and add a different IP: 0.0.0.0/0
* Create a Mongodbuser 
* Connect to the cluster: connection to your application (string)

In the app we need to add:
* `mongoose.connect("link from mongodbatlas", { useNewUrlParser: true, useCreateIndex: true}).then(() => {console.log("connected to db")} `
* on username write your username, and on password, write password --> this should be saved in an envar 

### Environment Variables
In Node, the way you access to the envars (variables that change depending on the environment) is using **process.ENV.nameOfVariable**. Example:
* `process.ENV.port` or `process.ENV.IP` and use like `app.listen(process.ENV.port, process.ENV.IP)`

For creating ENVARs we always write them in capital letters. We write this on the command line:
* `export DATABASEURL=mongodb://localhostXXX`

## Keyword this
### Global
If `this` is not inside any object, its value will always be the global object **browser**.

### Implicit: inside an object
If `this` is inside an object, its value will take the value of the **closest object**. With nested objects see next section.

### Call, Apply and Bind Methods
We can choose what we want the context of `this` to be, using this 3 methods. They can only be used by functions.
* **Call**: the first argument is whatever you want the value `this` to be. Commonly called **thisArg**. The rest of arguments are `thisArg, a, b, c..`. It invokes the function immediately. `person.dog.sayHello.call(person)`
* **Apply**: almost identical to "Call", except "Apply" only takes 2 parameters, the first is thisArg, the second is **an array of parameters** that we want to send: thisArg, [a , b, c...]. It invokes the function immediately.
* **Bind**: almost the same as "Call" but instead of invoking the function immediately, it returns a **function definition**. Used a lot with asyncronous code. We do not need to know all the arguments we want to pass upfront.

Note: **setTimeOut** is a method from the window object. In asyncronous code, it will run a function after the time you defined. `setTimeOut(function() {...}, 2000)`

### New Keyword
We can set the context of the keyword `this` using the `new` keyword. It refers to the object created when we use new.
## OOP
### Constructor Functions
* The function name is capitalized: `function House(bedrooms, bathrooms){this.bedrooms= bedrooms; this.bathrooms=bathrooms};`
* We are attaching properties to the keyword `this` to refer to the object we will create from our constructor function
### The New Keyword
* The constructor will only work if we add `new`, when creating a new object: `var firstHouse = new House(2,3)`
* First, it creates an empty object
* Second, it sets the value of the keyword `this` in the constructor function
* Third, it adds an implicit `return this` at the end of the function
### Multiple Constructors
* When we have 2 constructors very similar (i.e. for creating a Car and a Motorbike) we can refactor the code, using call/apply to change the value of `this`.