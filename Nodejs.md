### String Functions

```node
var string = "Hello World"
```
**Length**
```node
string.length
```
return the number of positions that compose a string.

**Replace**
```node
string.replace('str1', 'str2')
```
search 'str1' into the string, and replaces with 'str2'.

### Number Functions
```node
var number = 1234
```
**Round**
```node
Math.round(number)
```

**Convert into a string**
```node
n.toString()
```

### Konditional statements

**If**
```node
if(condition){
  action
}
```
The condition return a boolean value, 'True' or 'False',  if the value is 'True', the action is executed.

**For**
```node
for(var i = initialValue; i<limit; i++){
    action 
}
```

### Arrays
Define with values
```node
var numbers= [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

**Filtering**
```node
var filtered = numbers.filter(function evenNumbers (number) {  
       return (number % 2 == 0);  
     });
```

**Accesing array values**
```node
numbers[1]
```
Return the second element of the **numbers** array, the key of the first element is **0**.

**If you want to use the entries**
```node
numbers.forEach(function(entry) {
    console.log(entry)
});
```
If you want to modify the entries
```node
for(var i=0; i<numbers.length;i++){
    pets[i]= pets[i]+1
}
```
###Scope

 Scope is the set of variables, objects, and functions you have access to.

  JavaScript has two scopes: global and local. A variable that is declared
  outside a function definition is a global variable, and its value is
  accessible and modifiable throughout your program. A variable that is
  declared inside a function definition is local. It is created and
  destroyed every time the function is executed, and it cannot be accessed
  by any code outside the function.

  Functions defined inside other functions, known as nested functions, have
  access to their parent function's scope.

  Pay attention to the comments in the code below:

```node
var a = 4;    // a is a global variable, it can be accessed by the functions below

function foo() {
  var b = a * 3;    // b cannot be accessed outside foo function, but can be accessed by functions
                    // defined inside foo
  function bar(c) {
    var b = 2;  // another `b` variable is created inside bar function scope
                // the changes to this new `b` variable don't affect the old `b` variable
    console.log( a, b, c );
  }

  bar(b * 4);
}

foo(); // 4, 2, 48
```

Example 2:
```node
 var a = 1, b = 2, c = 3;

 (function firstFunction(){
     var b = 5, c = 6;

     (function secondFunction(){
         var b = 8;
        console.log("a: "+a+", b: "+b+", c: "+c); 
        
         (function thirdFunction(){
             var a = 7, c = 9;

             (function fourthFunction(){
                 var a = 1, c = 8;

             })();
         })();
     })();
 })();
```
The output is **a: 1, b: 8,c: 6**

###Command-line arguments
You can access command-line arguments via the global process object. The  
process object has an **argv** property which is an array containing the 
complete command-line. As a example, a program that simply contents:
```node
console.log(process.argv) 
```
Return the next result:
```node
[ 'node', '/path/to/your/program.js', '1', '2', '3' ]  
```
When is call in the next way:
```node
node program.js 1 2 3
```

