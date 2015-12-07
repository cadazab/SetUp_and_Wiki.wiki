### String Functions

```node
var string = "Hello World"
```
#### Length
```node
string.length
```
return the number of positions that compose a string.

#### Replace
```node
string.replace('str1', 'str2')
```
search 'str1' into the string, and replaces with 'str2'.

###Number Functions
```node
var number = 1234
```
#### Round
```node
Math.round(number)
```

#### Convert into a string
```node
n.toString()
```

### Konditional statements

#### If
```node
if(condition){
  action
}
```
The condition return a boolean value, 'True' or 'False',  if the value is 'True', the action is executed.

####For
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

#### Filtering
```node
var filtered = numbers.filter(function evenNumbers (number) {  
       return (number % 2 == 0);  
     });
```

#### Accesing array values
```node
numbers[1]
```
Return the second element of the **numbers** array, the key of the first element is **0**.

#### Looping through arrays
If you want to use the entries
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
