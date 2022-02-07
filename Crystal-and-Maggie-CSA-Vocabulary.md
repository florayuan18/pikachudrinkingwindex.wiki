# Crystal and Maggie CSA VOCABULARY

## Casting
* changing from one data type to another data type
* specifically for Division
 `double d = num / (double) denom;`
* specifically for Truncating (Essentially cuts off number / will automatically round down)
 `(int)(99.9999) → Value of 99`

## Wrapper Classes
 * Wrapper classes provide a way to use primitive data types (int, boolean, etc..) as objects.
 * Wrapper Classes are built in object types
 * Essentially changes any data type into an object

| Primitive Data Type  | Wrapper Data Types  |
| ------------- | ------------- |
| boolean  | Boolean  |
| char | Character  |
| double | Double  |
| integer | Integer  |

```
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
}
```
> Example: Integer is a wrapper class of int

## Concatenation
* Concatenation: Joining two strings
* mixed type concatenation
```
String firstName = "Peter";
String lastName = "Cao"
System.out.println(firstName + lastName);
```

## Math class
* The class Math contains methods for performing basic numeric operations such as the elementary exponential, logarithm, square root, and trigonometric functions
* examples of math class methods:
   * Math.random()
      * returns a random number between 0.0 (inclusive), and 1.0 (exclusive) 
   * Math.max(x, y)
   * Math.min(x, y)
   * Math.sqrt(x)
   * Math.abs(x)
```
   for (int i =0; i < playerA.length; i++) {
            System.out.println("Roll the die for round " + round++);
            playerA[i] = (int) ((Math.random() * 6) + 1);
            playerB[i] = (int) ((Math.random() * 6) + 1);
```

## Compound Boolean Expression
```
if (score < 0 || score > 100)`
     {
         System.out.println("Score has an illegal value.");
     }
     if (score >= 0 && score <= 100)
     {
         System.out.println("Score is in the range 0-100");
     }
```

## Truth Tables
*How two logical conditions are combined based on AND, OR, and NOT
* True and True = True
* False and False = False
* True and False = False
* True or False = True
* False or True = True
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
> This method will print "No, you can't go out" because the boolean expression is false.

## De Morgan's Law
* !(A and B) is the same as Not A or Not B.
* !(A or B) is the same as Not A and Not B.
* || is "or" and && is "and". 
> For ||, either statement has to be true in order for the boolean to be true, and for && both statements have to be true in order for the boolean to be true.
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
| Symbol  | Meaning |
| ------------- | ------------- |
| ==  | Equals  |
| != | Does not Equal  |
| < | Less than  |
| > | Greater than  |
| <= | Less than or equal to|
| >= | Greater than or equal to|
> = is for variable assignments

### Comparing Numbers
* Primitive variables compared using ==, also known as the equality operator, should be compatible between argument types
### Comparing Strings
```
String a = "apple";
String b = "Bob is a high school student who likes apples";
String c = "apple";

a.equals("apple"); // This returns "true"
a.equals(c); // This returns "true"
b.equals(a); // This returns "false"

a.compareTo(c); // This returns 0
b.compareTo(a); // This returns a negative number (capital B comes before a)
a.compareTo("appl"); // This returns a positive number ("appl" is shorter)
```

### Comparing Objects
* both are derived from the same class and have the same values

## Loops
### for loop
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
### enhanced for loop
```
public static void main(String[] args) {	
for (int num = 1; num <= 10; num++)
	{
	System.out.println(num+1);
	}
	System.out.println(“Loop Completed”);
}
```
### While Loop
* Executed based on a given Boolean condition
* If true, loop continues | If false, loop stops
* Condition can be specified
    * ex: while (number > 100)
* **While loop vs. Do while**
    * DO WHILE: runs one time then checks condition (checks at the end)

**While EXAMPLE**
```
public static void main(String[] args){
	int value = 1;
	while (value <= 10){
	System.out.println(value+1);
        value++;
	}
	System.out.println(“Loop Completed”);
}
```
**Do While EXAMPLE**
```
public class Test {
   public static void main(String args[]) {
      int x = 10;
      do {
         System.out.print("value of x : " + x );
         x++;
         System.out.print("\n");
      }
     while( x < 20 );
     }
}
```

### nested loops
 * One loop inside another loop (nested loops)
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
* Used instead of raw time
* Used to help find the most efficient algorithm
* How long it would take relative to the data input/size
* Hash map  --> O(1)
* Binary Search --> O(log N)
* Single loop --> O(n)
* Nested Loop  --> O(n^2)

## Classes

### Creating a Class, describe Naming Conventions
* first letter is a capital letter
`public class ThisIsAClass{}`

### Constructor, describe why there is no return
* Has no return value
* Has the same name as the class that it inside
* Always public
* the variable of input in a constructor is the same as the instance variables
* has different parameters (cannot have multiple constructors with the same number of parameters)
* types of constructors:
   * default constructor
      * Has no parameters
      * For strings, parenthesis are empty
      * For numbers, set to 0
      * For boolean types, set to null
   * overloaded constructors
      * had different parameters
```
//default constructor
    public MaggieDinner(){
    }

    //overloaded constructor
    public MaggieDinner(Boolean rsvp, int selection){
        this.rsvp = rsvp;
        this.selection = selection;
    }
```

### Accessor methods, relationship to getter
* Always public
* make private variables available outside the class
```
//getters
  public String getCompany(){
    return company;
  }
```

### Mutator methods, relationship to setter, describe void return type
* always public
* updates the private variables in a class
```
//setters
  public void setFirstName(String first){
    this.firstName = first;
  }
```

### Static variables, Class variables
* static variables are local to class not to object, keep the value across the objects
* class variables are private instance variables
* Each instance of a class object “has-a” private instance variable
```
private Boolean rsvp;
private int selection;
private String option1;
private String option2 = "";
```
[Code example with class variables](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/MaggieFRQ/MaggieDinner.java)

### Static methods, Class methods
* Static methods: one copy will be available across the objects, belongs to the class rather than the instance of the class
`class.staticmethod()`
```
public static MethodName(){
   
}
```

### this Keyword
* refers to the class itself
* don't do `name = "name"` but do `this.name = name`
```
//overloaded constructor
    public MaggieDinner(Boolean rsvp, int selection){
        this.rsvp = rsvp;
        this.selection = selection;
    }
```

### main method, tester methods
* entry point of execution
```
public static void main(String[] args) {
     MaggiePayroll maggiepayroll = new MaggiePayroll();
     System.out.println("Bonus threshold items are : " + maggiepayroll.computeBonusThreshold());
     maggiepayroll.computeWages(10.0, 1.5);
     maggiepayroll.printWages();
}
```

### Inheritance, extends
* uses the parent class to inherit methods and properties
```
public class Animal{
[example information]
}
public class Dog extends Animal{
}
```

### Subclass constructor, super Keyword
* Superclasses has common attributes and methods of subclasses which they can call upon without repeating code and/or modify
* Subclasses extends superclasses, has an “is-a” relationship
* Super keyword can be used to call superclass’s constructor and methods
* Constructors aren’t inherited, so if not explicitly written, java inserts super() in subclass constructor
* Subclasses can override methods inherited from superclass
```
protected void init() {
        super.name = "While";
        long limit = super.size;
        long[] f = new long[]{1};
        while (limit-- > 0) {
            super.setData(f[0]);
            f = new long[]{f[0] * super.ratio};
       }
   }
```
[Code example with subclass](https://github.com/rkwreck/team_giraffe_website/blob/master/src/main/java/com/example/sping_portfolio/controllers/geometricModel/GeoStream.java)
### Overloading a method
* same name different parameters
```
    public MaggiePasswordGenerator(int length,String prefix) {
        this.prefix = prefix;
        this.length = length;
    }

    public MaggiePasswordGenerator(int length) {
        this.prefix = "A";
        this.length = length;
    }
```

### Overriding a method, same signature of a method
* parent and child class have the same method name
```
class Vehicle{  
  //defining a method  
  void run(){System.out.println("Vehicle is running");}  
}  
//Creating a child class  
class Bike2 extends Vehicle{  
  //defining the same method as in the parent class  
  void run(){System.out.println("Bike is running safely");
}
```

### Abstract Class, Abstract Method
* cannot be instantiated
* it can be used only as a parent class
* cannot create objects
```
//cannot be instantiated 
abstract void classAbstract (){
	abstract void message (){
	{
} 
```

### Object superclass methods: toString(), compare(), clone()
* when you compare two objects, you implement the methods of toString();
* toString() prints the contents of the object
```
//tostring method
  public String toString(){
      String tostring = "Company: " + this.company + "\n" +
                        "First Name: " + this.firstName + "\n" +
                        "Last Name: " + this.lastName + "\n" +
                        "Birthday: " + this.birthday + "\n" +
                        "Cake Flavor: " + this.cakeFlavor;
      return tostring;
 }
```
* compare() compares two class specific objects (x, y) given as parameters
```
 int x = 30;
 int y = 30;
 as 30 equals 30,
 Output will be zero
 System.out.println(Integer.compare(x, y));
 int w = 15;
 int z = 8;
 // as 15 is greater than 8,
 // Output will be a value greater than zero
 System.out.println(Integer.compare(w, z));
}
```

### Late binding of object, referencing superclass object
`Animal a = new Chicken(); Animal b = new Goat();`
> a is a chicken object even though it is declared as an Animal object

### Polymorphism: any of overloading, overriding, late binding
* a task that can perform a single action in different ways
> Vehicle is base class and it has a Drive method and car, van, SUV are the child objects derived from the Vehicle; Drive method can be called on car, van, SUV this is called polymorphism


## PBL Vocabulary

### Web API
* stands for "Application Programming Interface"
* Defines interactions between multiple software intermediaries
* defines the kinds of requests that can be made, how to make them, the data formats to be used, and the conventions to follow
* Better than web scraping\
[API Guide](https://padlet.com/jmortensen7/rest)

### REST
* stand for "Representational State Transfer"
* also known as RESTful APIs

### FETCH
Send network requests to the server and load new information whenever it’s needed (used in Web API to get the data from the HTTP)

### Request
Requests a data from the API (usually in the form JSON and needs to be converted to text)

### Response
Refers to the data sent back from the API.

### CRUD
* Create, Read, Update, Delete
> **Example of CRUD Model**\
> Create: A new record was added to the table, first with the User ID then all of the corresponding data.\
> Read: The table was filtered based off of the chosen ID.\
> Update: Existing records are updated and new records are added if they previously did not.\
> Delete: The records are taken out of the database.

![CRUD img](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/resources/static/images/CRUF.png)