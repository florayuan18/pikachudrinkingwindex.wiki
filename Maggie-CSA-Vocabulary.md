# Maggie CSA VOCABULARY

## Casting
* specifically for Division
    * Casting: Assigning a variable to a specific data type
    * Example: double d = num / (double) denom;

* specifically for Truncating or Rounding
    * Casting: Assigning a variable to a specific data type
    * Example: (int)(99.9999) → Value of 99

## Wrapper Classes
 * Wrapper classes provide a way to use primitive data types (int, boolean, etc..) as objects.\
 * Example: ArrayList<int> myNumbers = new ArrayList<int>(); // Invalid 
 * ArrayList<Integer> myNumbers = new ArrayList<Integer>(); // Valid

## Concatenation
* Concatenation: Joining two strings - are there any special cases
* Example: String s="Hello"+" You";

## Math class
* The class Math contains methods for performing basic numeric operations such as the elementary exponential, logarithm, square root, and trigonometric functions
* Example: double a = Math.random(); //generates number from 0 to 1 (but not 1)

## Compound Boolean Expression
* == equals
* != does not equal
* < less than
* greater than is ">"
* greater than or equal to is ">="
* <= less than or equal to

```
 for (int i = 1; i < itemsSold.length; i++) {
            sumOfItemsSold += itemsSold[i];

            if(itemsSold[i] > highest)
                highest = itemsSold[i];

            if(itemsSold[i] < lowest)
                lowest = itemsSold[i];
```

## Truth Tables

## De Morgan's Law

## Comparing
* Comparing Numbers
* Comparing Strings
* Comparing Objects

## Loops
* for loop, enhanced for loop
* while loop versus do while loop
* nested loops

## Big O notation
* Hash map
* Binary Search
* Single loop
* Nested Loop

## Classes
### Creating a Class, describe Naming Conventions
### Constructor, describe why there is no return
### Accessor methods, relationship to getter
### Mutator methods, relationship to setter, describe void return type
### Static variables, Class variables
### Static methods, Class methods
### this Keyword
* the variable of input in a constructor is the same as the instance variables
* don't do `name = "name"` but do `this.name = name`
### main method, tester methods
### Inheritance, extends
### Subclass constructor, super Keyword
### Overloading a method, same name different parameters
### Overriding a method, same signature of a method
### Abstract Class, Abstract Method
### Object superclass methods: toString(), compare(), clone()
### Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
### Polymorphism: any of overloading, overriding, late binding