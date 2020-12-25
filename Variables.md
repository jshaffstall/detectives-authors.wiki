Variables are an optional tool.  With variables, the mystery can be customized in many ways.  

## Declaring Variables

Variables are declared for the mystery as a whole.  Each variable has a name, a type, and an initial value.

The variable name can be any unique string.  

Variable Types are described below.

The initial value can be any legal value for the variable's type.

## Using Variables

Variables can be used in the following ways:

1) An answer can have multiple destinations, using variables to choose between them.  For more info, see the [Destinations](https://github.com/jshaffstall/detectives-authors/wiki/Destinations) page.

2) A variable can be set as a result of a destination being selected.  For more info, see the [Destinations](https://github.com/jshaffstall/detectives-authors/wiki/Destinations) page.

3) A variable can be used to decide if a particular answer gets shown in multiple choice scenes, using a variable comparison.  

4) A variable can be used to conditionally display blocks of content in the scene itself, using a variable comparison.

5) The value of a variable can be displayed in the scene itself.  This can be used to have the Detective name a companion, for example.

## Variable Types

The following variable types are possible.

* Flags - a flag variable can be True or False
* String - a string variable can be any text
* Number - a number variable can be any number.  You specify the number of decimal places used when you declare the variable
* Time - a time variable can be any legal 24 hour time, e.g. 19:56

## Variable Conditions

Comparisons against variables can use the following conditions:

* eq  - matches only if the variable and the value you're comparing against match exactly.  Works for any type.  
* ne  - matches only if the variable and the value you're comparing against do not match.  Works for any type.  
* gt  - matches if the variable is greater than the value you're comparing against.  Works for number and time variables.  
* gte - matches if the variable is greater than or equal to the value you're comparing against.  Works for number and time variables.  
* lt  - matches if the variable is less than the value you're comparing against.  Works for number and time variables.  
* lte - matches if the variable is less than or equal to the value you're comparing against.  Works for number and time variables.  
