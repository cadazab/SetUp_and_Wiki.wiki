# Ruby Basics

- [Ruby Basics](#ruby-basics)
  * [Flow of Control](#flow-of-control)
    + [Standard](#standard)
    + [Modifier Form](#modifier-form)
    + [Ternary Operator](#ternary-operator)
  * [True/False](#true-false)
  * [Triple equal](#triple-equal)
  * [Case Expressions](#case-expressions)
  * [Methods](#methods)
    + [Predicate Methods ?](#predicate-methods--)
    + [Replace Methods !](#replace-methods--)
    + [Default Arguments](#default-arguments)
    + [Splat](#splat)
  * [Blocks](#blocks)
    + [Coding with blocks](#coding-with-blocks)
      - [Implicit](#implicit)
      - [Explicit](#explicit)
  * [Files](#files)
    + [Reading from file](#reading-from-file)
    + [Writing to File](#writing-to-file)
  * [Handling Exceptions](#handling-exceptions)
  * [Strings](#strings)
    + [Single and Double quoted strings](#single-and-double-quoted-strings)
    + [Interpolation](#interpolation)
    + [Multile string](#multile-string)
  * [Symbols](#symbols)

## Flow of Control

### Standard

for

```ruby
for i in 0..2
  puts i
end
```

if, elsif, else

```ruby
a = 5
if a == 3
  puts "a is 3"
elsif a == 5
  puts "a is 5"
else
  puts "a is not 3 or 5"
end  
# => a is 5
```

unless

```ruby
a = 5
unless a == 6
  puts "a is not 6"
end
# => a is not 6
```

While

```ruby
a = 10
while a > 9
  puts a
  a -= 1
end
# => 10
```

Until

```ruby
a = 9
until a >= 10
  puts a
  a += 1
end
# => 9
```

### Modifier Form

works with if, unless, while, until

```ruby
a = 5
b = 0
puts "One liner" if a == 5 and b == 0
# => One liner

times_2 = 2
times_2 *= 2 while times_2 < 100
puts times_2
# => 128
```

### Ternary Operator

condition **?** true **:** false

```ruby
a = 5
a==5 ? puts("five") : puts("not five")
```

## True/False

**false** and **nil** are the only objects that are false, everything else is true.

## Triple equal

An alternative of `a === b` is "If a described **a** set, would **b** be a member of that set?", for example:

```ruby
(1..5) === 3           # => true
(1..5) === 6           # => false

Integer === 42          # => true
Integer === 'fourtytwo' # => false

 /ell/ === 'Hello'     # => true
 /ell/ === 'Foobar'    # => false
```

## Case Expressions

First Case

```ruby
age = 21

case
when age >= 21
  puts "you can buy a drink"
when 1 == 0
  puts "written by a drunk programmer"
else
  puts "Default condition"
```

Second case, in this case the **target** is compared in each **when** with a triple equal

```ruby
name = 'Fisher'
case = name
when /fishi/i then puts "something is fishy here"
when 'Smith' then puts "Your name is Smith"
# => something is fishy here
```

## Methods

- Parentheses are optional both when defining and calling

```ruby
def simple
  puts "no Parentheses"
end

def simple1()
  puts "yes Parentheses"
end

def simple2(a)
  puts a
end

simple() # => no Parentheses
simple # => no Parentheses
simple1 # => yes Parentheses
simple2("hi") # => hi
simple2 "hi" # => hi
```

- No need to declare **type** of **parameters**
- No restriction of **return** **type**
- return keyword is optional

```ruby
def divide(one, two)
  return "I don't think so" if two == 0
  one/two
end
```

### Predicate Methods ?

For convention return a boolean, it is a true/false question about an object

```ruby
def can_divide_by?(number)
    return false if number.zero?
    true
end
```

### Replace Methods !

modify the original variable instead of returning a modified version

```ruby
fruit = "orange"
fruit.capitalize!

puts fruit
# => Orange
```

### Default Arguments

If a value is passed in, the method uses that value, otherwise uses the default value

```ruby
def factorial( n = 5)
  n==0 ? 1 : factorial(n-1)
end

factorial # => 120
factorial(3) # => 6
```

### Splat

It is used to pass an undefined number of arguments into the method, the splat can be in the first position, in the last or in the middle.

```ruby
def max(one, *numbers, another)
  #The splat variable become an array
  numbers.max
end

puts max("hi",2,40,-1,"world") # => 40
```

## Blocks

Are chunks of code enclosed by curly braces {} or the keywords **do** and **end**. Are frequently passed to methods as last parameter or used as iterators. The blocks also accept parameter,, as show in the examples bellow (The parameter(s) is/are betwenn || ).

**Convention**:

- Use {} when block content is a single line
- Use **do** and **end** when block content spans multiple lines

```ruby
1.times { puts "Hello World!"}
# => Hello World!

2.times do |index|
  if index > 0
    puts index
  end
end
# => 1

2.times { |index| puts index if index > 0 }
# => 1
```

### Coding with blocks

There are two ways to configure methods in order to work with blocks

#### Implicit

- Use **block_given?** to see if block was passed in
- Use **yield** to "call" the block

```ruby
def two_times_implicit
  return "No block" unless block_given?
  yield
  yield
end
two_times_implicit { print "hi"} # => hi
                                 # => hi
two_times_implicit # => No block
```

#### Explicit

-  Use **&** in front of the last "parameter"
-  Use **call** method to call the block

```ruby
def two_times_explicit(&block)
  return "No block" if block.nil?
  block.call
  block.call
end
two_times_explicit # => No block
two_times_explicit {puts "Hello"} # => Hello
                                  # => Hello
```

## Files

### Reading from file

```ruby
File.foreach('test.txt') do |line|
  puts line
  p line
  p line.chomp #Chops off newline character
  p line.split #into array
end
```
### Writing to File
```ruby
File.open("test1.txt", "W") do |file|
  file.puts "One"
  file.puts "Another"
end
```
The file is automatically closed after the block executes

## Handling Exceptions

```ruby
begin

  File.foreach('test.txt') do |line|
    puts line.chomp
  end

rescue Exception => e
  puts e.message
  puts "Let's pretend this didn't happen"
end
```

## Strings

### Single and Double quoted strings

Single quoted strings are literal, and doesn't interpret special characters like **\n** or  **\t**. Double quoted interpret especial characters 

### Interpolation

```ruby
def multiply(one, two)
    "#{one} multiplied by #{two} equals #{one * two}"
end
///
puts multiply(5,3)
#-> 5 multiplied by 3 equals 15
```

### Multile string
Use **Q** for double_quotation and **q** sor single quotation
```ruby
%Q{mutiline 
   string}
```

## Symbols

Are identifiers common used to represent method and instance variable names. They are immutable, wich means that every symbol is unique, and it can not be changed.
**Strings are for data andsymbols are for identity**

looks like:
```ruby
:symbol
```