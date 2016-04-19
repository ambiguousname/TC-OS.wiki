So, you want to develop TC-OS? Great! So there are a couple of things you need to know:

## Table of Contents
[Requirements](#requirements)

[Let's get started] (#lets-get-started)

[Example Code] (#example-code)
## Requirements

### PC Specifications
First, you need a computer, and access to Github and the internet. That's pretty much it.

### Language knowledge
You need to know Javascript and HTML. Shouldn't be too hard to learn. W3 Schools has a program for learning both, and I'll include links to W3 Schools tutorials for certain programming stuff.

### Required Javascript Knowledge
[Switch Statements](http://www.w3schools.com/js/js_switch.asp), [The DOM](http://www.w3schools.com/js/js_htmldom.asp), [Functions](http://www.w3schools.com/js/js_functions.asp), [Variables](http://www.w3schools.com/js/js_variables.asp), and the [Window Object](http://www.w3schools.com/js/js_window.asp).

## Let's get started

### Breaking down the code
So, let's break down the TC-OS code. First, there are a few variables you need to know:

```javascript

full = document.getElementById("full");
 
input = document.getElementById("input");
 
output = document.getElementById("output");
```

So, let's breakdown what all these are. If you load up TC-OS UI you'll get a console that has a black background and something that will say:

'Welcome to TC-OS UI! This is a user friendly version of TC-OS. It's much simpler than the previous TC-OS. To start, let's type in tutorial. Just type in: "tutorial". Nothing more, nothing less.'

#### The input variable

The input variable is the console with the black background. The input variable is used in a switch statement to detect what the user is putting in. Here's some example code:
```javascript
input.addEventListener("input", myFunction);
```

#### The output variable

The output variable is where the text appears that welcomes you to TC-OS UI. The output variable is used to change what the text shown is. Here's an example line of code that changes the output variable:
```javascript
output.innerHTML = "Hello!";
```

#### The full variable

The full variable is used to change what the text overall looks like. It affects both the output and the input variable. So, say, if you wanted to make it so the user didn't have access to the console, you could change it using the full variable using:
```javascript
full.innerHTML = "Haha! You don't have access to anything now!";
```

### Breaking down the code, part 2

All input for TC-OS UI is detected using a switch statement. Here's the code:
```javascript
input.addEventListener("input",getCommand);

function getCommand(){
switch(input.value){
case 'blah':
blah
break;
}
}
```

If you don't know what a switch statement is yet, I advise you go here: [Switch Statements](http://www.w3schools.com/js/js_switch.asp)

All the commands go in there. Once you're comfortable with switch statements, you can look at the code, and add your own switch case. Just make sure it isn't similar to any other switch case.

## Example Code
Let's say I want to make some code that says hello to me when someone types in hello. First, I head to the getCommand function, and insert the case 'hello'.
```javascript
function getCommand(){
switch(input.value){
case 'hello':
break;
}
}
```
I then put in my code:
```javascript
window.alert("Hello!");
```
The my finished code looks like this: 
```javascript
function getCommand(){
switch(input.value){
case 'hello':
window.alert("hello!");
break;
//Other switch statements down below.
}
}
```
And that's how you develop for TC-OS!