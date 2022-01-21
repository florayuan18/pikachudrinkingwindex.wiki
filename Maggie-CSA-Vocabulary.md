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
* for loop
   * for loop: Repeats a specific block of code for known number of times
   * Parts: initialization, Boolean expression, and increment
   * If true, loop executes statements in body | If false, exit for loop
```
   public static void main(String args[]) {
      int [] numbers = {10, 20, 30, 40, 50};

      for(int x : numbers ) {
         System.out.print( x );
         System.out.print(",");
      }
   }

```
* enhanced for loop
```
public static void main(String[] args)
{
	
for (int num = 1; num <= 10; num++)
	{
		System.out.println(num+1);
	}
	System.out.println(“Loop Completed”);
}
```

* while loop versus do while loop
   * Executed based on a given Boolean condition
   * If true, loop continues | If false, loop stops
   * Condition can be specified
       * ex: while (number > 100)
   * Do while - runs one time then checks condition
While Loop
```
public static void main(String[] args)
{
	int value = 1;
	while (value <= 10)
	{
		System.out.println(value+1);
		value++;
	}
	System.out.println(“Loop Completed”);
}
```
Do While Loop:
```
public class Test {
   public static void main(String args[]) {
      int x = 10;


      do {
         System.out.print("value of x : " + x );
         x++;
         System.out.print("\n");
      }while( x < 20 );
   }
}
```
* nested loops
    * One loop inside another loop.
    * Ex: 2 for loops
```
class Main {
  public static void main(String[] args) {

    int weeks = 3;
    int days = 7;

    // outer loop prints weeks
    for (int i = 1; i <= weeks; ++i) {
      System.out.println("Week: " + i);

      // inner loop prints days
      for (int j = 1; j <= days; ++j) {
        System.out.println("  Day: " + j);
      }
    }
  }
}
```

## Big O notation
* Can calculate how long it takes a loop to find “i”
* Time complexity
*Used instead of raw time
*Used to help find the most efficient algorithm
*How long it would take relative to the data input/size
* Hash map  --> O(1)
* Binary Search --> O(log N)
* Single loop --> O(n)
* Nested Loop  --> O(n^2)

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