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
```
 if (rsvp == true){
            option1 = "Thanks for attending. You will be served " + food() + ".";
        }
```


## Math class
* The class Math contains methods for performing basic numeric operations such as the elementary exponential, logarithm, square root, and trigonometric functions
```
   for (int i =0; i < playerA.length; i++) {
            System.out.println("Roll the die for round " + round++);
            playerA[i] = (int) ((Math.random() * 6) + 1);
            playerB[i] = (int) ((Math.random() * 6) + 1);
```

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
*How two logical conditions are combined based on AND, OR, and NOT
```
 public static void main(String[] args)
   {
 	boolean cleanedRoom = true;
 	boolean didHomework = false;
 	if (cleanedRoom && didHomework)
 	{
     	System.out.println("You can go out");
 	}
 	else
 	{
     	System.out.println("No, you can't go out");
 	}
   }
```

## De Morgan's Law
* Not (A and B) is the same as Not A or Not B.
* Not (A or B) is the same as Not A and Not B.
* || is "or" and && is and. For ||, either statement has to be true in order for the boolean to be true, and for && both statements have to be true in order for the boolean to be true.

```
public static void main(String[] args) {
    // The two boolean expressions below are equal
    if (!(exampleVariableOne && exampleVariableTwo)) {
      System.out.println("The boolean expression is true");
    } else {
      System.out.println("The boolean expression is false");
    }
    if (!exampleVariableOne || !exampleVariableTwo) {
      System.out.println("The boolean expression is true");
    } else {
      System.out.println("The boolean expression is false");
    }
  }
```

## Comparing
* Comparing Numbers
     * Primitive variables compared using ==, also known as the equality operator, should be compatible between argument types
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