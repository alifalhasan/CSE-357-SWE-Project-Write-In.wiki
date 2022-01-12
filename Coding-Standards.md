# Coding Conventions:
1. Naming and declaration rules for variables and functions.
1. Rules for the use of white space, indentation, and comments.
1. Coding conventions secure quality:
   1. Improves code readability
   1. Make code maintenance easier
1. Always use the same naming convention for all your code. For example:
   1. Do use camelCasing for variable and function arguments names;
   1. Do use PascalCasing for function names and global variable;
   1. Constants (like PI) written in UPPERCASE;
   1. Do not use under_scores in variable, constants, function arguments or function names;
   1. Do not use hyphens in JavaScript names.

### Our Preferred Coding Conventions:
![Coding Conventions](https://raw.githubusercontent.com/Write-IN/Write-In/main/images/wiki%20images/Coding%20Convention/coding%20convention.png)

### Naming Conventions:
* Do use **PascalCasing** for function names:<br>
 `function HelloWorld() {`<br><br>
 `}`<br>
* Do use **camelCasing** for function arguments and local variables:<br>
 `function Hello(isShow) {`<br><br>
 `}`<br>
 firstName = "John";<br>
 lastName = "Doe";<br>
 price = 19.90;<br>
 discount = 0.10;<br>
 fullPrice = price * 100 / discount;<br><br>
 _Note_: Don't start names with a $ sign. It will put you in conflict with many JavaScript library names.

### Spaces Around Operators:<br>
 * Always put spaces around operators ( = + / * ), and after commas. Examples:<br>
`var x = y + z;`<br>
`var values = ["Volvo", "Saab", "Fiat"];`<br>

### Code Indentation:<br>
 * Always use 4 spaces for indentation of code blocks:<br>
  Functions:<br>
`function ToCelsius(fahrenheit)  {`<br>
`       return (5/9) * (fahrenheit-32);`<br>
`}`<br><br>
_Note_: Do not use tabs (tabulators) for indentation. Text editors interpret tabs differently.

### Statement Rules:
 * General rules for simple statements:<br>
  Always end simple statement with a semicolon.<br>
   Examples:<br>
`    var values = ["Volvo", "Saab", "Fiat"];`<br>    
`    var person = {`<br>
`        firstName: "John",`<br>
`        lastName: "Doe",`<br>
`        age: 50,`<br>
`        eyeColor: "blue"`<br>
`    };`<br>

### General rules for complex (compound) statements:
   1. Put the opening bracket at the end of the first line.
   1. Use one space before the opening bracket.
   1. Put the closing bracket on a new line, without leading spaces.
   1. Do not end complex statement with a semicolon.<br><br>
**Functions:**<br>
` function toCelsius(fahrenheit) {`<br>
`         return (5/9) * (fahrenheit-32);`<br>
` }`<br>
**Loops:**<br>
`for (i = 0; i < 5; i++) {`<br>
`      x += i;`<br>
`}`<br>
**Conditionals:**<br>
`    if (time < 20) {`<br>
`        greeting = "Good day";`<br>
`    } else {`<br>
`        greeting = "Good evening";`<br>
`    }`<br>

### Object Rules:<br>
*  General rules for object definitions:
   1. Place the opening bracket on the same line as the object name.
   1. Use colon plus one space between each property and it's value.
   1. Use quotes around string values, not around numeric values.
   1. Do not add a comma after the last property-value pair.
   1. Place the closing bracket, on a new line, without leading spaces.
   1. Always end an object definition with a semicolon.<br>
 Example:<br>
`    var person = {`<br>
`        firstName: "John",`<br>
`        lastName: "Doe",`<br>
`        age: 50,`<br>
`        eyeColor: "blue"`<br>
`    };`<br>
* Short objects can be written compressed, on one line, like this:<br>
`    var person = {firstName: "John", lastName: "Doe", age: 50, eyeColor: "blue"};`


### Line Length < 80:<br>
   For readability, avoid lines longer than 80 characters. If a JavaScript statement does not fit on one line,    the best place to break it, is after an operator or a comma.<br>
 Example:<br>
`    document.getElementById("demo").innerHTML = "Hello World.";`<br>

### File Extensions:
1. HTML files should have a .html extension (not .htm);
1. CSS files should have a .css extension;
1. JavaScript files should have a .js extension.
